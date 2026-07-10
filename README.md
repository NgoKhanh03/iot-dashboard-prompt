# IoT Telematics Dashboard — Full Prompt cho Lovable.dev

Paste đoạn này vào Lovable.dev để build toàn bộ project IoT Dashboard:

---

## Design System

**Theme:** Dark mode first (slate + blue), professional, data-heavy IoT telematics.
**Colors:** bg=#0f172a, card=#1e293b, border=#334155, text=#f8fafc, muted=#64748b, brand=#3b82f6.
**Status:** Online=#22c55e (green), Idle=#f59e0b (amber), Offline=#ef4444 (red).
**UI Kit:** shadcn/ui (Radix primitives). Charts: Recharts. Icons: Lucide React. Font: Inter.
**Layout:** Sidebar (256px, collapsible on mobile) + Header (56px, sticky, backdrop-blur) + Content.
**Spacing:** 4px grid — card padding=24px, section gap=24px, page padding=24px.
**Border radius:** rounded-xl (12px) for cards, rounded-lg (8px) for buttons, rounded-full for badges.
**Animations:** Subtle — hover scale 1.02 on cards, fade-in 0.3s on page load, transition 200ms.
**Responsive:** Mobile single-col → Tablet 2-col grid → Desktop sidebar+content.
**Empty states:** Icon + "No X yet" + CTA button. Loading: Skeleton pulse animation.
**Error boundaries:** Each page has error + 404 component with "Try again" button.

## Tech Stack

React 19 + TypeScript 5.8 + Vite + Tailwind CSS v4 + shadcn/ui + TanStack Router (file-based) + TanStack Query + Recharts + Lucide React + React Hook Form + Zod.

---

## Screens to Build (26 screens)

### 1. Login Page
Route: /login
- Email/password form, "Sign In" button
- Social login: Google SSO, GitHub SSO
- "Don't have an account? Sign up" link
- Clean centered layout, brand logo on top

### 2. Dashboard (Home)
Route: /
- **4 Stat Cards** hàng ngang: Total Devices (1,284 +12), Online (847 +8), Alerts (23 -5), Uptime (98.2% +0.3%)
  Mỗi card: icon top-right, big number, label, delta indicator (arrow up/down + percentage + "vs last week")
- **Area Chart** (Recharts): Queries Over Time — 7d/30d/90d filter tabs, gradient fill, grid lines #334155
- **Alert List** (right column): 4 active alerts với severity badge, device name, issue, time ago, "View All" link
- **Device Map** (Mapbox/Leaflet): Map preview with device markers colored by status, legend below (Online 523, Idle 214, Offline 48)
- All data is mock/static for demo purposes

### 3. Device List
Route: /devices
- **Search bar** + **Filters**: [All Status ▼] [All Types ▼] [All Locations ▼]
- **Table** sortable by clicking headers: Status badge | Device ID | Type (Gateway/Sensor/Actuator) | Location | Last Seen | Actions (...)
  — Row hover effect bg-hover, cursor-pointer
  — Click row → navigate to /devices/:id
- **Pagination**: Showing 1-10 of 845, page numbers ‹ 1 2 3 ... 85 ›
- **+ Add Device** button → Dialog modal with form: Device ID, Type (select), Location, Group (select)

### 4. Device Detail
Route: /devices/:id
- **Back button** + Device name header + Status badge (Online/Idle/Offline) + "Last seen: X min ago"
- **Real-time Telemetry Panel**: 4 metrics each with current value + mini sparkline (Recharts AreaChart small):
  — Temperature: 72.4°C
  — Humidity: 45.2%
  — Battery: 87%
  — Signal: -68dBm
- **Device Info Card**: Model, Firmware, IMEI, SIM, Installed date
- **Location Card**: Mini map with device pin, coordinates
- **Activity Log Table**: Timestamp | Icon | Event | Details. Filterable. Paginated.
  — Events: temp exceeded, data sync, firmware check, powered on/off

