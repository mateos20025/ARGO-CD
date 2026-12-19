# ARGO-CD — Despliegue GitOps con Argo CD y Kubernetes

Despliegue de una aplicación web en Kubernetes (Azure AKS) usando Argo CD, con este repositorio como fuente de verdad.

| Archivo | Contenido |
|---|---|
| `k8s/deployment.yml` | Deployment `web-app`, 2 réplicas, requests/limits de CPU y memoria, puerto 80 |
| `k8s/service.yml` | Service `NodePort` (80 → 80, nodePort 30080) |
| `k8s/hpa.yml` | HPA: mínimo 2, máximo 5 réplicas, CPU objetivo 50 % |
| `argocd/application.yml` | Aplicación de Argo CD con Automated Sync (prune + selfHeal), ruta `k8s` |

Autor: Mateo Sotomayor — UDLA
