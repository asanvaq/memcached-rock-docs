(monitor-health-checks)=

# Monitor health checks with Pebble

Rocks may define health checks. To list the checks for the running container, run:

```bash
docker exec memcached-container pebble checks
```

To inspect the overall health of the container, run:

```bash
docker exec memcached-container pebble health
```
