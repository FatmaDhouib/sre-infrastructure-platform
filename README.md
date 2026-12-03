# SRE Infrastructure Platform

A virtualized Site Reliability Engineering (SRE) infrastructure project built with **Vagrant, KVM/libvirt, Ansible, Nginx, Docker, Prometheus, Grafana, Alertmanager, and Blackbox Exporter**.

The project demonstrates infrastructure provisioning, configuration management, load balancing, observability, alerting, failure simulation, and basic SRE reliability measurements.

---

## 1. Project objectives

The main objectives are to:

- Provision a multi-VM infrastructure using Vagrant and libvirt.
- Automate server configuration with Ansible.
- Deploy and configure Nginx web servers.
- Configure an Nginx load balancer using a round-robin upstream.
- Deploy Prometheus for metrics collection and alert evaluation.
- Deploy Grafana for monitoring dashboards and visualization.
- Configure Alertmanager for alert handling.
- Use Node Exporter to collect host-level metrics.
- Use Blackbox Exporter to monitor HTTP endpoint availability.
- Simulate service failures and CPU stress.
- Calculate and interpret MTTD, MTTR, SLI, SLO, and error budget.

## 2. Architecture

The infrastructure consists of six virtual machines on the application network `192.168.57.0/24`.

| VM | IP address | Role |
|---|---|---|
| web1 | `192.168.57.11` | Nginx web server |
| web2 | `192.168.57.12` | Nginx web server |
| web3 | `192.168.57.13` | Nginx web server |
| web4 | `192.168.57.14` | Nginx web server |
| lb | `192.168.57.20` | Nginx load balancer |
| monitor | `192.168.57.30` | Monitoring and observability server |

### High-level architecture

```text
                         Clients
                            |
                            v
                  +-------------------+
                  |   Nginx Load      |
                  |   Balancer (lb)   |
                  |   192.168.57.20   |
                  +-------------------+
                     |   |   |   |
          +----------+   |   |   +----------+
          |              |   |              |
          v              v   v              v
       +------+       +------+ +------+   +------+
       | web1 |       | web2 | | web3 |   | web4 |
       +------+       +------+ +------+   +------+
          |              |       |           |
          +--------------+-------+-----------+
                         |
                  Node Exporter
                    :9100

              Monitoring network / access
                         |
                         v
                +--------------------+
                |      monitor       |
                |  Prometheus        |
                |  Grafana           |
                |  Alertmanager      |
                |  Blackbox Exporter |
                +--------------------+
```

The monitoring VM collects metrics from the infrastructure and performs HTTP availability checks against the web servers and load balancer.

## 3. Technology stack

| Technology | Purpose |
|---|---|
| Vagrant | VM lifecycle and provisioning |
| KVM/libvirt | Virtualization provider |
| Ansible | Configuration management and automation |
| Ubuntu | Guest operating system |
| Nginx | Web server and reverse proxy/load balancer |
| Docker | Monitoring services deployment |
| Docker Compose | Monitoring stack orchestration |
| Prometheus | Metrics collection, storage, and alert evaluation |
| Grafana | Dashboards and visualization |
| Alertmanager | Alert management |
| Node Exporter | Host metrics collection |
| Blackbox Exporter | HTTP endpoint probing |

## 4. Repository structure

```text
sre-infrastructure-platform/
├── Vagrantfile
├── ansible.cfg
├── README.md
│
├── ansible/
│   ├── inventory/
│   │   └── hosts.ini
│   ├── site.yml
│   ├── load-balancer.yml
│   ├── docker-monitor.yml
│   ├── deploy-monitoring.yml
│   └── templates/
│       ├── index.html.j2
│       └── nginx-lb.conf.j2
│
└── monitoring/
    ├── docker-compose.yml
    ├── alertmanager/
    │   └── alertmanager.yml
    ├── prometheus/
    │   ├── prometheus.yml
    │   └── alert_rules.yml
    └── grafana/
        ├── dashboards/
        │   └── sre-infrastructure.json
        └── provisioning/
            ├── dashboards/
            │   └── dashboards.yml
            └── datasources/
                └── prometheus.yml
```

## 5. Infrastructure provisioning

Vagrant is used to manage the virtual machines through the libvirt provider.

The infrastructure uses the following application subnet:

```text
192.168.57.0/24
```

A separate management network is configured as:

```text
192.168.58.0/24
```

The management network provides a separate network for infrastructure administration where configured.

### Useful Vagrant commands

Check VM status:

```bash
vagrant status
```

Start the infrastructure:

