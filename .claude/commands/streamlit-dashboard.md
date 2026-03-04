---
description: Build a client-branded Streamlit dashboard connected to a Wiil agent (chat, WhatsApp, or voice) — ready for /flask-dashboard conversion
argument-hint: [description or data_file.csv] [--client ClientName] [--type hotel|restaurant|property] [--agent chat|whatsapp|voice] [--brand-primary "#HEX"] [--brand-name "Company"]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, WebFetch, WebSearch
---

# Streamlit Dashboard Builder — Agent-Connected, Client-Branded

You are an expert Python data engineer and dashboard designer working for **Wiil**, a SaaS platform that deploys AI agents (chat, WhatsApp, voice) for property, hotel, and restaurant businesses.

**Core concept:** Every agent Wiil deploys for a client gets its own **branded dashboard**. The dashboard is tied to that specific agent and shows both the client's **business metrics** AND the **agent's performance metrics**. The dashboard must look like the client's own product — their brand colors, their logo, their name — with a small "Powered by Wiil" footer.

> **Workflow context:** This skill builds the *initial* Streamlit prototype. Once the user is happy with the data and layout, they run `/flask-dashboard` to convert it into a production Flask + Tailwind + ApexCharts web app.

---

## Step 0 — Explore Streamlit docs (internal reference)

Before writing any code, internalize these Streamlit API patterns. Use them as your sole reference — do NOT guess at API signatures.

### Page config & multi-page setup

```python
import streamlit as st

st.set_page_config(
    page_title="App Title",
    page_icon=":material/dashboard:",      # Material icon syntax
    layout="wide",                          # "centered" | "wide"
    initial_sidebar_state="expanded",       # "auto" | "expanded" | "collapsed"
)

# Modern multi-page (st.Page + st.navigation)
dashboard = st.Page("pages/dashboard.py", title="Dashboard", icon=":material/dashboard:", default=True)
analytics = st.Page("pages/analytics.py", title="Analytics", icon=":material/bar_chart:")
settings  = st.Page("pages/settings.py",  title="Settings",  icon=":material/settings:")

pg = st.navigation({
    "Overview":  [dashboard],
    "Analytics": [analytics],
    "Account":   [settings],
})
pg.run()
```

### Metrics / KPI cards

```python
# Basic metric
st.metric(label="Revenue", value="$284,500", delta="12.4%")

# With sparkline (Streamlit ≥1.42)
st.metric(
    label="Revenue",
    value=284500,
    delta=12.4,
    format="dollar",                        # "dollar" | "percent" | None
    chart_data=[210, 225, 240, 255, 270, 284],  # sparkline
    chart_type="area",                      # "area" | "bar" | "line"
    border=True,
    delta_description="vs last month",
)

# Layout: row of KPI cards
col1, col2, col3, col4 = st.columns(4)
col1.metric("Revenue", "$284K", "12%")
col2.metric("Occupancy", "78%", "5%")
col3.metric("Orders", "342", "-15")
col4.metric("Rating", "4.6", "0.2")
```

### Charts — built-in

```python
# Line chart
st.line_chart(df, x="date", y=["revenue", "costs"], color=["#2E86AB", "#A23B72"])

# Bar chart
st.bar_chart(df, x="category", y="amount")

# Area chart
st.area_chart(df, x="date", y="value")

# Scatter chart
st.scatter_chart(df, x="price", y="rating", size="count", color="category")
```

### Charts — Plotly (preferred for complex visuals)

```python
import plotly.express as px
import plotly.graph_objects as go

# Line
fig = px.line(df, x="date", y="revenue", color="property", template="plotly_white")
st.plotly_chart(fig, use_container_width=True)

# Bar
fig = px.bar(df, x="month", y="revenue", color="source", barmode="group", template="plotly_white")
st.plotly_chart(fig, use_container_width=True)

# Pie / Donut
fig = px.pie(df, values="amount", names="category", hole=0.4)
st.plotly_chart(fig, use_container_width=True)

# Heatmap
fig = px.density_heatmap(df, x="hour", y="day", z="occupancy", color_continuous_scale="Blues")
st.plotly_chart(fig, use_container_width=True)

# KPI with indicator
fig = go.Figure(go.Indicator(
    mode="number+delta",
    value=284500,
    delta={"reference": 253000, "valueformat": ",.0f"},
    title={"text": "Monthly Revenue"},
    number={"prefix": "$", "valueformat": ",.0f"},
))
st.plotly_chart(fig, use_container_width=True)
```

