# Graph API traversal and responses

The REST API works well for simple lookups, such as getting a project's details
by ID. When you need data from related resources, you may need more than one
REST request. The Graph API lets you select the fields you need from those
resources in one request.

For example, suppose you want to find entries by chemical formula on NOMAD
Central and check the processing status of the projects you can access. With
the REST API, you can first search for the entries, then use the results to look
up their projects by ID. A Graph API request can find the entries and follow each
match to its project to return the project's `process_status` in the same
response.

Both APIs use the same data sources for these lookups: The entry search uses
indexed metadata in Elasticsearch, while the project's processing status comes
from its record in MongoDB.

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

In the following diagrams, **rectangles and ovals** represent NOMAD resources
you can select, such as files, archive sections, and schema definitions. Each
oval also names a **top-level key** you can put directly inside the request's
outermost JSON object. The **label on each arrow** shows what to nest under the
current selection to reach the next box.
The diagrams show how to structure a request, not where NOMAD stores the data.

### Projects, entries, and search

<figure markdown style="width: 100%">

```mermaid
flowchart TD
    accTitle: Request paths between users, projects, entries, and archives
    accDescr: The top-level keys shown are users, uploads, entries, and search. A user links to associated projects and entries. A project links to its entries, and an entry links back to its project. An entry links to its stored archive and indexed metadata. Indexed metadata links back to the entry.
    User(["User<br/>Top-level key: users"])
    Project(["Project<br/>Top-level key: uploads"])
    Entry(["Entry<br/>Top-level key: entries"])
    Index(["Indexed metadata<br/>Top-level key: search"])
    User -->|uploads| Project
    User -->|entries| Entry
    Project -->|entries| Entry
    Entry -->|upload| Project
    Entry -->|archive| Archive["Stored archive"]
    Entry -->|metadata| Index
    Index -->|entry| Entry
```

<figcaption>Any of the keys in the ovals can be used at the top level of a request, regardless of where the oval appears.</figcaption>
</figure>

Example request paths (each `/` separates nested JSON keys):

- **Known project:** `uploads/<project-id>/entries/<entry-id>` selects an
  entry in a project.
- **Known entry:** `entries/<entry-id>/archive` selects the stored archive.
  `entries/<entry-id>/metadata` instead selects the entry's indexed
  (searchable) metadata.
- **Search:** `search/*/entry/archive` goes from matching indexed metadata
  through `entry` to the stored archive. The `"*"` key selects the hits on the
  current page; the response uses their entry IDs as keys.
- **Project status from a search:** `search/*/entry/upload/process_status`
  follows each matching entry to its project and returns its processing status
  if you have access. The final key, `process_status`, selects a field rather
  than following another relationship.
- **User:** `users/me/uploads/<project-id>` selects a project associated
  with the authenticated user, and `users/me/entries/<entry-id>` selects an
  associated entry. To select a different user, replace `me` with the user
  ID. Access permissions still apply.