```bash
vagrant up
```

Start a specific VM:

```bash
vagrant up web1
```

Connect to a VM:

```bash
vagrant ssh web1
```

Stop the infrastructure:

```bash
vagrant halt
```

Destroy the Vagrant-managed VMs:

```bash
vagrant destroy
```

**Warning:** `vagrant destroy` deletes the Vagrant-managed virtual machines. Use it only when you intentionally want to remove the lab infrastructure.

## 6. Ansible automation

Ansible is used to automate server configuration and application deployment.

The inventory is stored in:

```text
ansible/inventory/hosts.ini
```

The main playbook is:

```text
ansible/site.yml
```

Additional playbooks:

| Playbook | Responsibility |
|---|---|
| `site.yml` | Main infrastructure configuration |
| `load-balancer.yml` | Load balancer configuration |
| `docker-monitor.yml` | Docker setup on the monitoring VM |
| `deploy-monitoring.yml` | Monitoring stack deployment |

Templates are maintained under:

```text
ansible/templates/
```

### Useful Ansible commands

Check connectivity:

```bash
ansible all -m ping
```

Check inventory:

```bash
ansible-inventory -i ansible/inventory/hosts.ini --list
```

Validate a playbook:

```bash
ansible-playbook --syntax-check ansible/site.yml
```

Execute the main playbook:

```bash
ansible-playbook ansible/site.yml
```

Execute the load balancer playbook:

```bash
ansible-playbook ansible/load-balancer.yml
```

Execute the monitoring deployment playbook:

```bash
ansible-playbook ansible/deploy-monitoring.yml
```

### Idempotency

Ansible native modules help enforce idempotency by managing the desired state of resources.

Examples:

- `apt`: ensures packages are installed.
- `copy`: ensures a file has the expected content.
- `systemd`: ensures a service has the requested state.

This avoids unnecessary changes when playbooks are executed repeatedly.

## 7. Load balancing

Nginx is deployed on the `lb` VM and distributes incoming requests across four backend web servers.

The load balancer configuration is generated from:

```text
ansible/templates/nginx-lb.conf.j2
```

The project uses a round-robin upstream configuration.

### Validation

Requests can be sent to the load balancer with:

```bash
for i in $(seq 1 12); do
    curl -s http://192.168.57.20/
done
```

The test confirmed repeated distribution across:

```text
web1 -> web2 -> web3 -> web4
```

The observed response sequence demonstrated that the load balancer was distributing requests across the configured backends.

## 8. Monitoring and observability

The monitoring stack is deployed on the `monitor` VM using Docker Compose.

Configuration:

```text
monitoring/docker-compose.yml
```

### Components

**Prometheus**

Prometheus scrapes metrics from the configured targets, evaluates alerting rules, and stores time-series data.

Configuration files:

```text
monitoring/prometheus/prometheus.yml
monitoring/prometheus/alert_rules.yml
```

The configured scrape interval and rule evaluation interval are both 5 seconds.

Prometheus retention is configured for **35 days**, allowing the system to retain a 30-day measurement window, provided the required monitoring data has actually accumulated.

**Grafana**

Grafana provides dashboards for infrastructure and service monitoring.

Dashboard:

```text
monitoring/grafana/dashboards/sre-infrastructure.json
```

Provisioning:

```text
monitoring/grafana/provisioning/
```

The dashboard configuration is provisioned automatically through the monitoring stack.

**Alertmanager**

Alertmanager handles alerts generated by Prometheus.

Configuration:

```text
monitoring/alertmanager/alertmanager.yml
```

**Node Exporter**

Node Exporter collects host-level metrics, including CPU, memory, filesystem, and system-related information.

The standard Node Exporter endpoint is:

```text
http://<VM-IP>:9100/metrics
```

**Blackbox Exporter**

Blackbox Exporter performs HTTP probes against the web servers and load balancer.

The `probe_success` metric is used as an indicator of endpoint availability:

- `1`: probe succeeded.
- `0`: probe failed.

## 9. Alerting rules

Prometheus alert rules are stored in:

```text
monitoring/prometheus/alert_rules.yml
```

The project includes the following alerts:

| Alert | Purpose |
|---|---|
| InstanceDown | Detects unavailable monitored instances |
| HighCPU | Detects sustained high CPU usage |
| DiskSpaceLow | Detects low available disk space |
| NginxDown | Detects Nginx HTTP service failure |

The `for` duration prevents an alert from firing immediately after a brief condition.

For example, an alert with:

```yaml
for: 30s
```

