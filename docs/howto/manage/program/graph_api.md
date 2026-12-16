# How to make Graph API calls

Use the Graph API to retrieve selected fields from related projects, entries,
and archives in one request. Choose a task based on what you already know:

- **Project ID:** [Retrieve a project's name and creation time](#retrieve-a-projects-name-and-creation-time)
  or [Retrieve entries in a project](graph_api.md#list-entries-in-a-project).
- **Entry ID:** [Retrieve selected data for a known entry](#retrieve-selected-data-for-a-known-entry).
- **No entry or project ID:** [Find entries by metadata and retrieve selected data](#find-entries-by-metadata-and-retrieve-selected-data)
  or [List projects associated with your account](#list-projects-associated-with-your-account).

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

Most examples in this guide can be run with project or entry IDs from
NOMAD Central or your own NOMAD Oasis deployment, as long as you can access
the corresponding data. Examples with a fixed ID use public data on NOMAD
Central. If you use your own data, adjust any search filters or archive
paths that depend on the fields or sections available in your deployment
or entry.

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
creation time. Example response fragment:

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
next-page value:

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
Example response fragment:

```json hl_lines="5-6 10-11"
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

To select fields deeper in the stored archive, see
[Retrieve data from an archive section](#retrieve-data-from-an-archive-section).

To retrieve the entry's creation time, add `"entry_create_time": "*"`
directly under `entries/<entry-id>` in the request.

For indexed (i.e., searchable) metadata, use `entries/<entry-id>/metadata`
instead of `entries/<entry-id>/archive/metadata`, which selects metadata from
the stored archive. See
[Explanation > Graph API > Search index and stored archives](../../../explanation/graph_api.md#search-index-and-stored-archives).

## Find entries by metadata and retrieve selected data

To find entries by metadata without knowing their IDs, start `request.json`
with the top-level key `"search"`. You can filter by indexed fields, not by
arbitrary fields in stored archives.

!!! tip
    To look up searchable fields, make a separate `POST /apps/search-quantities`
    request if that endpoint is available. Send
    `{"pagination": {"page": 1, "page_size": 20}}` to get the first page of the
    catalog. Each result's `quantity` gives its name or path. If you send a PAT
    with this request, it needs `apps:read`.

    You can also find matching fields by typing in the **Entries** app's
    search bar. To turn filters you select in the app into an API query, see
    [How-to guides > ... > Use the API > Build a query in the GUI](api.md#build-a-query-in-the-gui).

The example below finds public entries in projects created after January 1,
2025, and returns each project's processing status.

In `search.m_request.query`, set `owner` to `public` and limit the page size
to two hits. Put the date filter in the `"query"` object inside those search
settings.

Add the `"*"` key directly under `"search"` to select what to return for each
hit. Under `"*"`, follow `"entry"` and then `"upload"` to select the project's
`"process_status"`.

`request.json`:

```json hl_lines="6 10-13"
{
  "search": {
    "m_request": {
      "query": {
        "owner": "public",
        "query": {"upload_create_time": {"gt": "2025-01-01"}},
        "pagination": {"page_size": 2}
      }
    },
    "*": {
      "entry": {
        "upload": {
          "process_status": "*"
        }
      }
    }
  }
}
```

Look for `process_status` under `search/<entry-id>/entry/upload` in the
response.
Example response fragment showing one hit and the next-page value (IDs and
values vary):

```json hl_lines="5 10"
{
  "search": {
    "m_response": {
      "pagination": {
        "next_page_after_value": "<next-page-value>"
      }
    },
    "<entry-id>": {
      "entry": {
        "upload": {"process_status": "SUCCESS"}
      }
    }
  }
}
```

To include non-public entries your account can access, [authenticate the
request](#before-you-begin) and set `owner` to `visible` instead. To search
by a different field, replace the `upload_create_time` filter in
`search.m_request.query.query` with a filter on a field indexed on your
deployment. For filter syntax, see
[Reference > REST API > Entry queries](../../../reference/api.md#entry-queries).

### Fetch the next search page

If `next_page_after_value` under `search/m_response/pagination` has a value,
copy it unchanged to `search.m_request.query.pagination.page_after_value`
in `request.json`.
Leave the other settings unchanged and send the request again. See
[Fetch the next page](#fetch-the-next-page) for when to stop.

For search-specific pagination settings, see
[Reference > Graph API > Search-index queries](../../../reference/graph_api.md#search-index-queries).

## Retrieve data from an archive section

To retrieve a quantity from a stored archive, start `request.json` with the
top-level key `"entries"`. Add `"archive"` under `entries/<entry-id>` and nest
the section and quantity names under `"archive"`. Use names from the entry's
schema. For the top-level archive sections, see
[Explanation > Data structure > Archives](../../../explanation/data.md#archives).

The example below retrieves the name of the second workflow input from a
public entry on NOMAD Central. If you haven't already, set `NOMAD_API_URL`
to the NOMAD Central base URL shown in [Before you begin](#before-you-begin).
Under `"workflow2"`, add `"inputs[1]"` to select the second input (positions
start at zero), then set `"name": "*"` inside it.

`request.json`:

```json hl_lines="5-6"
{
  "entries": {
    "x36WdKPMctUOkjXMyV8oQq2zWcSx": {
      "archive": {
        "workflow2": {
          "inputs[1]": {"name": "*"}
        }
      }
    }
  }
}
```

Look under `entries/<entry-id>/archive/workflow2/inputs` in the response.
The list keeps its original positions: `null` at position 0 means the first
input wasn't requested. Response fragment:

```json hl_lines="6"
{
  "entries": {
    "x36WdKPMctUOkjXMyV8oQq2zWcSx": {
      "archive": {
        "workflow2": {
          "inputs": [null, {"name": "Workflow method"}]
        }
      }
    }
  }
}
```

Replace `"inputs[1]"` with `"inputs[0:1]"` to request the names of the first
two inputs. The end position is inclusive, so this selects positions 0 and 1.
For more list options, see
[Reference > Graph API > List indices and pagination](../../../reference/graph_api.md#list-indices-and-pagination).

To execute the request on another entry, replace the entry ID and, if needed,
change the section, list position, or quantity to match its archive.

For complete archives or bulk retrieval, see
[How-to guides > ... > Download data > Download processed data matching a query](download.md#download-processed-data-matching-a-query)
or {{ nav_link("howto/manage/program/archive_query.md", breadcrumb=True) }}.

## Inspect an unfamiliar or large archive

If you don't know which sections to request, inspect the archive's structure
before retrieving its values. Start `request.json` with the top-level key
`"entries"` and add `"archive"` under `entries/<entry-id>`. Put `"m_request"`
under `"archive"` to inspect the archive, or under a section to inspect only
that part of it. Set `"include_quantities": false` to omit quantity values
and `"include_label_quantities": true` to keep labels where available.

The example below inspects `"workflow2"` for a public entry on NOMAD Central.
If needed, set `NOMAD_API_URL` to the NOMAD Central base URL shown in
[Before you begin](#before-you-begin).

`request.json`:

```json hl_lines="8-9"
{
  "entries": {
    "x36WdKPMctUOkjXMyV8oQq2zWcSx": {
      "archive": {
        "workflow2": {
          "m_request": {
            "directive": "plain",
            "include_quantities": false,
            "include_label_quantities": true
          }
        }
      }
    }
  }
}
```

Look under `entries/<entry-id>/archive/workflow2/inputs` in the response.
Use the names to tell the inputs apart. Response fragment:

```json hl_lines="6-9"
{
  "entries": {
    "x36WdKPMctUOkjXMyV8oQq2zWcSx": {
      "archive": {
        "workflow2": {
          "inputs": [
            {"name": "Input system"},
            {"name": "Workflow method"}
          ]
        }
      }
    }
  }
}
```

Use the input's position to select the fields you need, as in
[Retrieve data from an archive section](#retrieve-data-from-an-archive-section).
To execute the request on another entry, replace the entry ID and put
`"m_request"` under the section you want to inspect in that entry's archive.

**Related pages:** [Reference > Graph API > Archive selection and limits](../../../reference/graph_api.md#archive-selection-and-limits).

## Retrieve the schema definition for an archive section

To check a quantity's type or unit, retrieve the definition of its archive
section. Start `request.json` with the top-level key `"entries"`, then add
`"archive"` under `entries/<entry-id>`. Add `"m_def"` under the section you
want to inspect, then set `"directive": "plain"` in `m_def.m_request`.

The example below retrieves the definition for the second workflow input of
a public NOMAD Central entry. If needed, set `NOMAD_API_URL` to the NOMAD
Central base URL shown in [Before you begin](#before-you-begin).

`request.json`:

```json hl_lines="6-9"
{
  "entries": {
    "x36WdKPMctUOkjXMyV8oQq2zWcSx": {
      "archive": {
        "workflow2": {
          "inputs[1]": {
            "m_def": {
              "m_request": {"directive": "plain"}
            }
          }
        }
      }
    }
  }
}
```

Look under `entries/<entry-id>/archive/workflow2/inputs/1/m_def` in the
response. The `m_def` field inside that object gives the path to the section
definition. Follow it from the top level of the same response. Here, the path
ends in `section_definitions/0`: the first item in that list is `Link`, the
schema name for the workflow input. For other sections, follow the path
NOMAD returns.

In the definition's `quantities` list, find the item named `section`.
`"type_kind": "reference"` means the `section` field points to another
archive section.

Response fragment showing the pointer and the definition it points to:

```json hl_lines="10 25"
{
  "entries": {
    "x36WdKPMctUOkjXMyV8oQq2zWcSx": {
      "archive": {
        "workflow2": {
          "inputs": [
            null,
            {
              "m_def": {
                "m_def": "metainfo/nomad.datamodel.metainfo.workflow/section_definitions/0"
              }
            }
          ]
        }
      }
    }
  },
  "metainfo": {
    "nomad.datamodel.metainfo.workflow": {
      "section_definitions": [
        {
          "name": "Link",
          "quantities": [
            {"name": "name"},
            {"name": "section", "type": {"type_kind": "reference"}}
          ]
        }
      ]
    }
  }
}
```

To execute the request on another entry, replace the entry ID, choose a
section in its archive, and put `"m_def"` under that section. To retrieve
the data a reference field points to, see
[Follow an archive reference](#follow-an-archive-reference).

**Related pages:** [Reference > Graph API > Definition options](../../../reference/graph_api.md#definition-options)
for following related definitions and exporting a package;
[Reference > Graph API > Registered schema packages](../../../reference/graph_api.md#registered-schema-packages)
for looking up a package by name with `metainfo`.

## Follow an archive reference

An archive reference points to data elsewhere in the same archive or in
another entry's archive. Resolve the reference to request the linked data
in the same response.

Start `request.json` with the top-level key `"entries"` and add `"archive"`
under `entries/<entry-id>`. On the reference field, set
`"directive": "resolved"` in `"m_request"`. Set `"resolve_depth": 1` to follow
one reference per path.

This example follows the reference at `workflow2/inputs[0]/section`. To
execute the request on your entry, replace `<entry-id>` and adjust the path
if the reference is elsewhere in its archive.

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

Look under `entries/<entry-id>/archive/workflow2/inputs/0` for the path in
`section`. Follow that path from the top-level `uploads` key to find the
referenced data in the same response. In this example, the path ends in
`outputs/0`, the first output of that workflow. Example response fragment:

```json hl_lines="7 19"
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

If the path is rewritten but its target is absent or `null`, check `m_errors`
in the response. A rewritten path does not guarantee that the linked data was
returned.

**Related pages:** [Explanation > Graph API > Resolving archive references](../../../explanation/graph_api.md#resolving-archive-references);
[Reference > Graph API > Archive references](../../../reference/graph_api.md#archive-references).

## Inspect the files associated with an entry

To inspect an entry's mainfile without downloading it, start `request.json`
with the top-level key `"entries"`. Add `"mainfile"` under `entries/<entry-id>`
to select the raw file NOMAD starts from when processing that entry.

`request.json`:

```json hl_lines="3"
{
  "entries": {
    "<entry-id>": {"mainfile": "*"}
  }
}
```

Look under `entries/<entry-id>/mainfile` in the response. The key is the
file's path relative to the project root. Under that key, `path`, `size`
in bytes, and `m_is` describe the file. Example response fragment for a
mainfile at the project root:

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

To list a project directory, see
[List files in a project directory](#list-files-in-a-project-directory).
To download the files themselves, follow
{{ nav_link("howto/manage/program/download.md", breadcrumb=True) }}.

## List files in a project directory

To list files and subdirectories without downloading them, start
`request.json` with the top-level key `"uploads"`. Add `"files"` under
`uploads/<project-id>` and nest the directory names under `"files"`. Add
`"m_request"` under the directory you want to list. Set `"depth": 1` to
list only its immediate contents.

The example below lists `water/lambda-00` in a public NOMAD Central project.
If needed, set `NOMAD_API_URL` to the NOMAD Central base URL shown in
[Before you begin](#before-you-begin).

`request.json`:

```json hl_lines="4-10"
{
  "uploads": {
    "RzWMitKESo2dQmuE6uQB-Q": {
      "files": {
        "water": {
          "lambda-00": {
            "m_request": {
              "directive": "plain",
              "depth": 1,
              "pagination": {"page": 1, "page_size": 2}
            }
          }
        }
      }
    }
  }
}
```

Look under `uploads/<project-id>/files/water/lambda-00` in the response.
The file names are keys, and `m_response.pagination` tells you which page
was returned. Response fragment:

```json hl_lines="8-11"
{
  "uploads": {
    "RzWMitKESo2dQmuE6uQB-Q": {
      "files": {
        "water": {
          "lambda-00": {
            "m_response": {
              "pagination": {"page": 1, "page_size": 2}
            },
            "production.cpt": {"path": "water/lambda-00/production.cpt", "size": 11732, "m_is": "File"},
            "production.edr": {"path": "water/lambda-00/production.edr", "size": 70216, "m_is": "File"}
          }
        }
      }
    }
  }
}
```

Directory listings use page numbers, starting at 1. To fetch the next page,
change `"page": 1` to `"page": 2` in the request and keep `"page_size"`
unchanged.

To execute the request on another project, replace the project ID and change
the directory names to match its file tree. To list the project root, put
`"m_request"` directly under `"files"`.

**Related pages:** [Reference > Graph API > Directory listings](../../../reference/graph_api.md#directory-listings)
for sorting and filtering; {{ nav_link("howto/manage/program/download.md", breadcrumb=True) }}
for downloading file contents.

## List projects associated with your account

To find project IDs associated with your account,
[set up a PAT with `graph:read`](#before-you-begin). Start `request.json`
with the top-level key `"users"` and add `"me"` to select the account
identified by the PAT. Under `users/me`, add `"uploads"` and use the `"*"`
key to request the name of each project on the page.

`request.json`:

```json hl_lines="3-6"
{
  "users": {
    "me": {
      "uploads": {
        "m_request": {"pagination": {"page_size": 5}},
        "*": {"upload_name": "*"}
      }
    }
  }
}
```

Send the request with the [PAT authorization header](#how-to-send-the-request-for-each-task).
The request returns one page of up to five projects you own or that are
shared with you, directly or through a group. Look under `users/me/uploads`
in the response: each project is keyed by its ID. Example response fragment:

```json hl_lines="5"
{
  "users": {
    "me": {
      "uploads": {
        "<project-id>": {"upload_name": "Example project"}
      }
    }
  }
}
```

Use a project ID from the response to
[retrieve the project's name and creation time](#retrieve-a-projects-name-and-creation-time)
or [retrieve its entries](graph_api.md#list-entries-in-a-project).

**Related pages:** [Reference > Graph API > Resources and traversal keys](../../../reference/graph_api.md#resources-and-traversal-keys).

## Related pages

- {{ nav_link("explanation/graph_api.md", breadcrumb=True) }} — data sources, traversal, and response assembly.
- {{ nav_link("reference/graph_api.md", breadcrumb=True) }} — resources, selectors, filters, references, definitions, and errors.
- {{ nav_link("howto/manage/program/api.md", breadcrumb=True) }} — direct REST requests without graph traversal.
- {{ nav_link("howto/manage/program/archive_query.md", breadcrumb=True) }} — bulk archive retrieval and schema-aware Python objects.
- {{ nav_link("reference/archive_query.md", breadcrumb=True) }} — `ArchiveQuery` options and behavior.
