(run)=

# Get started

Run the Memcached rock and verify the server with a basic read/write request.

Use a container runtime such as Docker to start the Memcached rock:

```bash
docker run --name memcached-container \
    -p 11211:11211 \
    ubuntu/memcached:1.6-25.04_beta
```

The command publishes Memcached on `localhost:11211`.

Get instance statistics:

```bash
printf "stats\r\n" | nc -q 1 -w 1 127.0.0.1 11211
```

Write a value and read it back:

```bash
printf "set my_key 0 60 11\r\nhello world\r\n" | nc -q 1 -w 1 127.0.0.1 11211
printf "get my_key\r\n" | nc -q 1 -w 1 127.0.0.1 11211 | grep "hello world"
```

For available Docker options, see the [configuration reference](../reference/configuration.md).
