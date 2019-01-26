# Developing Extension

pgenv will just help you to develop your extension.

### Setting up a extension project

```bash
$ pgenv extension init myext
```

You can choice another templates.

```bash
$ pgenv extension init -t command -Dextname=myext myext
```


### Building your extension

You can build your extension for all installed version.

```bash
$ cd myext
$ pgenv extension install -v @all 
```

### Testing your extension

```bash
$ pgenv extension run -v @all 'initdb  ${ver}data'
$ pgenv extension run -v @all 'pg_ctl start -l $ver.log -D ${ver}data -o "-p $((9000+i))"'
$ pgenv extension run -v @all 'psql -p $((9000+i)) postgres -c "create extension myext"'
$ pgenv extension run -v @all 'psql -p $((9000+i)) postgres -c "select myext()"'
```