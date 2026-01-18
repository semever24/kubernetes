# Kubernetes Probes & Blackbox Exporter Monitoring

This repository demonstrates a complete Kubernetes health-check and monitoring setup using native Kubernetes probes and Prometheus Blackbox Exporter.

## 🚀 Overview
The project focuses on improving application reliability, availability, and observability by:
- Using Kubernetes Liveness, Readiness, and Startup probes
- Monitoring application endpoints externally using Blackbox Exporter
- Visualizing probe health and uptime in Grafana
- Managing deployments using GitOps with Argo CD

## 🔍 Kubernetes Probes
### Liveness Probe
Automatically restarts unhealthy containers.

### Readiness Probe
Controls traffic flow to pods based on application readiness.

### Startup Probe
Handles slow-starting applications safely.

## 🌐 Blackbox Exporter
Blackbox Exporter performs synthetic monitoring of endpoints from outside the cluster.

### Supported Checks
- HTTP / HTTPS
- TCP
- DNS
- ICMP

### Use Cases
- API uptime monitoring
- Ingress and Load Balancer validation
- End-to-end availability checks

## 🛠 Tech Stack
- Kubernetes (AWS EKS)
- Prometheus
- Grafana
- Blackbox Exporter
- Argo CD

## 📊 Dashboards & Alerts
- HTTP probe success rate
- Latency and response time
- Endpoint availability
- Alerting via Prometheus Alertmanager (optional)

## ✅ Key Outcomes
- Self-healing Kubernetes workloads
- Zero-downtime deployments
- Improved observability and faster incident detection
- Production-ready monitoring architecture
