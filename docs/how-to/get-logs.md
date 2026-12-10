(get-logs)=

# Get Pebble logs

To view the logs of the running container, run:

```bash
docker exec memcached-container pebble logs
```

To view logs for a specific service, run:

```bash
docker exec memcached-container pebble logs <service>
```
