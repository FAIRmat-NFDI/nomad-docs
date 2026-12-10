# Graph API traversal and responses

Suppose you know the IDs of a project and one of its entries. To retrieve
both the project name and the entry's mainfile path, you could make separate
REST requests for the project and the entry. The Graph API lets you select
those two values in one request by following the relationship from the
project to its entry.

Use an ordinary REST endpoint for a straightforward lookup, such as getting
the project details alone. Use the Graph API when you need specific fields
from related resources. For bulk archive retrieval and analysis with
schema-aware Python objects, use `ArchiveQuery`.

## Selection and response assembly are related but distinct

A graph request is the nested JSON body sent to `POST /graph/query`. It
specifies where to start, which relationships to follow, and which fields to
return. Each resource you can navigate to, such as a project or entry, is a
*node* in the graph.

In the following request, `uploads` is the API name for the project collection.
`<project-id>` selects a project, and the nested `entries` key follows the
relationship to entries in that project. `<entry-id>` selects one of them.
At the end of each path, `"*"` as a value asks NOMAD to return the named field.

```json
{
  "uploads": {
    "<project-id>": {
      "upload_name": "*",
      "entries": {
        "<entry-id>": {
          "mainfile_path": "*"
        }
      }
    }
  }
}
```

In a successful response, the two selected values appear at the paths used
in the request. The project name stays at the project level, and the
mainfile path appears under the selected entry:

```json
{
  "uploads": {
    "<project-id>": {
      "upload_name": "Example project",
      "entries": {
        "<entry-id>": {
          "mainfile_path": "example.archive.json"
        }
      }
    }
  }
}
```

Here the IDs and field paths determine what NOMAD retrieves and where the
values appear. The request names API resources, not storage systems. To
select records by criteria rather than by ID, use a collection's
`m_request.query` filter; it applies before field selection. Paginated
collections can add `m_response` with page information, and resolving
references or retrieving schema definitions can add data outside the
selected paths.

Selecting fields across related resources is similar to GraphQL. NOMAD uses
its own JSON format, not the GraphQL query language, and can select fields
defined by the schema of a particular archive.

## Data sources and relationships

In the example above, the `entries` key under `<project-id>` follows a
relationship from the project to its entries. The arrow shows that step in
the request. In contrast, `upload_name` and `mainfile_path` select values
from the project and entry; they do not lead to another resource.

<figure markdown style="width: 100%">

```mermaid
flowchart LR
    Project["Project"] -->|entries| Entry["Entry"]
```

<figcaption>The <code>entries</code> key connects the selected project to the entry in the example.</figcaption>
</figure>

Other relationships lead to different kinds of data about the same entry.
For example, the entry's processing record tracks whether processing is
complete, while following `archive` retrieves its processed data. The
[Reference > Graph API > Resources and traversal keys](../reference/graph_api.md#resources-and-traversal-keys)
lists the other paths, including those for files, datasets, and definitions.

## Choosing records and choosing fields

Suppose you know the project's ID but want the mainfile paths of several
entries whose IDs you do not know. Use `"*"` as a key under the project's
`entries` to apply the same field selection to each entry on the current
page. Within that selection, `"mainfile_path": "*"` asks for the field's
value. The two asterisks do different jobs.

If you only want entries handled by a particular parser, use
`m_request.query` on that collection to filter the records before selecting
their fields. The available filters depend on the collection: a project's
entries can be filtered by parser name, while `search` can filter by indexed
scientific quantities. If you already know the entry ID, select it directly
instead of enumerating a filtered page. All three approaches respect access
permissions.

**Related pages:** [How-to guides > ... > Make Graph API calls > Retrieve entries in a project](../howto/manage/program/graph_api.md#list-entries-in-a-project);
[Reference > Graph API > Collection queries and pagination](../reference/graph_api.md#collection-queries-and-pagination).

## Finding entries and reading their archives

Use `search` to find entries based on information in the Elasticsearch
index, such as a material's chemical formula. The root `search` key runs an
entry search and returns a page of hits keyed by entry ID. It does not search
arbitrary archive contents. If you already know the entry ID and only want
its indexed metadata, you can get it through `entries/<entry-id>/metadata`
without running a separate search.

Indexed fields can be nested. For example, if the index contains a reduced
chemical formula for that entry, the following selection returns it under
`metadata/results/material/chemical_formula_reduced`. The same `results`
selection can be used within a search hit.

```json
{
  "entries": {
    "<entry-id>": {
      "metadata": {
        "results": {
          "material": {"chemical_formula_reduced": "*"}
        }
      }
    }
  }
}
```

Use the archive when you need the processed data organized by the entry's
schema, including quantities that are not indexed. If you start from a
search hit, follow `search/<entry-id>/entry/archive`: `entry` takes you
from the hit to the entry that owns the archive. If you start from a known
entry, you are already there, so use `entries/<entry-id>/archive` directly.

The two paths `entries/<entry-id>/metadata` and
`entries/<entry-id>/archive/metadata` use different sources even when some of
their fields have the same names. Finding an entry in the index does not
guarantee permission to read its archive or raw files.

**Related pages:** [Reference > Graph API > Search-index queries](../reference/graph_api.md#search-index-queries).

## Archive references can expand the response

An archive reference points to data elsewhere in the same archive or in
another entry. For example, a workflow input can refer to an output defined
elsewhere in the workflow. Use plain retrieval if you only need the
reference as stored. If you also need the referenced data, request
`directive: resolved` to retrieve it in the same response.

In this example response, the request started at `entries`. The input's
`section` is still a string, but it now tells you where to find the output
in the response. Start at the top-level `uploads` key and follow the path;
the last segment, `0`, selects the first item in `outputs`.

```json
{
  "entries": {
    "<entry-id>": {
      "archive": {
        "workflow2": {
          "inputs": [
            {"section": "uploads/<project-id>/entries/<entry-id>/archive/workflow2/outputs/0"}
          ]
        }
      }
    }
  },
  "uploads": {
    "<project-id>": {
      "entries": {
        "<entry-id>": {
          "archive": {
            "workflow2": {
              "outputs": [{"name": "Example target"}]
            }
          }
        }
      }
    }
  }
}
```

This path is not a URL: reading the target does not require another HTTP
request. If several references point to the same target, they can point to
one copy in the response. A target can still be missing because of access
restrictions or retrieval limits.

**Related pages:** [Reference > Graph API > Archive references](../reference/graph_api.md#archive-references).

## Related pages

- {{ nav_link("howto/manage/program/graph_api.md", breadcrumb=True) }} — retrieve related data in practice.
- {{ nav_link("reference/graph_api.md", breadcrumb=True) }} — exact request and response conventions.
- {{ nav_link("explanation/data.md", breadcrumb=True) }} — entries, archives, and schemas.
- {{ nav_link("explanation/auth.md", breadcrumb=True) }} — visibility and permissions.
