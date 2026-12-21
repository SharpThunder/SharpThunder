<h1 align="center">Hi, I'm Sinan ⚡</h1>
<p align="center"><b>DevOps Engineer · Warsaw, Poland</b><br>
I build and run cloud infrastructure: Terraform, Kubernetes and CI/CD across AWS, Azure and GCP.</p>

<p align="center">
  <a href="https://sharpthunder.github.io"><img src="https://img.shields.io/badge/site-sharpthunder.github.io-0b7285?style=flat-square&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/sinan-b-%C3%B6zt%C3%BCrk-589b1279/"><img src="https://img.shields.io/badge/LinkedIn-connect-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://sharpthunder.github.io/blog/"><img src="https://img.shields.io/badge/blog-read-555?style=flat-square&logo=rss&logoColor=white" alt="Blog"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CKA-Certified_Kubernetes_Administrator-326ce5?style=flat-square&logo=kubernetes&logoColor=white" alt="CKA">
  <img src="https://img.shields.io/badge/AWS-Solutions_Architect_Associate-ff9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS SAA">
  <img src="https://img.shields.io/badge/HashiCorp-Terraform_Associate-7b42bc?style=flat-square&logo=terraform&logoColor=white" alt="Terraform Associate">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,azure,gcp,kubernetes,terraform,docker,githubactions,linux,bash,python,nginx,prometheus,grafana&perline=13" alt="Stack">
</p>

---

### 🛠️ What I work on

```yaml
now:
  role: DevOps Engineer, Ulula (EcoVadis)
  clouds: [AWS EU, AWS China, GCP]
  iac: Terraform, 25+ reusable modules across both AWS partitions
  ci_cd: Azure DevOps, Git Flow, zero-downtime releases, OIDC (no static keys)
  kubernetes: Helm chart PoC for moving from EC2 to Kubernetes
before:
  - PowerDev: EKS/Rancher with Terraform + eksctl, AWS -> Azure migration (10 TB Aurora PostgreSQL),
              solver scaled to 300 cores on AKS + Knative
  - Gözen Holding: on-prem VMware -> OpenNebula, Rancher/RKE, HAProxy, Zabbix across 300+ servers
building: homelab (k3s, Terraform, ArgoCD, Prometheus), in progress
```

### 📐 Projects

