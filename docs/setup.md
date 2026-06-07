## Overview

This document describes the full setup process for the log processing environment, including virtual machines, containerized services, and data pipeline configuration.

<br>

## 1. Requirements

* Virtualization platform `VMware Workstation`
* Ubuntu Server 26.04 LTS ISO
* Minimum resources:
  * 1 host machine with at least 16 GB RAM
  * 4+ CPU cores
  * 120+ GB free disk space
* Private network `192.168.1.0/24`

## 2. Virtual Machines Setup

Create the virtual machines according to the specifications defined in `vm-configuration.md`

## 3. System Preparation (Both VMs)

Switch to the `root` user, update the package index, upgrade installed packages, and install required system utilities.

```
sudo su
apt update && apt upgrade -y
apt install -y curl iputils-ping nano openssh-server
```

## 4. Docker Installation (VM_2)

Install Docker Engine according to the official installation guide https://docs.docker.com/engine/install/ubuntu/. The installation includes adding Docker’s official GPG key, configuring the APT repository, and installing Docker Engine with required plugins.

```
# Add Docker's official GPG key:
apt update
apt install ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update

apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

Verify that Docker is running correctly by checking the service status.

```
systemctl status docker
```


## 5. Container Stack Deployment

Create and navigate to the main deployment directory:

```
mkdir -p soc-monitoring-lab/{kafka,nifi,splunk}
cd soc-monitoring-lab
```

Create a shared Docker bridge network for all stack components. This network allows communication between Kafka, NiFi, and Splunk containers across separate Docker Compose projects.

```
docker network create soc-monitoring-lab-network
```

Place each `docker-compose.yml` file into its corresponding directory:

```
soc-monitoring-lab/
├── kafka/docker-compose.yml
├── nifi/docker-compose.yml
├── splunk/docker-compose.yml
```

Deploy each component separately using Docker Compose:


```
docker-compose -f kafka/docker-compose.yml up -d
docker-compose -f nifi/docker-compose.yml up -d
docker-compose -f splunk/docker-compose.yml up -d
```

## 6. Kafka Configuration

Create kafka `auth-logs` topic:
```
docker exec -it kafka1 \
  /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server kafka1:9094 \
  --create \
  --topic auth-logs \
  --partitions 3 \
  --replication-factor 3
```

## 7. Splunk Configuration

The default Splunk certificate does not contain the server IP address or Docker hostname in the Subject Alternative Name (SAN) field. This causes SSL hostname verification errors when Apache NiFi communicates with Splunk over HTTPS. 

Create a new OpenSSL configuration file on VM_2:

```
nano splunk/splunk-san.cnf
```
```
[req]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn
x509_extensions = v3_req

[dn]
CN = 192.168.1.102

[v3_req]
subjectAltName = @alt_names

[alt_names]
IP.1 = 192.168.1.102
DNS.1 = splunk
```

Generate a new certificate and private key:

```
openssl req -x509 -nodes -days 3650 \
-newkey rsa:2048 \
-keyout server.key \
-out server.crt \
-config splunk/splunk-san.cnf
```

Combine the certificate and private key into a single PEM file:

```
cat server.key server.crt > server.pem
```

Replace the default Splunk certificate and restart splunk:

```
docker cp server.pem splunk:/opt/splunk/etc/auth/server.pem
docker restart splunk
```

Enable HTTP Event Collector (HEC) and generate token `Settings -> Data Inputs -> HTTP Event Collector`. The token will be required by the NiFi `InvokeHTTP`.

Configure alert described in `alert.md`.

## 8. NiFi Configuration

Retrieve the Splunk HEC certificate from splunk:

```
openssl s_client -connect 192.168.1.102:8088 -showcerts </dev/null \
| openssl x509 -outform PEM > nifi/splunk-hec.crt
```

Copy the certificate to the NiFi container, create a Java TrustStore and import the Splunk certificate:

```
docker cp nifi/splunk-hec.crt nifi:/opt/nifi/nifi-current/conf/

docker exec -it nifi \
  keytool -importcert \
    -alias splunk-hec \
    -file conf/splunk-hec.crt \
    -keystore conf/splunk-truststore.jks \
    -storepass password \
    -noprompt
```

Import the provided NiFi flow definition from `soc-monitoring-lab.json`.

In NiFi, configure password in `StandardSSLContextService` Controller Service. Enable the Controller Services.

Open the `InvokeHTTP` processor and update the `Authorization` header with generated HEC token (`Authorization`:`Splunk <HEC_Token>`).


## 9. Fluent Bit and rsyslog Installation (VM_1)

Install and enable rsyslog:

```
apt install rsyslog -y
systemctl enable rsyslog
systemctl start rsyslog
```

Install Fluent Bit according to the official documentation https://docs.fluentbit.io/manual/installation/downloads/linux/ubuntu, configure it with `fluent-bit.conf` and `parsers.conf` at `/etc/fluent-bit/`

Enable and start fluent bit:

```
systemctl enable fluent-bit
systemctl start fluent-bit
```

## 10. Validation

Check pipeline flow:

```
Fluent Bit → Kafka → NiFi → Splunk
```

Verify:

* Kafka topic receives messages
* NiFi flow processes events
* Splunk indexes incoming logs

