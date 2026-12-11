# Graph API traversal and responses

With normal REST requests, you might want to search for entries first and then
look up details about their projects in a separate request. The Graph API lets
you choose which entries to retrieve and which fields to return from them and
their related resources in one request. For example, you can find entries in
projects created after a given date and return the project name and selected
archive fields for each match.

!!! tip
    - Use the REST API for straightforward lookups, such as getting a project's
      details.
    - Use the Graph API to retrieve selected fields from related resources in
      one request.
    - Use `ArchiveQuery` for bulk archive retrieval or analysis with
      schema-aware Python objects. See
      {{ nav_link("howto/manage/program/archive_query.md", breadcrumb=True) }}
      for examples and
      {{ nav_link("reference/archive_query.md", breadcrumb=True) }} for client
      options.

## Navigating the graph structure

In a graph API, the graph is a model of how objects are connected. In NOMAD,
those objects are resources such as projects and entries. A request can follow
their connections to retrieve related data.

In the diagram below, the boxes represent NOMAD resources, and each arrow is labeled
with the JSON key that reaches a related resource. For example, nesting
`entries` under a project follows the relationship from that project to the
entries it contains.

<figure markdown style="width: 100%">

```mermaid
flowchart TD
    accTitle: Selected relationships between NOMAD resources
    accDescr: A project connects to its entries and files. An entry connects to its stored archive and indexed metadata.
    Project["Project"] -->|entries| Entry["Entry"]
    Project -->|files| Files["Project files"]
    Entry -->|archive| Archive["Stored archive"]
    Entry -->|metadata| Metadata["Indexed metadata"]
```

<figcaption>The example below follows <code>entries</code>. The other arrows show paths to a project's files, an entry's stored archive, and its indexed metadata.</figcaption>
</figure>

**Related pages:** [Reference > Graph API > Resources and traversal keys](../reference/graph_api.md#resources-and-traversal-keys).

## How a graph request shapes its response

The Graph API accepts a nested JSON body at `POST /graph/query`. The body
specifies where NOMAD starts, which relationships it follows, and which fields
it returns.

In the request below, `uploads` is the API key for
[projects](../reference/glossary.md#project).
`<project-id>` identifies the project, and `<entry-id>` identifies one of its
entries under `entries`.

When a field is set to `"*"` in the request, NOMAD returns that field's value.
In this example, `"upload_name": "*"` returns the project's name, and
`"mainfile_path": "*"` returns the entry's mainfile path.

```json hl_lines="5"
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

A field can appear at different paths in the response depending on where the
request starts. For example, the project name appears at
`uploads/<project-id>/upload_name` when starting from the project, or at
`entries/<entry-id>/upload/upload_name` when starting from one of its entries.
The request must use a supported path. For example, changing `upload_name` to
`project_name` in the request does not rename the field in the response.

## Selecting resources and fields

A graph request makes two separate choices: which resources to retrieve and
which fields to return from those resources.

Suppose you know the project's ID but want the mainfile paths of several
entries whose IDs you do not know. Use `"*"` as a key under the project's
`entries` to apply the same field selection to each entry on the current
page. Within that selection, `"mainfile_path": "*"` asks for the field's
value.

When a key represents a group of resources, such as a project's `entries`,
`m_request.query` can narrow which resources match before the request selects
their fields. For example, a project's entries can be filtered to those handled
by a particular parser, while `search` can filter by indexed scientific
quantities. If you already know the entry ID, select it directly instead of
enumerating a filtered page. Access permissions apply regardless of how the
request selects resources.

**Related pages:** [How-to guides > ... > Make Graph API calls > Retrieve entries in a project](../howto/manage/program/graph_api.md#list-entries-in-a-project);
[Reference > Graph API > Collection queries and pagination](../reference/graph_api.md#collection-queries-and-pagination).

## Search index and stored archives

NOMAD's search index (Elasticsearch) contains metadata and scientific fields
that can be used to find entries. An entry's stored archive contains its
processed data, organized by its schema, including fields that may not be
indexed.

Which fields are indexed depends on the deployment and its installed schema
packages. To look up the searchable fields on your deployment, see
[How-to guides > ... > Make Graph API calls > Find entries by metadata and retrieve selected data](../howto/manage/program/graph_api.md#find-entries-by-metadata-and-retrieve-selected-data).

A `search` request returns a page of hits keyed by entry ID. On NOMAD Central,
the following request finds public entries with a reduced chemical formula
of `Si` and selects that same field to return:

```json hl_lines="6 12"
{
  "search": {
    "m_request": {
      "query": {
        "owner": "public",
        "query": {"results.material.chemical_formula_reduced": "Si"},
        "pagination": {"page_size": 1}
      }
    },
    "*": {
      "results": {
        "material": {"chemical_formula_reduced": "*"}
      }
    }
  }
}
```

The response contains up to one hit, with the formula under
`search/<entry-id>/results/material/chemical_formula_reduced`.

If the entry ID is already known, `entries/<entry-id>/metadata` reads its
indexed fields without a separate `search` request. The following request
selects the same nested formula field:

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

For the selected entry, the formula appears in the response under
`entries/<entry-id>/metadata/results/material/chemical_formula_reduced`.

Both examples read the search index. Stored archives are reached through a
different path. A search hit links to its entry, which in turn links to the
archive. That's why `search/<entry-id>/entry/archive` includes `entry`. A
request that starts at the entry reaches the archive directly through
`entries/<entry-id>/archive`.

The two paths `entries/<entry-id>/metadata` and
`entries/<entry-id>/archive/metadata` use different sources even when some of
their fields have the same names. Access can also differ. For example, a
published entry under embargo can appear in search results even if you don't
have access to its archive or raw files.

**Related pages:** [Reference > Graph API > Search-index queries](../reference/graph_api.md#search-index-queries).

## Resolving archive references

In the examples above, a `"*"` value is shorthand for setting
`"directive": "plain"` in the field's `m_request` object. It asks NOMAD to return that field's value. The expanded form is:

```json
{
  "<field>": {
    "m_request": {"directive": "plain"}
  }
}
```

However, an archive can not only contain data values but also references that point to data
elsewhere in the same archive or in another entry's archive.
For a reference field, plain retrieval returns the stored reference as a
string in the response field, without fetching the data it points to.

With `"directive": "resolved"` in the same `m_request` object, NOMAD also
returns the referenced data and rewrites the reference to point to it within
the same response.

NOMAD puts the referenced data under the top-level `uploads` key, even when
the request starts at a different key. This lets multiple references point
to one copy rather than repeating the data at each reference.

If the target is missing or you don't have access to it, NOMAD returns the
original reference string without adding the target under `uploads`. Check
`m_errors` in the archive portion of the response for an `ARCHIVEERROR`
explaining why. If the request reaches its `resolve_depth` limit, NOMAD
leaves further references unresolved without reporting an error.

**Related pages:** [How-to guides > ... > Make Graph API calls > Follow an archive reference](../howto/manage/program/graph_api.md#follow-an-archive-reference);
[Reference > Graph API > Archive references](../reference/graph_api.md#archive-references).

## Related pages

- {{ nav_link("howto/manage/program/graph_api.md", breadcrumb=True) }} — retrieve related data in practice.
- {{ nav_link("reference/graph_api.md", breadcrumb=True) }} — exact request and response conventions.
- {{ nav_link("explanation/data.md", breadcrumb=True) }} — entries, archives, and schemas.
- {{ nav_link("explanation/auth.md", breadcrumb=True) }} — visibility and permissions.