must remain active continuously for 30 seconds before Prometheus changes its state from Pending to Firing.

This reduces alert flapping caused by temporary failures.

## 10. Accessing monitoring services

The monitoring VM is:

```text
192.168.57.30
```

The following local access endpoints were used through SSH tunnels from the Windows host:

| Service | Local URL |
|---|---|
| Grafana | http://localhost:13000 |
| Prometheus | http://localhost:19090 |
| Alertmanager | http://localhost:19093 |

The corresponding SSH tunnel configuration must forward these local ports to the actual service ports on the monitoring VM.

Do not expose monitoring interfaces publicly without appropriate authentication and network restrictions.

## 11. Validation and testing

The infrastructure was validated through connectivity checks, load-balancing tests, monitoring checks, and failure simulations.

### 11.1 Ansible connectivity

The Ansible connectivity test succeeded for the configured infrastructure hosts:

```bash
ansible all -m ping
```

### 11.2 Load balancing

Twelve consecutive HTTP requests were used to validate round-robin distribution across the four web servers.

### 11.3 Prometheus configuration

The Prometheus configuration and alert rules were validated using `promtool`.

Example validation command:

```bash
docker run --rm \
  --entrypoint promtool \
  -v "$PWD/monitoring/prometheus:/etc/prometheus:ro" \
  prom/prometheus:latest \
  check config /etc/prometheus/prometheus.yml
```

### 11.4 Grafana dashboard

The dashboard JSON was validated:

```bash
python3 -m json.tool \
  monitoring/grafana/dashboards/sre-infrastructure.json \
  > /dev/null
```

### 11.5 Docker Compose

Validate the Compose configuration:

```bash
docker compose -f monitoring/docker-compose.yml config --quiet
```

### 11.6 Nginx failure simulation

Nginx was intentionally stopped on selected web servers to simulate service failures.

The monitoring system detected the failures through HTTP probes and generated the corresponding alert.

The load balancer continued serving requests through the remaining available backends.

### 11.7 CPU stress simulation

A CPU stress test was performed to validate the `HighCPU` alert.

The stress duration was extended to allow the configured alert `for` duration to elapse and ensure the alert could reach the Firing state.

## 12. SRE measurements

### 12.1 MTTD — Mean Time to Detect

MTTD measures the time between the occurrence of a failure and its detection.

For the Nginx failure test:

| Event | Timestamp |
|---|---|
| Failure injection started | 20:01:29 |
| NginxDown alert observed as Firing | 20:04:48 |

The monitoring UI clock was one hour ahead of the VM clock, so timestamps were normalized before calculating the result.

```text
MTTD = 20:04:48 - 20:01:29
MTTD = 3 minutes 19 seconds
MTTD = 199 seconds
```

### 12.2 MTTR — Mean Time to Recovery

For this experiment, MTTR is measured as the elapsed time from the initial failure to the observed HTTP recovery.

| Event | Timestamp |
|---|---|
| Failure injection started | 20:01:29 |
| All monitored HTTP probes healthy | 20:07:25 |

```text
MTTR = 20:07:25 - 20:01:29
MTTR = 5 minutes 56 seconds
MTTR = 356 seconds
```

These are observed measurements from a single failure simulation, not long-term statistical averages.

### 12.3 CPU stress test

The CPU stress test was used to validate the HighCPU alert.

| Event | Timestamp |
|---|---|
| Stress test started | 20:25:36 |
| HighCPU alert observed as Firing | 20:29:08 |
| Recovery observed | 20:32:51 |

The observed interval from stress initiation to alert observation was 3 minutes 32 seconds.

The observed interval from stress initiation to recovery was 7 minutes 15 seconds.

These values are observation-based measurements; they should not be interpreted as exact alert transition timestamps.

## 13. SLI, SLO, and Error Budget

### Service Level Indicator (SLI)

The project uses the Blackbox Exporter `probe_success` metric as an availability indicator.

### Service Level Objective (SLO)

The target availability is:

```text
99.9% over a 30-day period
```

### Error budget calculation

A 30-day period contains:

```text
30 × 24 × 60 = 43,200 minutes
```

The allowed downtime is:

```text
Error Budget = 43,200 × (1 - 0.999)
             = 43.2 minutes
             = 43 minutes 12 seconds
```

Therefore, the maximum permitted downtime for the 30-day SLO is **43 minutes and 12 seconds**.

### Five-minute outage scenario

If the entire service becomes unavailable for five minutes:

```text
Availability = (43,200 - 5) / 43,200 × 100
             ≈ 99.9884%
```

