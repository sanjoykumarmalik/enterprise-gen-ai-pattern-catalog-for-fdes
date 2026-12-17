# Enterprise GenAI Pattern Catalog for Forward Deployed Engineers

*A Practical Architecture and Engineering Handbook for Delivering Production-Grade Enterprise AI Solutions*

**Sanjoy Kumar Malik**

[Read the book](book/contents.md) · [Choose a pattern](book/chapters/85.md) · [Explore 15 reference solutions](book/chapters/86.md) · [Open the delivery playbook](book/chapters/88.md)

[![Cover of Enterprise GenAI Pattern Catalog for Forward Deployed Engineers by Sanjoy Kumar Malik](book/images/cover.png)](book/contents.md)

## Introduction

A customer asks for an AI agent to clear a backlog of invoices. The first difficult invoice turns out to be a correction to one already submitted. The supplier reused the invoice number. The accounting application can confirm a posting only in tomorrow's report.

Where should the agent stop today?

That question brings document understanding, identity, business authority, recovery and cost into the same design discussion. This book gives forward deployed engineers (FDEs) a way to work through such decisions with the people who own the process.

## Why this book exists

An AI demonstration can succeed while leaving the customer's hardest operational question unanswered. What happens when the source is out of date, the caller loses permission or a service commits an action just before the connection drops?

The catalog follows business requests across those boundaries. Each pattern explains when to use it, when a simpler solution will do, how the components interact, what can go wrong and what evidence to collect before expanding a deployment.

## Who should read it

- **Forward deployed engineers and delivery leads** working inside customer environments with existing systems and operating constraints.
- **AI, software, data and platform engineers** building retrieval, inference, integration and agent execution services.
- **Enterprise and solution architects** comparing designs, defining boundaries and recording decisions.
- **Product, security, governance and operations leaders** agreeing on release conditions, service ownership and measurable value.

## What you will learn

Follow a real unit of work from discovery to production. Choose where deterministic software is sufficient and where a model adds value. Compose evidence, tools and human decisions into a complete workflow. Test what the system actually did, recover incomplete work and compare total cost per verified outcome.

