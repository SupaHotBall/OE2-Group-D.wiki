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

`sudo mkdir -p /var/lib/prometheus/data`

![image](https://github.com/user-attachments/assets/06076921-5412-44e2-af1d-968e7619ceae)`

Create a user and group for Prometheus

`sudo useradd --no-create-home --shell /bin/false prometheus`

Ensure that appropriate ownerships are set

`sudo chown -R prometheus:prometheus /var/lib/prometheus`

![image](https://github.com/user-attachments/assets/deb5c258-20b9-424f-95ef-00c0194938f6)

Reload systemd, start Prometheus and check its status

```
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl status prometheus
```

![image](https://github.com/user-attachments/assets/879a1e9b-706c-4479-903f-46a71ffa7269)

Visit http://13.75.179.26:9090/targets to access the Prometheus dashboard. It should show in this instance, one target

![image](https://github.com/user-attachments/assets/6e5aee9e-c81a-45cf-9068-fc7cfaa64ddf)

Enter a metric name in the text box to view a summary of the collected data for the selected metric

`promhttp_metric_handler_requests_total`

![image](https://github.com/user-attachments/assets/cb6ff11c-6d9c-407d-b1f4-d075b8a85b7f)

Set up a Node Exporter by first downloading Node Exporter onto the backup server

`wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz`

![image](https://github.com/user-attachments/assets/ef0581f9-1352-43af-a87e-295daed9331b)

Unpack the tarbell 

`tar -xzf node_exporter-1.9.1.linux-amd64.tar.gz`

![image](https://github.com/user-attachments/assets/5cef396a-004e-4d6b-9a3a-7a6cc5344c47)

Cd into the unpacked directory and run the command ./node_exporter

![image](https://github.com/user-attachments/assets/0e8b353a-5f81-4334-a071-fc6c80010eb0)

Copy node_exporter executable into /user/local/bin/

`sudo cp node_exporter /usr/local/bin/`

Create a systemd service f ile to manage the exporter service

`sudo nano /etc/systemd/system/node_exporter.service`

```
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=nodeuser
Group=nodeuser
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

Create a user without the login shell for nodeuser

`sudo useradd --no-create-home --shell /usr/sbin/nologin nodeuser`

Set the permissions

`sudo chown nodeuser:nodeuser /usr/local/bin/node_exporter`

Reload systemd and start node_exporter 

```
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl status node_exporter
```

![image](https://github.com/user-attachments/assets/21d902ac-770e-4535-b366-ee9d1fe37fff)

Test that the node_exporter service file is running on http://13.75.179.26:9100/

![image](https://github.com/user-attachments/assets/d6067559-e96e-4d68-a494-a9f956d9fea6)

Configure the new target in the prometheus.yml file which can be found at /usr/local/bin/prometheus/prometheus.yml
Add the following code under the scrape_configs section

```
- job_name: ’node-exporter’
static_configs:
- targets: [’localhost:9100’]
```

![image](https://github.com/user-attachments/assets/f5132504-ef27-436a-b11c-54e2488ac688)

Restart Prometheus after saving the configuration

`sudo systemctl restart prometheus`

![image](https://github.com/user-attachments/assets/356a97fc-c4b8-495c-a6e5-36298e57500d)

Check that the node-exporter target appears in the targets list on the Prometheus page

![image](https://github.com/user-attachments/assets/182d12d8-ece0-4aa3-b402-ef6ba6ca386d)

Add rule groups to Prometheus in the same directory that the prometheus.yml file is located and create 2 new files (rule1.yml, rule2.yml):

![image](https://github.com/user-attachments/assets/8f72f51a-f85a-43a8-8012-59af8a7b8db3)

rule1.yml:

```
groups:
  - name: record-rules
    interval: 30s
    rules:
      - record: node_memory_MemFree_in_percent
        expr: 100 - (100 * node_memory_MemFree_bytes / node_memory_MemTotal_bytes)
        labels:
          team: backend

  - name: alert-rules
    interval: 30s
    rules:
      - alert: InstanceDown
        expr: instance:up == 0
        for: 1m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "Instance [{{ $labels.instance }}] down"
          description: "[{{ $labels.instance }}] of [{{ $labels.job }}] has been down for more than 1 minute."

```

rule2.yml:

```
groups:
  - name: example-rules
    interval: 30s
    rules:
      - record: job:http_inprogress_requests:sum
        expr: sum(http_inprogress_requests) by (job)
        labels:
          team: backend

      - alert: HighCPULoad
        expr: instance:node_cpu_utilization:rate5m > 0.85
        for: 10m
        labels:
          severity: warning
          team: infrastructure
        annotations:
          summary: "High CPU load on {{ $labels.instance }}"
          description: "CPU usage is above 85% for more than 10 minutes."

```
Check that both rules are correctly defined using Promtool

`sudo ./promtool check rules rule1.yml`

![image](https://github.com/user-attachments/assets/d5f44dd0-c724-476a-8259-19c5bb8fca3b)

Add the rules to the prometheus.yml file:

![image](https://github.com/user-attachments/assets/3107f0b3-6bfb-47c1-9ae1-5fbab9d24db5)

Reload the daemon and restart Prometheus

`sudo systemctl daemon-reload`
`sudo systemctl restart prometheus`

![image](https://github.com/user-attachments/assets/d255d2b8-20ca-4231-a1d9-a9b7447984be)

Install and configure Grafana by first installing Grafana dependencies

```
# Install dependencies
sudo apt-get install -y apt-transport-https software-properties-common
# Add Grafana GPG key
sudo wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
# Add Grafana APT repository
sudo echo "deb https://packages.grafana.com/oss/deb stable main" \
| sudo tee -a /etc/apt/sources.list.d/grafana.list
# Update package list
sudo apt-get update
# Install Grafana
sudo apt-get install grafana
sudo systemctl start grafana-server
```

![image](https://github.com/user-attachments/assets/441992c3-0341-460e-b25a-cc9aaf1146c1)

Start and enable Grafana

```
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server
```
Ensure that firewall allows incoming TCP traffic from port 3000 which is the default port that Grafana uses

`sudo ufw allow 3000/tcp`

![image](https://github.com/user-attachments/assets/bf1c7098-0a15-408f-9fb0-2b7ab41995b2)

Grafana is located at http://13.75.179.26:3000/login. The username and password by default will both be admin. I have changed the password to the same password that our servers are using

![image](https://github.com/user-attachments/assets/3bf2be0b-226d-4212-8848-13d1c7c5120d)

![image](https://github.com/user-attachments/assets/5b533620-67e2-4c40-a372-c87992d7ac30)

Next go to Connections > Data Sources > Add a data source and select Prometheus. Enter the ip of the prometheus site. Click Save and Test to verify the connection.

![image](https://github.com/user-attachments/assets/c42f8cc0-16cb-4e16-bc15-35cb718dcea2)

![image](https://github.com/user-attachments/assets/81cf97cc-d04f-409e-b8db-22ff7ce33365)

Import the Node Exporter and dashboard by clicking the + icon to import a dashboard. Then, enter the dashboard ID 1860 and click "Load"

![image](https://github.com/user-attachments/assets/041110f4-1a9a-4a6a-9fa4-9ecb9b795460)

Select Prometheus as the data source and click on Import

![image](https://github.com/user-attachments/assets/e3798dc4-ef32-4355-a59c-38913419d2ce)

Verify that the dashboard and node exporter targets are up

![image](https://github.com/user-attachments/assets/62a1a4b1-fa5c-4859-a287-efdd1f6dcd1a)

![image](https://github.com/user-attachments/assets/258daf6f-46f2-4f9d-a470-eb4a1163e044)

***

### Troubleshooting

![image](https://github.com/user-attachments/assets/fdbd6364-0e74-42a7-9e38-2c6c888dcc69)

Did not find expected key error is usually caused by incorrect formatting. The yml file did not have correct indentation, after fixing the formatting of the file and re-running the checking command, the rules have been found

![image](https://github.com/user-attachments/assets/39fa3b42-b25d-4861-8c87-39bca449c633)

***

### External Resources

N/A

***

### Ticket Reference 

https://rt.dataraster.com/Ticket/Display.html?id=270

***