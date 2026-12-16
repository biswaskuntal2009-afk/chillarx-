
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Chillarx — Pocket Money &amp; Savings Tracker</title>
  <style>
    /* ==========================================================================
       CHILLARX — PURE VANILLA CSS (ZERO EXTERNAL CDN DEPENDENCIES)
       Real Native Mobile App Layout • Obsidian & Crimson 3D Aesthetic
       ========================================================================== */
    :root {
      --bg-deep: #07070B;
      --bg-surface: #111119;
      --bg-card: #181824;
      --bg-card-2: #1E1E2E;
      --border-subtle: rgba(255, 255, 255, 0.10);
      --border-crimson: rgba(255, 30, 60, 0.42);
      --crimson: #FF1E3C;
      --crimson-dark: #B91C1C;
      --crimson-shadow: #630A18;
      --emerald: #10B981;
      --amber: #FFB800;
      --cyan: #00E5FF;
      --text-primary: #FFFFFF;
      --text-secondary: #C7CBD8;
      --text-muted: #8E95A9;
      --tier-accent: #FF1E3C;
      --tier-glow: rgba(255, 30, 60, 0.35);
      --radius-xl: 22px;
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      background-color: var(--bg-deep);
      color: var(--text-primary);
      font-family: var(--font-sans);
      line-height: 1.45;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* Subtle Dark Crimson-Obsidian Ambient Backdrop for Desktop Viewports */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background:
        radial-gradient(circle at 15% 10%, rgba(255, 30, 60, 0.22), transparent 44%),
        radial-gradient(circle at 85% 88%, rgba(255, 77, 46, 0.16), transparent 48%),
        radial-gradient(circle at 50% 45%, rgba(179, 0, 36, 0.10), transparent 55%),
        linear-gradient(165deg, #050508 0%, #12060A 52%, #07050A 100%);
    }

    /* ==========================================================================
       APP SHELL — REAL FULL-HEIGHT MOBILE APP (NO FAKE PHONE FRAME/BEZEL)
       ========================================================================== */
    .app-shell {
      position: relative;
      width: 100%;
      max-width: 480px;
      min-height: 100vh;
      min-height: 100dvh;
      margin: 0 auto;
      background: var(--bg-surface);
      display: flex;
      flex-direction: column;
      box-shadow: 0 0 60px rgba(0, 0, 0, 0.85);
    }

    @media (min-width: 481px) {
      .app-shell {
        border-left: 1px solid rgba(255, 255, 255, 0.07);
        border-right: 1px solid rgba(255, 255, 255, 0.07);
      }
    }

    /* ==========================================================================
       COMPACT TOP APP HEADER
       ========================================================================== */
    .app-header {
      position: sticky;
      top: 0;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 16px;
      background: rgba(11, 11, 18, 0.94);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .brand-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .brand-icon {
      width: 38px;
      height: 38px;
      border-radius: 12px;
      background: rgba(255, 30, 60, 0.14);
      border: 1px solid rgba(255, 30, 60, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      box-shadow: 0 0 16px rgba(255, 30, 60, 0.25);
    }

    .brand-title-row {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .brand-title {
      margin: 0;
      font-size: 18px;
      font-weight: 800;
      letter-spacing: 0.06em;
      color: var(--text-primary);
      line-height: 1.1;
    }
    .brand-title span {
      color: var(--crimson);
    }

    .tier-badge {
      display: inline-block;
      padding: 2px 7px;
      border-radius: 6px;
      font-size: 9px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      background: rgba(255, 30, 60, 0.16);
      color: var(--tier-accent);
      border: 1px solid var(--tier-accent);
    }

    .brand-sub {
      margin: 2px 0 0;
      font-size: 11px;
      color: var(--text-secondary);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .icon-btn {
      height: 34px;
      padding: 0 8px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      background: #1A1A26;
      color: var(--text-primary);
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      cursor: pointer;
      transition: transform 0.12s ease, border-color 0.2s ease, background 0.2s ease;
    }
    .icon-btn:hover {
      border-color: rgba(255, 255, 255, 0.24);
      background: #232334;
    }
    .icon-btn:active {
      transform: scale(0.95);
    }
    .icon-btn-crimson {
      background: rgba(255, 30, 60, 0.14);
      border-color: rgba(255, 30, 60, 0.45);
      color: #FFD1D8;
    }
    .icon-btn-crimson:hover {
      background: rgba(255, 30, 60, 0.24);
    }
    .icon-btn-lang {
      background: rgba(255, 184, 0, 0.12);
      border-color: rgba(255, 184, 0, 0.45);
      color: #FDE68A;
      min-width: 38px;
      justify-content: center;
    }

    /* ==========================================================================
       MAIN SCROLLABLE BODY & TAB VIEWS
       ========================================================================== */
    .app-main {
      flex: 1;
      padding: 14px 14px 108px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .tab-view {
      display: none;
      flex-direction: column;
      gap: 14px;
      animation: tabFadeIn 0.24s ease-out;
    }
    .tab-view.active {
      display: flex;
    }
    @keyframes tabFadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ==========================================================================
       UTILITY TYPOGRAPHY, PILLS & TACTILE 3D BUTTONS
       ========================================================================== */
    .section-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }
    .section-title {
      margin: 0;
      font-size: 15px;
      font-weight: 800;
      color: var(--text-primary);
      letter-spacing: 0.01em;
    }
    .section-sub {
      margin: 2px 0 0;
      font-size: 12px;
      color: var(--text-secondary);
    }
    .text-emerald { color: var(--emerald); }
    .text-crimson { color: var(--crimson); }
    .text-amber { color: var(--amber); }
    .text-muted { color: var(--text-muted); }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      background: rgba(255, 30, 60, 0.16);
      border: 1px solid rgba(255, 30, 60, 0.42);
      color: #FFD1D8;
    }

    .btn-3d-red {
      padding: 8px 14px;
      border-radius: 12px;
      border: 1px solid rgba(255, 175, 190, 0.42);
      background: linear-gradient(135deg, #FF2E4C 0%, #D91432 55%, #991B1B 100%);
      color: #FFFFFF;
      font-family: var(--font-sans);
      font-size: 12.5px;
      font-weight: 800;
      cursor: pointer;
      box-shadow:
        0 4px 0 var(--crimson-shadow),
        0 8px 18px -4px rgba(255, 30, 60, 0.55),
        inset 0 1px 1px rgba(255, 255, 255, 0.35);
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.15s ease;
    }
    .btn-3d-red:hover { filter: brightness(1.08); }
    .btn-3d-red:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 var(--crimson-shadow);
    }

    .btn-3d-dark {
      padding: 7px 12px;
      border-radius: 11px;
      border: 1px solid rgba(255, 255, 255, 0.14);
      background: linear-gradient(180deg, #242435 0%, #151521 100%);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 3px 0 #090910, inset 0 1px 0 rgba(255, 255, 255, 0.08);
      transition: transform 0.12s ease, border-color 0.18s ease, box-shadow 0.12s ease;
    }
    .btn-3d-dark:hover { border-color: rgba(255, 30, 60, 0.5); }
    .btn-3d-dark:active {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #090910;
    }

    /* ==========================================================================
       3D GLASSMORPHIC CARDS, MOTIVATION BANNER & BALANCE COIN VAULT
       ========================================================================== */
    .card {
      position: relative;
      padding: 15px;
      border-radius: var(--radius-xl);
      background: linear-gradient(160deg, rgba(28, 28, 42, 0.94) 0%, rgba(16, 16, 25, 0.98) 100%);
      border: 1px solid var(--border-subtle);
      box-shadow:
        0 12px 26px rgba(0, 0, 0, 0.52),
        inset 0 1px 0 rgba(255, 255, 255, 0.08);
      transition: transform 0.18s ease-out, border-color 0.2s ease;
      transform-style: preserve-3d;
    }
    .card-crimson {
      background:
        radial-gradient(circle at 92% 8%, rgba(255, 30, 60, 0.22), transparent 52%),
        linear-gradient(155deg, rgba(36, 15, 24, 0.95) 0%, rgba(15, 14, 22, 0.98) 65%, rgba(10, 10, 16, 0.99) 100%);
      border-color: var(--border-crimson);
      box-shadow:
        0 14px 30px rgba(0, 0, 0, 0.65),
        0 0 24px -8px var(--tier-glow),
        inset 0 1px 0 rgba(255, 130, 150, 0.18);
    }

    .motivation-card {
      padding: 13px 15px;
      border-radius: var(--radius-lg);
      background:
        radial-gradient(circle at 88% 15%, rgba(255, 184, 0, 0.18), transparent 48%),
        linear-gradient(135deg, rgba(54, 12, 22, 0.94) 0%, rgba(24, 12, 22, 0.95) 58%, rgba(14, 13, 22, 0.98) 100%);
      border: 1px solid rgba(255, 77, 46, 0.42);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.5), inset 0 1px 0 rgba(255, 184, 0, 0.15);
    }
    .motivation-quote {
      margin: 9px 0 0;
      font-size: 13.5px;
      font-weight: 700;
      color: #FFF5F6;
      line-height: 1.45;
      transition: opacity 0.18s ease;
    }
    .micro-motivation {
      margin: 12px 0 0;
      padding-top: 10px;
      border-top: 1px dashed rgba(255, 255, 255, 0.10);
      font-size: 11.5px;
      font-style: italic;
      color: #D8B4BE;
      text-align: center;
    }

    .balance-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    .balance-value {
      margin: 2px 0 3px;
      font-size: 32px;
      font-weight: 900;
      letter-spacing: -0.02em;
      line-height: 1.1;
    }
    .balance-gradient {
      background: linear-gradient(90deg, #FFFFFF 0%, #FFE4E8 52%, var(--tier-accent) 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .coin-box {
      position: relative;
      width: 114px;
      height: 114px;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .ratio-bar {
      display: flex;
      width: 100%;
      height: 7px;
      margin-top: 5px;
      border-radius: 999px;
      overflow: hidden;
      background: rgba(255, 255, 255, 0.08);
    }
    .ratio-in {
      height: 100%;
      background: linear-gradient(90deg, #059669, #10B981);
      transition: width 0.35s ease;
    }
    .ratio-out {
      height: 100%;
      background: linear-gradient(90deg, #FF1E3C, #FB7185);
      transition: width 0.35s ease;
    }

    .snapshot-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    .snapshot-card {
      padding: 10px 8px;
      border-radius: 14px;
      text-align: center;
      background: linear-gradient(160deg, rgba(26, 22, 34, 0.92), rgba(14, 14, 22, 0.96));
      border: 1px solid rgba(255, 255, 255, 0.09);
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.4);
    }

    .milestone-markers {
      display: flex;
      justify-content: space-between;
      margin-top: 5px;
      font-size: 9.5px;
      font-weight: 700;
      color: var(--text-muted);
    }

    .cat-breakdown-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px solid var(--border-subtle);
    }
    .cat-breakdown-row {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }
    .mini-bar-track {
      width: 100%;
      height: 6px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.08);
      overflow: hidden;
    }
    .mini-bar-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.35s ease;
    }
    .health-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }
    .health-tile {
      padding: 10px;
      border-radius: 12px;
      background: rgba(8, 8, 14, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.08);
      text-align: left;
    }

    .coin-box canvas {
      width: 100%;
      height: 100%;
      cursor: grab;
      touch-action: none;
    }
    .coin-box canvas:active {
      cursor: grabbing;
    }
    .coin-hint {
      position: absolute;
      bottom: -2px;
      font-size: 9px;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: var(--text-muted);
      pointer-events: none;
    }

    /* 3-Column Mini KPI Strip */
    .kpi-grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid var(--border-subtle);
    }
    .kpi-mini {
      text-align: center;
      padding: 6px 4px;
      border-radius: 10px;
      background: rgba(7, 7, 11, 0.55);
      border: 1px solid rgba(255, 255, 255, 0.06);
    }
    .kpi-mini-label {
      margin: 0;
      font-size: 10px;
      font-weight: 700;
      color: var(--text-muted);
      text-transform: uppercase;
    }
    .kpi-mini-val {
      margin: 3px 0 0;
      font-size: 14px;
      font-weight: 800;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    /* Hero Banner Carousel */
    .carousel-viewport {
      overflow: hidden;
      border-radius: var(--radius-xl);
      width: 100%;
    }
    .carousel-track {
      display: flex;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .carousel-slide {
      min-width: 100%;
      padding: 1px;
    }
    .carousel-dots {
      display: flex;
      justify-content: center;
      gap: 6px;
      margin-top: 8px;
    }
    .carousel-dot {
      width: 8px;
      height: 8px;
      padding: 0;
      border-radius: 999px;
      border: none;
      background: rgba(255, 255, 255, 0.22);
      cursor: pointer;
      transition: width 0.2s ease, background 0.2s ease;
    }
    .carousel-dot.active {
      width: 22px;
      background: var(--crimson);
    }
    .banner-cyber {
      background-image:
        radial-gradient(circle at 90% 10%, rgba(255, 30, 60, 0.28), transparent 50%),
        linear-gradient(135deg, rgba(34, 10, 18, 0.96), rgba(10, 10, 16, 0.98));
    }
    .banner-ember {
      background-image:
        radial-gradient(circle at 85% 20%, rgba(255, 184, 0, 0.20), transparent 52%),
        linear-gradient(135deg, rgba(38, 12, 16, 0.96), rgba(12, 10, 15, 0.98));
    }
    .banner-studio {
      background-image:
        radial-gradient(circle at 15% 15%, rgba(255, 30, 60, 0.24), transparent 55%),
        linear-gradient(135deg, rgba(28, 10, 20, 0.96), rgba(10, 10, 18, 0.98));
    }

    /* Progress Bar Track */
    .progress-track {
      width: 100%;
      height: 11px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.08);
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, 0.08);
    }
    .progress-fill {
      position: relative;
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #B30024 0%, #FF1E3C 48%, var(--tier-accent) 100%);
      box-shadow: 0 0 12px var(--tier-glow);
      transition: width 0.45s ease;
      overflow: hidden;
    }
    .progress-fill::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(90deg, transparent 0%, rgba(255, 255, 255, 0.32) 50%, transparent 100%);
      animation: barShimmer 2.4s linear infinite;
    }
    @keyframes barShimmer {
      from { transform: translateX(-100%); }
      to { transform: translateX(100%); }
    }

    /* Smart Alerts & Transaction Rows */
    .alert-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .alert-item {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      padding: 11px 13px;
      border-radius: 14px;
      background: rgba(22, 22, 34, 0.92);
      border: 1px solid var(--border-subtle);
      font-size: 12.5px;
      color: var(--text-primary);
      line-height: 1.4;
    }
    .alert-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      margin-top: 5px;
      flex-shrink: 0;
      background: var(--cyan);
    }
    .alert-crimson {
      border-color: rgba(255, 30, 60, 0.45);
      background: rgba(255, 30, 60, 0.12);
    }
    .alert-crimson .alert-dot { background: var(--crimson); }
    .alert-emerald {
      border-color: rgba(16, 185, 129, 0.45);
      background: rgba(16, 185, 129, 0.12);
    }
    .alert-emerald .alert-dot { background: var(--emerald); }
    .alert-amber {
      border-color: rgba(255, 184, 0, 0.45);
      background: rgba(255, 184, 0, 0.12);
    }
    .alert-amber .alert-dot { background: var(--amber); }

    .tx-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .tx-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 11px 12px;
      border-radius: 14px;
      background: rgba(10, 10, 16, 0.72);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }
    .tx-left {
      min-width: 0;
      flex: 1;
    }
    .tx-cat-row {
      display: flex;
      align-items: center;
      gap: 7px;
      min-width: 0;
    }
    .tx-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
    }
    .tx-cat {
      margin: 0;
      font-size: 13px;
      font-weight: 700;
      color: var(--text-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .tx-meta {
      margin: 2px 0 0;
      font-size: 11px;
      color: var(--text-secondary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .tx-right {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }
    .tx-amt {
      font-size: 14px;
      font-weight: 800;
    }
    .tx-btn {
      padding: 5px 8px;
      border-radius: 8px;
      font-size: 11px;
      font-weight: 700;
      border: 1px solid var(--border-subtle);
      background: rgba(255, 255, 255, 0.06);
      color: var(--text-primary);
      cursor: pointer;
    }
    .tx-btn-del {
      border-co
