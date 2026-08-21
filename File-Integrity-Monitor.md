# File Integrity Monitor

## Overview

**File Integrity Monitor (FIM)** is a Python-based security utility designed to detect unauthorized or unexpected changes to monitored files.

The project uses cryptographic hashes to establish a baseline for files and compare their current state against that baseline.

## Objectives

* Understand the concept of file integrity monitoring.
* Apply cryptographic hashing to files.
* Detect changes to file contents.
* Practice working with files and directories in Python.
* Explore a basic security mechanism used to monitor system and application files.

## Technologies

* **Python**
* **SHA-256**
* **File I/O**
* **Cryptographic hashing**

## How It Works

The monitor generates a cryptographic hash for each file being monitored.

A baseline is created from the initial state of the monitored files. During subsequent checks, the files are hashed again and the new values are compared with the stored baseline.

A change in the hash indicates that the contents of the file have changed.

### Basic Workflow

**Select Files → Generate Baseline → Monitor Files → Generate New Hashes → Compare → Report Changes**

## Integrity States

The monitor can identify changes such as:

* **No Change** — The current hash matches the stored baseline.
* **Modified** — The current hash differs from the stored baseline.
* **New File** — A file is detected that was not present in the baseline.
* **Missing File** — A file from the baseline can no longer be found.

## Security Relevance

File integrity monitoring is used as a security control for detecting unauthorized modifications to important files.

It can contribute to:

* Security monitoring
* Incident detection
* System integrity verification
* Change detection
* Digital forensics

## Current Status

**In Progress**

The project is being developed incrementally, with functionality and documentation being expanded as implementation progresses.

## Limitations

The current implementation is intended as an educational project and should not be considered a replacement for enterprise-grade file integrity monitoring solutions.

## Future Improvements

Potential improvements include:

* Directory monitoring
* Real-time change detection
* Improved alerting
* Detailed event logging
* Configuration files
* Baseline management
* Improved handling of new and deleted files

## Ethical Use

This project is intended for educational and authorized security monitoring purposes.