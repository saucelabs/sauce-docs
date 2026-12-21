---
id: system-requirements
title: System Requirements
sidebar_label: System Requirements
---

This document outlines the system requirements for Sauce Connect 5. The guidelines provided here are based on typical usage scenarios and are intended as rough estimates. Actual performance and resource needs may vary depending on your specific environment, workload, and network conditions.

## Supported Platforms

Sauce Connect 5 is available for **macOS**, **Linux**, and **Windows**.
We offer builds that support both **ARM** and **Intel/AMD** processor architectures on these platforms.

**Ensure that your operating system is up-to-date**.
We do not provide support for running Sauce Connect 5 on operating systems that are past their End-Of-Life (EOL) date.

## CPU and Memory Resources

### Connection Autoscaling and Throughput

Sauce Connect (5.2.0 and newer) leverages the available CPU resources to automatically scale number of connections to Sauce Labs servers:

- **Connections per CPU:**
  It establishes **4 connections per CPU core**.
- **Maximum Connections:**
  Each Sauce Connect instance is capped at a total of **16 connections**.
- **Concurrent HTTP Requests:**
  Each connection can handle up to **256 concurrent HTTP requests**.

Thus, a Sauce Connect running with 4 CPU cores achieves the maximum capacity:

- **Total Concurrent Requests:**
  16 connections * 256 requests = **4096 concurrent HTTP requests**

### CPU Recommendations

- **Optimal CPU Allocation:**
  We recommend using **1-4 CPU units per Sauce Connect**, with **4 CPU units being optimal** for maximum efficiency.
- **Scaling Strategy:**
  If your workload exceeds the capacity of a single instance (more than the maximum concurrent requests allowed), it is more effective to run an additional Sauce Connect instance rather than increasing the CPU count beyond 4.

### Memory Recommendations

- **Minimum Memory Requirement:**
  While Sauce Connect 5 operates efficiently with minimal memory, to fully leverage its capabilities, we recommend allocating at least **300MiB** of memory.
- **Optional Memory Tuning with GOMEMLIMIT:**
  If you wish to allocate more memory for improved performance or to handle larger workloads, it is recommended to set the `GOMEMLIMIT` environment variable.
  It controls the soft memory limit for the Sauce Connect process.
  See example:
  ```
  GOMEMLIMIT=500MiB sc run ...
  ```
  Adjust this value based on your workload requirements.

  To ensure that it is configured correctly, run Sauce Connect in [debug mode](/dev/cli/sauce-connect-5/run#log-level).
  Look for a log line that displays the configured limits:
  ```
  limits: GOMAXPROCS=4 GOMEMLIMIT=300MiB
  ```
  This line prints the effective configured values for GOMAXPROCS and GOMEMLIMIT.

## Open Files Limit

To fully unlock the potential of Sauce Connect, we recommend setting the open file limit to at least **16,000**.

On Linux and macOS, you can temporarily increase the open file limit by running `ulimit -n <limit>` in terminal before starting Sauce Connect.
This change applies only to the current shell session. To make it persistent, system configuration changes are needed.
On Windows there's no direct `ulimit` equivalent. If Sauce Connect hits OS limits, consider running multiple instances.

## Network Requirements

Sauce Connect 5 only makes outbound connections, all of them over TCP port `443`. No inbound ports have to be opened.

To start a tunnel and keep it running, the Sauce Connect host must be able to reach:

1. The Sauce Labs REST API for your data center. Sauce Connect uses it to create the tunnel, report its status and shut it down.
2. The Sauce Connect tunnel servers for your data center. The REST API tells Sauce Connect which server to connect to when the tunnel starts, so allow the whole hostname pattern, not a single server.

The simplest setup is to allow outbound HTTPS to `*.saucelabs.com`. If your network needs a narrower list, use the endpoints for your data center:

| Data Center  | REST API                              | Tunnel Servers                                                                          |
|--------------|---------------------------------------|-----------------------------------------------------------------------------------------|
| US West 1    | `api.us-west-1.saucelabs.com:443`    | `maki*.miso.saucelabs.com:443`<br/>`*.tunnels.us-west-4-i3er.saucelabs.com:443`          |
| US East 4    | `api.us-east-4.saucelabs.com:443`    | `*.tunnels.us-east-4.saucelabs.com:443`                                                  |
| EU Central 1 | `api.eu-central-1.saucelabs.com:443` | `maki*.eu-central-1.miso.saucelabs.com:443`<br/>`*.tunnels.eu-west-3-lnbf.saucelabs.com:443` |
| Asia South 2 | `api.asia-south-2.saucelabs.com:443` | `*.tunnels.asia-south-2-ud8b.saucelabs.com:443`                                          |

For IP-based allowlists, see [IP Address Ranges](/basics/data-center-endpoints/#ip-address-ranges---outgoing).

If the Sauce Connect host can only reach the internet through a proxy, pass it with `--proxy`. Traffic to Sauce Labs then goes through that proxy, and the proxy must allow the endpoints above.

### TLS Inspection

We recommend excluding the tunnel server hostnames above from TLS inspection.
Tunnel connections are long-lived, and TLS inspection devices that decrypt them can reset or stall them.
Some firewalls also fail on large or segmented TLS ClientHello messages and reset the connection during the handshake.
If the tunnel fails to connect with a connection reset right after the TLS handshake starts, check TLS inspection first.
