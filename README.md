# JARS Product Tool

A Windows desktop app that automates bulk product creation in the Dutchie backoffice, from a CSV, a form, a saved template or a vendor invoice PDF.

**[⬇ Download the latest installer](../../releases/latest)**

This repo holds only the installers and the auto-update files. The source code is kept in a separate private repo.

---

## Install

1. Download the `.exe` installer from the [latest release](../../releases/latest).
2. Run it. You can choose where to install it. It adds a desktop shortcut and a Start Menu entry.
3. You don't need Node.js or anything else. Automation runs in **Microsoft Edge**, which comes with Windows 11.

### Signing in

The tool opens on a sign-in screen. Click **Sign in with Microsoft** and sign in with your **@jarscannabis.com** account in the browser page that opens. You normally sign in once; the tool remembers it. If it says you haven't been given access, ask the IT team.

### First-time setup

An admin does this once on each computer, after installing and signing in: only admins can open the API key and Snowflake parts of **Settings**.

A fresh install has no Snowflake connection. Until it is added, the Invoice Parser won't run, and the dropdown lists come from the lists shipped with the app. Once Snowflake is connected, the tool reads the Claude API key from Snowflake by itself. Get the Snowflake details, the module list and the house brands from the IT team, and follow **First-time setup** in the staff SOP.

## Updates

The app checks for updates when it starts and downloads them in the background. When an update is ready, open **Settings → About** and click **Restart & Install**. To check by hand, click **Check for Updates** in the same place.

---

## What it does

| Page | What it's for |
|---|---|
| **Dashboard** | Launch the Dutchie session, manage the product queue and run it |
| **Add Product** | Add a product by hand |
| **Templates** | Save an in-house product format once, then make one product per strain |
| **Invoice** | Drop in a vendor invoice PDF and get products named to the naming guide, ready for the queue |
| **Create Strain** | Create Dutchie strains in bulk |
| **Add Vendor/Brand** | Create vendors and brands in Dutchie |
| **History** | Every run, with a log for each item and a CSV export |
| **Settings** | Companies and modules, lookups, updates and the log folder; API keys and Snowflake for admins |

---

## How to use it

Step-by-step instructions are in the **staff SOP** on SharePoint, which is kept up to date with each release. Ask the IT team for the link. This page covers only installing and updating.

---

## Reporting a problem

Open an [issue](../../issues). Include the app version (shown under **Settings → About**) and what you were doing. For an invoice problem, attach the invoice PDF if you're allowed to share it.
