The secrets are stored in the database in a hashed format.
When you need to replace a hashed value you can use the following
method to generate it.

1. Login to the device
```bash
ssh -i arpi_rsa argus@arpi.local
```

2. Generate new registration code hash
```console
# generate hashed value
$ argus-hash ABCD1234
SHA256 hash: 1635c8525afbae58c37bede3c9440844e9143727cc7c160bed665ec378d8a262
BCrypt hash: $2b$...
```

To check whether the database uses the current bcrypt hash format:

```bash
argus-hash --check
```
