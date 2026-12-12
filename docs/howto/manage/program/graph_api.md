# How to make Graph API calls

Use the Graph API to retrieve selected fields from related projects, entries,
and archives in one request. To make a Graph API call, append `/graph/query`
to your deployment's API base URL and send an HTTP `POST` request with a JSON
body. The examples start with a known project, then use an entry ID to
retrieve selected data before showing how to find entries by metadata.

For the relationship between resource selection and response structure, see
{{ nav_link("explanation/graph_api.md", breadcrumb=True) }}.

## Before you begin

The examples use `curl` to send JSON requests. Set `NOMAD_API_URL` to the full
API base URL shown in your deployment's API dashboard. For NOMAD Central:

```sh
export NOMAD_API_URL="https://nomad-lab.eu/backend/api/v1"
```

The public-data examples do not require authentication. To query non-public
data your account can access, follow
{{ nav_link("howto/manage/program/auth.md", breadcrumb=True) }}
to create and use a personal access token. For `/graph/query`, select
`graph:read` instead of the `uploads:read` scope used in that guide's examples.

## Retrieve a project's name and creation time

Start the JSON request with `uploads`, the Graph API key for the project
collection. Under `uploads`, use the project ID to select a specific project.
Under that ID, request its name (`upload_name`) and creation time
(`upload_create_time`).

Save this request as `request.json`, replacing `<project-id>`:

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

Send the file to `/graph/query`:

```sh
curl --fail-with-body --silent --show-error \
  "$NOMAD_API_URL/graph/query" \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  --data-binary @request.json
```

The response keeps the selected path and replaces the field configurations
with values. Example response:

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

!!! note
    For the following tasks, replace the contents of `request.json` and send it
    with the same command. Check for `m_errors` in the JSON response as well as
    an unsuccessful HTTP status: part of a graph may fail while the request
    returns HTTP 200.

## Retrieve entries in a project { #list-entries-in-a-project }

Add `"entries"` beneath a known project. Use the `"*"` key to apply the same
field selection to each entry on the returned page.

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

This request returns one page of up to five entries in the project. Each
entry's ID and mainfile path appear under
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

Use an entry ID from the project listing or one you already know. In the
request, put it under `"entries"`. Use `"upload"` to select project fields
and `"archive"` to select data from the stored archive. You can include
either key on its own or both in the same request.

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

The response will contain the project name and creation time under `upload`,
and the entry ID and mainfile under `archive/metadata`. Example response:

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

To retrieve indexed (i.e., searchable) metadata for the same entry, use
`entries/<entry-id>/metadata` instead. This differs from
`entries/<entry-id>/archive/metadata`: the first reads the search index, while
the second reads the stored archive.

## Find entries by metadata and retrieve selected data

Use `search` to find entries that match metadata criteria without knowing
their IDs. You can filter by indexed fields, such as a project's creation date
or, on NOMAD Central, a material's reduced chemical formula.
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

For example, to retrieve the section linked by a workflow's first input, set
the directive on that input's `section` field.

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
size without downloading it. For example, if you know an entry ID, request
`mainfile` beneath the entry to inspect the raw file NOMAD starts from when
processing that entry.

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