### 5. Alerts Page
Route: /alerts
- **Filter tabs**: [All] [Critical] [Warning] [Info]
- **Alert Cards** grouped by severity, each card:
  — Severity badge (🔴 Critical / 🟡 Warning / ℹ️ Info)
  — Device ID + name
  — Alert message + metric value
  — Time ago
  — Action buttons: [Acknowledge] [Mute] [Dismiss]
- **Alert Trends mini chart** (Recharts BarChart): alerts per day, last 30 days
- **Configure Rules** button → link to Alert Thresholds

### 6. Settings — Profile
Route: /settings
- **Tab navigation**: [Profile] [Notifications] [API Keys] [Billing]
- **Profile form**: Avatar upload, Name, Email, Company, Timezone select, [Save Changes]
- Notifications tab: toggle email/SMS/push preferences per event type
- API Keys tab: table of keys with name, prefix, created, last used, [Revoke] button, [+ Create API Key]
- Billing tab: current plan card, change plan button, invoices table

### 7. Settings — Organization (Tenant)
Route: /settings/organization
- Tab: [Organization] [Billing] [Team] [API Keys] [Audit Logs]
- Organization form: Logo upload, Name, Slug, Website, Timezone, Currency select
- **Plan Card**: Current plan name, status (Active), device limit (10K/Unlimited), users (25/50), [Change Plan →]
- **Danger Zone**: Delete Organization — irreversible, confirm dialog

### 8. Settings — Team (RBAC)
Route: /settings/team
- **Team Members table**: Avatar+Name | Role | Status (online/away/offline) | Last Active | Actions (...) | [+ Invite] button
- **Roles Matrix**: Table rows = roles (Owner, Admin, Editor, Viewer), columns = permissions (Devices CRUD, Alerts CRUD, Analytics, Billing, Users)
- **Security section**: Toggle: Enforce 2FA, Require SSO, IP whitelist input

### 9. Settings — Billing & Subscription
Route: /settings/billing
- **Current Plan**: Card showing plan name ($499/mo), next billing date, [Cancel] [Change Plan ▼] [Upgrade]
- **Plan Comparison**: 4 plan cards side-by-side (Starter $29, Pro $99, Business $249, Enterprise $499), highlight current plan
  — Each card: price, device limit, user limit, features list
- **Payment Method**: Card brand + last 4, expiry, [Remove] [Add Payment Method]
- **Invoice History Table**: Date | Invoice # | Amount | Status (Paid/Pending) | [PDF] download

### 10. Advanced Analytics
Route: /analytics
- **Date Range picker** + Compare with previous period toggle
- **4 charts grid (2x2)**:
  1. Device Uptime — AreaChart, avg 98.2%, min/max annotation
  2. Alert Frequency — BarChart, total 142, peak annotation
  3. Device Type Distribution — PieChart/DonutChart: Gateway 25%, Sensor 62%, Actuator 13%
  4. Top Alert Types — HorizontalBarChart: Temp High 48, Battery Low 35, Connection 28, Firmware 20
- **Fleet Health Score**: Score 94/100 with progress bar, breakdown bars: Connectivity 98%, Battery 92%, Firmware 85%, Signal 96%, Data 99%
- **Scheduled Reports**: Toggle weekly/monthly/daily summary, email recipients input, [Save Settings]

### 11. Fleet Management
Route: /fleet
- **Device Groups**: Table with Group Name, Devices count, Location, Status, Actions [Edit]
  — [+ Create Group] button → dialog: name, description, select devices
- **Bulk Actions**: Checkbox select all, selected count badge
  — Action buttons: [Update Firmware ▼] [Change Config ▼] [Restart] [Move to Group ▼] [Export Data] [Delete]
- **Firmware Update Wizard**: Version select, Rollout strategy (Gradual 20%/hr / Immediate / Scheduled), devices affected count, [Deploy]
- **Firmware History**: Date | Version | Devices | Status | [Rollback]

