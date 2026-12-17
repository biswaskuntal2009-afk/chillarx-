# Chillarx — Pocket Money & Savings Tracker

**Chillarx** is a fast, zero-login, mobile-first web application built for the **IAIB 2026 — MoneyWise** problem statement. It helps students track pocket money received and daily expenses, visualize spending categories, monitor a dated savings goal, and build strong saving habits—all directly inside the browser with offline support.

🔗 **Live App Link:** [https://chillarx.vercel.app](https://chillarx.vercel.app) *(Opens instantly on laptop and mobile with no login or sign-up required)*

## Problem It Solves

Students often lose track of where their pocket money goes due to frequent small expenses like snacks, travel, and hangouts. Without clear visibility and a daily savings plan, saving for an important goal (such as wireless headphones, books, or gadgets) becomes hard. **Chillarx** provides a lightweight, private, distraction-free pocket money tracker that loads quickly even on slow internet connections and works seamlessly on small phone screens.

## Mandatory Features Implemented (F1 – F6)

* **F1 — Add an Entry with Strict Validation:** Log `Money In` or `Money Out` with Date, Category, positive Amount (₹), and optional Note. Rejects blank fields, zero or negative amounts, invalid calendar dates, and far-future dates with clear inline error messages.
* **F2 — Saved History (`localStorage`):** Shows all saved transactions sorted **newest first**. Persists records, goal settings, monthly budget, language choice, and coach preference locally in browser `localStorage` so data stays intact after refresh or browser reopen—no account or server required.
* **F3 — Edit & Delete:** Edit or remove any saved record at any time. All dashboard totals, charts, progress bars, smart alerts, budgets, and badges update immediately.
* **F4 — Filter & Search:** Live search across notes, categories, and amounts, plus filters for Category, Type (In/Out), one-tap presets (**All Time**, **This Week [last 7 days including today and the 6 days before it]**, **This Month**), and a validated **Custom Date Range**.
* **F5 — Goal & Dashboard:** Displays Total Money Received, Total Money Spent, Current Balance, This Week Spending, Savings Goal progress bar with target date, an interactive **Spending by Category Doughnut Chart**, and a **7-Day Cash Flow Bar Chart**.
* **F6 — Smart Alerts:** Dynamic alerts that update automatically when data changes, including:
  * Dated daily savings calculation (e.g., *"Save ₹55 a day to reach your goal in 20 days."*)
  * Top spending category percentage share (e.g., *"Food & Snacks is 45% of your spending."*)
  * Weekly activity, budget threshold warnings, and inactivity reminders.

## Bonus Features Included

* **Monthly Spending Budget:** Set and edit a monthly rupee spending limit with live Safe / Caution / Exceeded status indicators.
* **No-Spend Streak Tracker:** Automatically calculates current and best consecutive zero-spend days.
* **7 Unlockable Milestones & Badges:** Tracks student milestones from *First Log* and *Streak Starter* up to *Goal Crusher (100%)*.
* **100% Local Coach Studio:** Two custom studio mentors (**Captain Veer** and **Coach Vikram**) that analyze the student’s actual balance, goal pace, and top spending category to provide actionable tips with zero external API calls.
* **Multi-Language Support (English / বাংলা / हिन्दी):** One-tap language switcher in the header that translates the interface and saves the chosen language locally.
* **Interactive 3D Coin Vault & Daily Motivation:** Touch/drag-to-spin native HTML5 Canvas 3D coin with progress-based tier colors, switchable daily motivation quotes, and one-tap progress sharing.

## Screenshots

| Home & 3D Coin Vault | Analytics & Charts | Coach Studio |
| :---: | :---: | :---: |
| ![Home Screen](screenshot-home.png) | ![Stats Screen](screenshot-stats.png) | ![Coach Studio](screenshot-coach.png) |

## Tech Stack & Tools Used

As required by the IAIB 2026 guidelines, here is every tool and technology used to build **Chillarx**:

* **Core Web Technologies:** Pure HTML5, CSS3, and Vanilla JavaScript (single-file architecture in `index.html`, zero external CDN dependencies for fast mobile loading and offline reliability).
* **Graphics & Visualization:** Native HTML5 `<canvas>` (interactive 3D Coin Vault, Doughnut Chart, and 7-Day Cash Flow Bar Chart) and custom inline `<svg>` illustrations.
* **Data Persistence:** Browser `localStorage` API with an automatic in-memory fallback.
* **AI Tool Used:** **Google Gemini** — used for code generation, UI/UX design iteration, multi-language support, responsive layout optimization, and debugging.
* **Hosting:** **Vercel** (free static hosting connected directly to this public GitHub repository for automatic deployments).

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Safari, Firefox) on laptop or phone.
3. Sample fictional data (Kabir saving ₹2,000 for Wireless Headphones) loads automatically on first launch. Use **Reset** or **Clear All** to test fresh states.

## Privacy & Safety Note

* Uses **fictional sample data only**; no real personal details are included.
* Contains **no passwords, API keys, or secrets**. All user-entered data stays strictly on the user’s own device.