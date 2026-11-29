[Español](README.md) · **English**

![FinanzaDos. A clear view of your household finances. Monthly overview on desktop and shared expenses on mobile.](portada.png)

I built **FinanzaDos** so two people can manage a shared budget while keeping their personal accounts private. The app shows how much is left for the month, which payments are coming up, and whether either person has paid for something on behalf of the household.

[See the stack and architecture](#how-i-built-finanzados)

## Two screens for everyday use

### Monthly overview

The dashboard brings together the budget, confirmed expenses, and pending payments. It also shows the joint account balance and the amount set aside for savings goals as separate figures.

![Monthly overview with the budget, joint account, savings, and spending trends](resumen-mensual.png)

### Shared expenses

**An example.** Álex pays **€26.40** for cinema tickets from their personal account. Both people can see the shared expense and who paid for it. The balance and other transactions in Álex's personal account remain private. The amount paid can be recorded for reimbursement or offset against a household contribution.

<details>
<summary>See the full mobile screenshot</summary>

<img src="gastos-compartidos.png" width="320" alt="Mobile view of shared expenses, including a pending bill and an expense paid by the second person">

</details>

## From recording a transaction to closing the month

- **Record and review.** Classify each transaction as personal, shared, or mixed. Enter purchases manually or review them from a CSV or XLSX statement before adding them.
- **Plan and split.** The budget compares planned and actual spending. Contributions can be split 50/50, in proportion to income figures shared voluntarily, or using an adjusted basis both people agree on.
- **Save and close.** Savings goals let you set money aside for specific purposes. The month-end reports bring together the period's transactions, and closing the shared month requires approval from both people.

## How I built FinanzaDos

I organized the app as a **modular monolith**. One API brings together the modules for identity, transactions, budgeting, contributions, savings, and reporting. Within the API, route handlers receive requests, use cases coordinate the work, and financial rules live in the domain layer. Repositories handle database reads and writes. This keeps deployment simple and lets me test the money and split calculations independently.

### Stack

| Layer | Technology | Role in FinanzaDos |
| --- | --- | --- |
| Interface | React · TypeScript · Vite | PWA screens and forms. Vite builds the interface into static files. |
| Data fetching | TanStack Query | Manages API reads and fetches affected data again after a change is saved. |
| API | Python · FastAPI · Pydantic | Validates requests, identifies the user, and runs use cases with the household's permissions. |
| Persistence | PostgreSQL · Asynchronous SQLAlchemy · Alembic | PostgreSQL stores transactions and their history. SQLAlchemy connects repositories to the database, and Alembic versions schema changes. |
| Deployment | Docker Compose · Nginx | Compose organizes the services. Nginx serves the interface and routes API requests from the same origin. |
| PWA | Workbox | Caches public assets and provides an offline notice. Financial data stays outside that cache. |

### How the components connect

The browser connects over HTTPS. Nginx serves the interface and forwards data requests to FastAPI. The API applies the household rules and queries PostgreSQL over the deployment's internal network. Each person's permissions determine which figures they receive, including in reports and exports.

```mermaid
flowchart TD
  UI["Browser · React PWA"] -->|HTTPS| ENTRY["Private entry point"]
  ENTRY --> WEB["Nginx · Web server and proxy"]
  WEB -->|Application requests| API["FastAPI · Modular monolith"]
  API -->|SQLAlchemy| DB[("PostgreSQL")]
```

### What happens when you record an expense

1. React collects the account, amount, and personal or shared breakdown and sends them to FastAPI.
2. The backend checks the session, access to the account, and whether the breakdown adds up. An idempotency key lets it recognize a retry of the same request and avoid recording the expense twice.
3. PostgreSQL saves the transaction, its ledger entries and breakdown, and the audit record in a single database transaction. The domain uses `Decimal` for calculations, and the database stores amounts as `NUMERIC` to preserve cent-level precision.
4. Once the save completes, TanStack Query fetches the affected views again. The API returns only the part of the shared expense the other person is allowed to see.

The screenshots and example in this showcase use **fictional data**.

**FinanzaDos is for private use. This page is a showcase for the project.**
