# 🌩️ AlertMesh

<p align="center">
  <strong>Know when something is happening where it matters.</strong>
  <br />
  Monitor official weather alerts and earthquake activity across your saved locations.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-MVP-blue?style=for-the-badge" alt="MVP Status" />
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Data-NWS%20%7C%20USGS-2E8B57?style=for-the-badge" alt="Data Sources" />
</p>

---

## 📌 Overview

**AlertMesh** is a location-based weather and earthquake alert monitoring system designed to keep people informed about hazards affecting the places they care about.

It continuously monitors official data from the **National Weather Service (NWS)** and **United States Geological Survey (USGS)**, matches incoming events against users' saved locations, and delivers email notifications when relevant alerts are detected or materially updated.

Instead of following alerts manually across multiple platforms, users get one centralized inbox for the locations that matter to them.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🌦️ Weather Monitoring | Ingests official National Weather Service alerts. |
| 🌎 Earthquake Monitoring | Tracks earthquake events using USGS feeds. |
| 📍 Location Tracking | Save and manage multiple named locations. |
| 🎯 Smart Matching | Matches weather alerts by official affected areas and earthquakes by configurable radius. |
| ⚙️ Custom Preferences | Configure hazard types and minimum weather severity for each location. |
| 📬 Unified Inbox | One inbox entry per user and alert, showing every matching location. |
| 📧 Email Notifications | Sends notifications for newly matching alerts and material changes. |
| 🕒 Alert History | Retains canceled and expired alerts for reference. |
| 🔁 Reliable Processing | Retries temporary ingestion and email delivery failures. |
| 🛡️ Account Security | Verified email accounts and account-level data deletion. |

## ⚙️ How It Works

```text
       OFFICIAL DATA SOURCES
       ┌─────────────────────┐
       │   NWS Weather API   │
       │   USGS Earthquake   │
       └──────────┬──────────┘
                  │
                  ▼
          ALERT INGESTION
                  │
                  ▼
          ALERT PROCESSING
                  │
                  ▼
          LOCATION MATCHING
                  │
          ┌───────┴────────┐
          ▼                ▼
     Weather Areas    Earthquake Radius
          │                │
          └───────┬────────┘
                  │
                  ▼
          USER PREFERENCES
                  │
                  ▼
          DEDUPLICATION
                  │
          ┌───────┴────────┐
          ▼                ▼
      ALERT INBOX      EMAIL DELIVERY
          │                │
          └───────┬────────┘
                  ▼
             ALERT HISTORY
```

## 🧠 Matching & Notification Logic

AlertMesh uses different matching strategies depending on the hazard type.

**Weather Alerts**
- Uses the official geographic areas supplied by NWS.
- Matches alerts against saved locations within affected areas.
- Respects each location's minimum weather severity preference.

**Earthquake Events**
- Uses earthquake coordinates from USGS.
- Calculates whether an earthquake falls within a location's configured radius.
- Defaults to a 25 km radius.

**Notification Deduplication**
- Maintains one inbox entry per user and alert.
- Includes all matching locations in that entry.
- Sends an initial email when an alert newly matches a user.
- Sends follow-up emails only when an alert changes materially.
- Does not send backdated emails when a user adds a location that is already affected by an active alert.

## 🏗️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Python |
| API | Python Standard Library |
| Database | SQLite |
| Weather Data | National Weather Service API |
| Earthquake Data | USGS Earthquake Feeds |
| Notifications | SMTP / Email |
| Configuration | Environment Variables |

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/AlertMesh.git
cd AlertMesh
```

### 2. Start the local API

```bash
python -m alertmesh.api
```

The local server runs at:

```text
http://127.0.0.1:8000/
```

### 3. Explore the demo

Open the local URL in your browser.

The read-only seeded browser demo lets you explore sample NWS and USGS alerts.

Use **Reset demo** to reload the sample data.

> The deterministic demo does not make live source requests or send real emails.

See the [Deterministic Demo Guide](./docs/deterministic-demo.md).

## 🔐 Configuration

AlertMesh supports environment-based configuration.

| Variable | Description |
|---|---|
| `ALERTMESH_DB_PATH` | Custom SQLite database location |
| `ALERTMESH_HOST` | Server host (default: `127.0.0.1`) |
| `ALERTMESH_PORT` | Server port (default: `8000`) |
| `ALERTMESH_SMTP_HOST` | SMTP server hostname |
| `ALERTMESH_SMTP_PORT` | SMTP server port |
| `ALERTMESH_SMTP_SENDER` | Sender email address |
| `ALERTMESH_SMTP_USERNAME` | SMTP authentication username |
| `ALERTMESH_SMTP_PASSWORD` | SMTP authentication password |

Email verification remains disabled until `ALERTMESH_SMTP_HOST` is configured.

## 🔌 API Reference

The account and Place API is built using Python's standard library and SQLite.

### Authentication

**Register**

`POST /api/register`

```json
{
  "email": "person@example.com",
  "password": "at-least-12-chars"
}
```

**Verify Email**

`POST /api/verify`

```json
{
  "token": "verification-token"
}
```

**Login**

`POST /api/login`

Use the returned bearer access token for authenticated endpoints.

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/me` | Get account information |
| DELETE | `/api/me` | Delete account and linked data |
| GET | `/api/places` | List saved locations |
| POST | `/api/places` | Create a location |
| PATCH | `/api/places/{id}` | Update a location |
| DELETE | `/api/places/{id}` | Delete a location |
| GET | `/api/inbox` | Retrieve alert inbox |
| POST | `/api/logout` | Log out |

### Place Configuration

New locations require a name and geographic coordinates.

Default settings:

- Radius: 25 km
- Weather alerts: Enabled
- Earthquake alerts: Enabled
- Minimum weather severity: Moderate

## 📂 Project Documentation

Important project decisions and domain concepts are documented separately.

- [Domain Glossary](./CONTEXT.md)
- [ADR 0001 – Place Matching Uses Source Geography](./docs/adr/0001-place-matching-uses-source-geography.md)
- [ADR 0002 – One Inbox Entry Per Person and Alert](./docs/adr/0002-one-inbox-entry-per-person-and-alert.md)
- [Deterministic Demo Guide](./docs/deterministic-demo.md)

## 🌐 Official Data Sources

AlertMesh relies on publicly available official data sources.

- [National Weather Service API](https://www.weather.gov/documentation/services-web-api)
- [USGS Earthquake Feeds](https://earthquake.usgs.gov/earthquakes/feed/v1.0/)

## ⚠️ Project Scope & Disclaimer

AlertMesh is a **portfolio and learning project**, focused on demonstrating:

- Reliable data ingestion
- Geographic event matching
- Alert deduplication
- Notification workflows
- Failure handling and retries
- Observable system behavior

The MVP supports individuals tracking multiple named locations in the contiguous United States.

**AlertMesh is not a production-operated emergency warning service.**

It does not guarantee email delivery, provide international coverage, or support webhooks. Users should continue relying on official emergency notification systems and local authorities for safety-critical information.

---

<p align="center">
  <strong>Built to make location-based hazard monitoring simpler and more reliable.</strong>
  <br />
  🌩️ AlertMesh
</p>
