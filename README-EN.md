# Observability Lab in OCI

This simple Lab consists of implementing Prometheus and Grafana with Docker Compose to observe and monitor instances and clusters created in OCI.

In this lab, we will create two containers with Docker Compose, one for Prometheus and another for Grafana. However, it is also possible to install them on your computer.

## Monitoring vs Observability

While monitoring tells you what is happening and alerts you when something breaks (reactive), observability answers why it happened and allows you to understand the internal state of the system (proactive). Monitoring is a basic part of observability.

Both are fundamental in DevOps, SRE, and Platform Engineering.

## Why use Prometheus?

If your company adopts a Multicloud strategy (using OCI alongside AWS, Azure, or Google Cloud) or maintains a Hybrid infrastructure (on-premises + cloud), Prometheus works as a universal layer.

### With Native OCI
You need to learn MQL, which is an Oracle-exclusive language. If tomorrow you need to migrate or mirror a service to another cloud, you will have to redo all alerts and dashboards from scratch in the other provider's proprietary language. This option is best if you only use OCI.

#### Your Scenario
> "My main environment is Oracle Cloud, I want to use their dashboards and structure and I don't want to worry about managing database servers for monitoring."

### With Prometheus and Grafana
Your queries (in PromQL), alert rules, and Grafana dashboards are exactly the same, regardless of where the application is running.

Although OCI's MQL is incredible for infrastructure aggregation, PromQL (Prometheus Query Language) is considered the de facto standard language for the world of containers and microservices.

#### Your Scenario
> "I have a Multicloud strategy and want to use the same monitoring tool for all my applications, regardless of where they are running. I want to have a centralized Grafana on my machine/company running queries directly on my Prometheus, monitoring several different things (including things outside Oracle)."

### Where does native OCI still win?
To be fair, native OCI monitoring with MQL has unbeatable advantages in two scenarios.

First, using Base Infrastructure Metrics. CPU of Compute instances, IOPS of Block Volumes, virtual network (VCN) traffic, and status of Autonomous Database instances are metrics that are already born within OCI, and native monitoring costs almost nothing (or is free up to a certain limit), and does not require you to manage any agent.

Second, alerts based on OCI IAM (access policies) and resource auditing work natively in a much more integrated way, offering more Governance and Security.

### Using Both

The [Oracle documentation](https://docs.oracle.com/en-us/iaas/management-agents/doc/set-management-agents-collect-prometheus-metrics.html) itself reflects a recommendation for companies: use the OCI Management Agent to scrape Prometheus metrics and push them into OCI Monitoring.

By doing this, you gain the richness of data and the Prometheus ecosystem in your applications, but you store and centralize everything in OCI's managed infrastructure, being able to use MQL to cross-application data with the underlying infrastructure data.

## Step 1. Creating a VM and installing Prometheus Node Exporter

Create a VM instance in OCI. When creating the image, a good option is to use:
* Image: Oracle Linux 8
* Shape: Ampere (VM.Standard.A1.Flex)
* Oracle Cloud Agents: Compute Instance Run Command (Required), Compute Instance Monitoring (Recommended), Block Volume Management (Recommended)

> Note: If you want Oracle's Observability tools instead of Prometheus and Grafana, you can install the Oracle Management Agent right when you spin up the VM.

By default, Oracle Cloud blocks all incoming ports. You need to tell the OCI network that your local Prometheus has permission to pull this data.

1. In the OCI console, go to your instance and click on its Subnet.

2. Click on the Security List.

3. Add some Ingress Rules with the following settings:

* **Source CIDR**: The public IP of your local network (where Prometheus is running). If just for quick tests, you can use 0.0.0.0/0 (opens to the world), but remember to close it afterwards for security.
* **IP Protocol**: TCP
* **Destination Port Range**: 9100

4. Save the rule and wait a few minutes for the changes to be applied. Meanwhile, SSH into your OCI VM to ensure it is running and allow it to use port 9100 for Node Exporter.

```
sudo firewall-cmd --permanent --add-port=9100/tcp
sudo firewall-cmd --reload
```

5. Now install Node Exporter on your OCI VM. Follow these commands to download and run Node Exporter:

```
wget https://github.com/prometheus/node_exporter/releases/download/v*/node_exporter-*.*-amd64.tar.gz

tar xvfz node_exporter-*.*-amd64.tar.gz

cd node_exporter-*.*-amd64

./node_exporter
```

The asterisk (*) should be replaced by any stable version of Node Exporter available, which can be found on the [project's releases page on GitHub](https://github.com/prometheus/node_exporter/).

> Credits to [Nirav Gandhi and Zubair Ansari](https://blogs.oracle.com/observability/using-oci-management-agents-to-collect-performance-metrics-for-cloud-native-environments) for the instructions on how to download Node Exporter.

## Step 2. Configuring Prometheus and Grafana with Docker Compose

Now that the VM is exposing metrics and the network is open, go back to your local machine and spin up Prometheus and Grafana using Docker Compose. Don't forget to have `prometheus.yml` in the same folder.

`docker-compose.yml`

```
volumes:
  prometheus_data: {}
  grafana_data: {}

networks:
  monitoring:
    driver: bridge # creates an isolated network between Prometheus and Grafana

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d' # Prevents Prometheus from filling your local disk indefinitely
    ports:
      - "9090:9090"
    restart: always
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    user: "1000"
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"
    restart: always
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false # Basic security to prevent external sign-ups      
    depends_on:
      - prometheus
    networks:
      - monitoring
```

`prometheus.yml`
```
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'oci_vm_metrics'
    static_configs:
      - targets: ['PUBLIC_IP_OF_YOUR_OCI_VM:9100']
```

1. Check if Prometheus came up after `docker compose up -d`

`http://localhost:9090/`

![01](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/01.png)

2. If Prometheus is running, it should be collecting metrics from the Node Exporter on your OCI VM. You can test this by going to `http://localhost:9090/targets` and looking for the `oci_vm_metrics` job. It should show the status "UP" for the target with your VM's public IP.

![02](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/02.png)

3. Now access Grafana at `http://localhost:3000/` with user `admin` and password `admin` (or the password you set in the environment variable). This password will be changed on first login.

![03](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/03.png)

4. In Grafana, add Prometheus as a data source:
Go to Connections, Data Sources, Add Data Source, choose Prometheus and configure the URL as `http://prometheus:9090` (because Grafana and Prometheus are on the same Docker network, it can resolve by service name).

5. Save the data source. Now click the + Sign and then Import Dashboard (or just go to `http://localhost:3000/dashboards/import`), and import a pre-made dashboard for Node Exporter, such as [Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/).

![04](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/04.png)

6. If everything is correct, Grafana will be able to connect to Prometheus and you can create dashboards using the metrics collected from your OCI VM.

![05](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/05.png)
![06](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/06.png)
![07](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/07.png)
![08](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/08.png)
![09](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/09.png)
![10](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/10.png)
![11](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/11.png)
