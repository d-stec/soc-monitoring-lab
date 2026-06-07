## Overview

This document describes the data formats used in the log processing pipeline: `Fluent Bit → Kafka → NiFi → Splunk`.

## Fluent Bit

Fluent Bit collects authentication logs from `auth.log`, enriches them with host metadata, and converts them into structured JSON records.

### Default Record Structure

```json
{
	"@timestamp": 1780227335.707894,
	"time": "2026-05-31T11:35:35.707894+00:00",
	"host": "lab-vm-victim",
	"process": "sshd-session",
	"pid": "2742",
	"message": "Accepted password for labadmin from 192.168.1.161 port 60047 ssh2",
	"host_ip": "192.168.1.101"
}
```

### Output to Kafka

Fluent Bit publishes structured log records to the Kafka topic `auth-logs`. Each Kafka message contains the original log event as the message `value`.

```json
{
  "key":"",
  "value": {
    "@timestamp": 1780227335.707894,
	"time": "2026-05-31T11:35:35.707894+00:00",
	"host": "lab-vm-victim",
	"process": "sshd-session",
	"pid": "2742",
	"message": "Accepted password for labadmin from 192.168.1.161 port 60047 ssh2",
	"host_ip": "192.168.1.101"
  }
}
```

## Kafka

Kafka acts as a transport layer between data producers and consumers, preserving the original JSON payloads.

### Raw Kafka Message

```json
{
	"@timestamp": 1780227335.707894,
	"time": "2026-05-31T11:35:35.707894+00:00",
	"host": "lab-vm-victim",
	"process": "sshd-session",
	"pid": "2742",
	"message": "Accepted password for labadmin from 192.168.1.161 port 60047 ssh2",
	"host_ip": "192.168.1.101"
}
```

No transformations are applied at this stage. Kafka stores and forwards messages exactly as received from Fluent Bit.

## NiFi

Apache NiFi consumes messages from Kafka using the `ConsumeKafka` processor. Each Kafka record is converted into a FlowFile, which serves as the internal data structure for routing, enrichment, and transformation.

### Input FlowFile Content

```json
{
	"@timestamp": 1780227335.707894,
	"time": "2026-05-31T11:35:35.707894+00:00",
	"host": "lab-vm-victim",
	"process": "sshd-session",
	"pid": "2742",
	"message": "Accepted password for labadmin from 192.168.1.161 port 60047 ssh2",
	"host_ip": "192.168.1.101"
}
```

### Processed FlowFile Content

During processing, NiFi extracts relevant fields from the log message, classifies the event, and generates a normalized structure for downstream analysis in Splunk.

```json
{
  "event": {
    "event": "ssh_login",
    "host": "lab-vm-victim",
    "host_ip": "192.168.1.101",
    "is_success": "true",
    "is_user_valid": "true",
    "log_type": "auth",
    "process": "sshd-session",
    "remote_ip": "192.168.1.161",
    "time": "2026-05-31T11:58:36.476074+00:00",
    "user": "labadmin"
  }
}
```

The transformation process extracts fields such as username, source IP address, authentication status, and event type from the original SSH log message. The resulting event format simplifies searching, correlation, and dashboard creation within Splunk.
