## Overview

This project demonstrates a multi-node Kubernetes cluster built using kubeadm and Calico CNI networking.

The project focuses on:

- Kubernetes architecture
- Pod networking
- Service routing
- NodePort exposure
- Deployment management
- Traffic distribution
- Horizontal scaling
- Troubleshooting workflows

The cluster was configured and validated in a real multi-node environment using declarative Kubernetes manifests.

---

# Project Goals

The purpose of this project is to demonstrate practical Kubernetes infrastructure operations including:

- Multi-node cluster setup
- Workload deployment
- Service discovery
- Internal cluster networking
- External traffic exposure
- Cross-node Pod communication
- Deployment scaling
- Kubernetes troubleshooting

---

# Cluster Architecture

Cluster Configuration:

| Component | Details |
|---|---|
| Kubernetes Setup | kubeadm |
| Container Runtime | containerd |
| Networking | Calico CNI |
| Control Plane Nodes | 1 |
| Worker Nodes | 2 |
| Service Exposure | NodePort |
| Workload Type | NGINX |

---

# Project Structure

```text
multi-node-kubernetes-cluster-showcase/
│
├── README.md
│
├── architecture/
│   ├── cluster-architecture.md
│   ├── networking-flow.md
│   └── traffic-routing.md
│
├── manifests/
│   ├── pod/
│   ├── service/
│   ├── deployment/
│   └── scaling/
│
├── troubleshooting/
│   ├── service-selector-issue.md
│   ├── pod-label-mismatch.md
│   └── nodeport-debugging.md
│
├── diagrams/
│   ├── service-routing.png
│   └── cluster-network.png
│
└── screenshots/
    ├── deployment-running.png
    ├── service-endpoints.png
    ├── nodeport-browser.png
    └── scaling-proof.png