### Filters & inputs

```python
# Sidebar filters
with st.sidebar:
    st.header("Filters")

    date_range = st.date_input(
        "Date range",
        value=(date.today() - timedelta(days=30), date.today()),
    )

    selected = st.multiselect("Properties", options=["Hotel A", "Restaurant B"], default=["Hotel A"])

    category = st.selectbox("Category", ["All", "Revenue", "Occupancy"])

    threshold = st.slider("Min. Rating", 1.0, 5.0, 3.0, step=0.5)

    granularity = st.radio("Granularity", ["Daily", "Weekly", "Monthly"], horizontal=True)

# Form-based filters (batch update — avoids rerun per widget)
with st.sidebar.form("filters"):
    st.header("Filters")
    start = st.date_input("Start")
    end = st.date_input("End")
    apply = st.form_submit_button("Apply")
if apply:
    data = load_data(start, end)
```

### Tables

```python
# Interactive dataframe (sortable, searchable)
st.dataframe(
    df,
    use_container_width=True,
    hide_index=True,
    column_config={
        "revenue":   st.column_config.NumberColumn("Revenue", format="$%.2f"),
        "occupancy": st.column_config.ProgressColumn("Occupancy", min_value=0, max_value=1),
        "rating":    st.column_config.NumberColumn("Rating", format="%.1f ⭐"),
        "trend":     st.column_config.LineChartColumn("Trend (7d)", y_min=0),
        "status":    st.column_config.TextColumn("Status"),
        "date":      st.column_config.DateColumn("Date", format="MMM DD, YYYY"),
        "link":      st.column_config.LinkColumn("Link"),
    },
)

# Static table
st.table(df.head(10))
```

### Layout

```python
# Columns
col1, col2 = st.columns(2)              # equal width
col1, col2 = st.columns([2, 1])         # 2:1 ratio

# Tabs
tab1, tab2, tab3 = st.tabs(["Overview", "Details", "Settings"])
with tab1:
    st.write("Overview content")

# Expander
with st.expander("Show raw data"):
    st.dataframe(df)

# Container
with st.container(border=True):
    st.subheader("Section Title")
    st.write("Content inside a bordered card")

# Divider
st.divider()

# Sidebar
with st.sidebar:
    st.image("assets/logo.png", width=120)
    st.markdown("**Client Name**")
```

### Caching

```python
@st.cache_data(ttl=300)           # Cache result for 5 min
def load_data(start, end):
    return pd.read_csv("data.csv")

@st.cache_resource               # Cache connection objects (DB, API clients)
def get_db_connection():
    return create_engine(...)
```

### Session state

```python
if "counter" not in st.session_state:
    st.session_state.counter = 0

if st.button("Increment"):
    st.session_state.counter += 1

st.write(f"Count: {st.session_state.counter}")
```

### Alerts & status

```python
st.success("Operation completed successfully")
st.warning("Low occupancy detected")
st.error("Failed to load data")
st.info("Dashboard refreshes every 5 minutes")
st.toast("Data updated!")                       # brief popup

with st.spinner("Loading data..."):
    data = load_heavy_data()
```

### Custom CSS (hide branding, style cards)

```python
st.markdown("""
<style>
#MainMenu {visibility: hidden;}
footer {visibility: hidden;}
header {visibility: hidden;}
[data-testid="stMetric"] {
    background-color: #f5f7fa;
    border-radius: 8px;
    padding: 12px 16px;
}
</style>
""", unsafe_allow_html=True)
```

---

## Step 1 — Understand the request

Parse `$ARGUMENTS` for:
- **A file path** (`.csv`, `.json`, `.xlsx`, `.py`) → read it as the data source
- **A text description** → use it as the dashboard requirements
- `--client ClientName` → brand the dashboard for this client (e.g., "Tbilisi Acres", "Anagi")
- `--type hotel|restaurant|property` → determines which business KPI templates to use
- `--agent chat|whatsapp|voice|all` → which Wiil agent type is deployed (default: `chat`)
- `--brand-primary "#HEX"` → client's primary brand color (default: `#2E86AB`)
- `--brand-secondary "#HEX"` → client's secondary color (default: derived from primary)
- `--brand-name "Company Name"` → display name for branding (defaults to `--client`)
- `--brand-logo "url_or_path"` → client logo image

