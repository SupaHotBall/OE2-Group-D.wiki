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

Create a systemd service for Prometheus. First, copy the Prometheus files to /usr/local/bin/prometheus

`sudo cp -r . /usr/local/bin/prometheus`

![image](https://github.com/user-attachments/assets/525ba323-5ab0-448a-bb26-f6e4973a57c1)

Then create a service file at /etc/systemd/system/prometheus.service

`sudo nano /etc/systemd/system/prometheus.service`

```
[Unit]
Description=Prometheus
After=network.target
[Service]
User=prometheus
Group=prometheus
ExecStart=/usr/local/bin/prometheus/prometheus \
--config.file=/usr/local/bin/prometheus/prometheus.yml \
--storage.tsdb.path=/var/lib/prometheus/data \
--web.console.templates=/usr/local/bin/prometheus/consoles
RestartSec=5s
[Install]
WantedBy=multi-user.target
```
![image](https://github.com/user-attachments/assets/7fe559ba-90b4-4721-9447-8d8dc9abd470)

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***