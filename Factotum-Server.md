## Overview

[Factotum Server](https://github.com/snowplow/factotum-server) is a job server as a web service. Enables the scheduling and concurrent execution of Factotum jobs.

# General Usage

* [USER GUIDE](https://github.com/snowplow/factotum/wiki/Factotum-Server-User-Guide)

## User quickstart

Assuming you are running on **64 bit**:

```{bash}
# Linux
host> wget https://github.com/snowplow/factotum-server/releases/download/0.3.0/factotum_server_0.3.0_linux_x86_64.zip
host> unzip factotum_server_0.3.0_linux_x86_64.zip
host> ./factotum-server --help

# macOS
host> wget https://github.com/snowplow/factotum-server/releases/download/0.3.0/factotum_server_0.3.0_darwin_x86_64.zip
host> unzip factotum_server_0.3.0_darwin_x86_64.zip
host> ./factotum-server --help
```

# Developers

Factotum Server is written in **[Rust](https://www.rust-lang.org/)**. We welcome contributions!

Please see the [README](https://github.com/snowplow/factotum-server/blob/master/README.md#developer-quickstart) for developer quickstart instructions.
