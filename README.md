<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="An open pull request: Raedin Khaled Sakhri, backend-focused full-stack engineer, into your team. Passed: Java and Spring Boot, 2 open-source PRs merged, M.Sc. in Computer Science completed. In progress: M.Sc. in AI.">
</picture>

# Hi, I'm Raedin

I'm a **backend-focused full-stack engineer with a growing interest in AI engineering**, looking for my first full-time engineering role. I wrote this page as a pull request to your team: what I would add, the work behind it, and what is still a draft.

📍 Linz, Austria · open to roles in Austria, Germany, and Bosnia and Herzegovina

[![LinkedIn](https://shieldcn.dev/badge/Let's%20connect-0077b5.svg?font=jetbrains-mono&logo=ri%3ABsLinkedin&statusDot=true)](https://www.linkedin.com/in/raedin-khaled-s-167850232/) [![Hugging Face](https://shieldcn.dev/badge/Research%20models.svg?font=jetbrains-mono&logo=huggingface&brand=huggingface&statusDot=true)](https://huggingface.co/raedinkhaled)

## Description: how I got here

After my computer science degrees in Sétif, Algeria, I started a retail business and spent four years importing goods, negotiating with suppliers and selling to customers. Software never left the picture: I kept learning and took on freelance projects alongside the shop. That chapter ended in October 2026, and I'm now ready to put my full working week into engineering, in a team I can learn from and contribute to.

```text
o  next  your team
|
*  2026  two open-source PRs merged
|\
| *  2022-2026  retail business, plus
| |             some software projects
* |  2022-now   M.Sc. in AI, JKU Linz
|/              (part-time, ongoing)
*  2022  M.Sc. in Data Engineering
|        and Web Technologies
*  2020  B.Sc. in Computer Science
```

## Diff: tech stack

```diff
@@ Backend @@
+ Java, Spring Boot, Spring Security
+ REST APIs, SQL, PostgreSQL
@@ Web and mobile @@
+ TypeScript, Angular, Flutter, Dart
+ React, Next.js, MongoDB (personal)
@@ AI research, academic @@
+ Python, PyTorch, Keras/TensorFlow
+ Hugging Face Transformers
@@ Tools @@
+ Git, Linux, Docker, Claude Code, Codex
@@ Still learning @@
! LangChain, LangGraph, RAG
! vector databases, Ollama
```

**Spoken languages:** Bosnian and Arabic (native), English and French (C1), German (A1, actively learning).

## Files changed: selected work

### GME, vehicle service platform
*Freelance development project, ended August 2026 · Spring Boot, Redis, WebSocket, Angular*

Worked on moving an existing Django backend, written by another developer, to Spring Boot. I implemented the WebSocket dispatch that pushes each job request to available mechanics, and the Redis-backed OTP data and caching. I also worked on the Angular Signals admin dashboard. The code is private.

### Agent Orchestrator
*Open source · two merged pull requests*

I planned both fixes and directed AI coding agents through them. Other contributors reviewed and approved the results.

- [#8515](https://github.com/OrchestratorInc/agent-orchestrator/pull/8515): automatic reviews now skip draft pull requests until they are marked ready.
- [#8041](https://github.com/OrchestratorInc/agent-orchestrator/pull/8041): the chat shows a Claude model's real context window during its first turn, and discards an outdated reading if you switch models meanwhile.

### Stationex
*Private project · Java, Spring Boot*

I'm the sole maintainer. I develop it with AI assistance and make the architecture decisions myself. I chose one modular application to keep cost and maintenance manageable for one person, with room to extract services if growth ever calls for it.

### Jijel Wildfires
*Personal project · Next.js, React, TypeScript, MapLibre GL JS*

An Arabic site for exploring satellite evidence from the August 2026 wildfires in Jijel, Algeria, through a map, a timeline and a data explorer. [Live site](https://jijel-fires.vercel.app/) · [Repository](https://github.com/raedinkhaled/algeria-fires)

### Casbah Connect
*Personal project on a tutorial baseline · Next.js, TypeScript, MongoDB*

The Q&A app itself started from a tutorial. My part is the migration on top, implemented with an AI coding agent under my direction: NextAuth passwordless sign-in in place of Clerk, and server-side identity and ownership checks before any edit or delete. [Live demo](https://casbah-connect.vercel.app/) · [Repository](https://github.com/raedinkhaled/casbahconnect-next)

## Checks: M.Sc. research

My co-authored thesis (2022, graded **18/20**) compared deep learning models for classifying cardiac MRI images. I prepared the dataset of 63,425 images, ran the fine-tuning with Hugging Face Transformers and PyTorch, and wrote two models from scratch in Keras/TensorFlow.

| Fine-tuned model | Evaluation accuracy | Model card |
| :--- | :---: | :--- |
| ViT-Base | 98.27% | [vit-base-mri](https://huggingface.co/raedinkhaled/vit-base-mri) |
| Swin-Tiny | 98.07% | [swin-tiny-mri](https://huggingface.co/raedinkhaled/swin-tiny-patch4-window7-224-finetuned-mri) |

*Academic results on one public dataset, without external or patient-level validation. Not for clinical use.*

## Draft: what I'm learning

- **M.Sc. in Artificial Intelligence, JKU Linz.** Part-time and mostly by distance learning, so it does not limit my commitment to full-time work. Exams passed include Computer Vision and Machine Learning: Supervised Techniques.
- **AI engineering.** Online course material on LangChain and LangGraph: retrieval-augmented generation, tool calling and agent loops. I'm also reading [ReAct](https://arxiv.org/abs/2210.03629) and [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) to understand how an agent decides its next step.
- **Claude Academy badges.** [Building with the Claude API](https://academy.claude.com/verify/5de0ee2f5a85117ad0379a1b74b969cc) · [Claude Code in action](https://academy.claude.com/verify/8a0622be9e72cbca8b5462e27ecd99df)

## Reviewers requested: you

If this looks like a change your team could use, [send me a message on LinkedIn](https://www.linkedin.com/in/raedin-khaled-s-167850232/). Review comments are welcome.
