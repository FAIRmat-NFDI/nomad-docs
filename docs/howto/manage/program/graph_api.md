# How to make Graph API calls

Use the Graph API to retrieve selected fields from related projects, entries,
and archives in one request. Choose a task based on what you already know:

- **Project ID:** [Retrieve a project's name and creation time](#retrieve-a-projects-name-and-creation-time)
  or [Retrieve entries in a project](graph_api.md#list-entries-in-a-project).
- **Entry ID:** [Retrieve selected data for a known entry](#retrieve-selected-data-for-a-known-entry).
- **No entry or project ID:** [Find entries by metadata and retrieve selected data](#find-entries-by-metadata-and-retrieve-selected-data).

For how a Graph request follows relationships, see
{{ nav_link("explanation/graph_api.md", breadcrumb=True) }}.

## Before you begin

The examples use `curl`. Set `NOMAD_API_URL` to your deployment's full API base
URL. For NOMAD Central:

```sh
export NOMAD_API_URL="https://nomad-lab.eu/backend/api/v1"
```

For other deployments, see
[Reference > REST API > API discovery and base URLs](../../../reference/api.md#api-discovery-and-base-urls).

The public-data examples do not require authentication. To query non-public
data your account can access, follow
[How-to guides > ... > Authenticate programmatically > Create a PAT](auth.md#create-a-pat)
and select `graph:read` instead of `uploads:read`. Then set `NOMAD_PAT` as shown
in [How-to guides > ... > Authenticate programmatically > Use a PAT](auth.md#use-a-pat).

### How to send the request for each task

To make a Graph API call, save the task's JSON as `request.json`, replacing
any placeholders. Send the file in a `POST` request to `/graph/query`:

```sh
curl --fail-with-body --silent --show-error \
  "$NOMAD_API_URL/graph/query" \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  --data-binary @request.json
```

If you're using a PAT, add `-H "Authorization: Bearer ${NOMAD_PAT}"` to the
command.

!!! note
    For each task in this how-to, use its JSON in `request.json` and run the
    same command. Check for HTTP errors and for `m_errors` in the JSON response:
    the request can return HTTP 200 even if part of it fails. See
    [Reference > Graph API > Errors and partial results](../../../reference/graph_api.md#errors-and-partial-results).

## Retrieve a project's name and creation time

Use the example `request.json` below to retrieve a project's name and creation
time. Start with the top-level key `"uploads"`. Replace `<project-id>` under
it with the project's ID, then select `"upload_name"` and
`"upload_create_time"` under that ID.

To look up a project ID in the GUI, see
[How-to guides > ... > Download data > Download a whole project](download.md#download-a-whole-project).

`request.json`:

```json hl_lines="4-5"
{
  "uploads": {
    "<project-id>": {
      "upload_name": {"m_request": {"directive": "plain"}},
      "upload_create_time": {"m_request": {"directive": "plain"}}
    }
  }
}
```

Look under `uploads/<project-id>` in the response for the project name and
creation time. Example response:

```json hl_lines="4-5"
{
  "uploads": {
    "<project-id>": {
      "upload_name": "Example project",
      "upload_create_time": "2026-01-15T12:00:00Z"
    }
  }
}
```

In the request, you can replace
`"upload_name": {"m_request": {"directive": "plain"}}` with
`"upload_name": "*"`. Both return the project's name. The examples below
use `"*"` as a value for plain retrieval and specify `"directive": "resolved"`
to follow an archive reference.

## Retrieve entries in a project { #list-entries-in-a-project }

To retrieve selected fields for entries in a project, start `request.json`
with the top-level key `"uploads"` and add `"entries"` under
`uploads/<project-id>`. Use the `"*"` key inside `"entries"` to select which
fields to return for each entry on the current page.

`request.json`:

```json hl_lines="4-6"
{
  "uploads": {
    "<project-id>": {
      "entries": {
        "m_request": {"pagination": {"page_size": 5}},
        "*": {"entry_id": "*", "mainfile_path": "*"}
      }
    }
  }
}
```

The `"page_size": 5` setting under `m_request.pagination` sets a maximum of
five entries per page. For each entry on the page, the selection under `"*"`
returns its ID and mainfile path. Look for those fields under
`uploads/<project-id>/entries/<entry-id>`.

Example response fragment showing the last entry on the page and the
pagination fields used below:

```json hl_lines="7 10-12"
{
  "uploads": {
    "<project-id>": {
      "entries": {
        "m_response": {
          "pagination": {
            "next_page_after_value": "<entry-id>"
          }
        },
        "<entry-id>": {
          "entry_id": "<entry-id>",
          "mainfile_path": "example.archive.json"
        }
      }
    }
  }
}
```

### Fetch the next page

Look for `next_page_after_value` in the response at
`uploads/<project-id>/entries/m_response/pagination`. In a successful
response, an empty page or a missing or `null` `next_page_after_value` means
there are no more matching entries to fetch. Otherwise, copy the returned
value into `page_after_value` in the `"pagination"` object in your
`request.json`, for example:

```json hl_lines="3"
{
  "page_size": 5,
  "page_after_value": "<value-from-response>"
}
```

Leave the rest of the request unchanged and send it again. To fetch all
matching entries, repeat using `next_page_after_value` from each successful
response. Even the last non-empty page can include this value, so the final
request may return an empty page.

### Filter project entries

To filter the list of entries, add `"query"` alongside `"pagination"` in
the entry collection's `"m_request"` object. For example, use
`"parser_name"` to select entries processed by the VASP parser:

```json hl_lines="2"
{
  "query": {"parser_name": ["^parsers/vasp$"]},
  "pagination": {"page_size": 5}
}
```

This is a case-sensitive regular-expression filter for entries in that
project, not a query over indexed scientific quantities. For those, use
`search` as in
[Find entries by metadata and retrieve selected data](#find-entries-by-metadata-and-retrieve-selected-data).

The supported filters and pagination models are listed in
[Reference > Graph API > Collection queries and pagination](../../../reference/graph_api.md#collection-queries-and-pagination).

## Retrieve selected data for a known entry

To retrieve selected data for an entry you know, start `request.json` with
the top-level key `"entries"` and put the entry ID under it. Under
`entries/<entry-id>`, add `"upload"` for project fields or `"archive"` for
stored archive data. The example uses both, but you can request either on
its own.

`request.json`:

```json hl_lines="4 8-9"
{
  "entries": {
    "<entry-id>": {
      "upload": {
        "upload_name": "*",
        "upload_create_time": "*"
      },
      "archive": {
        "metadata": {"entry_id": "*", "mainfile": "*"}
      }
    }
  }
}
```

Under `entries/<entry-id>` in the response, look in `upload` for the project
name and creation time and in `archive/metadata` for the entry ID and mainfile.
Example response:

```json hl_lines="4 8-9"
{
  "entries": {
    "<entry-id>": {
      "upload": {
        "upload_name": "Example project",
        "upload_create_time": "2026-01-15T12:00:00Z"
      },
      "archive": {
        "metadata": {
          "entry_id": "<entry-id>",
          "mainfile": "example.archive.json"
        }
      }
    }
  }
}
```

Replace or extend the selection beneath `"archive"` with fields present in the
entry's schema. For example, select quantities beneath `"data"` for an ELN
entry. For the common top-level sections, see
[Explanation > Data structure > Archives](../../../explanation/data.md#archives).
Request only the fields you need; fetching a complete archive can produce a
large response.

To retrieve the entry's creation time, add `"entry_create_time": "*"`
directly under `entries/<entry-id>` in the request.

For indexed (i.e., searchable) metadata, use `entries/<entry-id>/metadata`
instead of `entries/<entry-id>/archive/metadata`, which selects metadata from
the stored archive. See
[Explanation > Graph API > Search index and stored archives](../../../explanation/graph_api.md#search-index-and-stored-archives).

## Find entries by metadata and retrieve selected data

To find entries by metadata without knowing their IDs, start `request.json`
with the top-level key `"search"`. You can filter by indexed fields, such as a
project's creation date or, on NOMAD Central, a material's reduced chemical
formula.
You cannot filter by arbitrary fields in stored archives.

!!! tip
    To look up searchable fields, use `POST /apps/search-quantities` if
    available. Send `{"pagination": {"page": 1, "page_size": 20}}` to get the
    first page of the catalog. Each result's `quantity` gives its name or path.

    You can also find matching fields by typing in the **Entries** app's
    search bar. To turn filters you select in the app into an API query, see
    [How-to guides > ... > Use the API > Build a query in the GUI](api.md#build-a-query-in-the-gui).

In `m_request.query`, use `owner` to set which entries the search can include.
Put the filter criteria in the nested `query` object. Set `pagination` and
`required` alongside that inner `query`. Here, `required` specifies which
fields to load from the search index.

The `"*"` key applies the same selection to each hit on the current page.
For each hit, the request returns the indexed `entry_id` and follows
`"entry"` to the corresponding entry. From there, it uses the same
`"upload"` and `"archive"` branches as the known-entry request above.

`request.json`:

```json hl_lines="2 5-6 8 13"
{
  "search": {
    "m_request": {
      "query": {
        "owner": "public",
        "query": {},
        "pagination": {"page_size": 2},
        "required": {"include": ["entry_id", "upload_id"]}
      }
    },
    "*": {
      "entry_id": "*",
      "entry": {
        "upload": {
          "upload_name": "*",
          "upload_create_time": "*"
        },
        "archive": {
          "metadata": {"entry_id": "*", "mainfile": "*"}
        }
      }
    }
  }
}
```

The example sets `owner` to `public` so it can return up to two entries
without authentication. To include non-public entries your account can
access, [authenticate the request](#before-you-begin) and set `owner` to
`visible` instead.

Replace the inner empty `query` with the criteria you need, using
[Reference > REST API > Entry queries](../../../reference/api.md#entry-queries).

The response puts each hit under `search/<entry-id>`. Example response
fragment for one hit:

```json hl_lines="2-3"
{
  "entry_id": "<entry-id>",
  "entry": {
    "upload": {
      "upload_name": "Example project",
      "upload_create_time": "2026-01-15T12:00:00Z"
    },
    "archive": {
      "metadata": {
        "entry_id": "<entry-id>",
        "mainfile": "example.archive.json"
      }
    }
  }
}
```

For search-specific pagination settings, see
[Reference > Graph API > Search-index queries](../../../reference/graph_api.md#search-index-queries).

## Follow an archive reference

An archive reference points to data elsewhere in the same archive or in
another entry's archive. To retrieve that data in the same request, rather than
just getting the reference path, set `"directive": "resolved"` on the reference.

To retrieve the section linked by a workflow's first input, start
`request.json` with the top-level key `"entries"` and put the entry ID under
it. Set the directive on the `"section"` field under
`entries/<entry-id>/archive/workflow2/inputs[0]`.

`request.json`:

```json hl_lines="6 8"
{
  "entries": {
    "<entry-id>": {
      "archive": {
        "workflow2": {
          "inputs[0]": {
            "section": {
              "m_request": {"directive": "resolved", "resolve_depth": 1}
            }
          }
        }
      }
    }
  }
}
```

Use a reference path that exists in your entry; not every archive has a
workflow or an input.

The response puts a path in `section` rather than the referenced data itself.
Follow that path from the top-level `uploads` key in the same response. In
this example, the path ends in `outputs/0`, which selects the first output of
the same workflow:

```json hl_lines="7 18"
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
              "outputs": [{"name": "Example output"}]
            }
          }
        }
      }
    }
  }
}
```

**Related pages:**

- [Reference > Graph API > Archive references](../../../reference/graph_api.md#archive-references) — resolution limits and response layout.
- [Reference > Graph API > Archive selection and limits](../../../reference/graph_api.md#archive-selection-and-limits) — list indexing, glob filters, depth, and size limits.
- [Reference > Graph API > Schema definitions](../../../reference/graph_api.md#schema-definitions) — retrieving schema definitions and their dependencies.

## Inspect the files associated with an entry

Use the Graph API to list a project's raw files or check a file's path and
size without downloading it. To inspect an entry's mainfile, start
`request.json` with the top-level key `"entries"`. Add `"mainfile"` under
`entries/<entry-id>` to select the raw file NOMAD starts from when processing
that entry.

`request.json`:

```json hl_lines="3"
{
  "entries": {
    "<entry-id>": {"mainfile": "*"}
  }
}
```

The response groups the file's `path`, `size` in bytes, and `m_is` under its
project-relative path. Example response fragment for a mainfile at the
project root:

```json hl_lines="4-8"
{
  "entries": {
    "<entry-id>": {
      "mainfile": {
        "example.archive.json": {
          "path": "example.archive.json",
          "size": 123,
          "m_is": "File"
        }
      }
    }
  }
}
```

For a project directory listing, use `uploads/<project-id>/files` with a
directory path and pagination. The syntax is documented in
[Reference > Graph API > File information](../../../reference/graph_api.md#file-information).
To download the files themselves, follow
{{ nav_link("howto/manage/program/download.md", breadcrumb=True) }}.

## Related pages

- {{ nav_link("explanation/graph_api.md", breadcrumb=True) }} — data sources, traversal, and response assembly.
- {{ nav_link("reference/graph_api.md", breadcrumb=True) }} — resources, selectors, filters, references, definitions, and errors, including `users/me`.
- {{ nav_link("howto/manage/program/api.md", breadcrumb=True) }} — direct REST requests without graph traversal.
- {{ nav_link("howto/manage/program/archive_query.md", breadcrumb=True) }} — bulk archive retrieval and schema-aware Python objects.
- {{ nav_link("reference/archive_query.md", breadcrumb=True) }} — `ArchiveQuery` options and behavior.
