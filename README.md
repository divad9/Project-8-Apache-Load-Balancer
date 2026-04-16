# Project 8 – Apache Load Balancer

A DevOps infrastructure project that implements an Apache-based load balancer on Ubuntu 20.04 to distribute HTTP traffic across two RHEL8 web servers.

---

## Prerequisites

Before setting up the load balancer, ensure the following servers are already installed and configured from the previous project:

- Two RHEL8 Web Servers
- One MySQL DB Server (Ubuntu 20.04)
- One RHEL8 NFS Server

---

## Architecture Overview

```
Internet
    │
    ▼
┌─────────────────────────┐
│  Apache Load Balancer   │  ← Ubuntu 20.04 EC2 (Project-8-apache-lb)
│     Port 80 (TCP)       │
└────────────┬────────────┘
             │  mod_proxy_balancer (bytraffic)
     ┌───────┴───────┐
     ▼               ▼
┌─────────┐     ┌─────────┐
│  Web1   │     │  Web2   │   ← RHEL8 Web Servers
│ :80     │     │ :80     │
└─────────┘     └─────────┘
                    │
                    ▼
            ┌─────────────┐
            │  MySQL DB   │   ← Ubuntu 20.04
            └─────────────┘
                    │
                    ▼
            ┌─────────────┐
            │  NFS Server │   ← RHEL8
            └─────────────┘
```

---

## Setup Guide

### 1. Create the Load Balancer EC2 Instance

Launch a new **Ubuntu Server 20.04** EC2 instance and name it `Project-8-apache-lb`.

### 2. Open Port 80

In the EC2 Security Group for `Project-8-apache-lb`, create an **Inbound Rule** to allow TCP traffic on port **80**.

### 3. Install Apache and Required Modules

SSH into the load balancer instance and run the following:

```bash
# Update packages and install Apache
sudo apt update
sudo apt install apache2 -y
sudo apt-get install libxml2-dev

# Enable required Apache modules
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_balancer
sudo a2enmod proxy_http
sudo a2enmod headers
sudo a2enmod lbmethod_bytraffic

# Restart Apache to apply changes
sudo systemctl restart apache2
```

Verify Apache is running:

```bash
sudo systemctl status apache2
```

### 4. Configure Load Balancing

Open the default Apache virtual host configuration file:

```bash
sudo vi /etc/apache2/sites-available/000-default.conf
```

Inside the `<VirtualHost *:80>` block, add the following configuration:

```apache
<Proxy "balancer://mycluster">
    BalancerMember http://<WebServer1-Private-IP-Address>:80 loadfactor=5 timeout=1
    BalancerMember http://<WebServer2-Private-IP-Address>:80 loadfactor=5 timeout=1
    ProxySet lbmethod=bytraffic
    # ProxySet lbmethod=byrequests
</Proxy>

ProxyPreserveHost On
ProxyPass / balancer://mycluster/
ProxyPassReverse / balancer://mycluster/
```

Replace `<WebServer1-Private-IP-Address>` and `<WebServer2-Private-IP-Address>` with the actual private IP addresses of your web servers.

Restart Apache to apply the load balancer configuration:

```bash
sudo systemctl restart apache2
```

> **Note on `loadfactor`:** The `bytraffic` method distributes traffic based on current load. Both servers are set to `loadfactor=5`, which means traffic is distributed evenly. Adjust these values to weight traffic toward a specific server.
>
> Other available balancing methods: `bybusyness`, `byrequests`, `heartbeat`.

---

## Verification

### Test the Load Balancer

Access the load balancer from your browser:

```
http://<Load-Balancer-Public-IP-Address-or-Public-DNS-Name>/index.php
```

### Confirm Traffic Distribution

> **Important:** If you previously mounted `/var/log/httpd/` from your web servers to the NFS server, unmount it first so each web server maintains its own log directory.

Open two SSH sessions — one for each web server — and tail the access log on each:

```bash
sudo tail -f /var/log/httpd/access_log
```

Refresh the browser page several times and confirm that both web servers receive HTTP GET requests. Since both servers share the same `loadfactor`, requests should be distributed approximately equally between them.

---

## Optional: Local DNS Name Resolution

To avoid managing IP addresses directly, configure local hostname resolution on the load balancer.

Edit the `/etc/hosts` file:

```bash
sudo vi /etc/hosts
```

Add entries for your two web servers:

```
<WebServer1-Private-IP-Address> Web1
<WebServer2-Private-IP-Address> Web2
```

Update your Apache load balancer config to use the hostnames:

```apache
BalancerMember http://Web1:80 loadfactor=5 timeout=1
BalancerMember http://Web2:80 loadfactor=5 timeout=1
```

You can verify connectivity using `curl`:

```bash
curl http://Web1
curl http://Web2
```

> **Note:** This DNS resolution is local to the load balancer only. These hostnames are not resolvable from other servers or from the internet.

---

## Further Reading

- [Apache mod_proxy_balancer documentation](https://httpd.apache.org/docs/2.4/mod/mod_proxy_balancer.html)
- Understand **sticky sessions** (session persistence) and when to use them in stateful web applications.

---

## Outcome

With this setup in place, incoming HTTP traffic is transparently distributed between your two web servers. End users interact with a single endpoint and are unaware that multiple servers are handling their requests — giving you both scalability and a foundation for high availability.
