## Overview

This document lists the network services exposed by the platform and the ports used for communication between its components.

<br> 

| Protocol | Type | Address       | Port | Purpose                    | Authentication |
| -------- | --- | ------------- | ---- | -------------------------- | ---- |
| TCP      | External | 192.168.1.102 | 19092 (kafka1), 29092 (kafka2), 39092 (kafka3) | Kafka client communication | Not required
| HTTP     | External | 192.168.1.102 | 8080 | Kafka management web interface | Not required
| HTTPS    | External | 192.168.1.102 | 8443 | NiFi web interface | Authentication credentials defined in configuration
| HTTP     | External | 192.168.1.102 | 8000 | Splunk web interface | username: admin, password: defined in configuration
| TCP | Internal | kafka1, kafka2, kafka3 | 9094 | Kafka broker-to-broker communication | Not required
| HTTPS | Internal | splunk | 8088 | Splunk HEC | HEC Token 