**Related pages:** [Reference > Graph API > Resources and traversal keys](../reference/graph_api.md#resources-and-traversal-keys).

### Raw files

The Graph API can inspect a file by name in a project's file tree or find
the mainfile NOMAD starts from when processing an entry. Both routes return
file information, such as `path` and `size`, without downloading the file.

<figure markdown style="width: 100%">

```mermaid
flowchart TD
    accTitle: Request paths to raw files and back to entries
    accDescr: A project leads to a tree of raw files through files. Directory and file name keys select a raw file. An entry leads directly to its mainfile. A raw file leads to an entry only if NOMAD recognizes the file as a mainfile.
    Project["Project"] -->|files| Tree["Raw-file tree"]
    Tree -->|directory and file names| File["Raw file"]
    Entry["Entry"] -->|mainfile| File
    File -->|entry| Entry
```

<figcaption>Only a file that NOMAD recognizes as a mainfile links back to an entry.</figcaption>
</figure>

Example request paths:

- **Via the project:** `uploads/<project-id>/files/run/example.archive.json`
  follows `files` and then selects `run` and `example.archive.json` as nested
  JSON keys. Add `entry` under the file name to reach its entry, if the file
  is a mainfile.
- **Via the entry:** `entries/<entry-id>/mainfile` selects the file without
  naming it. The field `mainfile_path`, by contrast, returns only the path
  as a string.

**Related pages:** [How-to guides > ... > Make Graph API calls > Inspect the files associated with an entry](../howto/manage/program/graph_api.md#inspect-the-files-associated-with-an-entry).

### Archive sections and definitions

Sometimes you only need to know what an archive contains, without retrieving
all its data. A graph request can return the section structure and omit the
quantity values, while still including labels if you ask for them (see
[Reference > Graph API > Field selection](../reference/graph_api.md#field-selection)). If an archive contains several sections of the same
type, labels can help you tell them apart and choose which ones to retrieve.

Archive sections are selected by name, such as `data` when present. The
`m_def` key selects the definition of the current section, whether that's the
archive root or a section nested inside it. If the schema is unfamiliar, the
definition helps you interpret the values by describing a quantity's type
and, where applicable, its unit.

<figure markdown style="width: 100%">

```mermaid
flowchart TD
    accTitle: Request path from an archive section to its definition
    accDescr: A section name such as data selects a section within the stored archive. The m_def key selects the definition of that section.
    Archive["Stored archive"] -->|section name, e.g. data| Section["Archive section"]
    Section -->|m_def| Definition["Section definition"]
```

<figcaption>The archive holds the data. A section definition describes the structure of that data.</figcaption>
</figure>

**Related pages:** [Reference > Graph API > Archive selection and limits](../reference/graph_api.md#archive-selection-and-limits);
[Reference > Graph API > Schema definitions](../reference/graph_api.md#schema-definitions);
[Explanation > Data structure > Schemas](data.md#schemas).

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

When you write a graph request, you choose which resources to retrieve and
which fields to return from them. How you choose the entries depends on what
you already know:

- **You know the entry ID:** Select that entry directly.
- **You know the project ID:** Use `entries` under `uploads/<project-id>`.
  You can narrow the list by specifying filter criteria in `m_request.query`
  under `entries`.
- **You have metadata criteria:** Use `search` to find matching entries by
  indexed fields, even if you don't know their entry or project IDs.

You choose which fields to return separately. For example, to get mainfile
paths from a known project, add a `"*"` key under
`uploads/<project-id>/entries`. In the JSON object under that key, put
`"mainfile_path": "*"` to return the path for each entry on the current page.
Changing the filter criteria changes which entries match, not which fields
you ask for.

**Related pages:** [How-to guides > ... > Make Graph API calls > Retrieve entries in a project](../howto/manage/program/graph_api.md#list-entries-in-a-project);
[Reference > Graph API > Collection queries and pagination](../reference/graph_api.md#collection-queries-and-pagination).

## Search index and stored archives

A graph request can retrieve processing information, searchable metadata, or
processed data. The path you choose determines where NOMAD gets the data:

- **Processing information (MongoDB):** NOMAD stores information such as a
  project's processing status and which parser handled an entry. Filtering
  `uploads/<project-id>/entries` by parser selects entries within that
  project, without using the search index.
- **Search index (Elasticsearch):** Some entry metadata and scientific fields
  are indexed so `search` can find entries by those fields. If you already
  know the entry ID, `entries/<entry-id>/metadata` selects its indexed fields
  directly.
- **Stored archive:** An entry's archive contains its processed data, organized
  by its schema. `entries/<entry-id>/archive` selects that data, including
  fields that may not be indexed and therefore cannot be used with `search`.

Some fields, such as `entry_id`, appear in both indexed metadata and archive
metadata. `entries/<entry-id>/metadata` selects the indexed copy;
`entries/<entry-id>/archive/metadata` selects the metadata stored in the
archive. Access can also differ. Depending on the search scope, a published
entry under embargo can appear in the results even if you don't have access
to its archive or raw files.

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

If you already know the entry ID, you can select the same indexed field at
`entries/<entry-id>/metadata/results/material/chemical_formula_reduced`
without a separate `search` request.

**Related pages:** [Reference > Graph API > Search-index queries](../reference/graph_api.md#search-index-queries).

## Resolving archive references

An archive can contain values and references to data elsewhere in the same
archive or in another entry's archive. If you only need to know where a
reference points, you can retrieve the stored reference without fetching the
data. If you need the linked data, you can resolve the reference to include
that data in the same response.

By default, selecting just the reference field with `"*"` returns the stored
reference string. The `"*"` value is shorthand for `"directive": "plain"`
in that field's `m_request` object:

```json
{
  "<field>": {
    "m_request": {"directive": "plain"}
  }
}
```

With `"directive": "resolved"` in the same `m_request` object, NOMAD tries
to retrieve the linked data. When successful, it puts the data under the
top-level `uploads` key in the response, even if the request has no `uploads`
key. NOMAD rewrites the reference to point there, so multiple references
can point to one copy instead of repeating the same data.

Referenced data can itself contain references to other data, forming chains
of links. Setting `resolve_depth` limits how many references NOMAD follows
along each path, which can reduce the response size. It doesn't limit how
many levels of nested data are returned from a linked section. If a target
is missing or inaccessible, the response keeps the original reference
without including the data it points to. If NOMAD finds the target but cannot
read its data, the response can contain a rewritten path without the linked
data.

**Related pages:** [How-to guides > ... > Make Graph API calls > Follow an archive reference](../howto/manage/program/graph_api.md#follow-an-archive-reference);
[Reference > Graph API > Archive references](../reference/graph_api.md#archive-references).

## Related pages

- {{ nav_link("howto/manage/program/graph_api.md", breadcrumb=True) }} — retrieve related data in practice.
- {{ nav_link("reference/graph_api.md", breadcrumb=True) }} — exact request and response conventions.
- {{ nav_link("explanation/data.md", breadcrumb=True) }} — entries, archives, and schemas.
- {{ nav_link("explanation/auth.md", breadcrumb=True) }} — visibility and permissions.
