# Kanzal Qalandri

**DevOps / Platform Engineer** · CNCF Kubestronaut (CKA, CKAD, CKS, KCNA, KCSA)

[kanzal.com](https://kanzal.com) · [LinkedIn](https://www.linkedin.com/in/kanzalqalandri/) · [Email](mailto:kanzalqalandri@gmail.com)

I'm a DevOps engineer at [PufferSoft](https://www.puffersoft.com/), where I build and run the Kubernetes platform behind [Apporto](https://www.apporto.com/), a browser-based virtual desktop and computer lab service. My work spans GitOps delivery, multi-cloud cluster operations, secrets management, stateful services on Kubernetes, and observability.

## Certifications

<table>
  <tr>
    <td align="center" width="16%">
      <a href="https://www.credly.com/badges/f05b5438-7c4b-4580-a2b7-21849f0ef97c"><img src="./certs/kubestronaut.png" alt="CNCF Kubestronaut" width="110"></a><br>
      <sub><b>Kubestronaut</b></sub>
    </td>
    <td align="center" width="16%">
      <a href="https://ti-user-certificates.s3.amazonaws.com/e0df7fbf-a057-42af-8a1f-590912be5460/86d40434-8c77-487f-8fa6-3b3527b67329-kanzal-muhammad-ali-qalandri-09940990-c157-4efd-8108-1d292ac21218-certificate.pdf"><img src="./certs/cka.png" alt="Certified Kubernetes Administrator (CKA)" width="110"></a><br>
      <sub><b>CKA</b></sub>
    </td>
    <td align="center" width="16%">
      <a href="https://ti-user-certificates.s3.amazonaws.com/e0df7fbf-a057-42af-8a1f-590912be5460/86d40434-8c77-487f-8fa6-3b3527b67329-kanzal-muhammad-ali-qalandri-25748271-c3fa-4df8-aff3-3e7d30c007d6-certificate.pdf"><img src="./certs/ckad.png" alt="Certified Kubernetes Application Developer (CKAD)" width="110"></a><br>
      <sub><b>CKAD</b></sub>
    </td>
    <td align="center" width="16%">
      <a href="https://ti-user-certificates.s3.amazonaws.com/e0df7fbf-a057-42af-8a1f-590912be5460/86d40434-8c77-487f-8fa6-3b3527b67329-kanzal-muhammad-ali-qalandri-dba76565-bc4a-45a2-bdf8-3bf7db5a263e-certificate.pdf"><img src="./certs/cks.png" alt="Certified Kubernetes Security Specialist (CKS)" width="110"></a><br>
      <sub><b>CKS</b></sub>
    </td>
    <td align="center" width="16%">
      <a href="https://ti-user-certificates.s3.amazonaws.com/e0df7fbf-a057-42af-8a1f-590912be5460/86d40434-8c77-487f-8fa6-3b3527b67329-kanzal-muhammad-ali-qalandri-e4eb7564-bb3b-49e3-b025-23a8886c9101-certificate.pdf"><img src="./certs/kcna.png" alt="Kubernetes and Cloud Native Associate (KCNA)" width="110"></a><br>
      <sub><b>KCNA</b></sub>
    </td>
    <td align="center" width="16%">
      <a href="https://ti-user-certificates.s3.amazonaws.com/e0df7fbf-a057-42af-8a1f-590912be5460/86d40434-8c77-487f-8fa6-3b3527b67329-kanzal-muhammad-ali-qalandri-8ef00dee-9b91-4ba8-98d3-b91642353b66-certificate.pdf"><img src="./certs/kcsa.png" alt="Kubernetes and Cloud Native Security Associate (KCSA)" width="110"></a><br>
      <sub><b>KCSA</b></sub>
    </td>
  </tr>
</table>

## What I work on

- Operate a fleet of 30+ RKE2 clusters managed through Rancher across AWS and Azure, reconciled by six regional Argo CD hubs.
- Designed and drove the move from a single GitOps monorepo with a custom renderer to a tiered, data-driven platform: 130+ cluster add-ons placed by fleet, role, cloud and cluster tiers with ring-based version promotion, and tenant stacks delivered from separate config repos.
- Centralised secrets in OpenBao with External Secrets Operator, namespace-scoped policies, and GitHub OIDC for CI secret seeding.
- Run self-hosted GitHub Actions runners on Kubernetes (ARC) and migrate pipelines from Drone CI to GitHub Actions.
- Run stateful workloads on Kubernetes: PostgreSQL (CloudNativePG, Crunchy PGO), Percona XtraDB, Strimzi Kafka (ZooKeeper to KRaft), Dragonfly, MinIO and Keycloak.
- Build observability on OpenTelemetry, VictoriaMetrics, Grafana, Tempo and Graylog, and handle incident response and RCAs.

## Tech stack

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" title="Kubernetes" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rancher/rancher-original.svg" alt="Rancher" title="Rancher" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/helm/helm-original.svg" alt="Helm" title="Helm" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/argocd/argocd-original.svg" alt="Argo CD" title="Argo CD" width="40" height="40">
  <img src="https://cdn.simpleicons.org/flux" alt="Flux" title="Flux" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" title="GitHub Actions" width="40" height="40">
  <img src="https://cdn.simpleicons.org/drone" alt="Drone CI" title="Drone CI" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" alt="Terraform" title="Terraform" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original.svg" alt="AWS" title="AWS" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" alt="Azure" title="Azure" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cloudflare/cloudflare-original.svg" alt="Cloudflare" title="Cloudflare" width="40" height="40">
  <img src="https://cdn.simpleicons.org/openbao" alt="OpenBao" title="OpenBao" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vault/vault-original.svg" alt="Vault" title="Vault" width="40" height="40">
  <img src="https://cdn.simpleicons.org/keycloak" alt="Keycloak" title="Keycloak" width="40" height="40">
  <img src="https://cdn.simpleicons.org/cilium" alt="Cilium" title="Cilium" width="40" height="40">
  <img src="https://cdn.simpleicons.org/envoyproxy" alt="Envoy" title="Envoy" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachekafka/apachekafka-original.svg" alt="Kafka" title="Kafka" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" alt="Redis" title="Redis" width="40" height="40">
  <img src="https://cdn.simpleicons.org/minio" alt="MinIO" title="MinIO" width="40" height="40">
  <img src="https://cdn.simpleicons.org/opensearch" alt="OpenSearch" title="OpenSearch" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opentelemetry/opentelemetry-original.svg" alt="OpenTelemetry" title="OpenTelemetry" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/prometheus/prometheus-original.svg" alt="Prometheus" title="Prometheus" width="40" height="40">
  <img src="https://cdn.simpleicons.org/victoriametrics" alt="VictoriaMetrics" title="VictoriaMetrics" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" alt="Grafana" title="Grafana" width="40" height="40">
  <img src="https://cdn.simpleicons.org/graylog" alt="Graylog" title="Graylog" width="40" height="40">
  <img src="https://cdn.simpleicons.org/pagerduty" alt="PagerDuty" title="PagerDuty" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" alt="Go" title="Go" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" alt="Bash" title="Bash" width="40" height="40">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" title="Python" width="40" height="40">
</p>

| Area | Tools |
|---|---|
| Cloud & clusters | AWS, Azure, Kubernetes, RKE2, Rancher, Helm, Kustomize, Crossplane, KEDA, Cluster Autoscaler |
| GitOps & CI/CD | Argo CD, Flux, GitHub Actions (ARC), Drone CI, Terraform, Atlantis, AWX |
| Security & identity | OpenBao / Vault, External Secrets Operator, cert-manager, Kyverno, Keycloak |
| Networking | Envoy Gateway, Gateway API, ingress-nginx, Cilium, Cloudflare |
| Data | PostgreSQL (CloudNativePG, PGO), Percona XtraDB, Kafka (Strimzi), Dragonfly / Redis, MinIO, OpenSearch |
| Observability | OpenTelemetry, Prometheus, VictoriaMetrics, Grafana, Loki, Tempo, Graylog, PagerDuty |
| Languages | Go, Bash, Python |

## Projects

| Project | Description |
|---|---|
| [gitops](https://github.com/kanzalqalandri/gitops) | Low-templating Argo CD app-of-apps layout for managing several Kubernetes clusters from one repo. |
| [system-setup](https://github.com/kanzalqalandri/system-setup) | Idempotent provisioning of a Linux workstation with DevOps tooling. |

## Writing

- [Deploy Argo CD using Helm with SSL and Ingress](https://kanzal.com/blog/argocd-gitops-deployment/)
- [Deploy Kubernetes with kubeadm 1.30 and Calico on Ubuntu 22.04](https://kanzal.com/blog/kubernetes-with-kubeadm-and-calico/)
- [More on kanzal.com/blog](https://kanzal.com/blog/)
