If you launch an instance from (eg) an imported-db ami there are a few hoops to jump through.


## db

- If you don't use a big enough instance then the shared_buffer value in postgresql's config will be too big:
comment out the line `shared_buffer 4gb` in `/etc/postgresql/10/main/postgresql.conf`

- Then `will@...~$ sudo su postgres` and `postgres@...$ /usr/lib/postgresql/10/bin/pg_ctl start -D /etc/postgresql/10/main/`

## tags

make sure you've set a tag like `Env: test` in the AWS console.

## IAM role

This should be set to `packer-ami-builder`