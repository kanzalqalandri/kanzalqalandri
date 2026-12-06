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

<table>
  <tr>
    <td><b>Kubernetes and GitOps</b></td>
    <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" title="Kubernetes" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rancher/rancher-original.svg" alt="Rancher" title="Rancher" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/helm/helm-original.svg" alt="Helm" title="Helm" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/argocd/argocd-original.svg" alt="Argo CD" title="Argo CD" width="64" height="64"> <img src="https://cdn.simpleicons.org/flux" alt="Flux" title="Flux" width="64" height="64"> <img src="./icons/kyverno.svg" alt="Kyverno" title="Kyverno" width="64" height="64">  <img src="./icons/keda.svg" alt="KEDA" title="KEDA" width="64" height="64"> <img src="./icons/velero.svg" alt="Velero" title="Velero" width="64" height="64"> <img src="./icons/crossplane.svg" alt="Crossplane" title="Crossplane" width="64" height="64"></td>
  </tr>
  <tr>
    <td><b>CI/CD and automation</b></td>
    <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" title="GitHub Actions" width="64" height="64"> <img src="https://cdn.simpleicons.org/drone" alt="Drone CI" title="Drone CI" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" alt="Terraform" title="Terraform" width="64" height="64"> <img src="./icons/terragrunt.svg" alt="Terragrunt" title="Terragrunt" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ansible/ansible-original.svg" alt="Ansible" title="Ansible" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/harbor/harbor-original.svg" alt="Harbor" title="Harbor" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sonarqube/sonarqube-original.svg" alt="SonarQube" title="SonarQube" width="64" height="64"></td>
  </tr>
  <tr>
    <td><b>Cloud and networking</b></td>
    <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original.svg" alt="AWS" title="AWS" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" alt="Azure" title="Azure" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cloudflare/cloudflare-original.svg" alt="Cloudflare" title="Cloudflare" width="64" height="64"> <img src="https://cdn.simpleicons.org/cilium" alt="Cilium" title="Cilium" width="64" height="64"> <img src="https://cdn.simpleicons.org/envoyproxy" alt="Envoy" title="Envoy" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" alt="NGINX" title="NGINX" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/haproxy/haproxy-original.svg" alt="HAProxy" title="HAProxy" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/netbox/netbox-original.svg" alt="NetBox" title="NetBox" width="64" height="64"></td>
  </tr>
  <tr>
    <td><b>Secrets and identity</b></td>
    <td><img src="https://cdn.simpleicons.org/openbao" alt="OpenBao" title="OpenBao" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vault/vault-original.svg" alt="Vault" title="Vault" width="64" height="64"> <img src="./icons/external-secrets.svg" alt="External Secrets" title="External Secrets" width="64" height="64"> <img src="./icons/cert-manager.svg" alt="cert-manager" title="cert-manager" width="64" height="64"> <img src="https://cdn.simpleicons.org/keycloak" alt="Keycloak" title="Keycloak" width="64" height="64"> <picture><source media="(prefers-color-scheme: dark)" srcset="./icons/hoop-white.svg"><img src="./icons/hoop-black.svg" alt="Hoop.dev" title="Hoop.dev" width="64" height="64"></picture></td>
  </tr>
  <tr>
    <td><b>Data and messaging</b></td>
    <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="64" height="64"> <img src="./icons/cloudnativepg.svg" alt="CloudNativePG" title="CloudNativePG" width="64" height="64"> <img src="./icons/crunchy-pgo.png" alt="Crunchy PGO" title="Crunchy PGO" width="64" height="64"> <img src="./icons/stackgres.png" alt="StackGres" title="StackGres" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" alt="MySQL" title="MySQL" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachekafka/apachekafka-original.svg" alt="Kafka" title="Kafka" width="64" height="64"> <img src="./icons/strimzi.svg" alt="Strimzi" title="Strimzi" width="64" height="64"> <img src="./icons/kafka-ui.svg" alt="Kafka UI" title="Kafka UI" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" alt="Redis" title="Redis" width="64" height="64"> <img src="./icons/dragonfly.svg" alt="Dragonfly" title="Dragonfly" width="64" height="64"> <img src="https://cdn.simpleicons.org/minio" alt="MinIO" title="MinIO" width="64" height="64"> <img src="https://cdn.simpleicons.org/opensearch" alt="OpenSearch" title="OpenSearch" width="64" height="64"></td>
  </tr>
  <tr>
    <td><b>Observability</b></td>
    <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opentelemetry/opentelemetry-original.svg" alt="OpenTelemetry" title="OpenTelemetry" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/prometheus/prometheus-original.svg" alt="Prometheus" title="Prometheus" width="64" height="64"> <img src="https://cdn.simpleicons.org/victoriametrics" alt="VictoriaMetrics" title="VictoriaMetrics" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" alt="Grafana" title="Grafana" width="64" height="64"> <img src="./icons/tempo.png" alt="Grafana Tempo" title="Grafana Tempo" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/elasticsearch/elasticsearch-original.svg" alt="Elasticsearch" title="Elasticsearch" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kibana/kibana-original.svg" alt="Kibana" title="Kibana" width="64" height="64"> <img src="https://cdn.simpleicons.org/graylog" alt="Graylog" title="Graylog" width="64" height="64"> <img src="https://cdn.simpleicons.org/pagerduty" alt="PagerDuty" title="PagerDuty" width="64" height="64"></td>
  </tr>
  <tr>
    <td><b>Apps, OS and languages</b></td>
    <td><img src="https://cdn.simpleicons.org/apacheguacamole" alt="Apache Guacamole" title="Apache Guacamole" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/drupal/drupal-original.svg" alt="Drupal" title="Drupal" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" title="Linux" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" alt="Docker" title="Docker" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" alt="Go" title="Go" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" alt="Bash" title="Bash" width="64" height="64"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" title="Python" width="64" height="64"></td>
  </tr>
