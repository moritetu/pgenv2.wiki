# Getting started

## Required

Bash 4.2 or later ( But recommend Bash 4.4 or later )

## Installing pgenv2

**Clone the Github project:**

```bash
$ git clone https://github.com/moritoru81/pgenv2
$ cd pgenv2
$ source install.sh
```

**Use source archive:**

```bash
$ unzip pgenv2-master.zip
$ cd pgenv2
$ source install.sh
```

## Basic usage example

### Installing PostgreSQL

Before installing a PostgreSQL, you should check available PostgreSQL versions.
To do it, you can use `versions` command.

```bash
$ pgenv versions
```

pgenv2 gets available versions information from the public PostgreSQL website, so please confirm whether the version you are going to install exists in the list.

Next, you can build a PostgreSQL with `install` command.

```bash
$ pgenv install 10.4
```

pgenv2 gets source archive from the public PostgreSQL repository, expands it and builds. If all is well, you will see the installed version with `list` command.

```bash
$ pgenv list
  10.4       
```

### Customizing configure options

You can customize configure options with `configure` command.

```bash
# With EDITOR
$ pgenv configure -e
# From STDIN
$ pgenv configure -e <<EOF
--with-libxml
EOF
```

Configure options file is read with the following priority:

1.`$PGENV_ROOT/configure_options-<version>`
```
pgenv configure -e [--global]
```
2.`$PGENV_ROOT/configure_options`
```
pgenv configure -e --default
```
3.`$PWD/pgenv_configure_opts`
```
pgenv configure -e --local
```

### Setting default PostgreSQL

You can set the version to be used by default with `global` command.

```bash
$ pgenv global 10.4
Current version -> versions/10.4

[Next step]

  Create an instance and start postmaster:
    $ initdb pgdata
    $ pg_ctl -D pgdata -l postgresql.log start

  Connect to the postgres database:
    $ psql postgres
```

Run `list` command again. `*` mark means that current active version is 10.4.

```bash
$ pgenv list
* 10.4
```

Or you can do it with `current` command.

```bash
$ pgenv current
10.4
```

Execute the `psql` command and confirm current active version in the same way.

```bash
$ psql -V
psql (PostgreSQL) 10.4
```

OK, `psql` says current active version is 10.4.

### Showing path

When you need to know where resources of the version that you installed are stored, you can use `prefix` command.

```bash
$ pgenv prefix
/Users/guest/pgenv2/versions/10.4
```

If with `--bin`, `--share`, `--lib` or `--source` option, path will be shown more deeply.

```bash
$ pgenv prefix --bin
/Users/guest/pgenv2/versions/10.4/bin
$ pgenv prefix --share
/Users/guest/pgenv2/versions/10.4/share
$ pgenv prefix --lib
/Users/guest/pgenv2/versions/10.4/lib
$ pgenv prefix --source
/Users/guest/pgenv2/sources/10.4
```

In addition to it, you can pass arbitrary commands as arguments.

```bash
$ pgenv prefix --bin initdb pgdata
$ pgenv prefix --source 'find src/backend -type f -name "*.c" | xargs grep "too many clients"'
src/backend/postmaster/postmaster.c:					 errmsg("sorry, too many clients already")));
src/backend/storage/ipc/procarray.c:				 errmsg("sorry, too many clients already")));
src/backend/storage/ipc/sinvaladt.c:					 errmsg("sorry, too many clients already")));
src/backend/storage/lmgr/proc.c:				 errmsg("sorry, too many clients already")));
``` 

### Link to the existed one

If built version already exists, you can make a link to it with arbitrary name.

```bash
$ pgenv link /path/to/existed/postgresql mypg
$ pgenv list
* 10.4       
  mypg    
```

### Executing command

You can execute commands with any version you specify.
 
```bash
$ pgenv exec -v 9.6.9 <<EOF
initdb pgdata
pg_ctl -D pgdata -l postgresql.log start
EOF
```

`pgenv exec` command tries to read environment variables from `pgenv_myenv` file in the current directory. You can create its file with `pgenv env` command.

```bash
$ pgenv env -w -v 9.6.9
file created: /Users/guests/pgenv_myenv-9.6.9
$ pgenv exec -v 9.6.9 <<'EOF'
echo \$PGHOST
EOF
localhost
```