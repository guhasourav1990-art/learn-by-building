# List 3: AI infrastructure (5 projects)

These projects teach how AI models actually run in production: where they live, how they scale, and what they cost.

> **The big idea:** a model is a very large program that needs special hardware (GPUs) and a lot of memory. "AI infrastructure" means making that program fast, reliable and affordable for many users at once.

## Words you will see

| Word | Simple meaning |
|---|---|
| Inference | Using a trained model to answer a question |
| GPU | A chip that does the maths for models very fast |
| Token | A small piece of text (about three-quarters of a word) |
| KV cache | The model's short-term memory for the current conversation |
| Autoscaling | Adding or removing machines automatically as demand changes |

---

## 1. Dockerfile writer with a local model 🟢

```mermaid
flowchart LR
  P["Project files"] --> S["Python script"]
  S --> M["Local model (Ollama)"]
  M --> DF["Dockerfile"]
  DF --> B["docker build"]
  B --> T{"Does it run?"}
```

*A model on your laptop writes a Dockerfile, and you test the result.*
- **What you build:** a small script that uses a model running on your laptop to write a Dockerfile for a project.
- **Why it matters:** it is the easiest way to run a model yourself and see how it behaves.
- **Steps:** 1) Install Ollama. 2) Download a small open model. 3) Write a Python script that reads a project's files and asks the model for a Dockerfile. 4) Build the image and see if it runs.
- **You learn:** running models locally, prompting, checking AI output.
- **Done when:** it produces a working Dockerfile for two different sample projects.

## 2. LLM serving on Kubernetes 🔴

```mermaid
flowchart LR
  C["Clients"] --> RT["Router / ingress"]
  RT --> R1["Model replica 1"]
  RT --> R2["Model replica 2"]
  R1 --> MT["Metrics: speed, errors"]
  R2 --> MT
  MT --> D["Dashboard"]
```

*Several copies of the model behind a router, with measurements.*
- **What you build:** a model served on Kubernetes with several copies, routing and monitoring.
- **Why it matters:** this is how companies serve models to many people.
- **Steps:** 1) Start a local Kubernetes cluster (kind). 2) Install a serving engine such as vLLM (or Ollama as a stand-in). 3) Deploy it with Helm, with two replicas. 4) Send traffic and watch speed and errors. 5) Write down how many tokens per second you get.
- **You learn:** serving engines, replicas, routing, the KV cache, measuring speed.
- **Done when:** you have a table: requests per second, time to first token, tokens per second.
- **In my repos:** planned as `llm-serving-on-k8s` in the [roadmap](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/roadmap/projects.md).

## 3. DevOps and AIOps together 🟡

```mermaid
flowchart LR
  APP["App on Kubernetes"] --> MON["Monitoring"]
  MON --> DT{"Detect: rules first, then a model"}
  DT --> AL["Alert with context"]
  DT --> AC["Safe automatic action"]
```

*Start with rules; add a model where rules are not enough.*
- **What you build:** a system that watches itself, spots problems and starts a response.
- **Why it matters:** modern platforms cannot rely on people watching dashboards all day.
- **Steps:** 1) Run a small app on Kubernetes with monitoring. 2) Break it on purpose. 3) Use rules (and then a model) to detect the problem. 4) Trigger an alert or an automatic safe action.
- **You learn:** monitoring, alert quality, where AI helps and where plain rules are enough.
- **Done when:** a planted failure triggers the right alert with useful context.

## 4. GPU autoscaling for inference 🔴

```mermaid
flowchart LR
  TR["Traffic"] --> MS["Model service"]
  MS --> SG["Signal: requests in flight or queue length"]
  SG --> AS{"Autoscaler"}
  AS -->|"busy"| UP["More copies"]
  AS -->|"quiet"| DN["Fewer copies"]
```

*Copies follow the traffic, because GPUs are expensive.*
- **What you build:** model serving that adds and removes copies as requests go up and down.
- **Why it matters:** GPUs are expensive. You only want to pay for what you use.
- **Steps:** 1) Deploy a model server (for example with KServe). 2) Pick a signal to scale on (queue length or requests in flight). 3) Send a burst of traffic. 4) Watch copies increase, then decrease.
- **You learn:** autoscaling signals, cold starts, cost versus speed.
- **Done when:** the number of copies follows your traffic, and you know what a scale-up costs in waiting time.
- **Tip:** use a CPU stand-in locally. Learn the idea first, then change to GPUs.

## 5. Scale to zero 🔴

```mermaid
flowchart LR
  ID["Idle: 0 copies running"] -->|"request arrives"| KD["KEDA wakes the service"]
  KD --> WU["Start 1 copy: cold start wait"]
  WU --> AN["Answer the request"]
  AN -->|"no traffic for a while"| ID
```

*Pay nothing when idle; accept a short wait on the first request.*
- **What you build:** model serving that turns completely off when nobody is using it, and wakes up on the next request.
- **Why it matters:** an idle GPU still costs money. Scaling to zero can save most of it.
- **Steps:** 1) Install KEDA (event-driven autoscaling). 2) Scale the model server to zero when idle. 3) Send a request and time the wake-up. 4) Decide which workloads can afford the wait.
- **You learn:** event-driven scaling, cold-start trade-offs.
- **Done when:** the app sits at zero copies when idle and answers the next request, and you wrote down the wait.

---

## What to measure in every AI infrastructure project

| Measure | Why |
|---|---|
| Time to first token | How long a user waits before anything appears |
| Tokens per second | How fast the answer flows |
| Cost per million tokens | Whether it is affordable |
| Idle time | Money spent on nothing |

*Idea source: a public list of five AI infrastructure projects, rewritten in my own words with added explanations and checks.*
