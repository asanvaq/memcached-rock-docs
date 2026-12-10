# Memcached rock

**Memcached** is a high-performance, distributed memory object caching system,
packaged as an Ubuntu rock image for easy deployment with Docker or another
OCI container runtime.

This documentation covers how to run the Memcached rock, inspect and manage it
with Pebble, and configure its options.

## In this documentation

* **Getting started**: [Run the Memcached rock and verify it works](tutorials/run)
* **How-to guides:** [Inspect the Pebble plan](how-to/inspect) • [Get Pebble logs](how-to/get-logs) • [Monitor health checks](how-to/monitor-health-checks)
* **Reference:** [Configuration options](reference/configuration) • [Legacy version tracks](reference/version-tracks)

## How this documentation is organized

- The [Get started](tutorials/run) tutorial takes you step-by-step through
running the Memcached rock and verifying it with a basic read/write request.
- [How-to guides](how-to/index) assume basic familiarity with the Memcached
rock and Pebble. They cover tasks such as inspecting the Pebble plan,
retrieving logs and monitoring health checks.
- [Reference](reference/index) provides technical details of configuration
options and version tracks.
- [Explanation](explanation/index) includes background and context.

---------

## Project and community

Memcached rock is a member of the Ubuntu family. It's an open source project
that warmly welcomes community contributions.

### Get involved

* [Source code](https://github.com/canonical/memcached-rock)
* [Issue tracker](https://github.com/canonical/memcached-rock/issues)

### Resources

* [Memcached website](https://memcached.org/)

---------

This documentation uses the [Diátaxis documentation structure](https://diataxis.fr/).

```{toctree}
:hidden:
:maxdepth: 2

Get started <tutorials/run>
how-to/index
reference/index
explanation/index
release-notes/index
contribute/index
```