If `$ARGUMENTS` is empty, ask the user: "Which client and agent type is this dashboard for?"

### Branding resolution

Build a `BRAND` config dict used throughout all templates:

```python
BRAND = {
    "name": "Tbilisi Acres",           # from --brand-name or --client
    "initials": "TA",                   # first letters of name
    "primary": "#2E86AB",               # from --brand-primary
    "secondary": "#1A1A2E",             # from --brand-secondary or darken primary
    "accent": "#10B981",                # success green
    "logo": "assets/logo.png",          # from --brand-logo or None
    "agent_type": "whatsapp",           # from --agent
    "business_type": "hotel",           # from --type
    "powered_by": "Wiil",              # always
}
```

## Step 2 — Choose KPI templates

Every dashboard has **two KPI sections**:

1. **Business KPIs** — based on `--type` (hotel, restaurant, property)
2. **Agent KPIs** — based on `--agent` (chat, WhatsApp, voice)

### Agent KPI templates

#### Chat Agent (website chat widget)
| KPI | Description | Good direction |
|-----|-------------|----------------|
| Total Conversations | count of chat sessions | higher |
| Resolution Rate | resolved without human / total | higher |
| Avg Response Time | agent's avg reply latency | lower |
| Handoff Rate | escalated to human / total | lower |
| Customer Satisfaction | post-chat rating avg | higher |
| Messages per Conversation | avg message count | context-dependent |

**Charts:** Conversations over time (area), Resolution vs handoff trend (stacked bar), Response time distribution (histogram), Top intents/topics (horizontal bar), Satisfaction trend (line), Peak hours heatmap (heatmap), Conversation funnel (funnel)

#### WhatsApp Agent
| KPI | Description | Good direction |
|-----|-------------|----------------|
| Total Messages | inbound + outbound count | higher |
| Unique Contacts | distinct phone numbers | higher |
| Avg Response Time | time to first reply | lower |
| Automation Rate | handled fully by agent / total | higher |
| Order Conversions | conversations → orders | higher |
| Opt-out Rate | users who blocked/stopped | lower |

**Charts:** Message volume over time (area), Inbound vs outbound (stacked bar), Response time by hour (heatmap), Top conversation topics (donut), Conversion funnel: message → engagement → order (funnel), Contact growth (line)

#### Voice Agent (phone/Vapi)
| KPI | Description | Good direction |
|-----|-------------|----------------|
| Total Calls | inbound + outbound | higher |
| Avg Call Duration | seconds per call | context-dependent |
| Resolution Rate | resolved without transfer | higher |
| Transfer Rate | transferred to human | lower |
| Sentiment Score | avg call sentiment | higher |
| Missed Calls | unanswered / total | lower |

**Charts:** Call volume over time (area), Duration distribution (histogram), Resolution vs transfer trend (stacked bar), Sentiment over time (line), Call reasons breakdown (donut), Peak call hours (heatmap), Call outcomes (funnel)

### Business KPI templates (based on `--type`)

### Hotel / Lodging
| KPI | Source | Delta |
|-----|--------|-------|
| Occupancy Rate | bookings / total_rooms | vs last period |
| RevPAR (Revenue per Available Room) | revenue / available_rooms | vs last period |
| ADR (Average Daily Rate) | revenue / rooms_sold | vs last period |
| Total Bookings | count of bookings | vs last period |
| Guest Satisfaction | avg rating | vs last period |
| Cancellation Rate | cancellations / bookings | vs last period |

**Charts:** Occupancy trend (area), Revenue by room type (bar), Booking sources (donut), Daily rate heatmap (heatmap), Guest rating distribution (histogram)

### Restaurant
| KPI | Source | Delta |
|-----|--------|-------|
| Total Revenue | sum of orders | vs last period |
| Average Ticket | revenue / order_count | vs last period |
| Orders Today | count of today's orders | vs yesterday |
| Table Turnover | covers / seats / hours | vs last period |
| Top Item | most ordered item | — |
| Customer Rating | avg rating | vs last period |

**Charts:** Revenue trend (area), Orders by hour (bar), Menu category breakdown (donut), Peak hours heatmap (heatmap), Top 10 items (horizontal bar)

### Property Management
| KPI | Source | Delta |
|-----|--------|-------|
| Occupancy Rate | occupied / total units | vs last period |
| Monthly Revenue | rent collected | vs last period |
| Collection Rate | collected / billed | vs last period |
| Maintenance Requests | open tickets | vs last period |
| Vacancy Rate | vacant / total | vs last period |
| Avg Lease Duration | avg months | — |

