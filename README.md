🩺 Kubernetes Health Probes Lab

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Level](https://img.shields.io/badge/Difficulty-CKA%20Level-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

A comprehensive, hands-on lab designed to master pod lifecycle management in Kubernetes. This repository provides practical scenarios for configuring and debugging **Liveness**, **Readiness**, and **Startup** probes to build highly resilient workloads.

## 📖 Overview

In production environments, Kubernetes needs to know the exact state of your applications to route traffic effectively and recover from failures. This lab covers three primary probe mechanisms:

* **Liveness Probes:** Detect and recover from application deadlocks by restarting containers.
* **Readiness Probes:** Ensure traffic is only routed to pods that are fully ready to process requests.
* **Startup Probes:** Protect slow-starting legacy applications from being prematurely terminated.

## 📂 Repository Structure

The manifests in this repository are broken down into four progressive scenarios:

| Task | File | Description | Method |
| :--- | :--- | :--- | :--- |
| **1** | `liveness-http.yaml` | Basic liveness check triggering a restart on failure. | HTTP GET |
| **2** | `liveness-exec.yaml` | Custom shell command monitoring file existence. | Exec |
| **3** | `ready-demo.yaml` | Deployment dynamically removing unhealthy pods from endpoints. | HTTP GET |
| **4** | `slow-app.yaml` | Using a startup probe to delay liveness checks for 5 minutes. | HTTP GET |
| **5** | `production-app.yaml`| A production-grade pod combining all three probes. | HTTP GET |

## 🚀 Getting Started

### Prerequisites
* A running Kubernetes cluster (Minikube, kind, or a managed service like GKE/EKS/AKS).
* `kubectl` installed and configured to communicate with your cluster.

### Execution

Clone this repository and navigate into the directory:

```bash
git clone [https://github.com/yourusername/k8s-health-probes-lab.git](https://github.com/yourusername/k8s-health-probes-lab.git)
cd k8s-health-probes-lab
You can apply any of the scenarios independently. For example, to test the production-grade pod combining all three probes:

Bash
# Apply the manifest
kubectl apply -f production-app.yaml

# Verify the probes are configured in the pod spec
kubectl describe pod production-app | grep -E 'Liveness|Readiness|Startup' -A8

# Watch the pod lifecycle events
kubectl get pod production-app -w
🧠 Key Formulas & Concepts
When configuring your probes, timing is everything. Keep this formula in mind to calculate the exact time it takes for Kubernetes to take action upon a failure:

Time to Action = initialDelaySeconds + (failureThreshold × periodSeconds)

Probe Ordering in Production:

Startup Probe: Executes first and exclusively.

Liveness & Readiness Probes: Execute concurrently only after the startup probe succeeds.

