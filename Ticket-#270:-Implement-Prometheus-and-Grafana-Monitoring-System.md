### Task 

- Prometheus Setup
* Download and install Prometheus v2.53.4
* Configure prometheus.yml with proper scrape intervals
* Create systemd service for Prometheus
* Verify web interface at http://<server-ip>:9090

- Node Exporter Configuration
* Install node_exporter v1.9.1 on all monitored servers
* Set up systemd service for node_exporter
* Add node_exporter targets to Prometheus config

- Alert Rules Implementation
* Create two rule files (rule1.yml, rule2.yml) with:
* Instance down detection
* High CPU/Memory usage alerts
* Disk space warnings
* Validate rules using promtool
* Configure in prometheus.yml

- Grafana Installation
* Install and configure Grafana
* Add Prometheus as data source
* Import Node Exporter dashboard (ID: 1860)

- Verification
* Confirm all targets are UP in Prometheus
* Validate alert rules are evaluating correctly
* Check Grafana dashboards display metrics properly

***

### Steps Taken

Download Prometheus in the backup server

`wget https://github.com/prometheus/prometheus/releases/download/v2.53.4/prometheus-2.53.4.linux-amd64.tar.gz`

![image](https://github.com/user-attachments/assets/2df97d16-a2af-4829-9eec-812568654266)

Unpack the tar file and move into the extracted directory

`tar -xvf prometheus-2.53.4.linux-amd64.tar.gz`

![image](https://github.com/user-attachments/assets/0e08d657-d890-4629-86a9-670ad9a27df8)

`cd prometheus-2.53.4.linux-amd64`

![image](https://github.com/user-attachments/assets/d577b014-837c-4025-8875-092fae3ea974)

Start Prometheus

`sudo ./prometheus --config.file=prometheus.yml`

Access the Prometheus UI at http://13.75.179.26:9090/

![image](https://github.com/user-attachments/assets/e3c780cb-bb1b-49d3-b277-84152b68b05e)

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***