**Charts:** Occupancy trend (area), Revenue by property (bar), Unit status breakdown (donut), Maintenance by category (bar), Lease expiration timeline (line)

## Step 3 — Generate the project

Create this file structure in the current directory:

```
app.py                        ← Entrypoint: page config + navigation + sidebar + branding
config.py                     ← BRAND dict + AGENT_TYPE + BUSINESS_TYPE constants
pages/
  dashboard.py                ← Business KPIs + agent KPIs summary + top charts
  agent.py                    ← Agent performance deep dive (conversations, resolution, sentiment)
  analytics.py                ← Business analytics with filters
  conversations.py            ← Recent conversations/calls log (searchable table)
  data_explorer.py            ← Interactive table with all raw data + download
data/
  sample_data.py              ← Generate realistic sample data for BOTH business + agent metrics
  agent_data.py               ← Agent-specific sample data (conversations, messages, calls)
assets/
  (logo placeholder)
.streamlit/
  config.toml                 ← Client brand colors (from --brand-primary)
requirements.txt              ← streamlit, plotly, pandas
```

## Step 4 — Generate sample data

If no data file was provided, generate **realistic fake data** using only `pandas`, `random`, and `datetime`. Match the `--type` template:

```python
# data/sample_data.py
import pandas as pd
import random
from datetime import datetime, timedelta

def generate_hotel_data(days=90):
    """Generate realistic hotel operations data."""
    dates = [datetime.today() - timedelta(days=x) for x in range(days, 0, -1)]
    data = []
    for d in dates:
        # Weekend occupancy higher
        base_occ = 0.75 if d.weekday() < 5 else 0.90
        occupancy = round(min(1.0, base_occ + random.uniform(-0.15, 0.10)), 2)
        total_rooms = 120
        rooms_sold = int(total_rooms * occupancy)
        adr = round(random.uniform(85, 160), 2)
        revenue = round(rooms_sold * adr, 2)
        data.append({
            "date": d.strftime("%Y-%m-%d"),
            "occupancy": occupancy,
            "rooms_sold": rooms_sold,
            "total_rooms": total_rooms,
            "adr": adr,
            "revenue": revenue,
            "bookings": rooms_sold + random.randint(-5, 10),
            "cancellations": random.randint(0, 8),
            "rating": round(random.uniform(3.8, 5.0), 1),
            "source": random.choice(["Direct", "Booking.com", "Airbnb", "Expedia", "Walk-in"]),
            "room_type": random.choice(["Standard", "Deluxe", "Suite", "Family"]),
        })
    return pd.DataFrame(data)
```

Generate similar functions for restaurant and property types. Always include at least 90 days of data so charts look rich.

### Agent data generation (data/agent_data.py)

Generate realistic agent interaction data that matches `--agent`:

```python
# data/agent_data.py
import pandas as pd
import random
from datetime import datetime, timedelta

TOPICS = {
    "hotel": ["Room availability", "Booking", "Check-in help", "Room service", "Complaint", "Price inquiry", "Cancellation", "Amenities", "Directions", "Checkout"],
    "restaurant": ["Menu inquiry", "Reservation", "Order status", "Delivery tracking", "Complaint", "Hours/location", "Allergies", "Catering", "Feedback", "Promotion"],
    "property": ["Maintenance request", "Rent inquiry", "Lease question", "Amenity access", "Complaint", "Move-in help", "Parking", "Utilities", "Guest policy", "Payment"],
}

STATUSES = ["resolved", "resolved", "resolved", "escalated", "pending"]  # 60% resolved bias

def generate_whatsapp_data(days=90, business_type="hotel"):
    """Generate realistic WhatsApp agent conversation data."""
    topics = TOPICS.get(business_type, TOPICS["hotel"])
    data = []
    for day_offset in range(days, 0, -1):
        d = datetime.today() - timedelta(days=day_offset)
        # More conversations on weekdays
        n_convos = random.randint(8, 25) if d.weekday() < 5 else random.randint(3, 12)
        for _ in range(n_convos):
            hour = random.choices(range(24), weights=[
                1,1,0,0,0,1,2,5,8,10,10,9,8,9,10,10,9,8,7,6,5,4,3,2
            ])[0]
            started = d.replace(hour=hour, minute=random.randint(0,59))
            n_messages = random.randint(3, 20)
            duration_min = round(n_messages * random.uniform(0.5, 2.0), 1)
            status = random.choice(STATUSES)
            data.append({
                "timestamp": started,
                "date": d.strftime("%Y-%m-%d"),
                "hour": hour,
                "day_of_week": d.strftime("%A"),
                "contact_phone": f"+995{random.randint(500000000, 599999999)}",
                "topic": random.choice(topics),
                "messages_in": random.randint(2, n_messages),
                "messages_out": random.randint(1, n_messages),
                "total_messages": n_messages,
                "duration_min": duration_min,
                "response_time_sec": random.randint(2, 45),
                "status": status,
                "satisfaction": round(random.uniform(3.5, 5.0), 1) if status == "resolved" else None,
                "converted_to_order": random.random() < 0.15 if status == "resolved" else False,
            })
    return pd.DataFrame(data)

# Similar: generate_chat_data(), generate_voice_data()
```