| Project | What it is |
|---|---|
| [**eks-platform-design**](https://github.com/SharpThunder/eks-platform-design) | EKS platform for a RealWorld app at millions of users: 3-AZ network, GitHub Actions on autoscaling runners, Prometheus + Loki, and what I'd change in 2026 |
| [**sharpthunder.github.io**](https://github.com/SharpThunder/sharpthunder.github.io) | My site and blog (Jekyll on GitHub Pages) |

### 🤝 Open source

When something breaks, I dig until I find the cause, then send it upstream so the next person doesn't hit it.

| Project | Link | What I did |
|---|---|---|
| rancher/fleet | [#1185](https://github.com/rancher/fleet/pull/1185) ![merged](https://img.shields.io/badge/-PR_merged-8250df?style=flat-square) | Disabling GitOps broke the Fleet controller. Traced it to the Helm template ([#1166](https://github.com/rancher/fleet/issues/1166)) and fixed it. |
| eksctl-io/eksctl | [#4047](https://github.com/eksctl-io/eksctl/pull/4047) ![merged](https://img.shields.io/badge/-PR_merged-8250df?style=flat-square) | Added a missing IAM permission to the EKS minimum-permissions docs ([#4046](https://github.com/eksctl-io/eksctl/issues/4046)). |
| zatosource/zato | [#962](https://github.com/zatosource/zato/pull/962) ![solved](https://img.shields.io/badge/-solved-2da44e?style=flat-square) | Server creation crashed on CLI-passed secrets (text vs bytes for Fernet). Reported it, found the cause and sent the fix; the maintainers implemented it upstream. The original report is no longer public. |
| terraform-aws-eks | [#1748](https://github.com/terraform-aws-modules/terraform-aws-eks/issues/1748) ![solved](https://img.shields.io/badge/-solved-2da44e?style=flat-square) | Load Balancer Controller webhook failed after the v18 upgrade. Posted the fix (open 9443 to nodes); 7 👍. |
| rancher/rancher | [#37940](https://github.com/rancher/rancher/issues/37940) ![solved](https://img.shields.io/badge/-solved-2da44e?style=flat-square) | EKS broke after an upgrade. Found the stale version in `clusters.management.cattle.io`; others used the same fix. |
| elastic/cloud-on-k8s | [#4835](https://github.com/elastic/cloud-on-k8s/issues/4835) ![solved](https://img.shields.io/badge/-solved-2da44e?style=flat-square) | APM showed only "Internal Server Error" in Stack Monitoring. Worked out the missing `monitoring` config with the maintainers. |
| kodekloud CKA course | [#178](https://github.com/kodekloudhub/certified-kubernetes-administrator-course/issues/178) ![solved](https://img.shields.io/badge/-solved-2da44e?style=flat-square) | kubeadm lab failed on paths with spaces. Found the unquoted paths and posted the fix. |
| getredash/redash | [#5526](https://github.com/getredash/redash/issues/5526) ![solved](https://img.shields.io/badge/-solved-2da44e?style=flat-square) | Forced HTTPS on a fresh install. Traced it to the `.dev` domain's built-in HSTS. |
| rancher/rancher | [#36465](https://github.com/rancher/rancher/issues/36465) ![reported](https://img.shields.io/badge/-reported-0969da?style=flat-square) | Rancher deleted EKS nodegroups on import. Confirmed as a bug and fixed in [#36128](https://github.com/rancher/rancher/issues/36128). |
| rancher/rancher | [#34690](https://github.com/rancher/rancher/issues/34690) ![reported](https://img.shields.io/badge/-reported-0969da?style=flat-square) | Autoscaled EKS node groups ignored zones and stranded EBS-backed pods. Asked for per-node-group subnets, which Rancher supports today. |

### 🔭 On my radar

I've starred **1,100+ repositories since 2016**. It's how I keep up with the ecosystem. A few I keep coming back to:

| Kubernetes | IaC & delivery | Observability | Security |
|---|---|---|---|
| [k3s](https://github.com/k3s-io/k3s) | [terragrunt](https://github.com/gruntwork-io/terragrunt) | [SigNoz](https://github.com/SigNoz/signoz) | [trivy](https://github.com/aquasecurity/trivy) |
| [k9s](https://github.com/derailed/k9s) | [OpenTofu](https://github.com/opentofu/manifesto) | [k6](https://github.com/grafana/k6) | [prowler](https://github.com/prowler-cloud/prowler) |
| [cilium](https://github.com/cilium/cilium) | [infracost](https://github.com/infracost/infracost) | [OpenObserve](https://github.com/openobserve/openobserve) | [semgrep](https://github.com/semgrep/semgrep) |
| [talos](https://github.com/siderolabs/talos) | [argo-cd](https://github.com/argoproj/argo-cd) | [uptime-kuma](https://github.com/louislam/uptime-kuma) | [wazuh](https://github.com/wazuh/wazuh) |
| [vcluster](https://github.com/loft-sh/vcluster) | [renovate](https://github.com/renovatebot/renovate) | [osquery](https://github.com/osquery/osquery) | [sealed-secrets](https://github.com/bitnami/sealed-secrets) |
| [Reloader](https://github.com/stakater/Reloader) | [act](https://github.com/nektos/act) | [below](https://github.com/facebookincubator/below) | [How-To-Secure-A-Linux-Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) |

#### 📊 What my stars say

<!-- STATS:START -->
```text
1,168 repos starred since 2016

Kubernetes             ████████████████████████ 301
Security               ███████████████          184
Containers             ██████████               127
Cloud (AWS/Azure/GCP)  █████████                111
Observability          ███████                  82
IaC                    █████                    62
CI/CD & GitOps         █████                    61
Self-hosted & homelab  ██                       27
```
<!-- STATS:END -->

#### ⭐ Recently starred

<!-- STARRED:START -->
| Repo | What it is | ⭐ |
|---|---|---|
| [DevOps-Directive/kube-starter-kit](https://github.com/DevOps-Directive/kube-starter-kit) |  | 39 |
| [ricsanfre/pi-cluster](https://github.com/ricsanfre/pi-cluster) | Pi Kubernetes Cluster. Homelab kubernetes cluster automated with Ansible, Terraform and... | 597 |
| [lasharor/cleanyourtv-WebOS](https://github.com/lasharor/cleanyourtv-WebOS) | A clean home screen for rooted LG webOS TVs, with an optional debloat of LG's ads and t... | 630 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI... | 65,442 |
| [morluto/rea](https://github.com/morluto/rea) | Reverse engineer anything, Reimagine everything. RE anything from app behavior down to... | 506,370 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid,... | 83,354 |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | Point Claude at any game. Skills, tools and the fal MCP that let Claude Code mod almost... | 10,273 |
| [openriti-platform/openriti](https://github.com/openriti-platform/openriti) | OpenRiti (formerly OpenChoreo) is an internal developer platform for Kubernetes | 2,065 |
<!-- STARRED:END -->

<sub>This list updates itself weekly via a <a href=".github/workflows/starred.yml">GitHub Actions workflow</a>.</sub>

---

<p align="center"><sub>Off-call: bicycles, travel, games and a homelab that is never finished.</sub></p>
