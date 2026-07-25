# From Code to Production: CI/CD, Jenkins, Docker, Kubernetes & EKS — A Beginner's Overview

> A ground-up **overview** of how the code you write ends up running reliably in production — automatically. No prior DevOps knowledge assumed. We follow one running analogy (**shipping cargo**) that connects all the pieces, explain each tool in plain language, and show how they fit together in one pipeline. This is the *big picture* first; you can dive into each tool's details later.

---

## Table of Contents
1. [The Problem: Why Any of This Exists](#1-the-problem-why-any-of-this-exists)
2. [The Whole Journey in One Picture](#2-the-whole-journey-in-one-picture)
3. [CI/CD — The Idea](#3-cicd--the-idea)
4. [Jenkins — The Automation Engine](#4-jenkins--the-automation-engine)
5. [Containers & Docker — The Portable Box](#5-containers--docker--the-portable-box)
6. [Kubernetes — The Container Conductor](#6-kubernetes--the-container-conductor)
7. [EKS — Managed Kubernetes on AWS](#7-eks--managed-kubernetes-on-aws)
8. [Putting It All Together — The Full Pipeline](#8-putting-it-all-together--the-full-pipeline)
9. [Who Does What (quick map)](#9-who-does-what-quick-map)
10. [Glossary](#10-glossary)

---

## 1. The Problem: Why Any of This Exists

You've written some code. Now it has to actually *run* — on real servers, reliably, for real users. The old, manual way went like this: build the app by hand, copy the files onto a server, install the right versions of everything, start it, and pray. This breaks constantly:

- **"It works on my machine"** — the server has different versions/settings, so the app behaves differently or won't start.
- **Manual = slow and error-prone** — a human copying files and running commands forgets a step, deploys the wrong version, or does it at 2 a.m. and makes a mistake.
- **One server isn't enough** — real traffic needs many copies across many machines, and something has to keep them all alive, balanced, and updated.

The four things in this guide each solve one part of that:

- **CI/CD** — *automate* the build → test → deploy steps so no human copies files by hand.
- **Jenkins** — the *tool that runs* that automation.
- **Docker (containers)** — *package* the app so it runs identically everywhere (kills "works on my machine").
- **Kubernetes / EKS** — *run and manage* many containers across many machines (keeps them alive, balanced, updated).

> 💡 **One sentence:** together they turn "a human manually copies code to a server and hopes" into "you push code, and it's automatically built, tested, packaged, and rolled out across a fleet of machines with no downtime."

---

## 2. The Whole Journey in One Picture

Here's the trip your code takes, start to finish. Don't worry about the words yet — we'll unpack each one.

```
  You                Git             Jenkins                         Docker Registry        Kubernetes (on EKS)
  ┌────────┐  push   ┌──────┐ trigger ┌───────────────────────────┐  push image  ┌────────┐  deploy  ┌──────────────┐
  │ write  │ ──────► │ repo │ ──────► │ build → test → make image │ ───────────► │  ECR   │ ───────► │ runs your app│
  │ code   │         └──────┘         └───────────────────────────┘              └────────┘          │ on a fleet   │
  └────────┘                          (this whole box = the CI/CD pipeline,                           │ of machines  │
                                       run by Jenkins)                                                └──────────────┘
                                                                                                          │
                                                                                                      users hit it
```

Read it as a sentence: **you push code → Jenkins automatically builds and tests it, packages it into a container image, and stores that image → then tells Kubernetes to run the new version → Kubernetes rolls it out across many machines with no downtime → users get the update.**

---

## 3. CI/CD — The Idea

**CI/CD is not a tool — it's a practice**: automating the path from "code written" to "code running," as a series of steps called a **pipeline**. The letters:

### CI — Continuous Integration
Every time a developer pushes a code change, it's **automatically built and tested**. On a team, everyone's changes are merged frequently (continuously integrated) into one shared branch, and each merge kicks off an automatic **build + automated tests**. The goal: **catch bugs the moment they're introduced**, and keep the shared code always working — instead of discovering a week later that two people's changes don't fit together.

### CD — Continuous Delivery / Deployment
After CI passes, the tested code is **automatically packaged and moved toward production**. The second "D" has two flavors:
- **Continuous *Delivery*** — the release is prepared automatically and waits for a human to click "deploy to production" (a safety gate).
- **Continuous *Deployment*** — fully automatic, all the way to production, no human click.

### The pipeline
A **pipeline** is just the ordered list of automated stages, e.g.:
```
  commit → build → test → package (make image) → deploy → live
     if any stage fails, the pipeline STOPS and tells you — bad code never reaches production
```

> 🏭 **Analogy — a factory assembly line for code.** Raw materials (your code change) enter one end; each station does one job (build it, test it, box it); if any station finds a defect, the line halts and flags it; what comes out the other end is a finished, tested product ready to ship. CI/CD is that assembly line; the tools below are the machines on it.

---

## 4. Jenkins — The Automation Engine

CI/CD is the *idea*; **Jenkins is a tool that actually runs it**. It's an open-source **automation server** — a program that sits and watches your code repository, and when something changes, it runs your pipeline stages automatically.

How it works, plainly:
- You describe your pipeline in a file (a **Jenkinsfile**) that lists the stages: "build, then test, then make an image, then deploy."
- Jenkins is **triggered** when you push code (via a webhook from Git) — or on a schedule.
- It then **runs each stage in order**, on worker machines it manages. If a stage fails (a test breaks), it stops and notifies you; if all pass, it proceeds to deploy.
- It shows you a dashboard of every run — green (passed) or red (failed).

**Where it sits:** Jenkins is the **conductor of the CI/CD pipeline** — it doesn't run your app in production; it *prepares and ships* your app. (Common alternatives you'll hear: GitHub Actions, GitLab CI, CircleCI, Argo CD. Jenkins is the classic, most widely known one.)

> 🤖 **Analogy — the factory foreman.** If CI/CD is the assembly line, Jenkins is the foreman (or the robot) who starts the line when materials arrive, runs each station in order, stops everything if a defect is found, and reports what happened.

---

## 5. Containers & Docker — The Portable Box

Before Kubernetes, you must understand **containers**, because Kubernetes exists to manage them.

**The problem containers solve:** your app needs a specific environment — a certain language runtime, specific library versions, config. On your laptop it's all set up; on the server it might not be → "works on my machine." A **container** fixes this by **packaging your app together with everything it needs to run** (its runtime, libraries, dependencies, config) into one sealed, portable unit. That unit runs **identically** on your laptop, a teammate's laptop, a test server, and production — because it carries its whole environment with it.

**Docker** is the most popular tool for building and running containers. Key words:
- **Image** — the **blueprint/template**: a read-only package of your app + its environment. Built from a recipe file called a **Dockerfile**.
- **Container** — a **running instance** of an image (you can run many containers from one image, like many houses from one blueprint).
- **Registry** — a **warehouse for images** (e.g., Docker Hub, or **AWS ECR** — Elastic Container Registry). You *push* images there and *pull* them from there to run.

**Container vs Virtual Machine (VM):** a VM includes a whole guest operating system (heavy, slow to start — minutes). A container **shares the host's OS kernel** and packages only the app + its dependencies (lightweight, starts in seconds). That lightness is why you can run *hundreds* of containers on one machine — and why Kubernetes is needed to manage them all.

> 📦 **Analogy — a shipping container.** Before standardized shipping containers, loading a ship meant hand-packing odd-shaped cargo — slow and unreliable. The steel container changed everything: pack your goods once, and that identical box moves seamlessly from truck to crane to ship to train, anywhere in the world, because everything is built to the same standard. A software container is the same idea: pack your app once, and it runs the same on any machine. (This is literally where the name comes from — and why Docker's logo is a whale carrying containers.)

---

## 6. Kubernetes — The Container Conductor

Now you have containers. In production you don't run one — you run **many** copies of **many** apps across **many** machines. Something has to: place containers onto machines, restart them when they crash, run more copies when traffic spikes, load-balance across them, and update them without downtime. Doing that by hand is impossible. **Kubernetes (often written "K8s") is the system that does it automatically** — it's a **container orchestrator**.

**The core idea — you declare, Kubernetes reconciles.** You don't run commands like "start a container here." Instead you **declare the desired state**: "I want 5 copies of this app running at all times, using this image." Kubernetes constantly compares reality to that declaration and **fixes any difference** — this is the single most important concept.

The main parts, plainly:
- **Cluster** — the whole set of machines Kubernetes manages, working as one.
- **Node** — a single worker machine (a server/VM) in the cluster that actually runs your containers.
- **Control plane** — the **brain** of the cluster. It makes all the decisions (where to place things, what to restart) and holds the desired state. You talk to it; it commands the nodes.
- **Pod** — the **smallest unit** Kubernetes runs: a wrapper around one container (sometimes a few tightly-coupled ones). Pods are **disposable** — Kubernetes creates and destroys them freely.
- **Deployment** — where you **declare what you want**: which image, how many copies (**replicas**). It manages rolling out new versions and keeping the right number of pods alive.
- **Service** — a **stable address + load balancer**. Because pods come and go (with changing IPs), a Service gives a fixed front door and spreads incoming traffic across all the healthy pods.

**What you get from this (the payoff):**
- **Self-healing** — a container crashes or a machine dies? Kubernetes automatically starts replacements elsewhere to restore your declared count.
- **Scaling** — need more capacity? Change "5 replicas" to "20" (or let it autoscale on load), and Kubernetes spins up more.
- **Rolling updates (zero downtime)** — deploying a new version, Kubernetes replaces old pods with new ones **gradually**, checking each new one is healthy before removing an old one — so users never see an outage. If the new version is broken, it can **roll back**.
- **Load balancing** — traffic is spread across all copies automatically.

> 🎼 **Analogy — an orchestra conductor** (or a shipping-yard manager). You have a huge fleet of containers and many machines. Kubernetes is the conductor: it decides which musician (machine) plays which part (container), keeps the whole thing in sync, brings in a substitute instantly if someone stops (self-healing), adds players when the piece needs more sound (scaling), and swaps in new sheet music mid-performance without the audience noticing (rolling update). You just hand it the score ("I want it to sound like *this*") — the desired state — and it makes reality match.

---

## 7. EKS — Managed Kubernetes on AWS

Kubernetes is powerful but **hard to run yourself** — especially the **control plane** (the brain), which must be highly available, secured, patched, backed up, and upgraded. Getting that wrong takes down your whole cluster.

**EKS (Elastic Kubernetes Service) is Amazon's *managed* Kubernetes.** It's the same Kubernetes — but **AWS runs and maintains the hard part (the control plane) for you**: they keep the brain healthy, patched, and highly available across data centers. You just focus on running your apps on the worker nodes.

What EKS gives you:
- **Managed control plane** — AWS operates the brain; you don't babysit it.
- **Worker nodes on AWS** — your containers run on AWS machines (EC2 servers you manage, or **Fargate**, where AWS even runs the machines for you — "serverless" nodes).
- **Tight AWS integration** — pulls images from **ECR** (AWS's image registry), uses AWS load balancers for Services, AWS **IAM** for permissions, and AWS networking (VPC).

> 🏗️ **Analogy — renting a managed shipping yard vs building your own.** Kubernetes is the shipping-yard system. You *could* buy the land, build the cranes, and hire staff to run it (self-managed Kubernetes) — but that's a huge, risky operation. EKS is renting a fully-staffed, professionally-run yard from Amazon: the yard works exactly the same way (it's real Kubernetes), but the operator handles the exhausting infrastructure so you just bring your cargo (apps).

**In short:** EKS = Kubernetes, hosted and operated by AWS, so you get all of Kubernetes' power without running the fragile brain yourself.

---

## 8. Putting It All Together — The Full Pipeline

Now the whole thing, end to end — this is the payoff. Watch how each tool hands off to the next:

```
1. YOU push code to Git (e.g., GitHub).
        │  (a webhook notifies Jenkins)
        ▼
2. JENKINS wakes up and runs the CI/CD pipeline:
        ├─ checkout the code
        ├─ BUILD it (compile)
        ├─ TEST it (automated tests)              ← if this fails, STOP — bad code never ships
        ├─ package it into a DOCKER IMAGE
        └─ PUSH the image to a registry (AWS ECR)
        │
        ▼
3. JENKINS tells KUBERNETES (running on EKS) to use the new image:
        "update the Deployment to image version 2"
        │
        ▼
4. KUBERNETES (EKS) performs a ROLLING UPDATE:
        ├─ pulls the new image from ECR
        ├─ starts new pods, health-checks them
        ├─ shifts traffic to the healthy new pods
        └─ removes the old pods   ← zero downtime; can ROLL BACK if the new version misbehaves
        │
        ▼
5. Your app's new version is LIVE, running as many copies across the EKS cluster,
   load-balanced, self-healing. Users get the update seamlessly.
```

**The roles, said as one story:** *CI/CD is the assembly-line practice; Jenkins is the foreman running that line — building, testing, and boxing your app into a Docker container image; Docker is the standardized box that runs the same everywhere; Kubernetes is the conductor that runs and manages a fleet of those boxes across many machines, keeping them alive, scaled, and updated without downtime; and EKS is Amazon running Kubernetes' fragile brain for you so you don't have to.*

---

## 9. Who Does What (quick map)

| Piece | What it is | Its one job | Analogy |
|:--|:--|:--|:--|
| **CI/CD** | a practice (not a tool) | automate build → test → deploy as a pipeline | the assembly line |
| **Jenkins** | an automation server | *run* the pipeline when you push code | the factory foreman |
| **Docker / container** | a packaging tool | package the app to run identically everywhere | the standardized shipping box |
| **Image / Registry (ECR)** | template / warehouse | store & distribute the packaged app | blueprint / warehouse of boxes |
| **Kubernetes** | a container orchestrator | run & manage many containers across many machines | the orchestra conductor |
| **EKS** | managed Kubernetes on AWS | run Kubernetes' brain *for* you | a rented, fully-staffed shipping yard |

**The clean mental split:** **Jenkins gets your app *ready and shipped* (build/test/package); Kubernetes *runs and manages* it in production; EKS is where that Kubernetes lives (on AWS); Docker is the format everything travels in; CI/CD is the name for the whole automated flow.**

---

## 10. Glossary

- **CI (Continuous Integration)** — automatically build & test every code change as it's merged.
- **CD (Continuous Delivery/Deployment)** — automatically package & release tested code toward/into production.
- **Pipeline** — the ordered set of automated stages (build → test → package → deploy).
- **Jenkins** — an automation server that runs your CI/CD pipeline on each code push.
- **Jenkinsfile** — the file describing your pipeline's stages (pipeline-as-code).
- **Webhook** — an automatic notification (e.g., Git → Jenkins) that triggers the pipeline.
- **Container** — an app packaged with everything it needs, running identically anywhere.
- **Docker** — the most popular tool to build and run containers.
- **Image** — the read-only template/blueprint a container is created from.
- **Dockerfile** — the recipe used to build an image.
- **Registry (Docker Hub / ECR)** — a warehouse where images are stored and pulled from.
- **Kubernetes (K8s)** — a system that runs and manages containers across many machines (orchestration).
- **Cluster** — the whole group of machines Kubernetes manages as one.
- **Node** — a single worker machine in the cluster that runs containers.
- **Control plane** — the "brain" of Kubernetes that makes decisions and holds the desired state.
- **Pod** — the smallest unit Kubernetes runs; wraps one (or a few) container(s).
- **Deployment** — where you declare the desired state (which image, how many replicas).
- **Replica** — one of the identical copies of your app pod.
- **Service** — a stable network address that load-balances across pods.
- **Desired state** — what you declare you want; Kubernetes continuously makes reality match it.
- **Self-healing** — Kubernetes automatically replaces crashed containers / failed nodes.
- **Rolling update** — gradually replacing old pods with new ones for zero-downtime deploys.
- **Rollback** — reverting to the previous version if a new one is bad.
- **EKS (Elastic Kubernetes Service)** — AWS's managed Kubernetes (AWS runs the control plane).
- **ECR (Elastic Container Registry)** — AWS's image registry.
- **Fargate** — AWS mode where it runs the worker machines for you ("serverless" nodes).

---

*A beginner's overview. Each tool here — Jenkins pipelines, Docker, Kubernetes objects, EKS setup — has deep details to explore next; this guide is the map so those details have somewhere to land.*
