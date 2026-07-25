# From Jenkins to EKS: A Developer's Deployment Guide

> A practical, **developer-first** guide to getting your code from your laptop onto EKS through Jenkins. This is written from *your* seat — a backend developer who writes the app — not the platform team's. It covers exactly what you add to your repo (a Dockerfile, a Jenkinsfile, a few Kubernetes manifests), what the pipeline does automatically, and how you verify, debug, and roll back your own deployment. Examples are for a Java/Spring Boot service; all YAML is validated.

---

## Table of Contents
1. [Your Job vs the Platform Team's Job](#1-your-job-vs-the-platform-teams-job)
2. [The Mental Model: What Happens When You Push](#2-the-mental-model-what-happens-when-you-push)
3. [The Three Files You Add to Your Repo](#3-the-three-files-you-add-to-your-repo)
4. [Step 1 — Containerize Your App (the Dockerfile)](#4-step-1--containerize-your-app-the-dockerfile)
5. [Step 2 — Test the Container Locally (before you push)](#5-step-2--test-the-container-locally-before-you-push)
6. [Step 3 — The Jenkinsfile (your pipeline)](#6-step-3--the-jenkinsfile-your-pipeline)
7. [Step 4 — The Kubernetes Manifests You Care About](#7-step-4--the-kubernetes-manifests-you-care-about)
8. [Step 5 — Health Checks (wire Spring Boot to probes)](#8-step-5--health-checks-wire-spring-boot-to-probes)
9. [Step 6 — Config & Secrets the Right Way](#9-step-6--config--secrets-the-right-way)
10. [Step 7 — Your Everyday Workflow](#10-step-7--your-everyday-workflow)
11. [Step 8 — Verify & Debug Your Deployment (the dev kubectl toolkit)](#11-step-8--verify--debug-your-deployment-the-dev-kubectl-toolkit)
12. [Step 9 — Rolling Updates & Rollback](#12-step-9--rolling-updates--rollback)
13. [What You DON'T Need to Worry About](#13-what-you-dont-need-to-worry-about)
14. [Common Developer Gotchas](#14-common-developer-gotchas)
15. [Cheat Sheet](#15-cheat-sheet)

---

## 1. Your Job vs the Platform Team's Job

The most useful thing to know first is **where your responsibility ends**. On a team using EKS, the work splits cleanly:

```
YOU (the developer) own:                          PLATFORM / DevOps team owns:
  • your application code                            • creating & upgrading the EKS cluster
  • the Dockerfile (how your app is packaged)        • nodes / Karpenter / autoscaling
  • the Jenkinsfile (your build+deploy pipeline)*    • VPC, subnets, load balancer controller
  • your Kubernetes manifests (Deployment,           • IAM / IRSA roles (they give you a
    Service, Config) — the "what to run"               ServiceAccount to use)
  • health endpoints, resource sizing, config        • cluster security, monitoring stack
  • verifying & rolling back YOUR deployment          • ECR repo creation, base infrastructure
```
\* Often the platform team gives you a **shared Jenkins pipeline template** so you don't write the whole Jenkinsfile from scratch — you just fill in your app's details.

So your mental frame is: **"I package my app, describe how it should run, and push. The platform is already there waiting to run it."** You don't set up EKS; you *deploy onto* it.

---

## 2. The Mental Model: What Happens When You Push

From your `git push` to your app running on EKS, here's the whole trip — and which parts are automatic:

```
YOU:      write code → git push (to a branch / merge to main)
             │
AUTO ▼   Jenkins wakes up (a webhook triggered it) and runs your pipeline:
             ├─ build your app + run tests          (mvn clean verify)
             ├─ build a Docker image                (docker build)
             ├─ push the image to ECR               (docker push, tagged with the commit)
             └─ tell EKS to use the new image       (kubectl set image / helm upgrade)
             │
AUTO ▼   EKS does a rolling update: starts new pods, health-checks them,
          shifts traffic, removes old pods → zero downtime
             │
YOU:      verify it's green (pipeline + kubectl), roll back if needed
```

**The only things you do by hand are the first and last lines** — write code and push, then verify. Everything in the middle is the pipeline. Your job is to make that middle part *possible* by providing the three files in the next section, correctly.

---

## 3. The Three Files You Add to Your Repo

Beyond your source code, a deployable service typically has three additions:

```
your-service/
├── src/ ...                     ← your app code (you already have this)
├── pom.xml                      ← your build file (already have)
├── Dockerfile                   ← (1) how to PACKAGE the app into an image
├── Jenkinsfile                  ← (2) the PIPELINE: build → test → image → deploy
└── k8s/                         ← (3) how the app should RUN on Kubernetes
    ├── deployment.yaml
    ├── service.yaml
    └── configmap.yaml
```
(Some teams use a **Helm chart** instead of raw `k8s/` YAML, and some keep manifests in a separate GitOps repo — but the *contents* are the same ideas. We'll use plain YAML since it's clearest to learn.)

Let's build each one.

---

## 4. Step 1 — Containerize Your App (the Dockerfile)

A **Dockerfile** is the recipe that packages your app into an image — your compiled jar plus a Java runtime, sealed into one portable unit. Use a **multi-stage build**: a heavy stage with Maven+JDK to build the jar, then a slim stage with just a JRE to run it (small, secure final image).

```dockerfile
# ---- Stage 1: build the jar (has Maven + full JDK) ----
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline          # cache dependencies in their own layer
COPY src ./src
RUN mvn clean package -DskipTests      # tests run in Jenkins, not here

# ---- Stage 2: run the jar (slim JRE only) ----
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

Two developer details that matter:
- **Layer caching** — copying `pom.xml` and running `dependency:go-offline` *before* copying `src` means Docker only re-downloads dependencies when `pom.xml` changes, not on every code change. Faster builds.
- **Multi-stage** — the final image contains only the JRE + your jar (~200 MB), not Maven and the whole JDK (~700 MB+). Smaller images pull faster and have a smaller attack surface.

> 💡 **Rule:** the final image should contain *only what's needed to run* — a JRE and your jar. Never ship build tools to production.

---

## 5. Step 2 — Test the Container Locally (before you push)

Before trusting the pipeline, prove your app **containerizes and starts** on your own machine. This catches 80% of "works on my machine but not in the cluster" problems early.

```bash
# build the image locally
docker build -t payments-api:local .

# run it, mapping container port 8080 to your localhost 8080
docker run --rm -p 8080:8080 -e SPRING_PROFILES_ACTIVE=local payments-api:local

# in another terminal, hit it
curl http://localhost:8080/actuator/health
```
If it starts and `/actuator/health` returns `{"status":"UP"}`, your container is good. If it crashes, you'll see the stack trace right there — far easier than debugging it inside EKS later. (You can go further and run it against a local Kubernetes via **kind**, **minikube**, or Docker Desktop's built-in K8s, but plain `docker run` is enough for most day-to-day checks.)

---

## 6. Step 3 — The Jenkinsfile (your pipeline)

The **Jenkinsfile** lives in your repo and defines the stages Jenkins runs on each push. This is the "from Jenkins to EKS" core — build, test, package, push to ECR, deploy to EKS.

```groovy
pipeline {
  agent any

  environment {
    ECR      = '111122223333.dkr.ecr.ap-south-1.amazonaws.com/payments-api'
    REGION   = 'ap-south-1'
    CLUSTER  = 'my-cluster'
    NAMESPACE = 'dev'
    TAG      = "${GIT_COMMIT.take(7)}"      // immutable tag = the commit SHA
  }

  stages {
    stage('Build & Test') {
      steps { sh 'mvn -B clean verify' }    // compile + unit/integration tests; fails the build if tests fail
    }

    stage('Docker Build') {
      steps { sh "docker build -t $ECR:$TAG ." }
    }

    stage('Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $REGION \
            | docker login --username AWS --password-stdin $ECR
          docker push $ECR:$TAG
        '''
      }
    }

    stage('Deploy to EKS') {
      steps {
        sh '''
          aws eks update-kubeconfig --name $CLUSTER --region $REGION
          kubectl -n $NAMESPACE set image deploy/payments-api payments-api=$ECR:$TAG
          kubectl -n $NAMESPACE rollout status deploy/payments-api --timeout=180s
        '''
      }
    }
  }

  post {
    failure { echo 'Pipeline failed — nothing was deployed to EKS.' }
    success { echo "Deployed $ECR:$TAG to $NAMESPACE." }
  }
}
```

Reading it as a developer:
- **Build & Test** runs your tests; if any fail, the pipeline **stops here** and nothing reaches EKS. This is your safety net.
- **Docker Build / Push to ECR** packages the app and stores the image, **tagged with the commit SHA** (`$GIT_COMMIT`). Immutable tags mean every deploy is traceable to exact code and rollback is precise — *never* use `:latest`.
- **Deploy to EKS** points `kubectl` at the cluster and updates your Deployment to the new image, then **waits for the rollout to succeed** (`rollout status`). If the new pods don't become healthy, this stage fails and alerts you.

> 💡 In many orgs the platform team gives you a **shared library / template** so your Jenkinsfile is just a few lines of config (image name, namespace). But knowing what it does under the hood is what lets you debug it.

**Environment promotion:** typically the pipeline auto-deploys to **dev** on every merge, then to **staging** and **prod** behind a manual approval step (`input` in Jenkins) or a separate pipeline. As a developer you mostly live in the dev/staging flow.

---

## 7. Step 4 — The Kubernetes Manifests You Care About

These describe **how your app runs** on EKS. As a developer you own three simple ones (the platform team handles Ingress/load balancers/scaling policy in most setups).

### `deployment.yaml` — your app + how many copies (validated)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels: { app: payments-api }
  template:
    metadata:
      labels: { app: payments-api }
    spec:
      serviceAccountName: payments-sa        # provided by the platform team (IRSA)
      containers:
        - name: payments-api
          image: 111122223333.dkr.ecr.ap-south-1.amazonaws.com/payments-api:PLACEHOLDER
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef: { name: payments-config }   # non-secret config
            - secretRef:    { name: payments-secrets }  # secret config (DB pw, API keys)
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "dev"
          resources:
            requests: { cpu: "250m", memory: "512Mi" }  # what you normally need
            limits:   { cpu: "500m", memory: "1Gi" }    # hard ceiling
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            initialDelaySeconds: 30
            periodSeconds: 20
```
(The Jenkins `set image` step replaces `PLACEHOLDER` with the real commit tag at deploy time.)

### `service.yaml` — a stable internal address (validated)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments-api
  namespace: dev
spec:
  type: ClusterIP                    # internal; other services call http://payments-api
  selector: { app: payments-api }
  ports:
    - port: 80
      targetPort: 8080
```

### `configmap.yaml` — non-secret config (validated)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payments-config
  namespace: dev
data:
  LOG_LEVEL: "INFO"
  FEATURE_NEW_CHECKOUT: "true"
  DOWNSTREAM_BASE_URL: "http://orders-api.dev.svc.cluster.local"
```

The two developer settings that matter most here:
- **`resources.requests`** — be honest about what your app needs. The scheduler places your pod and the cluster sizes capacity based on these. Too low → your pod gets starved/OOM-killed; too high → wasted money and harder scheduling.
- **Probes** — these are how EKS knows your app is healthy (next section). Get them right and rolling updates are zero-downtime; get them wrong and you'll ship 502s.

---

## 8. Step 5 — Health Checks (wire Spring Boot to probes)

Kubernetes decides *when to send traffic to your pod* and *when to restart it* using two probes — and Spring Boot Actuator gives you the endpoints for free.

Add the dependency:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
Enable the Kubernetes-style probe endpoints in `application.yml`:
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true          # exposes /actuator/health/liveness and /readiness
  endpoints:
    web:
      exposure:
        include: health
```
Now:
- **Readiness probe** (`/actuator/health/readiness`) — "is the app ready to receive traffic?" Kubernetes only routes requests to a pod once this passes. During a rolling update, new pods get traffic **only** after they're ready → no requests hit a half-started app.
- **Liveness probe** (`/actuator/health/liveness`) — "is the app alive, or hung?" If this fails repeatedly, Kubernetes **restarts** the pod.

> 💡 **This is the single biggest developer lever for safe deploys.** Correct readiness probes are what make rolling updates zero-downtime. Set `initialDelaySeconds` high enough for your app's startup (Spring Boot can take 20–40s), or new pods get killed before they finish booting (a "CrashLoopBackOff" you caused yourself).

---

## 9. Step 6 — Config & Secrets the Right Way

Follow **12-factor config**: your image is the *same* everywhere; only the **environment** differs. So never hardcode environment-specific values or secrets in code or the image.

- **Non-secret config** → a **ConfigMap**, injected as env vars via `envFrom.configMapRef`. Spring Boot automatically reads env vars (e.g. `SPRING_DATASOURCE_URL`, or your own `FEATURE_NEW_CHECKOUT`).
- **Secrets** (DB passwords, API keys) → a **Secret**, injected via `envFrom.secretRef`. On EKS these are usually **backed by AWS Secrets Manager** (the platform team wires this up via the External Secrets Operator or the Secrets Store CSI driver) so you never store raw secrets in Git.
- **Never** put secrets in: your code, `application.yml` committed to Git, the Dockerfile, or a ConfigMap.

Spring Boot binding example — an env var `SPRING_DATASOURCE_URL` automatically overrides `spring.datasource.url`. So the same jar connects to the dev DB in dev and the prod DB in prod, purely by env vars supplied by the ConfigMap/Secret.

> 💡 **Rule:** build the image once; configure it per environment through env vars. If you find yourself building a "dev image" and a separate "prod image," something's wrong.

---

## 10. Step 7 — Your Everyday Workflow

Day to day, this is the entire loop:
```
1. git checkout -b feature/x        # branch
2. ...write code, run tests locally (mvn test)...
3. (optional) docker build + docker run   → confirm it containerizes
4. git commit && git push           # push the branch
5. open a Pull Request → review → merge to main
6. Jenkins auto-runs the pipeline on the merge:  build → test → image → push → deploy to dev
7. watch the Jenkins run go green   → your change is live in dev
8. verify on the cluster (next section); promote to staging/prod per your team's process
```
You almost never touch the cluster directly for a normal deploy — you push code, and the pipeline does the rest. You reach for `kubectl` mainly to **verify** and **debug**.

---

## 11. Step 8 — Verify & Debug Your Deployment (the dev kubectl toolkit)

After a deploy, or when something's wrong, these are the commands you'll actually use (all scoped to your namespace with `-n dev`):

```bash
# connect once (if you have direct access; some teams only allow this via a portal/CI)
aws eks update-kubeconfig --name my-cluster --region ap-south-1

# is my new version running?
kubectl -n dev get pods                          # are pods Running / how many restarts?
kubectl -n dev rollout status deploy/payments-api

# see my app's logs (the #1 debugging tool)
kubectl -n dev logs -f deploy/payments-api       # tail live logs
kubectl -n dev logs deploy/payments-api --previous   # logs from a crashed/restarted pod

# WHY is a pod not starting? (events: image pull, probe failures, scheduling)
kubectl -n dev describe pod <pod-name>

# test my service without exposing it publicly — forward it to my laptop
kubectl -n dev port-forward svc/payments-api 8080:80
# then: curl http://localhost:8080/actuator/health

# open a shell inside a running pod to poke around
kubectl -n dev exec -it <pod-name> -- sh

# quick resource check
kubectl -n dev top pods                          # live CPU/memory of my pods
```
**How to read a broken pod's STATUS:**
- `CrashLoopBackOff` → your app starts then exits/crashes → check `logs` (bad config, missing env var, failed DB connection) or a liveness probe firing too early.
- `ImagePullBackOff` → the cluster can't fetch your image → wrong tag/registry, or the image didn't push. Check the tag matches what Jenkins pushed.
- `Pending` → no room to schedule (resources) → usually a platform/capacity issue; check `describe pod`.
- `Running` but 502s from callers → readiness probe wrong, so traffic hit an unready pod.

---

## 12. Step 9 — Rolling Updates & Rollback

When Jenkins updates your Deployment's image, EKS performs a **rolling update** automatically: it starts new pods, waits for their **readiness probe** to pass, shifts traffic to them, then removes old pods — a few at a time, so users see no downtime.

If a deploy goes bad, you (or the pipeline) can **roll back instantly** to the previous version:
```bash
kubectl -n dev rollout undo deploy/payments-api           # back to the previous revision
kubectl -n dev rollout history deploy/payments-api        # see revisions
kubectl -n dev rollout undo deploy/payments-api --to-revision=3   # to a specific one
```
Because your images are tagged by commit SHA, a rollback maps exactly to known-good code. This is *why* immutable image tags matter.

> 💡 If you're on a **GitOps** setup (Argo CD/Flux), you don't run these commands — you **revert the Git commit** that changed the image tag, and the cluster syncs back automatically. Same outcome, Git as the control.

---

## 13. What You DON'T Need to Worry About

Knowing the boundary saves you from rabbit-holing into infra that isn't yours. As a developer, you generally **don't** deal with:
- **Creating/upgrading the cluster**, node groups, or **Karpenter/Cluster Autoscaler** — capacity appears when your pods need it.
- **VPC, subnets, security groups, the AWS Load Balancer Controller** — networking is set up; you just declare a Service.
- **IAM / IRSA setup** — the platform team creates the **ServiceAccount** (e.g. `payments-sa`); you just reference it and get the AWS permissions your app needs.
- **ECR repo creation, cluster monitoring stack, TLS certs, DNS** — provided.
- **Ingress/ALB config** for public exposure — often owned by platform, though you may supply the hostname/path.

Your world is: **the image, the manifests, the config, the health of your own service.** If something outside that breaks, it's usually a platform ticket, not your code.

---

## 14. Common Developer Gotchas

- **`CrashLoopBackOff` right after deploy** — almost always your app failing to start: missing env var/secret, can't reach the DB, or a **liveness probe with too-short `initialDelaySeconds`** killing Spring Boot before it finishes booting. Check `kubectl logs --previous`.
- **Using `:latest`** — makes deploys non-deterministic and rollback impossible. Always tag by commit SHA (the Jenkinsfile does this).
- **No/incorrect readiness probe** — traffic hits pods before they're ready → intermittent 502s during every deploy. Wire it to `/actuator/health/readiness`.
- **`resources.requests` missing or wrong** — pod gets OOM-killed (too low) or won't schedule (too high). Base them on real usage (`kubectl top pods`).
- **Secrets in Git / the image** — never. Use a Secret (backed by AWS Secrets Manager). A leaked key in a Docker image is a real incident.
- **Config baked into the image** — build one image, configure per env via ConfigMap/Secret env vars.
- **Forgetting the image didn't push** — `ImagePullBackOff` means EKS can't find your tag; check the Push stage in Jenkins actually succeeded.
- **Big Docker images / slow builds** — use multi-stage builds and order Dockerfile layers (deps before source) for caching.

---

## 15. Cheat Sheet

**The three files you own**
```
Dockerfile   → multi-stage: build jar (JDK+Maven) → run on slim JRE; order layers for caching
Jenkinsfile  → build & test → docker build → push to ECR (tag=commit SHA) → kubectl set image → rollout status
k8s/         → deployment.yaml (image, replicas, envFrom config/secrets, resources, probes)
               service.yaml (ClusterIP), configmap.yaml (non-secret config)
```
**Local check before pushing**
```bash
docker build -t app:local . && docker run --rm -p 8080:8080 app:local
curl localhost:8080/actuator/health
```
**Verify / debug on EKS (always -n <your-namespace>)**
```bash
kubectl -n dev get pods
kubectl -n dev logs -f deploy/payments-api          # live logs
kubectl -n dev logs deploy/payments-api --previous  # crashed pod's logs
kubectl -n dev describe pod <pod>                   # events: image pull, probes, scheduling
kubectl -n dev port-forward svc/payments-api 8080:80
kubectl -n dev rollout status deploy/payments-api
```
**Rollback**
```bash
kubectl -n dev rollout undo deploy/payments-api      # (or revert the Git commit if GitOps)
```
**Status decoder:** `CrashLoopBackOff`=app crashes on start (check logs/probes) · `ImagePullBackOff`=bad/missing image tag · `Pending`=no capacity · `Running`+502s=readiness probe wrong.

**The whole flow in one line:** *push code → Jenkins builds, tests, and images it, pushes to ECR tagged by commit, and tells EKS to run the new tag → EKS rolling-updates your pods with zero downtime → you verify with `kubectl logs`/`rollout status` and `rollout undo` if needed. You own the Dockerfile, Jenkinsfile, manifests, probes, and config; the platform team owns the cluster underneath.*

---

*Developer-focused reference. All Kubernetes YAML validated with a parser. The platform/infrastructure side of EKS (cluster setup, IAM, networking, autoscaling) is in the separate "Amazon EKS in Depth" guide if you ever need it.*