</table>

| Area | Tools |
|---|---|
| Cloud & clusters | AWS, Azure, Kubernetes, RKE2, Rancher (backup, monitoring), Helm, Kustomize, Crossplane, KEDA, Cluster Autoscaler, Descheduler, Velero, ScaleOps, Kubecost, Docker |
| GitOps & CI/CD | Argo CD, Flux, GitHub Actions (ARC), Drone CI, Terraform, Terragrunt, Atlantis, Ansible / AWX, Harbor, SonarQube |
| Security & identity | OpenBao / Vault, External Secrets Operator, cert-manager, Kyverno, Keycloak, Hoop.dev |
| Networking | Envoy Gateway, Gateway API, ingress-nginx, HAProxy, Cilium, Cloudflare, NetBox, phpIPAM |
| Data | PostgreSQL (CloudNativePG, Crunchy PGO, StackGres), MySQL (Percona XtraDB), Kafka (Strimzi, Kafka UI), Dragonfly / Redis, MinIO, OpenSearch |
| Observability | OpenTelemetry, Prometheus, kube-state-metrics, VictoriaMetrics, vmalert, Grafana, Loki, Grafana Tempo, Elastic stack (ECK, Elasticsearch, Kibana, APM, ElastAlert), Kube Logging operator, Graylog, PagerDuty |
| Applications | Apache Guacamole, Drupal, Frappe HR |
| Languages | Go, Bash, Python |

## Projects

| Project | Description |
|---|---|
| [gitops](https://github.com/kanzalqalandri/gitops) | Low-templating Argo CD app-of-apps layout for managing several Kubernetes clusters from one repo. |
| [system-setup](https://github.com/kanzalqalandri/system-setup) | Idempotent provisioning of a Linux workstation with DevOps tooling. |

## Open source contributions

| Project | Contribution | Status |
|---|---|---|
| [OpenSearch Kubernetes Operator](https://github.com/opensearch-project/opensearch-k8s-operator) | [Add missing `caSecret` in the Helm template](https://github.com/opensearch-project/opensearch-k8s-operator/pull/903) | Merged |
| [OpenSearch Kubernetes Operator](https://github.com/opensearch-project/opensearch-k8s-operator) | [Add missing `snapshotRepositories` option to the Helm chart](https://github.com/opensearch-project/opensearch-k8s-operator/pull/826) | Merged |
| [OpenMausBot](https://github.com/milind-soni/OpenMausBot) | [Linux: show the Open/Quit tray icon](https://github.com/milind-soni/OpenMausBot/pull/7008) | Merged |
| [CloudNativePG charts](https://github.com/cloudnative-pg/charts) | [Render custom `externalClusters` in standalone mode](https://github.com/cloudnative-pg/charts/pull/832) (fixes [#831](https://github.com/cloudnative-pg/charts/issues/831)) | Open |
| [flutter_distributor](https://github.com/GopeedLab/flutter_distributor) | [Map pre-release versions to an RPM-compatible `Version`](https://github.com/GopeedLab/flutter_distributor/pull/1) | Open |

Feature requests and bug reports I filed upstream:
[Rancher: configurable OS disk host caching on the Azure node driver](https://github.com/rancher/rancher/issues/58322),
[Rancher: Elastic IP from a BYOIP / IPAM pool on the amazonec2 node driver](https://github.com/rancher/rancher/issues/55827),
[rancher2 Terraform provider: public IPv4 from a BYOIP / IPAM pool](https://github.com/rancher/terraform-provider-rancher2/issues/2308).

## Writing

- [Deploy Argo CD using Helm with SSL and Ingress](https://kanzal.com/blog/argocd-gitops-deployment/)
- [Deploy Kubernetes with kubeadm 1.30 and Calico on Ubuntu 22.04](https://kanzal.com/blog/kubernetes-with-kubeadm-and-calico/)
- [More on kanzal.com/blog](https://kanzal.com/blog/)