### 12. Maintenance Scheduler
Route: /maintenance
- **Toggle view**: [Calendar View] [List View]
- **Upcoming Maintenance list**: Date | Icon+Type | Scope | Devices count | Actions
  — [+ Schedule Maintenance] button → dialog: Title, Type (Firmware/Hardware/Battery), Scope (group/device), Date+Time range, Notify toggle (Email/Slack)
- **Calendar View** (month grid): Dates with colored dots — 🟢 completed, 🟡 in progress, 🔴 overdue

### 13. Geofencing Zones
Route: /geofencing
- **Interactive Map** (full height, left 70%): Display zone polygons, device markers within zones
- **Zones Panel** (right 30%): List of zones with device count, [Edit] [Delete]
  — [+ Add Zone]: Draw polygon on map, name, color
- **Zone Rules**: Per-zone rule list — IF device leaves/enters zone THEN send alert (Critical/Warning/Info)

### 14. Automation / Rules Engine
Route: /automation
- **Tabs**: [My Rules] [Templates] [Logs]
- **Rules Table**: WHEN condition | THEN action | Status (Active/Paused) | toggle switch
  — [+ Create Rule] button
- **Rule Builder** (visual form):
  — WHEN: Field select (Temperature/Humidity/Battery/Signal) + Operator (>/</=) + Value + Unit
  — AND/OR conditions (add multiple)
  — THEN: Checkbox actions — Send alert (severity), Send email (to), Execute webhook (URL + method), Activate device action
  — Status toggle: Active/Inactive
  — [Save Rule] [Test Rule]
- **Rule Execution Log**: Timestamp | Rule name | Device | Result (Triggered/Passed/Failed)
- **Templates tab**: Pre-built rule templates (Overheat Protection, Battery Low, Device Offline, etc.) — click to clone

### 15. API Keys & Integrations
Route: /settings/integrations
- **Tabs**: [API Keys] [Webhooks] [Integrations]
- **API Keys Table**: Name | Key (masked sk-••••a1) | Created | Last Used | [Revoke] [+ Create API Key]
  — Create dialog: name, permissions (read/write/admin), expiry
- **Webhooks Table**: Endpoint URL | Events subscribed | Status (green/red) | [+ Add Webhook]
  — Add dialog: URL, events checkboxes (device.*, alert.*, firmware.*), secret
- **Test Webhook**: Input URL, select event, [Send Test], show response status + latency
- **Integrations**: PagerDuty, Opsgenie, Slack, Discord connect buttons

### 16. Audit Logs
Route: /settings/audit
- **Filters**: Action select, User select, Date range, [Apply]
- **Audit Table**: Timestamp | User | Action | Details | IP
  — Click row → expand: full metadata JSON, user agent, changes diff
- **[Export CSV]** [Export PDF] buttons
- **Pagination**

### 17. AI Smart Analytics
Route: /ai/analytics
- **AI Insights Header**: "3 anomalies detected in last 24h" with summary cards
- **Anomaly Detection Results**:
  — Table: Time | Device | Metric | Expected | Actual | Deviation | Severity | Status
  — Color-coded rows by severity
- **Anomaly Trend Chart**: Time series with anomaly points highlighted in red
- **Smart Correlation**: "Devices with high temperature also show vibration increase — 85% correlation"
- **Forecast Panel**: Predicted values for next 7 days (dashed line on chart), "Battery replacement needed for 12 devices within 2 weeks"
- **Root Cause Analysis**: "Analysis: 80% of temperature alerts originate from Factory A, Zone 3 — check HVAC system"

### 18. AI Predictive Maintenance
Route: /ai/predictive
- **Health Score Distribution**: Bar chart — devices by health score buckets (90-100%, 70-89%, 50-69%, <50%)
- **Prediction Cards**: "12 devices need battery replacement in 14 days" | "3 gateways predicted to fail in 30 days" — each with device list + [Schedule Maintenance] button
- **Maintenance Recommendations Table**: Device | Issue | Predicted Failure | Confidence | Recommended Action | [Schedule]
- **Cost Impact**: "Preventive maintenance saves $12,400 vs $48,000 in emergency repairs"
- **Model Performance**: Accuracy 94.2%, Precision 92.1%, Recall 96.5% — with mini chart