If you have a customer meeting tomorrow, start with the [selection framework](book/chapters/85.md). If you have a failed pilot, examine [evaluation](book/chapters/61.md), [trajectory checks](book/chapters/63.md) and [distributed tracing](book/chapters/79.md). If several product teams need the same controls, review the [enterprise agent fleet composition](book/chapters/86.md#15-enterprise-agent-fleet-platform).

---

<p align="center"><a href="https://sanjoykumarmalik.substack.com/subscribe" target="_blank"><img src="https://raw.githubusercontent.com/sanjoykumarmalik/the-boardroom-ai-handbook/main/book/images/subscribe-to-substack.png" width="418" alt="Agentic AI Engineering"/></a></p>
<p align="center"><a href="https://sanjoykumarmalik.substack.com/subscribe" target="_blank">Subscribe to Agentic AI Engineering Publication</a></p>

---

## Book organization

| Part | Chapters | Use it to |
| :--- | :--- | :--- |
| [I — Business Solution Patterns](book/contents.md#part-i--business-solution-patterns) | 01–42 | Identify the capability the customer needs and its business boundary. |
| [II — AI Engineering Patterns](book/contents.md#part-ii--ai-engineering-patterns) | 43–60 | Select orchestration, context, customization and integration mechanisms. |
| [III — Production Enablement Patterns](book/contents.md#part-iii--production-enablement-patterns) | 61–84 | Establish quality, authority, reliability, performance and financial accountability. |
| [IV — Pattern Catalog Summary and Application](book/contents.md#part-iv--pattern-catalog-summary-and-application) | 85–88 | Make architecture decisions and lead an engagement through value realization. |

## Pattern catalog overview

The 84 patterns are organized into 14 categories. Each category contains six chapters. Follow a category link to its first pattern or browse the [complete table of contents](book/contents.md).

| Business solutions | Engineering and production |
| :--- | :--- |
| [K · Knowledge and retrieval](book/chapters/01.md) | [O · Orchestration and workflows](book/chapters/43.md) |
| [D · Document intelligence](book/chapters/07.md) | [X · Context and model customization](book/chapters/49.md) |
| [G · Content generation and transformation](book/chapters/13.md) | [I · Enterprise integration](book/chapters/55.md) |
| [C · Enterprise copilots](book/chapters/19.md) | [E · Evaluation and quality assurance](book/chapters/61.md) |
| [V · Conversation and multimodal AI](book/chapters/25.md) | [S · Security, safety and governance](book/chapters/67.md) |
| [A · Data intelligence and analytics](book/chapters/31.md) | [M · Inference, performance and cost](book/chapters/73.md) |
| [B · Business processes and transactions](book/chapters/37.md) | [L · LLMOps and reliability](book/chapters/79.md) |

The priority labels guide learning. **P1** identifies core patterns, **P2** specialized choices and **P3** advanced designs that require a specific justification. They do not estimate adoption rates.

Use the [dependency and compatibility map](book/chapters/87.md) to find prerequisites, alternatives and combinations that deserve additional testing. Each chapter includes its own further reading or direct links to relevant patterns.

## Open Knowledge Initiative

*Enterprise GenAI Pattern Catalog for Forward Deployed Engineers* is an open knowledge initiative designed to help Forward Deployed Engineers (FDEs), AI engineers, and architects identify, select, compose, implement, and operate enterprise Generative AI patterns that address real-world business challenges.

Its goal is to equip practitioners with reusable solution patterns, architectural guidance, implementation strategies, and decision frameworks to build scalable, reliable, secure, and cost-effective GenAI systems that deliver measurable business value in production environments.

This book is freely accessible to the global technology community. Readers are encouraged to explore the material, apply the patterns, share the repository, and contribute to its continuous improvement. Attribution to the original repository is appreciated.

### Open Access

This book is free for everyone.

- No registration, subscription, or membership is required.
- There is no paywall of any kind.
- It is open to technology professionals anywhere in the world.
- Readers are encouraged to share what they learn and engage with the community.

### Content Development Philosophy

The book follows a human-led, AI-generated approach to knowledge development. It draws on enterprise architecture principles, AI engineering practices, technology leadership experience, structured research, and scenario-based learning grounded in practical enterprise challenges.

Generative AI supports knowledge synthesis, exploration of architectural alternatives, pattern development, content drafting, and editorial refinement. Human judgment guides the intellectual direction, pattern classification, architectural reasoning, learning objectives, critical evaluation of ideas, and their applicability to enterprise environments.

The emphasis throughout the book is on connecting business problems with appropriate architectural patterns, engineering decisions, production requirements, and measurable business outcomes.

The initiative is curated and maintained by **Sanjoy Kumar Malik**.

### Continuous Improvement

This book is a living knowledge repository. It is kept current with a commitment to technical accuracy, enterprise relevance, and practical value. Agentic AI changes quickly, so the patterns, tools, and guidance here are revisited as the field matures.

The material is meant for professional development and education. Readers should evaluate the patterns, frameworks, and recommendations critically, apply their own professional judgment, and adapt them to their own organizational and business contexts.

Feedback makes the book better. Suggestions, constructive criticism, and alternative perspectives are all welcome, and they help improve its quality, depth, and practical relevance.

## Disclaimer

All materials in this repository, including architectural patterns, reference architectures, diagrams, code snippets, scripts, prompts, templates, datasets, implementation examples, and engineering guidance, are provided “as is,” without warranty of any kind, express or implied, for educational and informational purposes only.

This book has been developed using generative AI under human direction. The materials may contain inaccuracies, omissions, outdated information, or AI-generated errors. No guarantee is made regarding their accuracy, completeness, reliability, suitability, or fitness for any particular purpose.

All scenarios, calculations, metrics, thresholds, and implementation examples are illustrative. Architectural patterns, recommendations, and implementation examples require independent assessment, adaptation, validation, security review, and testing before production deployment.

You are responsible for independently reviewing and securing all implementations, verifying current technology and service provider capabilities, protecting sensitive and proprietary information, managing access permissions, ensuring appropriate human oversight of AI-driven actions, and complying with applicable laws, regulatory requirements, contractual obligations, and organizational policies.

You should use these materials only in environments you own or are authorized to use. You are responsible for managing associated costs, including cloud infrastructure, model inference, API usage, and third-party services, and for cleaning up any resources created.

To the maximum extent permitted by applicable law, the curator, maintainer, and contributors accept no liability for any damages, financial losses, cloud or API charges, data loss, privacy breaches, security incidents, unintended agent actions, incorrect AI-generated outputs, operational disruptions, or other consequences arising from the use of or reliance on these materials.

These materials do not constitute legal, financial, medical, regulatory, or compliance advice. Consult qualified professionals and responsible organizational stakeholders wherever appropriate.

Use these materials at your own risk and exercise independent professional judgment.

## Gentle Request

- 💬 [**Discussions**](https://github.com/sanjoykumarmalik/enterprise-gen-ai-pattern-catalog-for-fdes/discussions) — Ask questions, share real-world implementation experiences, explore architectural trade-offs, discuss pattern selection and composition, or propose new enterprise GenAI patterns.
- 🛠️ [**Issues**](https://github.com/sanjoykumarmalik/enterprise-gen-ai-pattern-catalog-for-fdes/issues) — Report technical inaccuracies, implementation issues, architectural inconsistencies, broken links, or suggest improvements to existing patterns and reference architectures.

Your feedback and contributions will help make this book a more comprehensive and practical resource for the Forward Deployed Engineering community.

If you find this book helpful, **please ⭐ star this repository** so more Forward Deployed Engineers, architects, AI engineers, and technology practitioners can discover and benefit from it.
