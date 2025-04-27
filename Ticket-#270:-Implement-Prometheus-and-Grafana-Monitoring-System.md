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

***

### Challenges

***

### External Resources

***

### Ticket Reference 

***