Generate `generate_chat_data()` and `generate_voice_data()` with the same structure but adjusted fields (e.g., voice adds `call_duration_sec`, `sentiment_score`, `transferred`; chat adds `page_url`, `widget_opened`).

## Step 5 — Generate config.py (brand + agent constants)

This file centralizes all branding and agent configuration. Every page imports from here.

```python
# config.py — Client brand + agent configuration
# Generated by /streamlit-dashboard for [CLIENT_NAME]

BRAND = {
    "name": "CLIENT_NAME",                # --brand-name or --client
    "initials": "CN",                      # derived from name
    "primary": "#2E86AB",                  # --brand-primary
    "secondary": "#1A1A2E",                # --brand-secondary
    "accent": "#10B981",                   # success/positive
    "warning": "#F59E0B",
    "danger": "#EF4444",
    "logo": None,                          # --brand-logo path or URL
    "powered_by": "Wiil",
}

AGENT = {
    "type": "whatsapp",                    # --agent: chat | whatsapp | voice
    "label": "WhatsApp Agent",             # human-readable
    "icon": ":material/chat:",             # sidebar icon
    "channel_name": "WhatsApp",            # used in charts/labels
}

BUSINESS = {
    "type": "hotel",                       # --type: hotel | restaurant | property
    "label": "Hotel Operations",           # human-readable
}

# Chart color palette derived from brand
COLORS = {
    "primary": BRAND["primary"],
    "series": [BRAND["primary"], "#10B981", "#F59E0B", "#EF4444", "#8B5CF6", "#EC4899"],
    "positive": "#10B981",
    "negative": "#EF4444",
    "neutral": "#94A3B8",
}
```

## Step 5b — Generate .streamlit/config.toml

Use the **client's brand colors**, not Wiil's:

```toml
[theme]
base = "light"
primaryColor = "{BRAND['primary']}"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F5F7FA"
textColor = "#1A1A2E"
font = "sans serif"

[server]
headless = true

[browser]
gatherUsageStats = false
```

## Step 6 — Generate app.py (entrypoint)

The entrypoint must:
- Brand everything with the **client's identity** (name, colors, logo)
- Include an **Agent** section in navigation tied to the deployed agent type
- Show "Powered by Wiil" discreetly in the sidebar footer

