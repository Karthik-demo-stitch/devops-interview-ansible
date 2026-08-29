# DevOps Interview Demo

## Overview

This project demonstrates a simple DevOps setup using:

- AWS EC2
- K3s (lightweight Kubernetes)
- Ansible
- Nginx
- Docker/ECS disabled to avoid runtime conflicts

The existing Kubernetes application is kept running independently from the Nginx demo.

---

## Architecture

AWS EC2
│
├── K3s
│   ├── devops-demo application
│   ├── Traefik
│   └── CoreDNS
│
└── Nginx
    └── Port 8080
        └── Ansible-managed HTML page

---

## Project Structure

```text
devops-interview-ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── site.yml
│   └── nginx.yml
└── roles/
    └── nginx/
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            ├── index.html.j2
            └── nginx.conf.j2
Ansible Configuration

The inventory contains the AWS EC2 server:

[k3s]
demo-server ansible_host=3.86.4.239

[k3s:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=/home/karthik/.ssh/devops-interview-demo-key.pem
K3s Playbook

Run:

ansible-playbook -i inventory/hosts.ini playbooks/site.yml

This ensures:

Docker is stopped and disabled
Docker socket is stopped and disabled
ECS agent is stopped and disabled
K3s is enabled and running
Nginx Playbook

Run:

ansible-playbook -i inventory/hosts.ini playbooks/nginx.yml

The Nginx role:

Installs Nginx
Deploys the Nginx configuration
Deploys the HTML page using a Jinja2 template
Enables Nginx
Restarts Nginx when configuration changes

Nginx listens on:

8080
Verification

Check Ansible connectivity:

ansible -i inventory/hosts.ini k3s -m ping

Check K3s:

ansible -i inventory/hosts.ini k3s -m shell -a "sudo systemctl is-active k3s"

Check Kubernetes node:

ansible -i inventory/hosts.ini k3s -m shell -a "sudo k3s kubectl get nodes"

Check Kubernetes pods:

ansible -i inventory/hosts.ini k3s -m shell -a "sudo k3s kubectl get pods -A"

Check Nginx:

ansible -i inventory/hosts.ini k3s -m shell -a "sudo systemctl is-active nginx"

Check Nginx locally on EC2:

ansible -i inventory/hosts.ini k3s -m shell -a "curl -s http://127.0.0.1:8080"
Demo URLs
Kubernetes Application
http://3.86.4.239:30000
Ansible + Nginx
http://3.86.4.239:8080
K3s Issue and RCA

Initially, K3s was running and port 6443 was listening, but Kubernetes API requests were timing out.

The API endpoint returned 401 Unauthorized when tested without authentication, which confirmed that the API server itself was reachable.

After restarting K3s, the Kubernetes API became responsive and:

kubectl get nodes

returned the node as:

Ready

The environment was also checked for Docker/ECS runtime conflicts. Docker, Docker socket and ECS were disabled.

Current State

K3s is stable:

k3s = active
node = Ready
application pod = Running
Traefik = Running
# DevOps Interview Demo

## Overview

This project demonstrates a simple DevOps setup using:

- AWS EC2
- K3s (lightweight Kubernetes)
- Ansible
- Nginx
- Jinja2 templates

The existing Kubernetes application and the Ansible-managed Nginx server run independently on the same EC2 instance.

---

## Architecture

```text
                    AWS EC2
                3.86.4.239
                     |
        +------------+------------+
        |                         |
     K3s/Kubernetes             Nginx
        |                         |
   Port 30000                  Port 8080
        |                         |
 devops-demo app          Ansible-managed
                              HTML page
```

---

## Project Structure

```text
devops-interview-ansible/
│
├── ansible.cfg
│
├── inventory/
│   └── hosts.ini
│
├── playbooks/
│   ├── site.yml
│   └── nginx.yml
│
└── roles/
    └── nginx/
        ├── handlers/
        │   └── main.yml
        │
        ├── tasks/
        │   └── main.yml
        │
        └── templates/
            ├── index.html.j2
            └── nginx.conf.j2
```

---

## Ansible Configuration

`ansible.cfg` configures the Ansible role path and disables SSH host key checking.

```ini
[defaults]
roles_path = ./roles
host_key_checking = False
```

---

## Inventory

The inventory contains the AWS EC2 server.

```ini
[k3s]
demo-server ansible_host=3.86.4.239

