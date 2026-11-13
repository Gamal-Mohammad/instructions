# DevOps Setup Guides & Lab Instructions

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![Istio](https://img.shields.io/badge/Istio-466BB0?logo=istio&logoColor=white)

> Step-by-step installation guides and lab files for Docker, Jenkins, Kubernetes, Nagios, Istio, Prometheus and Ansible.

## Overview

A collection of practical, copy-paste-ready guides used across the DevOps training track, plus sample manifests and config files for the labs.

## Tech Stack

- **Docker**
- **Jenkins**
- **Kubernetes**
- **Ansible**
- **Prometheus**
- **Istio**

## Guides

| Guide | Description |
|---|---|
| [`docker-setup-on-ubuntu`](docker-setup-on-ubuntu) | Install Docker Engine on Ubuntu |
| [`docker_setup_centos_redhat`](docker_setup_centos_redhat) | Install Docker on CentOS / RHEL |
| [`jenkins_setup_Ubuntu_CentOS.txt`](jenkins_setup_Ubuntu_CentOS.txt) | Install Jenkins on Ubuntu and CentOS |
| [`MiniKube Ubuntu_Debian_docker_driver`](MiniKube%20Ubuntu_Debian_docker_driver) | Minikube on Ubuntu/Debian (Docker driver) |
| [`MiniKube CentOS_Rocky docker driver`](MiniKube%20CentOS_Rocky%20docker%20driver) | Minikube on CentOS/Rocky (Docker driver) |
| [`MiniKube on CentOS KVM dirver`](MiniKube%20on%20CentOS%20KVM%20dirver) | Minikube on CentOS (KVM driver) |
| [`Nagios_Setup_on_RHEL_CentOS_Rocky`](Nagios_Setup_on_RHEL_CentOS_Rocky) | Nagios monitoring on RHEL/CentOS/Rocky |
| [`prom_docker_compose`](prom_docker_compose) | Prometheus + Node Exporter + Grafana with Docker Compose |
| [`istio-gateway`](istio-gateway) | Istio Gateway & VirtualService example |
| [`playbook1.yml`](playbook1.yml) | First Ansible playbook |
| [`Containerfile`](Containerfile) | Sample Containerfile (RHEL rsyslog image) |
| [`k8s/`](k8s/) | Kubernetes lab manifests: Pod, Deployment, Services (ClusterIP / NodePort / LoadBalancer), Ingress, PV & PVC |

## How to Use

Open a guide and run the commands in order on a fresh VM. The Kubernetes files in `k8s/` are stored as `.txt` — rename or copy them to `.yml` before applying:

```bash
cp k8s/pod.yml.txt pod.yml
kubectl apply -f pod.yml
```

## Repository Structure

```text
Containerfile
docker-setup-on-ubuntu
docker_setup_centos_redhat
index.html
istio-gateway
jenkins_setup_Ubuntu_CentOS.txt
k8s/deploy-httpd-lb.yml.txt
k8s/ingress.txt
k8s/pod.yml.txt
k8s/pv.yml.txt
k8s/pvc-pod.yml.txt
k8s/pvc.yml.txt
k8s/README.md
k8s/svc-loadbalance.yml.txt
k8s/svc-nodeport.yml.txt
k8s/svc.yml.txt
k8s/test-pod.yml.txt
MiniKube CentOS_Rocky docker driver
MiniKube on CentOS KVM dirver
MiniKube Ubuntu_Debian_docker_driver
Nagios_Setup_on_RHEL_CentOS_Rocky
playbook1.yml
prom_docker_compose
README.md
```

## Author

**Gamal Mohammad**

[![GitHub](https://img.shields.io/badge/GitHub-Gamal--Mohammad-181717?logo=github)](https://github.com/Gamal-Mohammad)
