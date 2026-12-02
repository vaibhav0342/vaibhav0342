<div align="center">

# `vaibhav@devsecops-eks:~$` **Vaibhav Upare**
### **DevSecOps & Cloud Engineer • Kubernetes (AWS EKS) • Automated CI/CD**

**[LinkedIn](https://linkedin.com)** `|` **[Hashnode](https://hashnode.dev)** `|` **[Email](mailto:vaibhavupare757@gmail.com)**

</div>

> [!IMPORTANT]
> **PIPELINE STATUS: `HEALTHY`** — Architecting shift-left DevSecOps pipelines, hardened Docker containers, Infrastructure-as-Code security scanning, and production **AWS EKS** clusters.

---

### 🛡️ End-to-End Jenkins DevSecOps & AWS EKS Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#0f172a', 'primaryTextColor': '#f8fafc', 'primaryBorderColor': '#38bdf8', 'lineColor': '#38bdf8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a'}}}%%
flowchart LR
    subgraph Source["1️⃣ Source & CI"]
        Git["🔀 Git / GitHub"] --> Jenkins["⚙️ Jenkins Pipeline"]
    end

    subgraph ShiftLeft["2️⃣ Shift-Left Security & Build"]
        Jenkins --> Sonar["🔍 SonarQube\n(SAST & Code Quality)"]
        Sonar --> Checkov["🛡️ Checkov\n(IaC Security Scan)"]
        Checkov --> Build["📦 App Build\n(Maven / Node / Py)"]
        Build --> Nexus["🗄️ Sonatype Nexus\n(Artifact Repository)"]
    end

    subgraph ContainerSec["3️⃣ Container & Registry"]
        Nexus --> Docker["🐳 Docker Build\n(Multi-Stage Image)"]
        Docker --> Trivy["🔒 Trivy Scan\n(CVE Vulnerability Gate)"]
        Trivy --> Registry["☁️ AWS ECR / DockerHub"]
    end

    subgraph ProdEKS["4️⃣ Production AWS EKS & Telemetry"]
        Registry --> EKS["☸️ AWS EKS\n(Kubernetes Cluster)"]
        EKS --> Mon["📊 Prometheus & Grafana"]
    end
```

---

### 🗂️ Interactive DevSecOps & Cloud Runbooks

<details>
<summary><b>⚙️ 1. Jenkins CI/CD & DevSecOps Security Gates (Click to expand)</b></summary>
<br/>

* **CI/CD Orchestration:** `Jenkins` (Declarative & Scripted Pipelines, Shared Libraries, Webhooks, RBAC)
* **Static Code & Quality Gate:** `SonarQube` (SAST vulnerability analysis, code smells, coverage gates)
* **IaC Policy & Misconfiguration Scan:** `Checkov` (Terraform, Dockerfile, and Kubernetes manifest compliance)
* **Artifact & Binary Management:** `Sonatype Nexus` (Maven, npm, Docker hosted/proxy repositories)
* **Container Vulnerability Scanning:** `Trivy` (OS package & dependency CVE scanning before registry push)
</details>

<details>
<summary><b>☸️ 2. Docker, Kubernetes & AWS EKS Production Stack (Click to expand)</b></summary>
<br/>

* **AWS Cloud & EKS:** `AWS EKS` (Managed Node Groups, IRSA, ALB Ingress Controller, VPC, IAM, ECR, S3)
* **Kubernetes Operations:** `Deployments`, `StatefulSets`, `Helm`, `ConfigMaps/Secrets`, `HPA` Autoscaling, Network Policies
* **Containerization:** `Docker` (Multi-stage builds, Distroless/Alpine hardening, non-root runtime security)
* **Infrastructure as Code:** `Terraform` (Modular AWS EKS & VPC provisioning with S3 + DynamoDB state locking)
</details>

<details>
<summary><b>📊 3. Observability, Scripting & Databases (Click to expand)</b></summary>
<br/>

* **Monitoring & Alerting:** `Prometheus` (PromQL, Node/Kube-State Exporters), `Grafana` (Cluster & pod health dashboards)
* **Automation & OS:** `Linux` (Ubuntu/RHEL administration), `Bash`, `Python`
* **Data Layer:** `PostgreSQL`, `MySQL`, `MongoDB`
</details>

---

### 📋 Pipeline Quality & Security Gates Matrix

| Stage | Tool | Gate / Enforcement Action |
| :--- | :--- | :--- |
| **01. Checkout & Lint** | `Git` + `Jenkins` | Triggers declarative pipeline on PR/merge webhook. |
| **02. Code Analysis** | `SonarQube` | Blocks build if Quality Gate fails (`Bugs`, `Vulnerabilities`, `Coverage`). |
| **03. IaC Security** | `Checkov` | Scans Terraform & K8s YAML for CIS/AWS security misconfigurations. |
| **04. Build & Archive** | `Build` + `Nexus` | Compiles application binaries and publishes versioned artifacts to Nexus. |
| **05. Image & CVE Scan** | `Docker` + `Trivy` | Builds hardened image and fails pipeline on `HIGH` / `CRITICAL` CVEs. |
| **06. GitOps / Deploy** | `Kubernetes` + `AWS EKS` | Rolls out zero-downtime deployment to EKS with Prometheus metrics. |

---

### ⚡ Live Automated Repository Feed

*Updated automatically every 12 hours via GitHub Actions:*

<!-- REPO-FEED:START -->
| Repository | Description | Language | Stars | Updated |
| :--- | :--- | :---: | :---: | :---: |
| [**metabase**](https://github.com/vaibhav0342/metabase) | metabase setup on eks  pod  | `Dockerfile` | ⭐ 0 | Dec 01, 2026 |
| [**Banking-Production-Source-Code-Backup**](https://github.com/vaibhav0342/Banking-Production-Source-Code-Backup) | Cloud & DevSecOps implementation | `Shell` | ⭐ 1 | Sep 13, 2026 |
| [**kafdrop-k8s**](https://github.com/vaibhav0342/kafdrop-k8s) | AWS EKS + AWS MSK + Kafdrop | `Shell/Docs` | ⭐ 1 | Sep 13, 2026 |
| [**redis-k8s**](https://github.com/vaibhav0342/redis-k8s) | How do I set up Redis on an EKS cluster, while Elasticsearch i... | `Shell/Docs` | ⭐ 1 | Sep 13, 2026 |
| [**elastic-k8s**](https://github.com/vaibhav0342/elastic-k8s) | EKS is the recommended Kubernetes operator approach for managi... | `Shell/Docs` | ⭐ 1 | Sep 13, 2026 |
<!-- REPO-FEED:END -->

---

### 📡 Recent GitHub Activity

<!-- ACTIVITY-FEED:START -->
- 🚀 Pushed **0** commit(s) to [vaibhav0342/vaibhav0342](https://github.comvaibhav0342/vaibhav0342)
- 🚀 Pushed **0** commit(s) to [vaibhav0342/vaibhav0342](https://github.comvaibhav0342/vaibhav0342)
- ✨ Created new branch in [vaibhav0342/metabase](https://github.comvaibhav0342/metabase)
- 🚀 Pushed **0** commit(s) to [vaibhav0342/vaibhav0342](https://github.comvaibhav0342/vaibhav0342)
- 🚀 Pushed **0** commit(s) to [vaibhav0342/vaibhav0342](https://github.comvaibhav0342/vaibhav0342)
<!-- ACTIVITY-FEED:END -->

---

### 🐍 Contribution Telemetry

<div align="center">
  <img src="https://githubusercontent.com" width="95%" alt="Contribution Telemetry" />
</div>