### 19. AI Model Config & Training
Route: /ai/models
- **Models List**: Name | Type (Anomaly/Prediction/Classification) | Version | Status (Training/Active/Error) | Accuracy | Last Trained | Actions
  — [+ Train New Model] button
- **Model Detail Panel**: Hyperparameters display, training data stats (rows, features, date range)
- **Training Config**: Algorithm select (Isolation Forest / LSTM / XGBoost), Feature select checkboxes, Train/Test split slider, [Start Training]
- **Training History**: Run | Model | Version | Duration | Accuracy | Status | [Deploy] [Compare]
- **A/B Comparison**: Side-by-side chart comparing current vs candidate model performance on test data

### 20. AI Performance Dashboard
Route: /ai/performance
- **Live Metrics**: Predictions today: 1,284 | Accuracy: 96.2% | Avg latency: 124ms | False positives: 3
  — Sparkline trends for each
- **Latency Chart**: P50/P95/P99 latency over time
- **Confusion Matrix**: Grid visualization for classification models
- **Feature Importance**: Horizontal bar chart — top features ranked by importance score
- **Data Drift Monitor**: "Data drift detected in temperature sensor readings — model retraining recommended" with drift score

### 21. AI Chat Assistant
Route: /ai/chat
- **Chat Interface** (full page, similar to ChatGPT):
  — Message list with user/AI bubbles
  — Input bar with send button, placeholder "Ask about your IoT fleet..."
  — Suggested prompts: "Show me devices with anomalies", "What's the fleet health score?", "Predict failures for next week"
- **Context Panel** (right sidebar): Current context — "Analyzing: Fleet A — 245 devices"
- **AI Responses** include rendered charts, tables, and device links inline when relevant
- **Conversation History**: Previous chats list, search, delete

### 22. AI Prompt & Agent Config
Route: /ai/agents
- **AI Agents List**: Name | Type (Analyst/Maintenance/Support) | LLM Model | Status | [+ Create Agent]
- **Agent Editor**:
  — Name, Description
  — System prompt textarea (with template variables: {{fleet_name}}, {{device_count}}, {{alert_count}})
  — Model select: GPT-4o, Claude Sonnet, Gemini Pro
  — Temperature slider (0-1)
  — Max tokens input
  — Tools/Function access checkboxes: [x] Query devices [x] Read analytics [x] Schedule maintenance [ ] Modify config
  — [Test Agent] [Save] [Deploy]
- **Prompt Library**: Saved prompt templates, [Use Template] button

### 23. Dataset & Labeling
Route: /ai/datasets
- **Datasets Table**: Name | Records (1,284) | Features (24) | Size | Status (Ready/Processing/Error) | Last Updated
  — [+ Create Dataset] button
- **Dataset Detail**: Records preview table, feature columns with type (numeric/categorical/timestamp), statistics summary (min, max, mean, std)
- **Labeling Interface**: Record-by-record view — metric values display, label select dropdown (Normal/Anomaly/Unknown), confidence score, [Next] [Save] progress bar
- **Import/Export**: [Upload CSV] [Connect Data Source] [Export Labeled]

### 24. Alert Threshold Configuration
Route: /settings/thresholds
- **Tabs**: [Thresholds] [Notification Channels] [Escalation] [Schedule]
- **Metric Groups select**: [Temperature] [Humidity] [Battery] [Signal] [Vibration] [Pressure] [Packet Loss]
- **Threshold Rules Table** per metric:
  — Severity (🔴 Critical / 🟡 Warning / 🔵 Info) | Condition (> / < / = / Between) | Value | Duration (sustained for X min) | Actions
  — [+ Add Rule] [Reset to Defaults]
