# QuickBasket Orders: codebase analysis

An unfamiliar Java / Spring Boot grocery-delivery backend, taken on as its new Forward Deployed
Engineer: mapped, six customer complaints answered with evidence, no application code changed.

> QuickBasket is a fictional company. The application, case files and assignment brief come from
> [uday-ik/quickbasket-assignment](https://github.com/uday-ik/quickbasket-assignment).
> My work is the analysis below.

## What to read

| File | What it is |
|---|---|
| [ANSWERS.md](ANSWERS.md) | Codebase walkthrough, six case answers, reflection |
| [docs/ONBOARDING.md](docs/ONBOARDING.md) | Architecture, payment sequence and order-state diagrams |

## Findings

| Case | Complaint | Verdict | Next step (owner) |
|---|---|---|---|
| [01](cases/CASE-01.md) | Charged delivery on a $40 basket | Intended | Reword the banner (Product) |
| [02](cases/CASE-02.md) | Only one promo code applied | Doc or process gap | Correct the rules page (Product) |
| [03](cases/CASE-03.md) | 3 in stock, could not buy 2 | Intended | Show available, not on-hand (app team) |
| [04](cases/CASE-04.md) | Stuck "Under review" | Doc or process gap | Approve or cancel now (Ops); add list and alert (Dev) |
| [05](cases/CASE-05.md) | No loyalty points | Intended | Review the held order (Ops) |
| [06](cases/CASE-06.md) | Refund $4.99 short | **Bug** | Repay (Finance); fix `RefundCalculator` (Dev) |

## How I worked

- Claude Code in VS Code, using plan mode and approving drafts before they were written.
- Claims checked against code, tests and configuration; cases reproduced against the running app.
- `src/`, `pom.xml` and `application.yml` left unchanged.

## Quick start

Needs Java 21. The included wrapper downloads Maven.

```bash
./mvnw test              # Windows: .\mvnw.cmd test
./mvnw spring-boot:run   # http://localhost:8080
```

## Attribution

The application code, `cases/`, `docs/BUSINESS-RULES.md`, `ASSIGNMENT.md` and `TOOLS.md` are the
upstream author's work. The upstream repository has no licence file, so none is granted here.
