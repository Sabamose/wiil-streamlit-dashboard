# /streamlit-dashboard

Claude Code skill that builds **client-branded Streamlit dashboards** connected to Wiil agents.

## What it does

- Takes a client name, business type (hotel/restaurant/property), and agent type (chat/WhatsApp/voice)
- Generates a multi-page Streamlit dashboard branded with the **client's** colors, logo, and name
- Includes both business KPIs and agent performance KPIs
- Creates 5 pages: Dashboard, Agent, Conversations, Analytics, Data Explorer
- Generates realistic sample data so it runs immediately
- Used for **sales demos** — show clients what their dashboard will look like

## Usage

```
/streamlit-dashboard "hotel booking assistant" --client "Tbilisi Acres" --type hotel --agent whatsapp --brand-primary "#1B4F8A"
```

### Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--client` | Client name for branding | required |
| `--type` | `hotel` / `restaurant` / `property` | required |
| `--agent` | `chat` / `whatsapp` / `voice` | `chat` |
| `--brand-primary` | Client's primary color (hex) | `#2E86AB` |
| `--brand-name` | Display name | same as `--client` |
| `--brand-logo` | Logo image path or URL | none |

## Output

```
app.py                    # Entrypoint with navigation + branding
config.py                 # BRAND, AGENT, BUSINESS constants
pages/
  dashboard.py            # Business + agent KPIs
  agent.py                # Agent performance deep dive
  conversations.py        # Recent conversations log
  analytics.py            # Business analytics with filters
  data_explorer.py        # Raw data + CSV export
data/
  sample_data.py          # Realistic fake business data
  agent_data.py           # Realistic fake agent data
.streamlit/config.toml    # Client brand theme
requirements.txt
```

## Pipeline

This is step 1 of the Wiil dashboard pipeline:

```
/streamlit-dashboard  →  /connect-agent  →  /flask-dashboard
     SELL                   BUILD               SHIP
```

## Installation

Copy `.claude/commands/streamlit-dashboard.md` into your project's `.claude/commands/` directory.

## Part of

[Wiil](https://github.com/Sabamose/wiil-3) — SaaS platform for property, hotel, and restaurant management