- **Advanced Conditions**:
  — Rate of change: > [5] [°C] per [10] [minutes]
  — Consecutive readings: > [3] above threshold
  — Custom expression: [temp > 80 AND vibration > 2x baseline]
- **Apply to**: [All Devices] / [Device Groups] / [Specific Devices]
- **[Test Alert]** button — triggers test alert through all configured channels
- **Bulk Import/Export**: [Download CSV Template] [Import CSV] [Export Current]

### 25. Notification Channel Configuration
Route: /settings/notifications
- **Email Channel**:
  — Toggle enable
  — SMTP Server, Port, Username, Password, From address
  — [Test Connection] button
  — Recipients table: Email | Severity filter (Critical/Warning/Info) | [+ Add Recipient]

- **SMS Channel**:
  — Toggle enable
  — Provider: Twilio — Account SID, Auth Token, From Number
  — [Test Connection] button
  — Phone Recipients table: Phone | Severity filter | Verified status

- **Slack Channel**:
  — Toggle enable
  — Webhook URL input, Channel select
  — Severity to post checkboxes
  — [Test Notification] button

- **Telegram Channel**:
  — Toggle enable
  — Bot Token, Chat ID
  — Message Format: [Detailed / Compact / Minimal]
  — **Preview card** showing how message will look:
    ```
    🔴 CRITICAL: Device #A023 — Temperature 87°C
    Location: Factory A, Zone 3
    Time: Jul 10 10:23 UTC+7
    🔗 https://dashboard.io/devices/A023
    ```
  — [Test Notification] button

- **Discord Channel**:
  — Toggle enable
  — Webhook URL, Username (bot name), Avatar URL
  — Severity checkboxes
  — [Test Notification] button

- **Custom Webhook Channel**:
  — Toggle enable
  — Name, URL, Method (POST/PUT), Format (JSON/XML)
  — Headers table: Key | Value | [+ Add Header]
  — **Payload Template** textarea với variables:
    ```
    {
      "event_type": "{{severity}}",
      "title": "{{device_id}} - {{metric}}",
      "message": "{{description}}",
      "source": "{{device_id}}",
      "timestamp": "{{timestamp}}"
    }
    ```
  — Full list of available variables: severity, device_id, device_name, metric, value, threshold, description, timestamp, location, link
  — [Test Notification] button

- **PagerDuty Channel**:
  — Toggle enable
  — Integration Key (read more: PagerDuty Events API v2)
  — Severity mapping: Critical → P1, Warning → P3, Info → P5
  — [Test Integration] button

### 26. Escalation Policy
Route: /settings/escalation
- **Default Escalation** for 🔴 Critical (read-only display):
  — Level 1: Instant → On-call engineer → SMS + Slack
  — Level 2: After 15 min → Team lead → Phone call
  — Level 3: After 30 min → Engineering manager → Email + SMS
  — Level 4: After 1 hour → VP Engineering → PagerDuty
  — [+ Add Level] button

- **Schedule Override** tabs: [Business Hours] [After Hours] [Weekend] [Holiday]
  — Business Hours: Mon-Fri 08:00-18:00 (UTC+7)
  — After Hours: Escalate L2 after 5 min instead of 15
  — [+ Add Schedule Override]

- **On-Call Schedule**:
  — Table: Day | Person | Hours | Role (Primary/Secondary)
  — [Edit Schedule] [Override] buttons
  — Sunday: "Auto — AI auto-escalate" badge

---

## Data Flow Notes for Developers

All data is MOCK/STATIC for UI demo purposes. Define TypeScript types for each entity:
- Device: id, name, type ('gateway' | 'sensor' | 'actuator'), status ('online' | 'idle' | 'offline'), location, metrics, firmware, etc.
- Alert: id, deviceId, severity ('critical' | 'warning' | 'info'), message, timestamp, acknowledged, muted
- User: id, name, email, role, avatar, status
- Organization: id, name, slug, plan, deviceLimit, userLimit
- Threshold: id, metric, severity, condition, value, duration
- NotificationChannel: id, type, enabled, config object
- EscalationRule: level, afterMinutes, notifyRole, channel
- AIModel: id, name, type, version, status, accuracy, lastTrained
- Dataset: id, name, records, features, size, status

