# Port Checker

## Overview

**Port Checker** is a Python-based network utility that checks whether a specified TCP port is accessible on a target host.

The project demonstrates basic network communication using Python sockets and provides an introduction to port-level network security concepts.

## Objectives

* Understand basic TCP socket communication.
* Determine whether a specified TCP port is accessible.
* Practice handling network connections using Python.
* Introduce fundamental concepts used in network reconnaissance and security assessment.

## Technologies

* **Python**
* **Socket programming**
* **TCP/IP**

## How It Works

The program accepts a target host and a port number, then attempts to establish a TCP connection to the specified port.

If the connection succeeds, the port is reported as **open**. If the connection cannot be established, the port is reported as **closed or inaccessible**.

## Example

```text
Target: 127.0.0.1
Port: 80

Port 80 is open.
```

The result depends on the target host and the network conditions at the time of testing.

## Security Relevance

Port checking is a basic technique used in network security assessments to identify services that may be accessible on a system.

Understanding ports and network services provides a foundation for studying topics such as:

* Network reconnaissance
* Service enumeration
* Network security
* Firewall configuration
* Attack surface assessment

## Limitations

This project is intentionally simple and is designed for educational purposes. It checks a specified port rather than performing comprehensive network or service enumeration.

## Future Improvements

Potential improvements include:

* Support for checking multiple ports.
* Configurable connection timeouts.
* Improved error handling.
* Service identification.
* Command-line arguments.
* Logging of scan results.

## Ethical Use

This tool should only be used against systems and networks for which you have explicit authorization to perform testing.
