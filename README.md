# ☸️ Kubernetes Labs — CKA Preparation

> Hands-on Kubernetes labs, aligned with the **Certified Kubernetes Administrator (CKA)** exam curriculum.
> Everything here runs on a real cluster (kubeadm + minikube), not just theory.

![Kubernetes](https://img.shields.io/badge/Kubernetes-CKA%20Prep-326CE5?logo=kubernetes&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## Why This Repo Exists

The CKA is a **performance-based** exam — you pass it with your fingers, not your memory. This repo is my lab notebook: every exercise includes the task, my solution manifests, and the `kubectl` commands I used, so I can rebuild any scenario from scratch.

## 📁 Repository Structure

```
kubernetes-labs/
├── 00-cluster-setup/        # kubeadm install, minikube, kubeconfig
├── 01-workloads/            # Pods, Deployments, ReplicaSets, Jobs, DaemonSets
├── 02-scheduling/           # Labels, selectors, taints/tolerations, affinity
├── 03-services-networking/  # ClusterIP, NodePort, Ingress, NetworkPolicies, DNS
├── 04-storage/              # PV, PVC, StorageClasses, volume modes
├── 05-configuration/        # ConfigMaps, Secrets, resource limits
├── 06-security/             # RBAC, ServiceAccounts, SecurityContexts
├── 07-cluster-maintenance/  # Upgrades, drain/cordon, etcd backup & restore
├── 08-troubleshooting/      # Broken clusters and how I fixed them
└── cheatsheets/             # Fast kubectl reference for exam speed
```

Each lab folder contains:
- `task.md` — the scenario, written like an exam question
- `solution/` — YAML manifests
- `walkthrough.md` — commands + explanation of *why*

## 🗺️ CKA Domains Covered (2025 curriculum weights)

| Domain | Weight | Labs |
|---|---|---|
| Troubleshooting | 30% | `08-troubleshooting/` |
| Cluster Architecture, Installation & Configuration | 25% | `00`, `06`, `07` |
| Services & Networking | 20% | `03` |
| Workloads & Scheduling | 15% | `01`, `02`, `05` |
| Storage | 10% | `04` |

## ⚡ Speed Cheatsheet (exam essentials)

```bash
# Set up fast aliases (allowed in exam via .bashrc)
alias k=kubectl
export do="--dry-run=client -o yaml"

# Generate a deployment manifest without writing YAML by hand
k create deploy web --image=nginx --replicas=3 $do > deploy.yaml

# Expose it
k expose deploy web --port=80 --type=NodePort

# Debug fast
k get pods -A -o wide
k describe pod <name> | tail -20
k logs <pod> -c <container> --previous

# etcd backup (memorize this)
ETCDCTL_API=3 etcdctl snapshot save /opt/backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

## 🎯 Progress Tracker

- [x] Cluster setup with kubeadm (1 control plane + 1 worker)
- [ ] Workloads & scheduling labs
- [ ] Networking & Ingress labs
- [ ] Storage labs
- [ ] RBAC & security labs
- [ ] Full etcd backup/restore drill
- [ ] 3 timed mock exams (killer.sh)

## 📚 Resources

- Official docs: kubernetes.io/docs (the only reference allowed in the exam)
- KodeKloud CKA course + labs
- killer.sh mock exams

---

**Part of my DevOps roadmap:** [`linux-fundamentals`](https://github.com/ijlalpk/linux-fundamentals) → **`kubernetes-labs`** → [`terraform-aws-basics`](https://github.com/ijlalpk/terraform-aws-basics) → [`100-days-of-devops`](https://github.com/ijlalpk/100-days-of-devops)

*Maintained by [Ijlal (@ijlalpk)](https://github.com/ijlalpk)*