Use TanStack Query with mock data (simulate async with setTimeout 300ms). Use React Hook Form + Zod for forms.

---

## Component Architecture

```
src/
├── components/
│   ├── ui/              # shadcn/ui primitives
│   ├── layout/          # AppShell, Sidebar, Header
│   ├── dashboard/       # StatCard, UsageChart, AlertList, DeviceMap
│   ├── devices/         # DeviceTable, DeviceFilters, AddDeviceDialog
│   ├── device-detail/   # TelemetryPanel, DeviceInfo, DeviceMapSmall, ActivityLog
│   ├── alerts/          # AlertCard, AlertChart, AlertFilters
│   ├── analytics/       # UptimeChart, AlertFreqChart, PieDistribution, HealthScore
│   ├── fleet/           # GroupTable, BulkActions, FirmwareWizard
│   ├── maintenance/     # MaintenanceCalendar, ScheduleDialog
│   ├── geofencing/      # ZoneMap, ZoneList, ZoneRules
│   ├── automation/      # RulesTable, RuleBuilder, RuleLog
│   ├── settings/        # OrgForm, TeamTable, RolesMatrix, Billing, APIKeys, AuditLog
│   ├── thresholds/      # ThresholdRules, AdvancedConditions
│   ├── notifications/   # EmailConfig, SMSConfig, SlackConfig, TelegramConfig, WebhookConfig
│   ├── escalation/      # EscalationLevels, OnCallSchedule, ScheduleOverride
│   ├── ai/              # AIDashboard, AnomalyTable, PredictionCards, ModelList, DatasetView
│   └── auth/            # LoginForm, SignupForm
├── lib/
│   ├── types.ts         # All TypeScript interfaces
│   ├── mock-data.ts     # All mock data
│   ├── constants.ts     # Colors, config defaults
│   └── utils.ts         # cn(), formatters, helpers
├── routes/
│   ├── __root.tsx       # Root layout + error boundary + 404
│   ├── index.tsx        # Dashboard
│   ├── login.tsx
│   ├── devices/
│   │   ├── index.tsx    # Device List
│   │   └── [id].tsx     # Device Detail
│   ├── alerts/
│   │   └── index.tsx
│   ├── analytics/
│   │   └── index.tsx
│   ├── fleet/
│   │   └── index.tsx
│   ├── maintenance/
│   │   └── index.tsx
│   ├── geofencing/
│   │   └── index.tsx
│   ├── automation/
│   │   └── index.tsx
│   └── settings/
│       ├── index.tsx    # Profile (default)
│       ├── organization.tsx
│       ├── team.tsx
│       ├── billing.tsx
│       ├── integrations.tsx
│       ├── audit.tsx
│       ├── thresholds.tsx
│       ├── notifications.tsx
│       └── escalation.tsx
│   └── ai/
│       ├── analytics.tsx
│       ├── predictive.tsx
│       ├── models.tsx
│       ├── performance.tsx
│       ├── chat.tsx
│       ├── agents.tsx
│       └── datasets.tsx
```

---

## Build Order Suggestion

1. Layout (AppShell + Sidebar + Header) — xương sống
2. Types + Mock data — dữ liệu
3. Dashboard — màn ấn tượng nhất
4. Device List + Detail — core feature
5. Alerts — core feature
6. Settings tabs (Profile, Organization, Team, Billing, API Keys, Audit)
7. Thresholds + Notifications + Escalation — IoT-specific
8. Analytics + Fleet + Maintenance — operations
9. Geofencing + Automation — advanced
10. AI screens (Analytics, Predictive, Models, Performance, Chat, Agents, Datasets) — AI features