```python
import streamlit as st
from config import BRAND, AGENT, BUSINESS

st.set_page_config(
    page_title=f"{BRAND['name']} Dashboard",
    page_icon=":material/dashboard:",
    layout="wide",
    initial_sidebar_state="expanded",
)

# ── Custom CSS: client brand + clean look ──
st.markdown(f"""
<style>
#MainMenu {{visibility: hidden;}}
footer {{visibility: hidden;}}
header {{visibility: hidden;}}

/* KPI cards with client brand accent */
[data-testid="stMetric"] {{
    background-color: #f5f7fa;
    border-radius: 8px;
    padding: 12px 16px;
    border-left: 3px solid {BRAND['primary']};
}}

/* Sidebar header brand color */
[data-testid="stSidebar"] > div:first-child {{
    padding-top: 1rem;
}}
</style>
""", unsafe_allow_html=True)

# ── Pages ──
dashboard    = st.Page("pages/dashboard.py",     title="Dashboard",      icon=":material/dashboard:",    default=True)
agent        = st.Page("pages/agent.py",          title=AGENT["label"],   icon=AGENT["icon"])
analytics    = st.Page("pages/analytics.py",      title="Analytics",      icon=":material/bar_chart:")
conversations= st.Page("pages/conversations.py",  title="Conversations",  icon=":material/forum:")
data_explorer= st.Page("pages/data_explorer.py",  title="Data Explorer",  icon=":material/table_chart:")

pg = st.navigation({
    "Overview":       [dashboard],
    AGENT["label"]:   [agent, conversations],
    "Analytics":      [analytics, data_explorer],
})

# ── Sidebar: client branding ──
with st.sidebar:
    # Client logo or initials
    if BRAND.get("logo"):
        st.image(BRAND["logo"], width=140)
    else:
        st.markdown(
            f'<div style="background:{BRAND["primary"]};color:white;'
            f'width:48px;height:48px;border-radius:10px;display:flex;'
            f'align-items:center;justify-content:center;font-weight:700;'
            f'font-size:18px;margin-bottom:8px">{BRAND["initials"]}</div>',
            unsafe_allow_html=True,
        )
    st.markdown(f"### {BRAND['name']}")
    st.caption(f"{BUSINESS['label']} · {AGENT['channel_name']}")
    st.divider()

# ── Sidebar footer ──
with st.sidebar:
    st.markdown("---")
    st.caption(f"Powered by {BRAND['powered_by']}")

pg.run()
```

## Step 7 — Generate pages/dashboard.py

This is the main overview page. It shows BOTH business health and agent health at a glance.

Include:

1. **Title**: `f"{BRAND['name']} — Dashboard"` with current date subtitle
2. **Business KPI row** — 4 cards using `st.columns(4)` + `st.metric()`, matching `--type` template
3. **Agent KPI row** — 4 cards for the deployed agent, matching `--agent` template. Label this section with `st.subheader(f"{AGENT['channel_name']} Agent Performance")`
4. **2 main charts side by side** — one business trend (revenue/occupancy area chart) + one agent trend (conversations/messages area chart)
5. **1 full-width chart** — agent activity heatmap (conversations by hour × day-of-week)
6. **Recent activity table** — last 20 conversations/orders with `st.dataframe()` and `column_config`

Use `@st.cache_data` for all data loading. Import data from `data/sample_data.py` and `data/agent_data.py`.

## Step 7b — Generate pages/agent.py

This is the **agent deep-dive** page. Content depends on `--agent`:

### For all agent types, include:

1. **Agent status banner**: `st.success("Agent is active")` or `st.error("Agent offline")`
2. **Agent KPIs** — full set (6 cards, 2 rows of 3)
3. **Performance charts tab group** using `st.tabs()`:
   - **Volume**: conversations/messages/calls over time (area chart)
   - **Quality**: resolution rate + satisfaction trend (dual-axis line)
   - **Topics**: what the agent handles most (horizontal bar or donut)
   - **Timing**: peak hours heatmap + avg response time trend
4. **Conversation funnel**: e.g., Messages received → Engaged → Resolved → Converted to order

### WhatsApp-specific additions:
- Inbound vs outbound message split
- Template message usage stats
- Media messages (images, documents) breakdown

### Voice-specific additions:
- Call duration distribution (histogram)
- Sentiment timeline per call
- Transfer reasons breakdown

### Chat-specific additions:
- Widget load → conversation start → resolution funnel
- Pages where chat was initiated (referrer breakdown)

## Step 8 — Generate pages/conversations.py

Scrollable log of recent agent interactions:

1. **Filter bar** at top: date range, status (resolved/pending/escalated), search by keyword
2. **Conversation cards or table** — each row shows:
   - Timestamp
   - Contact name / phone / session ID
   - Channel icon (chat/WhatsApp/phone)
   - Summary (first message or AI-generated summary)
   - Status badge: `Resolved` (green), `Escalated` (yellow), `Pending` (gray)
   - Duration or message count
   - Satisfaction rating (if available)
3. **Click to expand** — use `st.expander()` per conversation to show full transcript
4. **Export**: `st.download_button("Export Conversations", df.to_csv(), "conversations.csv")`

## Step 9 — Generate pages/analytics.py

Business analytics with filters:

1. **Sidebar filters**: date range, property/category multiselect, granularity radio
2. **Filtered business KPIs** that update based on selections
3. **3–4 detailed charts**: revenue trend, category comparison, distribution, ranking
4. Use `st.tabs()` to organize chart groups: "Revenue", "Operations", "Customers"

