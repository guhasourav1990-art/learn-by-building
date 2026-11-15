# Learn by building

A simple, plain-language guide to **55 projects** that teach cloud, platform engineering, AI infrastructure and system design. Each project has a **diagram**, and says what you build, why it matters, the steps, and how you know you are done.

The lists run from first steps to **industry-grade patterns** (lists 6 and 7) that large companies rely on. Come back to those when you want a reference for real design reviews at work. They teach patterns, not any company's internal design.

The best way to learn this work is to build small real things. This repo is the list, with the "why" explained in the simplest way I can.

## How to use it

1. Pick **one** project. One strong project beats five half-done ones.
2. Read its page. Do the steps in order.
3. Run it on your own laptop first (free tools, no big cloud bill).
4. Write down what broke and why. That is the real learning.
5. Tick it off and pick the next one.

Each project has a level:

| Level | Meaning |
|---|---|
| 🟢 Beginner | A few hours. No prior knowledge of the topic |
| 🟡 Intermediate | A weekend. You know the basics |
| 🔴 Advanced | Several weekends. You have built similar things before |

## The seven lists

**Foundations (learn the building blocks)**

| List | Projects | Best for |
|---|---|---|
| [1. Cloud foundations](01-cloud-foundations.md) | 10 | Understanding how real cloud systems are put together |
| [2. AI + DevOps + Cloud](02-ai-devops-cloud.md) | 5 | Adding AI to operations work in a sensible way |
| [3. AI infrastructure](03-ai-infrastructure.md) | 5 | Running AI models in production |
| [4. System design](04-system-design.md) | 10 + 27 concepts | Thinking about big systems and passing design interviews |
| [5. AI agents and Claude](05-ai-agents-and-claude.md) | 5 | Building useful things with AI assistants |

**Industry-grade (niche patterns for real systems)**

| List | Projects | Best for |
|---|---|---|
| [6. Industry system design](06-industry-system-design.md) | 12 | Outbox, ledger, cells, sagas, safe migrations, progressive delivery and more |
| [7. Industry AI infrastructure](07-industry-ai-infrastructure.md) | 8 | LLM gateway, GPU fair-share, prefix-aware routing, safe model rollout, agent guardrails |

**Explainers (read before you build)**

| Page | Best for |
|---|---|
| [8. AIDLC explained](08-aidlc-explained.md) | Understanding the AI Development Lifecycle: AI at every stage, held to the same pull request, checks and approval as a person |

Lists 1-3 and 5 come from public posts, rewritten in my own words. Lists 4, 6 and 7 and the explainer are my own selection.

## A suggested order if you are not sure where to start

1. 🟢 Secure two-layer network (list 1, project 1)
2. 🟢 URL shortener (list 4, project 1)
3. 🟡 Terraform pipeline (list 1, project 5)
4. 🟡 Run a small AI model on Kubernetes (list 3, project 2)
5. 🟡 AI incident helper (list 2, project 1)

## Where the ideas came from

The lists come from public social media posts and short guides that I saved over time. I rewrote every project in my own words and added the explanations, steps and "done when" checks. List 4's ten projects and 27 concepts, and all of lists 6 and 7, are my own selection of well-known industry patterns. Nothing here is copied, and no company's internal work is used.

## Going deeper

These lists are the beginner-friendly versions. For in-depth guides with the problem solved, architecture diagrams, build phases and failure modes, see [ai-infra-projects](https://github.com/guhasourav1990-art/ai-infra-projects) (AI infrastructure and AIDLC) and the [platform-as-a-product map](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/platform-as-a-product.md).

## How this connects to my other repos

- [platform-architecture](https://github.com/guhasourav1990-art/platform-architecture): the decisions behind a platform and a system-design track.
- [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules): reusable Terraform modules.
- [infra-live](https://github.com/guhasourav1990-art/infra-live): how a product team uses those modules.
- [gitops-apps](https://github.com/guhasourav1990-art/gitops-apps): how applications are delivered.

Projects on these lists that are already built in those repos say so. Everything else is a plan, marked 🎯, until it exists.

## Honest status

All projects here are **🎯 plans to learn from**. None is claimed as finished work. When I build one, it gets its own repo and this page links to it.
