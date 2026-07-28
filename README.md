# GitLab Runner

## ১. GitLab Runner কী?

GitLab Runner হলো একটি **lightweight application (tool)**, যেটা GitLab CI/CD pipeline-এর মধ্যে থাকা **jobs**-গুলো execute করে।

সহজ ভাষায় — যখন তুমি `.gitlab-ci.yml` ফাইলে কোনো pipeline define করো (build, test, deploy stage), তখন সেই stage-গুলোর কাজ **কোথায় execute হবে** — সেটা handle করে Runner।

- **GitLab** = orchestrator (কোন job কখন run হবে, সেটা ঠিক করে)
- **Runner** = executor/worker (আসল কাজ করে — code checkout, build, test, deploy run করে)

সহজ একটা উদাহরণ — GitLab হলো "ম্যানেজার" যে বলে "এই কাজটা করো", আর Runner হলো "কর্মী" যে আসলে কাজটা করে।

---

## ২. Runner কি কোনো tool?

হ্যাঁ, Runner একটি **standalone application** — Go language-এ লেখা, open source (GitLab-এরই নিজস্ব project)।

- এই tool-টা তুমি server-এ, local machine-এ, VM-এ, container-এ, এমনকি Kubernetes cluster-এও install/register করতে পারো।
- Runner নিজে GitLab instance-এর সাথে continuously connected থাকে, আর check করতে থাকে "নতুন কোনো job আছে কিনা" (polling)।

---

## ৩. Runner কীভাবে কাজ করে (Workflow)

#### ১. Developer কোড push করে GitLab repository-তে
#### ২. `.gitlab-ci.yml` ফাইল অনুযায়ী pipeline trigger হয়
#### ৩. GitLab server pipeline থেকে jobs তৈরি করে, আর সেগুলো একটা **queue**-তে রাখে
#### ৪. Registered Runner-গুলো GitLab-কে বারবার জিজ্ঞেস করে — "আমার জন্য কোনো job আছে?"
#### ৫. job পেলে, Runner সেই job-টাকে তার **executor** (Docker, Shell ইত্যাদি) দিয়ে run করে
#### ৬. Result (success/fail/log) GitLab-কে পাঠিয়ে দেয়, যা তুমি pipeline-এর UI-তে দেখতে পাও

---

## ৪. Runner-এর ধরন (Types) — Scope অনুযায়ী

Runner **কোন level-এ available**, তার ভিত্তিতে ৩ ভাবে ভাগ করা হয়:

### ক) Shared Runner
- GitLab.com (অথবা self-hosted GitLab instance)-এ **admin** কর্তৃক দেওয়া হয়
- **সব project** এটা ব্যবহার করতে পারে
- Public/free project-এর জন্য GitLab.com-এ ডিফল্টভাবেই shared runner থাকে

### খ) Group Runner
- একটা নির্দিষ্ট **group**-এর ভেতরে থাকা সব project এটা ব্যবহার করতে পারবে
- Group admin এটা সেটআপ করে

### গ) Project (Specific) Runner
- একটা **নির্দিষ্ট project**-এর জন্য dedicated
- নিজের server-এ install করে নির্দিষ্ট project-এ register করলে সেটা হয় specific runner
- Sensitive/private project-এর জন্য এটাই সবচেয়ে ভালো (security control বেশি থাকে)

---

## ৫. Runner Executor কী? (গুরুত্বপূর্ণ ধারণা)

Executor বলে দেয় — Runner **কোন environment-এ** job run করবে। Registration-এর সময় এটা বেছে নিতে হয়।

| Executor | কাজের ধরন |
|---|---|
| **Shell** | সরাসরি host machine-এর shell-এ run হয় (দ্রুততম, তবে isolation কম) |
| **Docker** | প্রতিটা job একটা নতুন Docker container-এ run হয় (clean, isolated, সবচেয়ে জনপ্রিয়) |
| **Docker Machine (Autoscaling)** | চাহিদা অনুযায়ী নতুন VM নিজে থেকে তৈরি করে, খরচ কম |
| **Kubernetes** | Kubernetes cluster-এর pod হিসেবে job run হয় (বড় স্কেলের CI/CD-র জন্য সেরা) |
| **SSH** | Remote machine-এ SSH করে job run করে |
| **VirtualBox / Parallels** | সম্পূর্ণ virtual machine-এর ভেতরে isolated job run হয় |
| **Custom** | নিজের script দিয়ে custom execution logic ঠিক করা যায় |

**পরামর্শ:** আধুনিক প্রজেক্টগুলোতে সাধারণত **Docker executor** ব্যবহার করা হয়, কারণ এটা clean, reproducible এবং isolated environment দেয়।

---

## ৬. Runner Registration (কীভাবে সেটআপ করা হয়)

মূল ধাপগুলো:

#### ১. Runner application install করো (Linux/Windows/Mac/Docker)
#### ২. GitLab project অথবা group-এ গিয়ে **Settings > CI/CD > Runners** থেকে registration token সংগ্রহ করো
#### ৩. এই command চালাও:
   ```bash
   gitlab-runner register
   ```