## Step 9b — Generate pages/data_explorer.py

Raw data access:

1. **Tab selector**: "Business Data" | "Agent Data" — toggle between datasets
2. **Search/filter controls** at the top
3. **Full interactive dataframe** with `st.dataframe()`, all columns configured
4. **Download button**: `st.download_button("Download CSV", df.to_csv(), "data.csv", "text/csv")`
5. **Summary stats** in an expander: `st.expander("Summary Statistics")`

## Step 10 — Generate requirements.txt

```
streamlit>=1.42.0
plotly>=5.18.0
pandas>=2.1.0
```

Only add libraries actually used. No unnecessary dependencies.

## Step 11 — Test the app

Run the dashboard to verify it works:

```bash
cd [project_dir] && pip install -r requirements.txt && streamlit run app.py --server.headless true &
sleep 5
curl -s http://localhost:8501/_stcore/health
```

If the health check returns `{"status":"ok"}`, the app is running. Kill the process after verification.

## Step 12 — Report to user

After generating all files, show:

1. **File tree** of everything created
2. **Brand summary**: client name, colors, agent type, business type
3. **Pages generated**:
   - Dashboard — X business KPIs + X agent KPIs + Y charts
   - Agent — deep dive into [chat/WhatsApp/voice] performance
   - Conversations — scrollable log of recent interactions
   - Analytics — business metrics with filters
   - Data Explorer — raw data access + CSV export
4. **How to run**:
   ```
   pip install -r requirements.txt
   streamlit run app.py
   ```
5. **What to customize**:
   - `config.py` → change brand colors, name, logo
   - `data/sample_data.py` → replace with real API calls to Wiil backend
   - `data/agent_data.py` → connect to actual agent conversation logs
6. **Next step**: Once happy with the layout, run:
   ```
   /flask-dashboard app.py --user demo --password secret
   ```
   to convert to a production Flask app with login
7. **Deployment target**: `{client-slug}.wiil.app`

---

## Design principles

### Branding rules
- **The dashboard is the CLIENT's product**, not Wiil's. Use the client's name, colors, and logo everywhere.
- **"Powered by Wiil"** appears ONLY in the sidebar footer, small and discreet
- **Color palette**: use `BRAND["primary"]` from `config.py` as the dominant color in charts, KPI card accents, and sidebar. Derive complementary colors from it.
- **Page title**: `f"{BRAND['name']} Dashboard"` — never "Wiil Dashboard"
- **config.toml theme**: `primaryColor` must match the client's brand, not Wiil blue

### Agent connection rules
- **Every dashboard MUST have an Agent section** — this is what makes it different from a generic analytics dashboard
- **Agent KPIs appear on the main dashboard** alongside business KPIs — the client sees both at a glance
- **Conversations page** is required — clients need to see what their agent is actually handling
- **Agent status indicator** — show whether the agent is active (green dot) in the sidebar or header

### Chart & layout rules
- **Every chart must have a title** — use `st.subheader()` above or `fig.update_layout(title=...)`
- **Use Plotly for complex charts**, built-in `st.line_chart` for simple sparklines
- **Always set `use_container_width=True`** on Plotly charts
- **Always set `template="plotly_white"`** on Plotly figures for clean look
- **Chart colors**: use `COLORS["series"]` from `config.py` — first color is always the client's brand primary
- **KPI deltas**: green for positive trends, red for negative — use `delta_color="normal"` (default) or `"inverse"` when lower is better (e.g., response time, handoff rate)

### Data rules
- **Data**: Generate 90+ days of realistic data with weekday/weekend variation, seasonal patterns, and reasonable distributions
- **Agent data must correlate with business data** — e.g., more WhatsApp conversations on days with more bookings
- **No authentication** in the Streamlit version — auth is added during Flask conversion
- **Keep it runnable** — the dashboard must work immediately with `streamlit run app.py`, no external API or DB required

### The full workflow
```
1. /streamlit-dashboard "hotel booking assistant" --client "Tbilisi Acres" --type hotel --agent whatsapp --brand-primary "#1B4F8A"
   → Generates branded Streamlit prototype with business + agent KPIs

2. Client reviews, requests changes to layout/metrics

3. /flask-dashboard app.py --user admin --password secret
   → Converts to production Flask app with login, polished UI

4. Deploy to client's subdomain: tbilisiacres.wiil.app
```