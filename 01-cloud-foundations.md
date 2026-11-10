# List 1: Cloud foundations (10 projects)

Ten projects that cover what real cloud teams build. Names are given for Azure and AWS, because the ideas are the same. If you only use one cloud, use that one.

> **The big idea:** every cloud system is made of a few building blocks (network, identity, compute, storage, monitoring) connected carefully. These ten projects practise the connections.

---

## 1. Secure two-layer network 🟢

```mermaid
flowchart LR
  I["Internet"] --> W
  subgraph PUB["Public layer"]
    W["Web servers"]
  end
  subgraph PRV["Private layer: no internet access"]
    DB[("Database")]
  end
  W -->|"allowed by firewall rule"| DB
  I -.-x|"blocked"| DB
  AD["Admin"] --> BA["Managed jump point"] --> DB
```

*Two layers: the web layer is reachable, the database is not. Admins use a managed jump point.*
- **What you build:** a network with a public layer (web servers) and a private layer (database), and a safe way to log in to private machines without opening them to the internet.
- **Why it matters:** almost every company starts here. Getting it wrong leaks data.
- **Steps:** 1) Make a network with two subnets. 2) Add firewall rules: the web layer can talk to the database, the internet cannot. 3) Add a managed jump point (Azure Bastion, or AWS Systems Manager Session Manager). 4) Try to reach the database from outside and watch it fail.
- **You learn:** subnets, firewall rules, least access.
- **Done when:** you can log in to a private machine, and the internet cannot reach it.
- **In my repos:** the `network` module in [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules).

## 2. Backup and disaster recovery to a second region 🟡

```mermaid
flowchart LR
  subgraph A["Region A: live"]
    APP["App"] --> DB[("Database")]
  end
  DB -->|"copy backups"| BK[("Backups in Region B")]
  subgraph B["Region B: second region"]
    RS["Restore steps, tested"] --> APP2["App restored"]
  end
  BK --> RS
```

*Back up to a second region, and practise the restore until it is boring.*
- **What you build:** a copy of an app's data in another region, and a written, tested way to bring the app back there.
- **Why it matters:** a plan nobody has tested is only a hope.
- **Steps:** 1) Pick a simple app with a database. 2) Copy backups to another region. 3) Write the restore steps. 4) Delete the app in a test account and restore it from the backup. 5) Time how long it took.
- **You learn:** RTO (how fast you recover), RPO (how much data you can lose), and why testing matters.
- **Done when:** you restored the app in the second region and wrote down the time.
- **In my repos:** [design 01, multi-region failover](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/system-design/01-multi-region-failover.md).

## 3. Web app that survives a zone going down 🟡

```mermaid
flowchart TD
  U["Users"] --> LB["Load balancer + health checks"]
  LB --> Z1["Zone 1: app"]
  LB --> Z2["Zone 2: app"]
  LB --> Z3["Zone 3: app"]
  Z2 -.->|"zone goes down"| X["Traffic moves to zones 1 and 3"]
```

*Three zones: if one fails, the load balancer stops sending it traffic.*
- **What you build:** a web app running in three zones behind a load balancer.
- **Why it matters:** one data centre failing should not take your app down.
- **Steps:** 1) Run the app on machines in three zones. 2) Put a load balancer in front. 3) Add health checks. 4) Switch one zone off and watch traffic move.
- **You learn:** load balancing, health checks, high availability.
- **Done when:** the site stays up while a whole zone is off.

## 4. Secure static website with automatic deploys 🟢

```mermaid
flowchart LR
  D["You push code"] --> GH["GitHub Actions"]
  GH -->|"short-lived login (OIDC), no saved keys"| S[("Private storage bucket")]
  S --> CDN["CDN: HTTPS only"]
  CDN --> U["Visitors"]
```

*Code to live site, with no cloud keys stored anywhere.*
- **What you build:** a website stored in cloud storage, served through a CDN, updated automatically when you push code.
- **Why it matters:** it is the simplest full "code to live" path.
- **Steps:** 1) Store the site in a private bucket. 2) Put a CDN in front (CloudFront or Front Door). 3) Add a GitHub Actions workflow that uploads on every push, using short-lived login (OIDC), not saved keys. 4) Force HTTPS.
- **You learn:** CDN, HTTPS, CI/CD, why you never store cloud keys in GitHub.
- **Done when:** a push to `main` updates the live site in a few minutes.

## 5. Terraform pipeline 🟡

```mermaid
flowchart LR
  PR["Pull request"] --> C1["Format + validate"]
  C1 --> C2["Security scan"]
  C2 --> C3["terraform plan shown in the PR"]
  C3 --> RV{"Human review"}
  RV -->|"approved"| AP["Apply to protected environment"]
  RV -->|"changes needed"| PR
```

