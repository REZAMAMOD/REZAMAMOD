# Hi, I'm Mams 👋

Developer based in **Antananarivo, Madagascar**.
I build business tools, Odoo integrations and AI agents for small businesses.

## What I build

### Odoo MCP server
A read-only MCP server for Odoo 18 Community: OAuth authentication, three generic tools, and reads straight from PostgreSQL. I use it on my own shop. A commercial version built on the Odoo API is in progress for my clients.

<!-- ![Odoo MCP server](./assets/odoo-mcp.png) -->

### LifeOS
A personal finance and life-organisation app built on Supabase. Transactions are logged through RPC functions.

<!-- ![LifeOS](./assets/lifeos.png) -->

### Hermes
A personal assistant agent running on a VPS, with a Telegram interface. It connects to Odoo through the API, produces reports and writes automation scripts.

```mermaid
flowchart LR
    U[Me on Telegram] --> H[Hermes agent on a VPS]
    H -->|Odoo API| O[(Odoo 18)]
    H --> R[Reports]
    H --> S[Automation scripts]
```

<!-- ![Hermes](./assets/hermes.png) -->

### A team of Grok bots
A set of specialised bots that work together:
- a **router** bot that sends each request to the right bot;
- an **Odoo accounting** bot;
- a **tech watch** bot;
- a **sandbox** bot that safely opens suspicious links;
- a **bot lab** where the other bots get tested and improved;
- **community manager and visual** bots for two local fashion brands, Queendom'S and Malaza Be, that produce product videos and Reels for Facebook and Instagram.

```mermaid
flowchart TD
    IN[Incoming request] --> RT[Router bot]
    RT --> AC[Odoo accounting bot]
    RT --> TW[Tech watch bot]
    RT --> SB[Sandbox bot<br/>suspicious links]
    RT --> CM[Community manager<br/>and visual bots]
    CM --> FB[Facebook and Instagram<br/>product videos and Reels]
    LAB[Bot lab] -. tests and improves .-> RT
```

<!-- ![Grok bots](./assets/grok-bots.png) -->

### Boussole
A family finance app, work in progress. I'm currently building its MCP layer.

## Stack

Odoo 18 · PostgreSQL · Supabase · Python · MCP · Telegram · Grok Bot · Claude Code

## Note

Most repositories are private (client and production work). Happy to demo on request.

## Links

- X: [@rezamamod](https://x.com/rezamamod)
- Malaza Be: [Facebook](https://www.facebook.com/people/Malaza-Be/100075874757449/)
