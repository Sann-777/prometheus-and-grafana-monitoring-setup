# Prometheus & Grafana Kubernetes Monitoring Setup

> **Disclaimer:**  
> This project is **not my original work**. It has been set up for **learning purposes only** — specifically to understand how Prometheus can act as a data source for Grafana to visualize Kubernetes metrics.

## 📌 Overview

This setup demonstrates a full **Kubernetes monitoring stack** where:

1. **Prometheus** collects metrics from all Kubernetes nodes and components using the **kubelet** and exporters.
2. **kube-state-metrics** is deployed to provide additional cluster state information (e.g., deployments, pods, services).
3. **Grafana** connects to Prometheus as a **data source** to visualize metrics through customizable dashboards.

The goal is to see **how raw metrics from Prometheus become visual, real-time graphs in Grafana**.

## 🏗 Components

- **Prometheus** → Scrapes metrics from Kubernetes nodes, pods, and system components.
- **kube-state-metrics** → Exposes detailed Kubernetes object state metrics for Prometheus to consume.
- **Grafana** → Creates interactive dashboards using Prometheus as a data source.
- **Helm** → Used to deploy Prometheus, kube-state-metrics, and Grafana easily.

## ⚙️ Deployment Steps

> **Note:** Make sure your Kubernetes cluster is running and `kubectl` is configured.

1. **Add Helm Repositories**
   ```bash
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo update```

2. **Install kube-state-metrics**
    ```bash
    helm install kube-state-metrics prometheus-community/kube-state-metrics
    ```

3. **Install Prometheus**
    ```bash
    helm install prometheus prometheus-community/prometheus
    ```

4. **Install Grafana**
    ```bash
    helm repo add grafana https://grafana.github.io/helm-charts
    helm install grafana grafana/grafana
    ```

5. **Access Grafana**
    > *Get the Grafana admin password:*
        ```bash
        kubectl get secret grafana -o jsonpath="{.data.admin-password}" | base64 --decode
        ```

    > *Port forward to access locally:*
        ```bash
        kubectl port-forward svc/grafana 3000:80
        ```

6. **Add Prometheus Data Source in Grafana**

**RESULT**
*Once configured:*
    > *Prometheus scrapes data from Kubernetes nodes and components.*
    > *kube-state-metrics enriches data with cluster object states.*
    > *Grafana uses Prometheus as a data source to create real-time visual dashboards.*

**LICENSE**
*This repo is for educational purposes only. Original source credits go to the respective authors.*