[k3s:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=/home/karthik/.ssh/devops-interview-demo-key.pem
```

---

# K3s Configuration

The K3s server is already installed on the EC2 instance.

The Ansible playbook manages the required services.

## K3s Playbook

Run:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/site.yml
```

The playbook ensures:

- Docker is stopped and disabled
- Docker socket is stopped and disabled
- ECS agent is stopped and disabled
- K3s is enabled and running

This prevents Docker/ECS services from interfering with the K3s setup.

---

# Nginx Configuration

Nginx is managed using an Ansible role.

## Nginx Playbook

Run:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/nginx.yml
```

The Nginx role:

1. Installs Nginx
2. Deploys the Nginx configuration
3. Deploys the HTML page using a Jinja2 template
4. Enables Nginx
5. Starts Nginx
6. Restarts Nginx automatically when the configuration changes

Nginx listens on:

```text
8080
```

---

## Nginx Template

The HTML page is located at:

```text
roles/nginx/templates/index.html.j2
```

It contains:

```html
<!DOCTYPE html>
<html>
<head>
    <title>DevOps Interview Demo</title>
</head>
<body>
    <h1>DevOps Interview Demo</h1>
    <p>Nginx is managed by Ansible.</p>
    <p>Server: {{ ansible_hostname }}</p>
</body>
</html>
```

The `ansible_hostname` variable is populated automatically from Ansible facts.

---

## Nginx Configuration

The Nginx configuration is located at:

```text
roles/nginx/templates/nginx.conf.j2
```

Nginx serves the page from:

```text
/usr/share/nginx/html
```

and listens on:

```text
8080
```

---

# Verification

## Test Ansible Connectivity

```bash
ansible -i inventory/hosts.ini k3s -m ping
```

Expected:

```text
demo-server | SUCCESS
```

---

## Check K3s

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo systemctl is-active k3s"
```

Expected:

```text
active
```

---

## Check Kubernetes Node

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo k3s kubectl get nodes"
```

Expected:

```text
NAME                        STATUS   ROLES           AGE   VERSION
ip-10-0-1-57.ec2.internal   Ready    control-plane   ...   v1.36.4+k3s1
```

---

## Check Kubernetes Pods

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo k3s kubectl get pods -A"
```

The important workloads should be running:

```text
devops-demo       Running
coredns           Running
traefik           Running
local-path        Running
```

---

## Check Nginx

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo systemctl is-active nginx"
```

Expected:

```text
active
```

---

## Check Nginx Port

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo ss -lntp | grep ':8080 '"
```

Expected:

```text
0.0.0.0:8080
[::]:8080
```

---

## Test Nginx From EC2

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "curl -s http://127.0.0.1:8080"
```

Expected output contains:

```text
DevOps Interview Demo
Nginx is managed by Ansible.
```

---

# Demo URLs

## Kubernetes Application

```text
http://3.86.4.239:30000
```

This demonstrates the existing Kubernetes application running through K3s.

---

## Ansible + Nginx

```text
http://3.86.4.239:8080
```

This demonstrates Nginx being installed and configured using Ansible.

---

# K3s Issue and RCA

## Problem

Initially, the K3s service was running and port `6443` was listening, but Kubernetes API requests were timing out.

For example:

```text
sudo k3s kubectl get nodes
```

was timing out.

A direct request to the API endpoint returned:

```text
401 Unauthorized
```

This confirmed that the Kubernetes API endpoint was reachable and responding to unauthenticated requests.

## Investigation

We verified:

- K3s service status
- Port `6443`
- Kubernetes node status
- Kubernetes pods
- Docker status
- Docker socket status
- ECS agent status
- System memory usage

Docker and ECS were disabled so that the K3s environment could run without competing container/runtime services.

## Resolution

K3s was restarted:

```bash
sudo systemctl restart k3s
```

After the restart:

```bash
sudo k3s kubectl get nodes
```

successfully returned the node as:

```text
Ready
```

Repeated tests confirmed that the Kubernetes API remained stable.

---

# Final System State

The final environment contains:

```text
K3s
 └── Kubernetes application
     └── Port 30000

Nginx
 └── Ansible-managed demo page
     └── Port 8080
```

Current health:

```text
K3s             active
Kubernetes node Ready
Application     Running
CoreDNS         Running
Traefik         Running
Nginx           active
```

---

# Important Design Decision

Nginx was configured to use port `8080`.

The existing Kubernetes application was not modified.

This keeps both demonstrations independent:

```text
Port 30000 → Kubernetes application

Port 8080  → Ansible-managed Nginx
```

This approach avoids disturbing the existing working Kubernetes application.

---

# How to Run the Demo

From the Ansible project directory:

```bash
cd ~/devops-interview-ansible
```

## 1. Verify Ansible

```bash
ansible -i inventory/hosts.ini k3s -m ping
```

## 2. Apply K3s configuration

```bash
ansible-playbook -i inventory/hosts.ini playbooks/site.yml
```

## 3. Apply Nginx configuration

```bash
ansible-playbook -i inventory/hosts.ini playbooks/nginx.yml
```

## 4. Verify Kubernetes

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo k3s kubectl get nodes"
```

## 5. Verify Nginx

```bash
ansible -i inventory/hosts.ini k3s -m shell -a "sudo systemctl is-active nginx"
```

## 6. Open the demo URLs

Kubernetes:

```text
http://3.86.4.239:30000
```

Nginx + Ansible:

```text
http://3.86.4.239:8080
```

---

# Technologies Used

- AWS EC2
- Amazon Linux 2023
- K3s
- Kubernetes
- Ansible
- Nginx
- Jinja2
- SSH
- NodePort
- Traefik
