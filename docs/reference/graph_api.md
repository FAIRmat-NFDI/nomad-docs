# Graph API

`POST /graph/query` accepts a JSON request and returns selected fields from
related NOMAD resources. The path is relative to your deployment's API base
URL. See
[Reference > REST API > API discovery and base URLs](api.md#api-discovery-and-base-urls).

Public data can be queried without authentication. A personal access token
for this endpoint needs the `graph:read` scope. Resource permissions still apply.

For how requests follow relationships, see
{{ nav_link("explanation/graph_api.md", breadcrumb=True) }}.

## Request and response structure

A request uses resource keys and IDs to select resources, and field names
to select the data to return. An optional `m_request` object controls how
NOMAD retrieves the resource or field it appears under.

A `"*"` **value** returns a field's value using the `plain` directive. For
example, `"upload_name": "*"` is equivalent to
`"upload_name": {"m_request": {"directive": "plain"}}`. A reference field
selected on its own this way returns the stored reference without following
it. An `m_request` object can also return fields without naming them
individually. An explicit child selection takes precedence for that child.

A *collection* is a group of resources of the same kind, such as the entries
under a project's `entries` key. A `"*"` **key** in a collection applies the
same field selection to each resource on the current page. For project
entries, a plain request without a child selection returns entry IDs as both
keys and values.

The following table shows request and response fragments under `uploads/<project-id>/entries`. The response fragments omit `m_response`.

| Request fragment | Response fragment |
| --- | --- |
| `{"m_request": {"directive": "plain"}}` | `{"<entry-id>": "<entry-id>"}` |
| `{"*": {"mainfile_path": "*"}}` | `{"<entry-id>": {"mainfile_path": "example.archive.json"}}` |

## Resources and traversal keys

The following table shows common keys at the request root or under a
resource, and what they select.

| Context | Key | Target |
| --- | --- | --- |
| Request root | `uploads`, `entries`, `groups` | Resource records keyed by ID. |
| Request root | `users` | A user selected by ID or by `me` for the authenticated user. |
| Request root | `search` | Indexed entry metadata, keyed by entry ID. |
| Request root | `metainfo` | Registered schema packages. |
| Project (`uploads/<project-id>`) | `entries` | Entry processing records belonging to the project. |
| Project | `files` | Raw-file directory information. |
| Entry processing record | `upload` | The project's processing record. |
| Entry processing record | `metadata` | The entry's indexed metadata, not its stored archive metadata. |
| Entry processing record | `archive` | The stored archive. |
| Entry processing record | `mainfile` | Mainfile information from the project's raw files. |
| Indexed metadata (search hit or an entry's `metadata`) | `entry` | The corresponding entry processing record. |
| Raw file | `entry` | The associated entry processing record, if the file is recognized as a mainfile. |
| User | `uploads`, `entries` | Collections associated with that user, subject to permissions. |
| Archive section | `m_def` | Its metainfo definition. |

To select fields for records in a collection such as `entries`, use a record
ID or a collection selector. Single-resource keys such as `upload`, `archive`,
and `metadata` do not require another ID.

`uploads` is the backend resource for GUI projects.

`users` does not support `m_request.query` or `m_request.pagination`. These
options can still be used on nested collections such as `users/me/uploads`.
For an example request and response, see
[How-to guides > ... > Make Graph API calls > List projects associated with your account](../howto/manage/program/graph_api.md#list-projects-associated-with-your-account).

On an entry processing record, `mainfile_path` returns the mainfile's path
within the project. The `mainfile` key returns file information instead.
In archive metadata, the field `mainfile` contains the path string.

## Response keys

The following table describes keys you may see in a Graph API response.

| Response key | Meaning |
| --- | --- |
| Resource ID | Identifies a selected resource. The value depends on what the request selects. |
| `m_response` | Details such as the collection query or pagination, when applicable. |
| `m_errors` | Errors that occurred while retrieving part of the requested data. |
| Top-level `uploads` or `metainfo` | May contain targets of resolved archive or definition references, even if the request starts at a different key. |

## Collection queries and pagination

For collection requests, `query` and `pagination` go in the collection's
`m_request` object, for example under `uploads/<project-id>/entries`. A query
on a parent collection does not filter its child collections.

The following table lists the supported filters and pagination models.

| Collection | `m_request.query` model | `m_request.pagination` model |
| --- | --- | --- |
| `entries` | `EntryQuery`: `mainfile`, `parser_name`, `references` | `EntryProcDataPagination` |
| `uploads` | `UploadProcDataQuery`: `upload_id`, `doi`, `upload_name`, `is_processing`, `is_published`, `process_status`, `is_owned` | `UploadProcDataPagination` |
| `groups` | `UserGroupQuery`: `group_id`, `user_id`, `search_terms` | `UserGroupPagination` |
| `search` | A complete entry-search `Metadata` request, described below | `MetadataPagination` |

Each `entries` filter takes a list of case-sensitive regular expressions.
An entry must match at least one pattern for each field included in the query.
For example, this `m_request` fragment filters a project's `entries` by parser
name:

```json
{
  "m_request": {
    "query": {"parser_name": ["^parsers/vasp$"]}
  }
}
```

For how to add this filter to a request, see
[How-to guides > ... > Make Graph API calls > Filter project entries](../howto/manage/program/graph_api.md#filter-project-entries).

Collections are paginated even without an explicit page size. The `"*"` key
applies to the current page. The response includes `total` and, when available,
`next_page_after_value` under the collection's `m_response.pagination`.
Using that value as `page_after_value` in the next request tells NOMAD where
to resume. The last non-empty page can still include `next_page_after_value`,
so the next page may be empty. A successful response with no results or with
`next_page_after_value` missing or set to `null` marks the end.

An explicit ID selects a resource directly rather than a page of matches.
Which resources can match depends on where the request starts and on the
user's permissions. For example, a project's `entries` collection is limited
to that project's entries. A request to the root `entries` collection does
not search the public index; `search` does.

### Search-index queries

Use the top-level `search` key to find entries by indexed metadata without
knowing their IDs in advance. The search settings go in
`search.m_request.query`. The fields to return are selected separately:

- `search.m_request.query.query` contains the filter criteria. The `owner`
  setting alongside those criteria limits which entries the search considers.
- `search.m_request.query.required` controls which fields the initial search
  loads from the index. It does not load fields from stored archives.
- The `"*"` key directly under `search` specifies what to return for each
  matching entry on the current page.

A `search` uses its own filters. Nesting it under a project does not limit
the results to that project.

For an example request and response, see
[How-to guides > ... > Make Graph API calls > Find entries by metadata and retrieve selected data](../howto/manage/program/graph_api.md#find-entries-by-metadata-and-retrieve-selected-data).
The How-to also shows how to look up searchable fields.

Search hits are keyed by entry ID even when `entry_id` is not selected as a
field. The Graph API accepts `aggregations` in the entry-search settings but
does not return aggregation results. For those, use `POST /entries/query`.

`search.m_request.query.pagination` takes precedence over
`search.m_request.pagination` if both are set. The response includes page
information at `search.m_response.pagination`.

Set `owner` explicitly: its default depends on whether the request is
authenticated. See [Reference > REST API > Entry queries](api.md#entry-queries)
and the deployment's `POST /entries/query` model for accepted search criteria
and ownership scopes.

**Related pages:** [Explanation > Graph API > Search index and stored archives](../explanation/graph_api.md#search-index-and-stored-archives).

## Archive selection and limits

Archive paths follow the entry's schema, so fields and references can vary
by plugin or schema version. Archive selections do not accept
`m_request.query` filters. Use [Search-index queries](#search-index-queries)
to match entries before selecting data from their archives.

### Field selection

An archive request can name fields directly or use a plain `m_request` on
a section to select its fields without listing them. The `"*"` key used for
collections does not select archive or schema definition fields.

Set either `include` or `exclude` in `m_request`, not both. These glob
patterns match field names directly under the selected section. For example,
`"include": ["*name*"]` selects fields with `name` in their names. If a match
is a subsection, the pattern is not reapplied to its fields. Set a filter on
that subsection to limit those fields. [Schema definitions](#schema-definitions)
use different matching rules.

| Option | Behavior |
| --- | --- |
| `include_quantities: false` | Return the section structure without quantity values. Quantities requested by name are still returned. The default is `true`. |
| `include_label_quantities: true` | When `include_quantities` is `false`, still return scalar label fields such as `name` or a label field designated by the schema. The default is `false`. |

Settings such as `include_quantities` carry over to nested sections unless
overridden. With `inherit_from_parent: false`, a child uses defaults for any
settings it does not specify.

### List indices and pagination

Archive requests can select individual list positions or a range. Pagination
applies to repeating subsections, not to the fields within a section.

| Option | Behavior |
| --- | --- |
| `index: [i]`, or a field name such as `inputs[0]` | Select a zero-based list position. Negative indices count from the end. |
| `index: [start, end]`, or `inputs[0:2]` | Select a range with an **inclusive** end: `0:2` requests positions 0, 1, and 2, unlike Python slicing. |
| `pagination.page_size` | Number of items per page; defaults to 10 when pagination is enabled. |
| `pagination.page` | Page number, starting at 1. |
| `pagination.page_containing` | Zero-based item position. Returns the page containing that item, or the first page if the position is out of range. Cannot be combined with `page`. |

Both index selection and pagination keep items at their original list
positions. Positions before a returned item can appear as `null`.

For backends with archive pagination, page information appears in the parent
section at `m_response.subsection_lists.<subsection-name>.pagination`.
Explicitly selected children do not inherit the parent's selected page.
Repeating subsections returned without being named inherit only the page size.

### Depth and size limits

| Option | Behavior |
| --- | --- |
| `depth` | Limits traversal into nested archive sections. The depth limit alone does not omit primitive values. |
| `max_list_size`, `max_dict_size` | Omit lists or objects larger than the limit instead of truncating them. |

If the depth limit prevents NOMAD from entering a subsection, or a list or
object is larger than its size limit, the response can show an `__INTERNAL__:`
marker followed by the archive path instead of the contents. That path does
not mean the contents are available elsewhere in the response. A request can
still select specific fields or list items directly, so these options do not
cap the size of the whole response.

For limits on following references rather than entering nested sections, see
[Archive references](#archive-references).

## Archive references

An archive reference points to data in the same archive or another entry's
archive. What NOMAD returns depends on what the request selects:

- By default, selecting just the reference field with `"*"` or
  `"directive": "plain"` returns the stored reference string without retrieving
  the target.
- Setting `"directive": "resolved"` on the reference requests the target.
  Naming a field beneath the reference, as in `"section": {"name": "*"}`, also
  follows it, even with `plain`.

When resolution succeeds, NOMAD rewrites the reference to a path within the
same response. The target appears under the top-level `uploads` key even if
the request starts at `entries` or `search`. The same path format applies to
references within one archive and references to other entries on the same
deployment. The Graph API does not resolve references across deployments.

```text
uploads/<project-id>/entries/<entry-id>/archive/<section-path>
```

If the target is missing or inaccessible, the response keeps the original
reference and omits the target. An `ARCHIVEERROR` in the archive's `m_errors`
explains why. If NOMAD finds the target but cannot read its data, the path can
still be rewritten even if the target is absent or `null` in the response.
Check `m_errors` in the affected part of the response.

`resolve_depth: 1` follows one reference along each path. Further references
are left unresolved without an error. This limit counts references followed,
not levels of nesting in the archive. Without a resolution limit, NOMAD can
follow further references, increasing the response size.

| Additional option | Behavior |
| --- | --- |
| `always_rewrite_references` | Normalize reference paths even for plain retrieval; it does not by itself retrieve their targets. |
| `resolve_type` | With `"directive": "resolved"`, use a string value as an ID to look up a resource of the specified type, such as `upload`, `entry`, or `user`. This is separate from following archive references. |
| `resolve_inplace` | Deprecated; current backends force it to `false`. Targets are not inlined at the original reference field. |

For an example request and response, see
[How-to guides > ... > Make Graph API calls > Follow an archive reference](../howto/manage/program/graph_api.md#follow-an-archive-reference).

## Schema definitions

### Section definitions

Select `m_def` under an archive section to retrieve its schema definition.
The definition's `base_sections` lists the sections it inherits from directly;
`all_base_sections` also includes indirect bases. The following request
fragment selects `all_base_sections` under `entries/<entry-id>/archive/data`.
The selected section must exist in the archive; not every entry has `data`.

```json
{
  "m_def": {
    "m_request": {"directive": "plain"},
    "all_base_sections": "*"
  }
}
```

By default, the response places a pointer at the selected section. This
example fragment shows `entries/<entry-id>/archive/data` for an `EntryData`
section:

```json
{
  "m_def": {
    "m_def": "metainfo/nomad.datamodel.data/section_definitions/1",
    "m_def_id": "<definition-id>"
  }
}
```

Inside the pointer, `m_def` gives the path to the definition in the same
response, and `m_def_id` identifies the definition. The definition at that
path includes the requested `all_base_sections` list:

```json
{
  "name": "EntryData",
  "all_base_sections": ["metainfo/nomad.datamodel.data/section_definitions/0"]
}
```

Definitions from installed packages appear under `metainfo`. Definitions
stored in an entry appear under `definitions` in the archive that defines
them. The returned path specifies the location; the package name and section
index in the example are not fixed.

For an example that follows the returned path, see
[How-to guides > ... > Make Graph API calls > Retrieve the schema definition for an archive section](../howto/manage/program/graph_api.md#retrieve-the-schema-definition-for-an-archive-section).

### Definition options

| Option | Behavior |
| --- | --- |
| `include_definition: none` | Do not automatically add section definitions; default. Explicit `m_def` selections remain possible. |
| `include_definition: specialized_only` | Include specialized definitions identified by the archive section. |
| `include_definition: both` | Include definitions for standard and specialized sections. |
| `export_whole_package: true` | Export the whole package that contains the selected definition. |
| `m_def_format: short` | Return a `<qualified-name>@<definition-id>` string instead of the pointer object. This option alone does not export the definition. |

Set `m_def_format` in the archive section's own `m_request`, for example
`inputs[1].m_request` for the second workflow input. Do not set it inside
`m_def.m_request`.

`"directive": "resolved"` follows references to related definitions, such as
the sections in `base_sections`. The `depth` and `resolve_depth` settings
limit how far it follows them.

In an `m_def` request, `include` and `exclude` match the definition's path in
the response, not an archive field name or a package name by itself. For
example, `"include": ["metainfo/nomad.datamodel.data/*"]` matches the definition
shown above. A filter can omit a definition even if its pointer still appears.

### Registered schema packages

The top-level `metainfo` key supports direct lookup by registered package
name. For example, `{"metainfo": {"nomad.datamodel.metainfo.workflow": "*"}}`
retrieves the workflow package without starting from an archive.

To list registered packages by page, set `page` (starting at 1) and
`page_size` under `metainfo.m_request.pagination`. The response contains
packages keyed by name, with page information at
`metainfo.m_response.pagination`. Package listing does not support
`m_request.query` filters.

## File information

`uploads/<project-id>/files` lists a project's raw-file tree.
`entries/<entry-id>/mainfile` returns information about an entry's mainfile.
Neither returns file contents. File access is checked separately from
visibility in search results.

Within the `mainfile` object, the whole project-relative path is a single
key, for example `run/example.archive.json`. For an example request and
response, see
[How-to guides > ... > Make Graph API calls > Inspect the files associated with an entry](../howto/manage/program/graph_api.md#inspect-the-files-associated-with-an-entry).

| Field | Meaning |
| --- | --- |
| `m_is` | `File` or `Directory`. |
| `path` | File path relative to the project root. |
| `size` | File size in bytes. |

For file contents, see {{ nav_link("howto/manage/program/download.md", breadcrumb=True) }}.

### Directory listings

Nest path components under `files` to select a directory. The `".."` key
moves up one level within the project's file tree. Listings can include
nested contents by default. Set `"depth": 1` in the directory's `m_request`
to list only its immediate files and subdirectories.

By default, the listing returns page 1 with up to 10 items in ascending order,
with directories first. Set `page` (starting at 1), `page_size`, or `order`
(`asc` or `desc`) in the directory's `m_request.pagination` (`RawDirPagination`).
Page information appears in `m_response.pagination` under the requested
directory in the response, or under `files` for the project root.

`include` and `exclude` in the directory's `m_request` match full paths
relative to the project root. They filter the items after the page is
selected, so a filtered page can have fewer items than `page_size`. The
reported `total` is the count before these filters.

For an example request and response, see
[How-to guides > ... > Make Graph API calls > List files in a project directory](../howto/manage/program/graph_api.md#list-files-in-a-project-directory).

## Errors and partial results

Configuration errors can return HTTP 400. Other invalid graph requests can
return HTTP 422. Authentication or permission checks can also reject the
request before NOMAD retrieves any data.

HTTP 200 does not mean every part of the request succeeded. The JSON can
contain `m_errors` at the top level or inside the affected part of the
response. For example, an entry's `archive` can contain:

```json
{
  "m_errors": [
    {
      "error_type": "ARCHIVEERROR",
      "message": "Archive <entry-id> does not contain #/workflow2/outputs/4."
    }
  ]
}
```

Each error has an `error_type` and a `message`. Types include `NOACCESS`,
`NOTFOUND`, `ARCHIVEERROR`, and `GENERAL`. Check `m_errors` before assuming
a missing field is absent from the source data.

## Implementation

The [request configuration model](https://github.com/FAIRmat-NFDI/nomad/blob/develop/nomad/graph/model.py){:target="_blank" rel="noopener"}
lists the available options. The [graph readers](https://github.com/FAIRmat-NFDI/nomad/blob/develop/nomad/graph/graph_reader.py){:target="_blank" rel="noopener"}
define which options each resource accepts. These links point to the
development branch; deployed versions and schemas may differ.

## Related pages

- {{ nav_link("howto/manage/program/graph_api.md", breadcrumb=True) }} — common retrieval tasks and example requests.
- {{ nav_link("reference/api.md", breadcrumb=True) }} — shared API conventions and entry-search syntax.