৪. Prompt অনুযায়ী দাও:
   - GitLab instance URL
   - Registration token
   - Description/name
   - Tags (ঐচ্ছিক)
   - Executor type (docker/shell ইত্যাদি)

৫. Register হয়ে গেলে Runner-এর সব তথ্য একটা config file-এ save হয় — **`config.toml`**

---

## ৭. config.toml — Runner-এর "মস্তিষ্ক"

এই ফাইলে সব configuration থাকে — কোন executor, ডিফল্ট কোন docker image, একসাথে কয়টা job run হবে (concurrent), ইত্যাদি।

উদাহরণ:
```toml
concurrent = 4

[[runners]]
  name = "my-runner"
  url = "https://gitlab.com/"
  executor = "docker"
  [runners.docker]
    image = "node:20"
```

---

## ৮. Tags — job-কে সঠিক Runner-এ পাঠানোর system

Runner register করার সময় tag দেওয়া যায় (যেমন: `docker`, `production`, `linux`)।

`.gitlab-ci.yml`-এ job-এর ভেতর একই tag উল্লেখ করলে, **শুধু matching tag থাকা Runner**-ই সেই job run করবে:

```yaml
build-job:
  tags:
    - docker
    - linux
  script:
    - echo "Building..."
```

এটা তখন কাজে লাগে যখন একাধিক Runner থাকে, আর নির্দিষ্ট job-কে নির্দিষ্ট machine/environment-এ পাঠাতে চাও (যেমন GPU server, staging server ইত্যাদি)।

---

## ৯. Concurrent Jobs

`config.toml`-এ `concurrent` value দিয়ে বলা হয় — একটা Runner একসাথে **কয়টা job সমান্তরালে (parallel)** run করতে পারবে। বেশি CPU/RAM থাকলে বেশি concurrent job handle করা যায়, ফলে build/deployment দ্রুত হয়।

---

## ১০. Shared vs Specific Runner — কখন কোনটা ব্যবহার করবে

| পরিস্থিতি | সেরা পছন্দ |
|---|---|
| ছোট/personal project, দ্রুত setup দরকার | Shared Runner (GitLab.com-এর ডিফল্ট) |
| একাধিক project, একই team | Group Runner |
| Sensitive/private client project | Specific Runner (self-hosted) |
| Heavy build/GPU/custom hardware দরকার | Specific Runner (নিজের server-এ) |

---

## ১১. Autoscaling Runner (Advanced)

Production level-এ অনেক সময় fixed runner রাখা খরচসাপেক্ষ হয়ে যায়। তাই **Docker Machine executor** অথবা **Kubernetes executor** দিয়ে autoscaling করা হয় — job আসলে automatically নতুন instance/pod তৈরি হয়, কাজ শেষ হলে automatically destroy হয়ে যায়। এতে খরচ কম হয় এবং scale করা সহজ হয়।

---

## ১২. Security-সংক্রান্ত বিবেচনা

- Shared runner-এ **sensitive credentials/secrets** রাখা ঝুঁকিপূর্ণ (কারণ একাধিক project এটা share করে)
- Specific/self-hosted runner হলে তুমি environment পুরোপুরি নিয়ন্ত্রণ করতে পারো
- Secret manage করার জন্য `CI/CD Variables` (masked/protected) ব্যবহার করা উচিত, hardcode করা যাবে না
- Docker executor-এ privileged mode enable করলে ঝুঁকি থাকে (Docker-in-Docker ব্যবহার করলে সতর্ক থাকতে হবে)

---

## ১৩. দ্রুত সারাংশ (Cheat-Sheet)

- **GitLab Runner = job execute করার tool/application**
- **৩ ধরনের scope:** Shared, Group, Specific/Project
- **Executor** ঠিক করে কীভাবে/কোথায় job run হবে: Docker, Shell, Kubernetes, SSH, VM, Custom
- **`config.toml`** = runner-এর configuration file
- **Tags** = নির্দিষ্ট job-কে নির্দিষ্ট runner-এ পাঠানোর উপায়
- **Concurrent** = একসাথে কয়টা job সমান্তরালে চলবে সেই ক্ষমতা
- **Autoscaling** = চাহিদা অনুযায়ী runner instance স্বয়ংক্রিয়ভাবে তৈরি/ধ্বংস হওয়া

---

## ১৪. বাস্তব উদাহরণের Flow

```
Developer কোড push করে
      ↓
GitLab pipeline trigger হয় (.gitlab-ci.yml অনুযায়ী)
      ↓
job queue-তে যায়
      ↓
Registered Runner (matching tag/executor) job pick করে
      ↓
Docker container চালু হয় (যদি docker executor হয়)
      ↓
Script run হয় (build/test/deploy)
      ↓
Result GitLab-এ report হয় → Pipeline UI-তে green/red দেখা যায়
```

---

**পরবর্তী ধাপের পরামর্শ:** নিজের VPS/local machine-এ একটা test Runner install-register করে, একটা simple `.gitlab-ci.yml` দিয়ে "Hello World" job run করে দেখলে concept-টা সম্পূর্ণভাবে পরিষ্কার হয়ে যাবে বাস্তবে।
