# Ansible AWX Deployment on Kubernetes Using Vagrant

## Project Overview

This project demonstrates the deployment and configuration of **Ansible AWX on a Kubernetes cluster** provisioned using Vagrant and VMware.

The objective is to build a centralized automation platform that enables infrastructure management, configuration management, and task execution through a web-based interface.

The project covers Kubernetes infrastructure provisioning, AWX Operator deployment, persistent storage configuration, and manual Ansible project creation.

## Project Objectives

- Deploy a Kubernetes cluster using Vagrant.
- Install and configure the AWX Operator.
- Deploy Ansible AWX inside Kubernetes.
- Configure persistent storage for AWX projects and PostgreSQL.
- Access AWX through a NodePort service.
- Configure inventories and managed hosts.
- Configure SSH machine credentials.
- Create and execute Ansible playbooks manually.
- Automate infrastructure management through AWX Job Templates.

## Architecture

### Infrastructure

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| VM Provisioning | Vagrant |
| Operating System | Ubuntu 24.04 |
| Container Runtime | containerd |
| Container Orchestration | Kubernetes |
| CNI Plugin | Flannel |
| Automation Platform | Ansible AWX |
| AWX Operator | 2.19.1 |
| AWX Version | 24.6.1 |
| Storage | Local Path Provisioner |
| Database | PostgreSQL 15 |
| Access Method | Kubernetes NodePort |

### Kubernetes Cluster

| Node | IP Address | Role |
|---|---|---|
| master-01 | 192.168.3.10 | Kubernetes Control Plane |
| worker-01 | 192.168.3.11 | Worker Node |
| worker-02 | 192.168.3.12 | Worker Node |

## Architecture Diagram

```text
              Administrator
                    |
                    |
              Web Browser
                    |
                    |
             NodePort :32000
                    |
                    v
             Kubernetes Cluster
                    |
          +---------+---------+
          |                   |
          v                   v
      AWX Web              AWX Task
          |                   |
          |                   |
          +---------+---------+
                    |
                    v
               PostgreSQL
                    |
                    |
             Persistent Storage

                    |
                    v
             Ansible Execution
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Master    Worker-01  Worker-02
       .3.10      .3.11      .3.12
```


## Implementation Steps

### 1. Provision Kubernetes Infrastructure

Provision three Ubuntu virtual machines using Vagrant and VMware.

Configure:
- One Kubernetes control-plane node.
- Two Kubernetes worker nodes.
- Private networking between the nodes.
- CPU and memory resources.
- SSH connectivity.

### 2. Configure Kubernetes

Install and configure:
- containerd.
- kubeadm.
- kubelet.
- kubectl.
- Flannel CNI.

Verify the cluster:

```bash
kubectl get nodes -o wide
```

### 3. Deploy AWX Operator

Deploy AWX Operator version 2.19.1.

Verify the operator:

```bash
kubectl get pods -n awx
```

### 4. Deploy AWX

Deploy AWX version 24.6.1 using an AWX Custom Resource.

Configuration includes:
- NodePort service.
- PostgreSQL persistent storage.
- Persistent project storage.
- AWX web and task components.

Access AWX through:

```text
http://192.168.3.10:32000
```

### 5. Configure AWX Credentials

Create a Machine credential in AWX containing:
- SSH username.
- SSH private key.
- Privilege escalation settings, when required.

This allows AWX to authenticate with managed Linux hosts.

### 6. Configure Inventory

Create an inventory named `Kubernetes-Lab`.

Add the following managed hosts:

```ini
[masters]
master-01 ansible_host=192.168.3.10

[workers]
worker-01 ansible_host=192.168.3.11
worker-02 ansible_host=192.168.3.12

[kubernetes_cluster:children]
masters
workers
```

### 7. Create a Manual AWX Project

Create a Manual project named:

`Kubernetes-Automation`

Place Ansible playbooks in the AWX projects directory:

```text
/var/lib/awx/projects/Kubernetes-Automation/
```

Example playbook:

**playbooks/ping.yml**

```yaml
---
- name: Test Kubernetes Lab Connectivity
  hosts: all
  gather_facts: yes

  tasks:
    - name: Test connectivity
      ansible.builtin.ping:

    - name: Display hostname
      ansible.builtin.debug:
        msg: "Connected to {{ inventory_hostname }}"
```

### 8. Create an AWX Job Template

Configure a Job Template with:

| Setting | Value |
|---|---|
| Name | Test-Kubernetes-Connectivity |
| Job Type | Run |
| Inventory | Kubernetes-Lab |
| Project | Kubernetes-Automation |
| Playbook | ping.yml |
| Credentials | Kubernetes-SSH |

Launch the template to execute the playbook against the managed hosts.

## Verification

Check Kubernetes resources:

```bash
kubectl get nodes
kubectl get pods -n awx
kubectl get svc -n awx
kubectl get pvc -n awx
```

Check AWX jobs through the web interface.

Expected Ansible result:

```text
PLAY [Test Kubernetes Lab Connectivity]

TASK [Gathering Facts]
ok: [master-01]
ok: [worker-01]
ok: [worker-02]

TASK [Test connectivity]
ok: [master-01]
ok: [worker-01]
ok: [worker-02]

PLAY RECAP
master-01 : ok=2 changed=0 failed=0
worker-01 : ok=2 changed=0 failed=0
worker-02 : ok=2 changed=0 failed=0
```



**DevOps Engineering Project**

Technologies: Kubernetes | Ansible AWX | Vagrant | VMware | Ubuntu | containerd | Flannel