The 99.9% SLO would still be respected.

Remaining error budget:

```text
43.2 - 5 = 38.2 minutes
```

**Important:** Losing two backend servers does not automatically mean the entire service is unavailable. If the load balancer continues serving requests through the remaining healthy backends, the service-level SLI may remain healthy even though redundancy and capacity are reduced.

### Measurement limitation

The observed monitoring window was much shorter than 30 days. Prometheus retention has been increased to 35 days, but retention alone does not establish a verified 30-day SLO result.

A full 30-day measurement period must accumulate before reporting a definitive 30-day availability result.

## 14. Operational commands

Check running containers on the monitoring VM:

```bash
docker ps
```

Check all containers, including stopped containers:

```bash
docker ps -a
```

Inspect monitoring logs:

```bash
docker compose -f monitoring/docker-compose.yml logs
```

Follow logs:

```bash
docker compose -f monitoring/docker-compose.yml logs -f
```

Restart the monitoring stack:

```bash
docker compose -f monitoring/docker-compose.yml restart
```

Stop the monitoring stack:

```bash
docker compose -f monitoring/docker-compose.yml down
```

Start the monitoring stack:

```bash
docker compose -f monitoring/docker-compose.yml up -d
```

Run an Ansible playbook in check mode:

```bash
ansible-playbook --check ansible/site.yml
```

## 15. Reproducibility

To reproduce the project on a compatible Ubuntu control node, install and configure:

- Vagrant
- KVM/libvirt
- Vagrant libvirt provider
- Ansible
- Docker and Docker Compose on the monitoring host, through the provided automation

Then:

1. Clone the repository.
2. Review the Vagrant and Ansible configuration.
3. Verify that the required virtualization provider is available.
4. Provision the VMs using Vagrant.
5. Configure the infrastructure using Ansible.
6. Deploy the monitoring stack.
7. Access Grafana and Prometheus through the configured SSH tunnels.
8. Run the validation and failure-simulation procedures.

Example:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd sre-infrastructure-platform

vagrant up
ansible all -m ping
ansible-playbook ansible/site.yml
```

The exact provisioning sequence may depend on the playbook dependencies and the current Vagrantfile configuration.

## 16. Security and repository hygiene

Before publishing this project:

- Never commit passwords, API tokens, private keys, or SSH credentials.
- Do not commit private environment files.
- Review Ansible variables and monitoring configuration for secrets.
- Keep private keys outside the repository.
- Avoid publishing sensitive internal network details if the repository is public.
- Use Ansible Vault or another secret-management mechanism for sensitive values.
- Review the repository contents before every push.

The `.gitignore` file should exclude generated and sensitive files, including:

```gitignore
# Vagrant
.vagrant/

# Ansible
*.retry

# Secrets and environment files
.env
.env.*
!.env.example
*secret*
*password*

# SSH private keys
*.pem
id_rsa
id_ed25519

# Logs
*.log

# Temporary files
*.tmp
*.swp
.DS_Store
```

Review these exclusions against the actual project before committing. Do not exclude required source configuration files.

## 17. Future improvements

Possible extensions include:

- Add TLS/HTTPS to the load balancer.
- Configure authentication for Grafana and other monitoring interfaces.
- Introduce centralized logging using Loki.
- Add distributed tracing.
- Implement more advanced Nginx health checks.
- Add automated infrastructure tests.
- Introduce CI pipelines for Ansible syntax and Prometheus configuration validation.
- Add backup and restore procedures for Prometheus and Grafana.
- Implement long-term SLO reporting and error-budget tracking.
- Add alert notification integrations.
- Document recovery procedures and incident-response runbooks.

---

## 18. Project summary

This project demonstrates a small but complete SRE-oriented infrastructure environment.

It combines infrastructure provisioning, configuration automation, load balancing, metrics collection, dashboards, alerting, and failure testing.

The main outcomes are:

- Six virtual machines provisioned and configured.
- Ansible automation for infrastructure management.
- Nginx round-robin load balancing across four web servers.
- Prometheus monitoring with Node Exporter and Blackbox Exporter.
- Grafana dashboards and Alertmanager integration.
- Four validated alert rules.
- Successful Nginx failure and CPU stress simulations.
- Measured Nginx failure MTTD of 199 seconds and observed recovery interval of 356 seconds.
- A defined 99.9% monthly availability objective with a 43-minute-12-second error budget.

**Project:** SRE Infrastructure Platform  
**Purpose:** Learning, demonstration, experimentation, and future reference.
