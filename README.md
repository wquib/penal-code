# SAPD Penal Code Calculation Tool

A lightweight, fast web application for **San Andreas Police Department (SAPD)** officers to look up penal codes, calculate suspect sentences (jailtime, fine, and bail), manage reusable charge drafts, and copy ready-to-paste in-game roleplay commands (`/su`, `/ticket`, `/arrest`).

> Reference: [SAPD Penal Code Forum](https://police.san-andreas.net/viewtopic.php?t=148639)

---

## Features

- **Fast Single & Multi-Code Search** — Search by charge name, penal code, or multiple comma-separated codes (e.g. `1P, 1C, 8A`) with one-click **ADD ALL**.
- **Automatic Sentence Calculation** — Automatically sums arrestable charges, applies maximum caps, and displays the `S A C F` detention tag when required.
- **One-Click Command Copy** — Instantly copy `/su`, `/ticket`, `/arrest`, charge code lists, or raw charge text. Copied charges dim automatically so you can track what has already been issued.
- **Draft System (Up to 5 Presets)** — Save frequently used charge combinations directly in your browser cookies, with full **Edit** and **Delete** support.
- **Keyboard Shortcuts & Safety Guard** — Navigate quickly with `Ctrl` shortcuts and prevent accidental clears with hold-to-reset (`0.3s`).
- **Session Persistence** — Keeps your current suspect name and selected charges across page reloads (`sessionStorage`).
- **Direct Penal Code Links** — Click the link icon beside any charge to jump directly to its entry on the SAPD forum.

---

## User Guide

### 1. Enter Suspect Info
1. Click the **PlayerID or Name** field (or press `Ctrl + S`).
2. Enter the suspect's in-game ID or name.
   - Spaces are automatically converted to underscores (e.g. `John Doe` → `John_Doe`).
   - If left empty, the target defaults to `0`.

### 2. Search & Add Charges
Click the **Search** box (or press `Ctrl + K`) to filter the master charge table:

- **Single Search:** Type any charge name or code (e.g. `Evading`, `Robbery`, `1P`, `(4) B`). Click **ADD** next to the charge you want.
- **Multi-Code Search:** Enter multiple comma-separated codes (e.g. `1P, 1C, 8A`):
  - The table filters to the exact matching charges (up to 20 codes).
  - An **ADD ALL** button appears at the bottom of the table — click it or press `Ctrl + Enter` to add all matched charges at once.

### 3. Copy In-Game Commands
Once charges are added to the top table:

| Action | What Gets Copied |
| :--- | :--- |
| Click a charge name or its **COPY** button | `/su <player> <charge>` (for arrestable & `TAG` charges)<br>`/ticket <player> <fine> <charge>` (for `TICKET` charges) |
| Click the charge code cell (e.g. `(1) P`) | Raw charge string (e.g. `(1) P. Evading From Police`) |
| Click **COPY** on the `Code:` row | Comma-separated codes (e.g. `1C, 1P, 8A`) |
| Click the `/arrest ...` text or its **COPY** button | `/arrest <player> <jailtime> <fine> <bail>` |

> **Tip:** After copying an individual `/su` or `/ticket` command, its charge text dims so you can easily keep track of which charges you have already entered in-game.

### 4. Using the Draft System
Save common charge sets (for example, pursuit charges or illegal firearm stops) so you don't have to look them up every time.

- **Save a Draft:**
  1. Add one or more charges to the calculator.
  2. Click the green **SAVE** button on the `Code:` row (appears automatically once at least one charge is added).
  3. Enter a **Draft Name** (up to 24 characters), review or adjust the **Charge Codes**, and click **Save Draft**.
- **Apply a Draft:**
  1. Click any saved draft button in the draft bar above the charge table.
  2. The search box automatically fills with that draft's codes and filters the table.
  3. Click **ADD ALL** (or press `Ctrl + Enter`) to add them to the calculator.
  4. Click **Default** to clear the filter and view the full penal code list again.
- **Edit or Delete a Draft:**
  1. Select the draft you want to modify.
  2. Click the dropdown arrow (`▾`) next to the active draft button.
  3. Choose **Edit Draft** to change its name or charge codes, or **Delete Draft** to remove it.

> **Note:** Up to **5 drafts** can be saved at a time. Drafts are stored in your browser cookies so they remain available on future visits (clearing site cookies will remove saved drafts).

### 5. Resetting the Calculator
- **Hold** the yellow **RESET** button for **0.3 seconds** (supports mouse and touch), or
- Press `Ctrl + Delete` while your cursor is not inside the suspect or search input box.

---

## Calculation Rules

### Charge Types
| Type | Badge | Included in `/arrest` Totals? | Copied Command |
| :--- | :---: | :---: | :--- |
| **Arrestable** (`jailtime > 0`) | Numeric jailtime | Yes | `/su <player> <charge>` |
| **Ticket-Only** (`jailtime = 0`, `fine > 0`) | `TICKET` | No (issued separately) | `/ticket <player> <fine> <charge>` |
| **Tag / Warrant** (`jailtime = 0`, `fine = 0`) | `TAG` | No | `/su <player> <charge>` |

### Caps & Detention Location
- **Maximum Jailtime:** `480` minutes
- **Maximum Fine:** `$10,000.00`
- **Maximum Bail:** `$25,000.00`
- **Detention Tag (`S A C F`):** Automatically displayed when total jailtime exceeds **60 minutes** (San Andreas Correctional Facility).

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + S` | Focus **PlayerID or Name** input |
| `Ctrl + K` | Focus **Search** input |
| `Ctrl + Enter` | **ADD ALL** matched charges (during multi-code search) and scroll to top |
| `Ctrl + Delete` | Reset all selected charges (when inputs are not focused) |

*(Shortcuts are automatically paused while any modal dialog is open.)*

---

## Running Locally & Deployment

This project uses pure **HTML, CSS, and Vanilla JavaScript** with no build step or package manager required.

Because `data.json` is loaded using `fetch()`, opening `index.html` directly via `file://` may be blocked by browser CORS policies. Run it through any local static server instead:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then open `http://localhost:8000` in your browser. You can also deploy it directly with **GitHub Pages** from the `main` branch with zero configuration.

---

## Credits

Developed by **Islah / Lucas Rutherford** ([@wquib](https://github.com/wquib)).