*Every change is checked, shown and approved before it touches the cloud.*
- **What you build:** a pipeline that checks Terraform code on every pull request and applies it only after review.
- **Why it matters:** infrastructure changes should be reviewed like code.
- **Steps:** 1) Write a small Terraform project. 2) On a pull request, run format, validate, a security scan and `terraform plan`. 3) Show the plan in the pull request. 4) Apply only after approval, to a protected environment.
- **You learn:** infrastructure as code, review gates, remote state.
- **Done when:** a bad change is stopped by the pipeline and a good one deploys.
- **In my repos:** [infra-live](https://github.com/guhasourav1990-art/infra-live) and its check script.

## 6. Landing zone (a safe starting point for many teams) 🔴

```mermaid
flowchart TD
  G["Guardrail rules: no public storage, required tags, central logs"] --> O["Organisation"]
  O --> S["Security account"]
  O --> T["Shared tools account"]
  O --> W1["Workload account: team 1"]
  O --> W2["Workload account: team 2"]
  N["New account created from code"] --> O
```

*Every new account starts with the same safe rules.*
- **What you build:** a set of accounts or subscriptions with shared rules: logging, security tools, naming, tags, and budgets.
- **Why it matters:** if every team starts from scratch, every team makes different mistakes.
- **Steps:** 1) Make separate accounts for security, shared tools and workloads. 2) Turn on central logging. 3) Add rules (no public storage, required tags). 4) Make new accounts come out the same, from code.
- **You learn:** multi-account design, guardrails, standardisation.
- **Done when:** a new account is created from code and already follows the rules.
- **In my repos:** the [decision map](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/decisions/README.md).

## 7. Monitoring and cost control 🟡

```mermaid
flowchart LR
  A["App"] --> M["Metrics and logs"]
  M --> DS["Dashboard: traffic, errors, speed"]
  M --> AL["Alert on what users feel"]
  BU["Monthly budget"] --> EM["Email when spend crosses it"]
```

*See the system and the bill before they surprise you.*
- **What you build:** a dashboard and alerts for an app, plus budgets that warn you before the bill grows.
- **Why it matters:** you cannot fix or afford what you cannot see.
- **Steps:** 1) Collect metrics and logs. 2) Draw a dashboard: traffic, errors, speed. 3) Alert on what users feel (slow or failing), not on every small number. 4) Add a monthly budget with an email alert.
- **You learn:** observability, alerting, cost awareness.
- **Done when:** you get an alert when you break the app on purpose, and one when spending crosses the budget.

## 8. Who can do what (identity and access) 🟡

```mermaid
flowchart LR
  P["Person"] --> SSO["Single sign-on"]
  SSO --> R{"Role"}
  R --> RD["Reader"]
  R --> DP["Deployer"]
  P -->|"asks for admin"| AP["Approval"]
  AP --> TA["Temporary admin: 1 hour"]
  TA --> LG[("Audit log: who did what")]
```

*Small permissions by default; powerful access is temporary and logged.*
- **What you build:** access where people get only the permissions they need, and powerful access only when requested and approved.
- **Why it matters:** most security problems are access problems.
- **Steps:** 1) Use single sign-on, not individual passwords. 2) Create roles: reader, deployer, admin. 3) Make admin access temporary (just-in-time), with approval. 4) Turn on logs of who did what.
- **You learn:** roles, least privilege, temporary access, audit trails.
- **Done when:** nobody has permanent admin, and you can show who changed what.
- **In my repos:** the `identity-federation` module in [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules).

## 9. A production-style Kubernetes cluster 🔴

```mermaid
flowchart LR
  DEV["Developer"] -->|"pull request"| GIT[("Git")]
  GIT --> ARGO["ArgoCD watches Git"]
  ARGO --> CL["Private Kubernetes cluster"]
  CL --> APP["Running app"]
  GIT -.->|"nobody edits the cluster by hand"| CL
```

*Git is the source of truth; the cluster follows it.*
- **What you build:** a cluster with private access, encrypted secrets, separate environments and automatic deploys.
- **Why it matters:** Kubernetes runs much of the modern internet, and the defaults are not safe enough.
- **Steps:** 1) Create a private cluster from code. 2) Add a few worker nodes. 3) Deploy an app with GitOps (ArgoCD). 4) Add resource limits and network rules. 5) Practise upgrading it.
- **You learn:** cluster design, GitOps, safe defaults.
- **Done when:** a push to Git changes the running app, with no one touching the cluster.
- **In my repos:** the `kubernetes-cluster` module in [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules) and [gitops-apps](https://github.com/guhasourav1990-art/gitops-apps).

## 10. Hub-and-spoke network 🔴

```mermaid
flowchart LR
  SA["Spoke A: team 1"] <--> HUB["Hub: firewall and shared services"]
  HUB <--> SB["Spoke B: team 2"]
  SA -.-x|"no direct path"| SB
```

*All traffic between teams passes the hub, where it can be inspected.*
- **What you build:** one central network (the hub) with shared security, connected to many separate networks (spokes) for each team.
- **Why it matters:** it gives you one place to inspect traffic while keeping teams apart.
- **Steps:** 1) Make a hub with a firewall. 2) Make two spokes. 3) Connect them and send traffic through the hub. 4) Prove the spokes cannot talk to each other directly.
- **You learn:** network design, routing, isolation.
- **Done when:** traffic between spokes only works through the hub.
- **In my repos:** [hub-and-spoke decision](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/01-greenfield-aks-platform-azure/adr/0001-hub-spoke-topology.md).

---

*Idea source: a public list of ten cloud projects, rewritten in my own words with added explanations and checks.*
