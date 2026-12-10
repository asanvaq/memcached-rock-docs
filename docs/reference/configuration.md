(configuration)=

# Configuration

The following Docker options are available for this rock.

(port-configuration)=
## Port

(config-port)=
### `-p 11211:11211`

Expose Memcached on `localhost:11211`.

(environment-configuration)=
## Environment

(config-tz)=
### `-e TZ=UTC`

Set the container timezone.

(other-configuration)=
## Other

(config-args)=
### `--args <memcached-args>`

Pass specific arguments to `memcached`.
