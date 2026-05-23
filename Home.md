# Dragons-BotV2 Developer Documentation

Welcome to the internal developer documentation for **Dragons-BotV2**! This wiki provides a comprehensive technical overview of the bot's database layout, shared helper utilities, and various cogs (extensions) that drive its operations.

---

## 🗃️ Core Architecture & Schema

Essential components detailing the bot's persistent storage layers and shared programming utilities:
* **[Database Schema](Database-Schema)** — Detailed overview of the SQLAlchemy ORM mapping, persistent SQLite database structures, and Short-Term Storage (STS) caches.
* **[Shared Utilities](Utilities)** — Shared formatting helpers, authorization decorators, and custom Pycord view components.
* **[Developer FAQ & Reference](Developer-FAQ)** — Custom event dispatch loops (`on_start_done`, `on_webhook_entry`), client properties, caches, and general programming tips.
* **[Creating Extensions Guide](Developer-Extensions-Guide)** — Developer instructions detailing Cog boilerplate, command registration, guild settings API, and custom DesignerView Layouts.

---

## ⚙️ Administration & Command Setup

System modules configuring permission states and administrative behaviors:
* **[Command Groups](Command-Groups)** — Base registration paths and setup groups for slash commands (`/mod`, `/join2create`, `/event`, `/user`).
* **[Extension Commands](Administration-Extensions-Commands)** — Owner-only command management systems configuring disabled states in JSON configs.
* **[Feedback modal](Administration-Feedback)** — Anonymous feedback modals transmitting user requests to administrators.
* **[Guild Settings Manager](Administration-Settings)** — Administrative configurations associating target roles and channels with database settings.

---

## 🤖 Automated Modules

Background loops, parsers, and schedulers running independently:
* **[Join2Create Voice Creator](Automation-Join2Create)** — Dynamic voice channel generator, user permissions overwriting, and the voice board interface.
* **[GitHub Release Announcer](Automation-Release-Announcer)** — Periodical checks parsing tags from GitHub to notify updates.
* **[Tagesschau RSS News Scraper](Automation-Tagesschau-News)** — RSS feed parsing, STS caching, and delivery hooks.

---

## 🎭 Fun & Interactive Commands

Various interactive slash commands for server engagement:
* **[Event Planner & Reminders](Fun-Event-Reminder)** — Calendars, invitation states, RSVPs, and background reminder loops.
* **[NATO Translator](Fun-Nato-Translator)** — Translating words to NATO phonetics and dumping overflows.
* **[Decline Generator (/noooo)](Fun-Noooo)** — Kind refusals fetched from the external NAAS API.

---

## 🧩 Internal & Core Infrastructure

Underlying handlers and processing systems for error bounds and storage:
* **[Command Enable Checks](Internal-Enabled-Commands)** — Pre-execution interceptors validating commands are enabled for the target guild.
* **[Global Error Handler](Internal-Error-Handler)** — Central exception bounds handling and styling error messages.
* **[STS Garbage Collection](Internal-STS-Clear)** — Hourly cleanup processes removing expired Short-Term Storage cache rows.
* **[Webhook Delivery Relays](Internal-Webhooks)** — Internal caching and queue systems managing webhook delivery and rate-limiting.

---

## 🛡️ Moderation Operations

Command cogs managing server safety, moderation actions, and infractions:
* **[Malicious URL Filtering](Moderation-Bad-URLs)** — Automated Google Safe Browsing API v5 link validation and message cleaning.
* **[Member Ban Command](Moderation-Ban)** — Ban operations, confirmation dialogues, DMs, and logging.
* **[Member Kick Command](Moderation-Kick)** — Kick operations, DMs, and log channel dispatches.
* **[Member Timeout Command](Moderation-Timeout)** — Member timeout duration calculations, DMs, and database updates.
* **[Member Warn Command](Moderation-Warn)** — Warning infractions logging and mod log messages.
* **[Channel HTML Exporter](Moderation-Channel-Exporter)** — Single-file transcript creation archiving channels.
* **[Voice Moderation Panel](Moderation-Voice-Moderation)** — Voice channel claiming and paginated voice moderation dashboard views.
* **[Modmail Tickets Bridge](Moderation-Modmail)** — DM-to-thread relay systems and anonymity options.
* **[Message Purge](Moderation-Purge-Messages)** — Mass message deletion with user/role filter rules.

---

## 📊 Stats & Tools

User profiling, server activity logs, and minor utility tools:
* **[About Panel](Stats-About)** — Current bot specifications and versions.
* **[Activity Tracker](Stats-Bot-Stats)** — Commands, messages, and voice duration caching/aggregation.
* **[User Profiling](Stats-User-Info)** — Guild details, statistics, and infractions pagination view.
* **[Password Generator](Tools-Password-Generator)** — Ephemeral interactive random password builder.
