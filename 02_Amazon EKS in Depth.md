# Amazon EKS in Depth: A Practical Guide

> A full, hands-on guide to **Amazon EKS (Elastic Kubernetes Service)** for someone who now has to deploy and run apps on it. Assumes you know what containers and Kubernetes are at an overview level (see the CI/CD overview) and goes a level deeper: the control-plane/data-plane split, node options (managed / Fargate), the AWS-specific networking (VPC CNI, ALB/NLB), IAM auth and IRSA, ECR, the real YAML you deploy, storage, autoscaling, observability, cluster setup with `eksctl`, and how your existing Jenkins pipeline plugs into EKS. All YAML manifests are validated.

---

## Table of Contents
1. [What EKS Is — and What's Yours vs AWS's](#1-what-eks-is--and-whats-yours-vs-awss)
2. [Cluster Architecture: Control Plane + Data Plane](#2-cluster-architecture-control-plane--data-plane)
3. [Node Options: Managed Node Groups vs Fargate vs Self-Managed](#3-node-options-managed-node-groups-vs-fargate-vs-self-managed)
4. [Connecting to the Cluster (kubectl, eksctl, kubeconfig)](#4-connecting-to-the-cluster-kubectl-eksctl-kubeconfig)
5. [Networking Deep Dive (VPC, VPC CNI, load balancers, Ingress)](#5-networking-deep-dive-vpc-vpc-cni-load-balancers-ingress)
6. [IAM & Authentication (cluster access, IRSA, Pod Identity)](#6-iam--authentication-cluster-access-irsa-pod-identity)
7. [ECR: Where Your Images Live](#7-ecr-where-your-images-live)
8. [Deploying Your App (the real YAML)](#8-deploying-your-app-the-real-yaml)
9. [Storage (EBS & EFS CSI drivers)](#9-storage-ebs--efs-csi-drivers)
10. [Autoscaling (HPA for pods, Karpenter/Cluster Autoscaler for nodes)](#10-autoscaling-hpa-for-pods-karpentercluster-autoscaler-for-nodes)
11. [Observability (CloudWatch, logs, metrics)](#11-observability-cloudwatch-logs-metrics)
12. [Security Best Practices](#12-security-best-practices)
13. [Creating a Cluster with eksctl (walkthrough)](#13-creating-a-cluster-with-eksctl-walkthrough)
14. [How Jenkins Plugs Into EKS (the CI/CD flow)](#14-how-jenkins-plugs-into-eks-the-cicd-flow)
15. [Cost Model](#15-cost-model)
16. [Common Gotchas](#16-common-gotchas)
17. [Command & Concept Cheat Sheet](#17-command--concept-cheat-sheet)
18. [Glossary](#18-glossary)

---

## 1. What EKS Is — and What's Yours vs AWS's

**EKS is Kubernetes, with AWS running the hard part for you.** It's *real, upstream-conformant* Kubernetes — the same API and objects (`kubectl`, Deployments, Services) you'd use anywhere — but AWS operates the **control plane** (the cluster's brain) so you don't have to.

The single most important thing to internalize on day one is the **shared-responsibility split**:

```
┌──────────────────────────── AWS MANAGES (the control plane) ────────────────────────────┐
│  API server · etcd (cluster state DB) · scheduler · controller-manager                    │
│  → highly available across 3 Availability Zones, patched, backed up, auto-scaled by AWS   │
│  → you never SSH into it; you just talk to the API endpoint                               │
└───────────────────────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────── YOU MANAGE (the data plane) ─────────────────────────────────┐
│  Worker nodes (or Fargate) · your Deployments/Pods/Services · networking config           │
│  IAM roles · add-ons · scaling policies · your app images · observability                 │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

So EKS removes the scariest operational burden (running etcd and the API server reliably) but leaves you owning **what runs on the cluster and how it's wired to AWS**. Most of this guide is about that second box — because that's your new job.

---

## 2. Cluster Architecture: Control Plane + Data Plane

### The control plane (AWS-managed)
When you create an EKS cluster, AWS stands up a managed control plane in its own account and gives you an **API server endpoint** (an HTTPS URL). Internally it runs:
- **API server** — the front door; every `kubectl` command and controller talks to it.
- **etcd** — the key-value store holding the entire cluster state (your desired state lives here).
- **scheduler** — decides which node each new pod runs on.
- **controller-manager** — runs the control loops that make reality match desired state.

AWS spreads these across **3 Availability Zones** for high availability, patches and upgrades them, and scales them with load. You pay a flat hourly fee per cluster for this (see §15).

### The data plane (yours)
This is where your containers actually run — **worker nodes** inside **your VPC**. Each node runs three things that connect it to the control plane:
- **kubelet** — the agent that talks to the API server and runs the pods assigned to this node.
- **kube-proxy** — handles the networking rules for Services on the node.
- **container runtime** (containerd) — actually runs the containers.

Plus the **VPC CNI** plugin, which gives pods real VPC IP addresses (§5). The control plane commands; the data plane obeys and runs the workloads.

### Core add-ons
Every EKS cluster needs a few components, installed as **EKS managed add-ons** (AWS keeps them patched): **VPC CNI** (pod networking), **CoreDNS** (in-cluster DNS), **kube-proxy** (Service routing), and commonly the **EBS CSI driver** (persistent storage). You enable/upgrade these through EKS rather than installing them by hand.

---

## 3. Node Options: Managed Node Groups vs Fargate vs Self-Managed

How your pods get machines to run on — pick per workload; you can mix them in one cluster:

| Option | Who manages the machines | Best for | Trade-off |
|:--|:--|:--|:--|
| **Managed Node Groups** | AWS provisions/updates EC2 instances; you choose type & counts | most workloads — the default choice | you still pick instance types & pay for whole instances (even if partly idle) |
| **Fargate** | AWS runs each pod in its own micro-VM; **no nodes to manage** | spiky/irregular or isolated workloads; "serverless" | per-pod pricing can cost more; no DaemonSets; some limitations |
| **Self-Managed Nodes** | You run and patch the EC2 instances yourself | special needs (custom AMIs, GPUs, exotic config) | most operational work |

**Managed Node Group** — you declare a group ("3–10 `m5.large` instances"), and EKS handles provisioning the EC2 machines, joining them to the cluster, and doing rolling updates when you upgrade the node AMI. This is where most teams start.

**Fargate** — you don't see nodes at all. You define a **Fargate profile** (a rule like "pods in namespace `prod` with label `x` run on Fargate"), and AWS launches a right-sized micro-VM per pod, runs it, and tears it down. No capacity planning, no node patching — but you pay per pod's requested CPU/memory, and you lose node-level features (no privileged pods, no DaemonSets, no persistent local storage).

> **Rule of thumb:** start with **managed node groups** for steady workloads; use **Fargate** for bursty or strongly-isolated pods; only go **self-managed** when you truly need custom control.

---

## 4. Connecting to the Cluster (kubectl, eksctl, kubeconfig)

You drive EKS from your laptop/CI with the standard Kubernetes CLI, `kubectl`, pointed at the cluster's API endpoint. Three tools:

- **`aws` CLI** — your AWS credentials and the command that wires up `kubectl`.
- **`kubectl`** — talk to the Kubernetes API (deploy, inspect, debug).
- **`eksctl`** — the official CLI to *create and manage clusters* (§13). (Alternatives for provisioning: Terraform, CloudFormation, the console.)

**Point `kubectl` at your cluster** — this one command writes the connection info into your local kubeconfig:
```bash
aws eks update-kubeconfig --region ap-south-1 --name my-cluster
# now kubectl talks to EKS:
kubectl get nodes
kubectl get pods -A
kubectl config current-context
```
Under the hood, `kubectl` calls the AWS CLI to fetch a short-lived token, and authenticates to the EKS API server **as your IAM identity** (§6). No static kubeconfig passwords — auth is IAM-based.

---

## 5. Networking Deep Dive (VPC, VPC CNI, load balancers, Ingress)

Networking is the biggest way EKS differs from vanilla Kubernetes, because it's deeply integrated with AWS's VPC.

### Pods get real VPC IPs (the VPC CNI)
The **Amazon VPC CNI** plugin gives **every pod a real IP address from your VPC subnets** (not a separate overlay network). Pods are first-class citizens of your VPC — they can talk to RDS, other AWS services, and each other using normal VPC routing and security groups.

The catch to know: because pods use VPC IPs drawn from **ENIs (Elastic Network Interfaces)** attached to each node, the **number of pods per node is limited by the instance type's ENI/IP capacity** (e.g., an `m5.large` supports a few dozen pods). Plan node size with pod density in mind, or enable prefix delegation to raise the limit.

### Subnets & placement
A typical layout: nodes run in **private subnets** (no direct internet inbound), with **public subnets** hosting the load balancers that expose your apps. Outbound internet from private nodes goes through a **NAT gateway**. Control-plane↔node traffic flows over AWS-managed ENIs.

### Getting traffic in: Services and the AWS Load Balancer Controller
Two ways to expose apps, both backed by AWS load balancers provisioned automatically:

- **`Service type: LoadBalancer`** → provisions a **Network Load Balancer (NLB)** — Layer 4 (TCP), high throughput, one per Service.
- **`Ingress`** → provisions an **Application Load Balancer (ALB)** — Layer 7 (HTTP/HTTPS), with host/path routing, TLS termination, and the ability to fan multiple apps behind **one** ALB (cheaper than an NLB per service).

Both are driven by the **AWS Load Balancer Controller**, an add-on you install that watches your Service/Ingress objects and creates the matching AWS load balancer. For internal microservice-to-microservice calls you usually don't need any of this — a plain `ClusterIP` Service (internal only) is enough.

> **Mental model:** `ClusterIP` = internal-only address; `LoadBalancer` (NLB) = expose one TCP service to the internet; `Ingress` (ALB) = expose HTTP apps with routing/TLS, many behind one load balancer.

---

## 6. IAM & Authentication (cluster access, IRSA, Pod Identity)

EKS ties Kubernetes permissions to **AWS IAM** — this trips people up, so understand the two separate questions.

### Question 1 — "Who can talk to the cluster?" (cluster authentication)
When you run `kubectl`, EKS authenticates you as your **IAM identity**, then maps that identity to Kubernetes **RBAC** permissions. Two mechanisms:
- **EKS access entries** (the modern way) — you map an IAM role/user to a Kubernetes access policy directly in the EKS API.
- **`aws-auth` ConfigMap** (the legacy way) — a ConfigMap in `kube-system` that lists which IAM ARNs map to which Kubernetes groups. (Still widespread; edit carefully — a bad edit can lock everyone out.)

So: IAM says *who you are*; Kubernetes RBAC says *what you can do* once you're in.

### Question 2 — "What AWS permissions does my pod have?" (IRSA / Pod Identity)
Your app pod often needs to call AWS (read S3, publish to SQS, read a Secrets Manager secret). You do **not** want to give the whole node broad permissions. Instead:
- **IRSA (IAM Roles for Service Accounts)** — associate a Kubernetes **ServiceAccount** with an **IAM role** via an OIDC provider. Pods using that ServiceAccount automatically get **scoped, temporary** AWS credentials for exactly that role. Least privilege, per-workload.
- **EKS Pod Identity** (newer, simpler) — achieves the same without the OIDC setup, via an agent add-on and an association API.

The ServiceAccount side of IRSA looks like this (validated):
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: payments-sa
  namespace: prod
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/payments-s3-read
```
Any pod that sets `serviceAccountName: payments-sa` now assumes the `payments-s3-read` IAM role — nothing else on the node gets those permissions.

> **The clean split to say:** *access entries / aws-auth control who can administer the cluster; IRSA / Pod Identity control what AWS resources each pod can touch. Both are IAM, but they answer different questions.*

---

## 7. ECR: Where Your Images Live

**Amazon ECR (Elastic Container Registry)** is AWS's private Docker image registry — the warehouse your pipeline pushes images to and your nodes pull from.

```bash
# 1. authenticate Docker to ECR (short-lived token via IAM)
aws ecr get-login-password --region ap-south-1 \
  | docker login --username AWS --password-stdin 111122223333.dkr.ecr.ap-south-1.amazonaws.com

# 2. build, tag, push
docker build -t payments-api:1.4.2 .
docker tag payments-api:1.4.2 111122223333.dkr.ecr.ap-south-1.amazonaws.com/payments-api:1.4.2
docker push 111122223333.dkr.ecr.ap-south-1.amazonaws.com/payments-api:1.4.2
```
Nodes pull images from ECR automatically, authorized by their **node IAM role** (which needs the ECR read policy) — so you don't manage registry passwords on the cluster. Enable **scan-on-push** to catch image vulnerabilities, and set **lifecycle policies** to expire old tags so the registry doesn't grow forever.

---

## 8. Deploying Your App (the real YAML)

Deploying to EKS *is* deploying to Kubernetes — you apply the standard objects. Here's a realistic set (all validated). Typical workflow: `kubectl apply -f <file>` or, more commonly at scale, a **Helm chart** or a GitOps tool.

### Deployment — your app + how many copies
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: prod
  labels: { app: payments-api }
spec:
  replicas: 3
  selector:
    matchLabels: { app: payments-api }
  template:
    metadata:
      labels: { app: payments-api }
    spec:
      serviceAccountName: payments-sa          # IRSA (from §6)
      containers:
        - name: payments-api
          image: 111122223333.dkr.ecr.ap-south-1.amazonaws.com/payments-api:1.4.2
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: "250m", memory: "512Mi" }   # scheduler uses requests to place pods
            limits:   { cpu: "500m", memory: "1Gi" }      # hard ceiling (OOM-kill if exceeded)
          readinessProbe:                                  # "is it ready for traffic?"
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:                                   # "is it alive? restart if not"
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 20
```
Two things that matter enormously on EKS: **`resources.requests`** (the scheduler places pods and the node/cluster autoscaler size capacity based on these — omit them and scheduling/scaling misbehave) and **probes** (readiness gates traffic during rollouts so a rolling update stays zero-downtime; liveness restarts a hung pod).

### Service — a stable internal address
```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-api
  namespace: prod
spec:
  type: ClusterIP            # internal only; use for service-to-service calls
  selector: { app: payments-api }
  ports:
    - port: 80
      targetPort: 8080
```

### Ingress — expose it to the internet via an ALB
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payments-ingress
  namespace: prod
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    kubernetes.io/ingress.class: alb
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: payments-api
                port: { number: 80 }
```
Apply and watch the rollout:
```bash
kubectl apply -f deployment.yaml -f service.yaml -f ingress.yaml
kubectl -n prod rollout status deploy/payments-api      # watch the rolling update
kubectl -n prod get pods,svc,ingress
kubectl -n prod rollout undo deploy/payments-api        # roll back if the new version is bad
```

---

## 9. Storage (EBS & EFS CSI drivers)

Pods are ephemeral — their local disk vanishes when they restart. For data that must survive, EKS uses **CSI drivers** that back Kubernetes volumes with AWS storage:
- **EBS CSI driver** — block storage, **ReadWriteOnce** (one node at a time). For databases, single-writer stateful apps.
- **EFS CSI driver** — a shared file system, **ReadWriteMany** (many pods across nodes). For shared files.

You define a **StorageClass** (how to provision) and a **PersistentVolumeClaim** (a request for storage); Kubernetes dynamically creates the EBS volume (validated):
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com
parameters: { type: gp3 }
volumeBindingMode: WaitForFirstConsumer     # create the volume in the AZ where the pod lands
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
  namespace: prod
spec:
  accessModes: [ ReadWriteOnce ]
  storageClassName: ebs-gp3
  resources:
    requests: { storage: 20Gi }
```
> **Gotcha:** an EBS volume lives in **one Availability Zone**, so a pod using it can only run in that AZ — `WaitForFirstConsumer` avoids provisioning the volume in the wrong AZ. For most backend services, prefer keeping state in managed AWS services (RDS, DynamoDB, S3) and keeping pods **stateless**.

---

## 10. Autoscaling (HPA for pods, Karpenter/Cluster Autoscaler for nodes)

Two independent levels of autoscaling — you usually want both:

### Pod-level: Horizontal Pod Autoscaler (HPA)
Scales the **number of replicas** based on CPU/memory (or custom metrics). Requires the **metrics-server** add-on. Validated:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payments-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payments-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }   # add pods above 70% CPU
```

### Node-level: Karpenter or Cluster Autoscaler
When HPA wants more pods but there's no room, something must add **nodes**:
- **Cluster Autoscaler** — the classic; grows/shrinks your managed node groups when pods can't be scheduled.
- **Karpenter** (AWS's newer, recommended) — provisions right-sized nodes directly and fast, picks optimal instance types/Spot automatically, and consolidates underused nodes. More efficient and flexible than Cluster Autoscaler.

> **How they combine:** HPA adds pods → if pods can't fit, Karpenter/Cluster Autoscaler adds nodes → when load drops, both scale back down. Pod autoscaling and node autoscaling are separate mechanisms that work together.

---

## 11. Observability (CloudWatch, logs, metrics)

You need to see what the cluster and apps are doing:
- **Control-plane logs** — enable EKS control-plane logging (API server, audit, authenticator) → shipped to **CloudWatch Logs**.
- **Container logs & metrics** — **CloudWatch Container Insights** (via the CloudWatch agent + **Fluent Bit**) collects pod logs and node/pod metrics into CloudWatch dashboards.
- **Metrics stack** — many teams run **Prometheus + Grafana** (or **Amazon Managed Prometheus/Grafana**) for richer metrics and alerting.
- **Everyday debugging** — `kubectl logs`, `kubectl describe pod` (shows scheduling/probe/pull events), `kubectl top pods/nodes` (live resource usage), `kubectl get events`.

```bash
kubectl -n prod logs -f deploy/payments-api          # tail app logs
kubectl -n prod describe pod <pod>                    # why is it Pending/CrashLooping?
kubectl top pods -n prod                              # live CPU/memory
```

---

## 12. Security Best Practices

- **Least-privilege IAM** — use **IRSA/Pod Identity** so each workload gets only the AWS permissions it needs; never attach broad policies to node roles.
- **Private nodes** — run worker nodes in **private subnets**; expose only through load balancers.
- **Secrets** — don't bake secrets into images or plain ConfigMaps. Pull from **AWS Secrets Manager / SSM Parameter Store** (via IRSA or the Secrets Store CSI driver); enable **envelope encryption of Kubernetes Secrets with KMS**.
- **Network policies** — restrict pod-to-pod traffic (default-deny, then allow what's needed).
- **Image hygiene** — ECR **scan-on-push**, pin image digests/tags (not `:latest`), minimal base images.
- **RBAC** — grant humans and CI the minimum Kubernetes permissions; audit `aws-auth`/access entries.
- **Keep versions current** — patch node AMIs and upgrade the cluster's Kubernetes version regularly (EKS supports each version for a limited window).

---

## 13. Creating a Cluster with eksctl (walkthrough)

`eksctl` is the fastest way to get a working cluster — it provisions the VPC, control plane, node group, and IAM wiring from one command or a config file.

**One-liner (quick start):**
```bash
eksctl create cluster \
  --name my-cluster --region ap-south-1 \
  --nodegroup-name ng-1 --node-type m5.large \
  --nodes 3 --nodes-min 2 --nodes-max 6 \
  --managed
```

**Config-file (reproducible — the real-world way):**
```bash
eksctl create cluster -f cluster.yaml
```
where `cluster.yaml` declares the cluster name, region, Kubernetes version, VPC, one or more managed node groups (or Fargate profiles), add-ons, and IAM/OIDC settings. In production most teams use **Terraform** (the `terraform-aws-eks` module) or CloudFormation instead, so the cluster is version-controlled infrastructure-as-code.

**After creation:**
```bash
aws eks update-kubeconfig --name my-cluster --region ap-south-1   # wire up kubectl
kubectl get nodes                                                 # confirm nodes are Ready
# then install add-ons you need: AWS Load Balancer Controller, EBS CSI, metrics-server, Karpenter…
```

---

## 14. How Jenkins Plugs Into EKS (the CI/CD flow)

Moving to EKS **doesn't replace Jenkins** — Jenkins keeps doing **CI** (build + test) and now hands off **CD** to EKS. The pipeline:

```
Jenkins pipeline (on git push):
  1. checkout code
  2. build + run tests
  3. docker build → tag with the build number/commit SHA
  4. aws ecr get-login-password | docker login ...   &&   docker push  →  ECR
  5. deploy to EKS, one of:
       • kubectl set image deploy/payments-api payments-api=...:<tag>   (simple)
       • helm upgrade --install payments ./chart --set image.tag=<tag>  (templated)
       • update a Git manifest repo and let Argo CD/Flux sync it        (GitOps)
  6. kubectl rollout status deploy/payments-api   → wait for the rolling update to succeed
→ EKS performs the rolling update (new pods, health-checked, traffic shifted, old pods removed).
```

Two important practices:
- **Give Jenkins scoped AWS credentials** (an IAM role) with permission to push to ECR and update the cluster — via an EKS access entry / `aws-auth` mapping, least privilege.
- **Tag images immutably** (commit SHA or build number, never reuse `:latest`) so every deploy is traceable and rollback is exact.

**The GitOps alternative (worth knowing since you're rethinking CD):** instead of Jenkins running `kubectl`/`helm` directly, Jenkins only builds/pushes the image and updates a **Git repo of manifests**; a tool like **Argo CD** or **Flux** running *in* the cluster watches that repo and **pulls** changes into EKS. This makes Git the single source of truth, gives you automatic drift detection and easy rollbacks (revert the commit), and is a very common pattern on EKS. Jenkins for CI + Argo CD for CD is a popular split.

---

## 15. Cost Model

What you actually pay for on EKS:
- **Control plane** — a flat **~$0.10/hour per cluster (~$73/month)**, regardless of size.
- **Worker nodes** — the **EC2 instances** you run (the biggest cost for steady workloads); use **Spot instances** + **Karpenter** for big savings on tolerant workloads.
- **Fargate** — per-pod vCPU/memory-seconds (can be cheaper for spiky/small, pricier for steady heavy).
- **Networking** — **NAT gateways**, **load balancers** (each ALB/NLB has an hourly + traffic charge — consolidate apps behind one ALB via Ingress), data transfer.
- **Add-ons/storage** — EBS/EFS volumes, CloudWatch logs/metrics ingestion.

> **Cost levers:** right-size `requests`, use Karpenter + Spot for nodes, consolidate load balancers with Ingress, set ECR/log retention, and scale down non-prod clusters off-hours.

---

## 16. Common Gotchas

- **Pods stuck `Pending`** — usually no node has room for the pod's `requests`, or the cluster can't add nodes. `kubectl describe pod` shows the reason; check autoscaler and instance capacity.
- **Ran out of pod IPs** — the VPC CNI draws pod IPs from subnet ranges; small subnets or IP-limited instance types cap pod density. Size subnets and instances accordingly (or enable prefix delegation).
- **`aws-auth` lockout** — a bad edit to that ConfigMap can remove everyone's access. Prefer **access entries**; always keep a break-glass admin.
- **`ImagePullBackOff`** — the node's IAM role lacks ECR pull permission, wrong image tag, or wrong region in the image URI.
- **Rollout looks done but traffic 502s** — missing/incorrect **readiness probe**, so traffic hit pods before they were ready.
- **EBS volume won't attach** — the pod moved to a different **AZ** than the volume; keep single-AZ stateful pods pinned, or use EFS for multi-AZ.
- **`:latest` tag** — makes deploys non-deterministic and rollbacks impossible; always use immutable tags.
- **Forgetting node autoscaling** — HPA adds pods but nothing adds nodes, so scaling silently stalls. Install Karpenter/Cluster Autoscaler.

---

## 17. Command & Concept Cheat Sheet

**Connect & inspect**
```bash
aws eks update-kubeconfig --name my-cluster --region ap-south-1
kubectl get nodes                         # worker machines
kubectl get pods -A                       # all pods, all namespaces
kubectl -n prod get deploy,svc,ingress,hpa
kubectl -n prod describe pod <pod>        # events: scheduling, probes, image pulls
kubectl -n prod logs -f deploy/payments-api
kubectl top pods -n prod                  # live CPU/mem (needs metrics-server)
```
**Deploy & roll**
```bash
kubectl apply -f k8s/                      # apply manifests
kubectl -n prod set image deploy/payments-api payments-api=<ecr-uri>:<tag>
kubectl -n prod rollout status deploy/payments-api
kubectl -n prod rollout undo deploy/payments-api      # rollback
```
**The pieces:** control plane (AWS-managed brain) · data plane (your nodes/Fargate) · VPC CNI (pods get VPC IPs) · Service/ClusterIP (internal) · NLB (L4) / ALB via Ingress (L7) · IRSA (pod → IAM role) · access entries/aws-auth (who can use the cluster) · ECR (images) · EBS/EFS CSI (storage) · HPA (pods) + Karpenter (nodes) · eksctl/Terraform (create cluster).

---

## 18. Glossary
- **EKS** — Amazon's managed Kubernetes; AWS runs the control plane.
- **Control plane** — the cluster brain (API server, etcd, scheduler); AWS-managed on EKS.
- **Data plane** — your worker nodes/Fargate where pods actually run.
- **Managed node group** — EC2 worker nodes provisioned & updated by EKS.
- **Fargate** — serverless pods; AWS runs a micro-VM per pod, no nodes to manage.
- **VPC CNI** — the plugin giving each pod a real VPC IP address.
- **ENI** — Elastic Network Interface; source of pod IPs (limits pods per node).
- **Service (ClusterIP)** — stable internal address load-balancing across pods.
- **NLB / ALB** — AWS Network (L4) / Application (L7) Load Balancers fronting your apps.
- **Ingress** — Kubernetes object that provisions an ALB for HTTP routing/TLS.
- **AWS Load Balancer Controller** — add-on that turns Service/Ingress into AWS load balancers.
- **aws-auth / access entries** — map IAM identities to Kubernetes RBAC (who can use the cluster).
- **IRSA** — IAM Roles for Service Accounts; gives a pod scoped AWS permissions.
- **Pod Identity** — newer, simpler alternative to IRSA.
- **ECR** — AWS's private container image registry.
- **CSI driver (EBS/EFS)** — connects Kubernetes volumes to AWS storage.
- **PersistentVolumeClaim (PVC)** — a request for durable storage.
- **HPA** — Horizontal Pod Autoscaler; scales replica count on metrics.
- **Cluster Autoscaler / Karpenter** — scale the number of nodes.
- **eksctl** — official CLI to create/manage EKS clusters.
- **kubeconfig** — local file telling kubectl how to reach the cluster.
- **Add-on** — managed cluster component (VPC CNI, CoreDNS, kube-proxy, EBS CSI…).
- **GitOps (Argo CD/Flux)** — CD pattern where the cluster pulls desired state from Git.

---

*Reference document. All Kubernetes YAML manifests validated with a YAML parser. This is the practical map of EKS; each area (networking, IAM/IRSA, Karpenter, GitOps) has deeper documentation to explore next.*
