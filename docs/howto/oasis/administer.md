# How to administer a NOMAD Oasis

!!! note "CLI rename planned for NOMAD 2.1"
    This guide uses `nomad admin projects`, which replaces `nomad admin uploads` in NOMAD 2.1. On NOMAD 2.0 and earlier, use `nomad admin uploads` instead.

## Backups

To back up your Oasis, save at least your project files and MongoDB data. You configured the path to your project files during installation. By
default all data is stored in a directory called `.volumes` that is created in the
current working directory of your installation/docker-compose. This directory can be backed up like any other file backup (e.g. rsync).

To backup the mongodb, please refer to the official [mongodb documentation](https://www.mongodb.com/docs/manual/core/backups/){:target="_blank" rel="noopener"}. We suggest a simple mongodump export that is backed up alongside your files. The default configuration mounts `.volumes/mongo` into the mongodb container (as `/backup`) for this purpose. You can use this to export the NOMAD mongo database. Combine this with rsync on the `.volumes` directory and everything should be set. To create a new mongodump run:

```sh
docker exec nomad_oasis_mongo mongodump -d nomad_oasis_v1 -o /backup
```

The elasticsearch contents can be reproduced with the information in the files and the mongodb.

To create a new Oasis with the backup data, create the `.volumes` directory from your backup. Start the new Oasis. Use mongorestore:

```sh
docker exec nomad_oasis_mongo mongorestore /backup
```

Now you still have to recreate the elasticsearch index:

```sh
docker exec nomad_oasis_app python -m nomad.cli admin projects index
```

## Managing data with the CLI

The NOMAD command line interface (CLI) provides a few useful administrative functions. To use the NOMAD CLI, open a shell into the app container and run it from there:

```sh
docker exec -ti nomad_oasis_app bash
```

For example, you can list or remove projects:

```sh
nomad admin projects ls
nomad admin projects rm -- <project_id_1> <project_id_2>
```

If a project is stuck processing, you can reset its processing state and start it again:

```sh
nomad admin projects reset -- <project_id>
nomad admin projects process -- <project_id>
```

You can also use the CLI to wipe the whole installation:

```sh
nomad admin reset --i-am-really-sure
```

### Project commands

Use `nomad admin projects` to inspect and modify projects in your installation.
Subcommands include `ls`, `rm`, `chown`, `process` (see below), and `index` (see below).

You can filter which projects a command acts on. For example:

- `--unpublished`
- `--published`
- `--outdated` selects projects published with an older NOMAD version.
- `--processing-failure` selects projects with processing failures.

For a complete list, see the [CLI reference](../../reference/cli.md#nomad-admin-projects).

Alternatively, pass project IDs at the end of the command:

```sh
nomad admin projects ls -- <project_id_1> <project_id_2>
```

If you have IDs in a file, you can use `xargs`:

```sh
xargs nomad admin projects ls -- < file_with_ids.txt
```

### Re-processing

Processing includes the conversion of raw files into NOMAD entries. Files are parsed,
normalizers are called, the processing results are stored, and the search index
is updated. In certain scenarios (failed processing, [migration](migrate.md),
changed plugins) might require that admins process certain projects again.

```sh
nomad admin projects process
```

### Re-Indexing

Each NOMAD entry is represented in NOMAD's search index. Only if an entry is in this
index, you can find it via the search interface. Some changes between NOMAD versions
(see also our [migration guide](migrate.md)), might require that
you reindex all projects.

```sh
nomad admin projects index
```
