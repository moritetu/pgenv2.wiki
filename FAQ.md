**Q. Failed to `install` or `versions` command with reason for 'curl: (35) Peer reports incompatible or unsupported protocol version.'**

Try to change `PGENV_CURL` environment variable.
```bash
$ PGENV_CURL="curl --tlsv1.2" pgenv ...
```
