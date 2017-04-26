## User guide

### CLI Arguments

The only required arg is `--factotum-bin` which defines the path to the Factotum binary.

All other args are optional and have predefined defaults, as listed in the table below.

| Arg | Default | Description |
| ----- | ----- | -----|
| `factotum-bin=<path>` | None - **must be provided** | Path to Factotum binary file.
| `ip=<address>` | `0.0.0.0` | Specify binding IP address.
| `port=<number>` | `3000` | Specify port number.
| `log-level=<level>` | `WARN` | Specify logging level.
| `max-jobs=<size>` | `1000` | Max size of job requests queue.
| `max-workers=<size>` | `20` | Max number of workers.
| `webhook=<url>` | None | Factotum arg to post updates on job execution to the specified URL.
| `no-colour` | `false` | Factotum arg to turn off ANSI terminal colours/formatting in output.
| `consul-name=<name>` | `factotum` | Specify node name of Consul server agent.
| `consul-ip=<address>` | `127.0.0.1` | Specify IP address for Consul server agent.
| `consul-port=<number>` | `8500` | Specify port number for Consul server agent.
| `consul-namespace=<namespace>` | `com.snowplowanalytics/factotum` | Specify namespace of job references stored in Consul persistence.

## REST API

### Overview

* `GET /status`  General statistics on server and queue
  - version
  - state
  - start time, uptime
  - workers
  - queue size
* `POST /settings`  Update server settings and behaviour
  - run: all normal behaviour
  - drain: refuse any more job requests
* `POST /submit`  Submit a job with a DAG to the queue
  - validates job request
  - performs dry run
  - checks job is not already running
  - adds request to queue
* `GET /check`  Check status of a job request
  - retrieves job entry from persistence storage by id
  - `http://localhost:3000/check?pretty=1&id=abcd1234`