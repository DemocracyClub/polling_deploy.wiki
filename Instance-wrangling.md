If you launch an instance from (eg) an imported-db ami there are a few hoops to jump through.

## spot instances not available

- Sometimes wait times for these are really painful. Either bump the price in packer.json, but this won't help if there's no availability, or the instance is pulled out from under you - can cause a SockOpt error. In this case just delete the line and packer will fall back to asking for an on demand instance.

## db

- If you don't use a big enough instance then the shared_buffer value in postgresql's config will be too big:
comment out the line `shared_buffer 4gb` in `/etc/postgresql/10/main/postgresql.conf`

- Then `will@...~$ sudo su postgres` and `postgres@...$ /usr/lib/postgresql/10/bin/pg_ctl start -D /etc/postgresql/10/main/`

## tags

make sure you've set a tag like `Env: test` in the AWS console.

## IAM role

This should be set to `packer-ami-builder`

## Restart Gunicorn

`sudo service polling_stations_gunicorn.service restart`

## Logs

Papertrail
and `sudo journalctl -u polling_stations_gunicorn`
