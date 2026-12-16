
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
      border-color: rgba(255, 30, 60, 0.38);
      background: rgba(255, 30, 60, 0.14);
      color: #FFD1D8;
    }

    /* ==========================================================================
       CHARTS & BADGES
       ========================================================================== */
    .chart-wrap {
      position: relative;
      height: 210px;
      width: 100%;
    }
    .chart-wrap canvas {
      width: 100%;
      height: 100%;
      display: block;
    }
    .chart-tooltip {
      position: absolute;
      top: 6px;
      left: 50%;
      transform: translateX(-50%);
      padding: 4px 10px;
      border-radius: 10px;
      background: rgba(7, 7, 11, 0.94);
      border: 1px solid rgba(255, 30, 60, 0.65);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
      pointer-events: none;
      display: none;
    }
    .chart-tooltip.show { display: block; }
    .legend-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 6px;
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px solid var(--border-subtle);
    }
    .legend-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: 5px 8px;
      border-radius: 8px;
      background: rgba(7, 7, 11, 0.55);
      border: 1px solid rgba(255, 255, 255, 0.06);
      font-size: 11px;
      color: var(--text-primary);
    }
    .legend-swatch {
      width: 10px;
      height: 10px;
      border-radius: 3px;
      flex-shrink: 0;
    }

    .badges-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }
    .badge-card {
      padding: 10px;
      border-radius: 14px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      background: rgba(8, 8, 14, 0.65);
    }
    .badge-card.unlocked {
      border-color: rgba(255, 30, 60, 0.55);
      background: rgba(255, 30, 60, 0.14);
    }

    /* ==========================================================================
       COACH STUDIO (2 COOL REALISTIC MALE COACHES ONLY)
       ========================================================================== */
    .coach-switcher {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }
    .coach-option {
      padding: 12px 10px;
      border-radius: 18px;
      border: 1px solid var(--border-subtle);
      background: linear-gradient(155deg, rgba(24, 14, 22, 0.92), rgba(11, 11, 18, 0.96));
      color: var(--text-primary);
      text-align: center;
      cursor: pointer;
      transition: transform 0.18s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .coach-option:hover {
      transform: translateY(-2px);
      border-color: rgba(255, 30, 60, 0.55);
    }
    .coach-option.active {
      border-color: var(--crimson);
      background: linear-gradient(155deg, rgba(56, 12, 24, 0.92), rgba(16, 10, 18, 0.96));
      box-shadow: 0 0 22px rgba(255, 30, 60, 0.36), inset 0 1px 0 rgba(255, 120, 140, 0.35);
    }
    .coach-thumb {
      width: 66px;
      height: 66px;
      margin: 0 auto 8px;
      border-radius: 18px;
      overflow: hidden;
      border: 2px solid rgba(255, 255, 255, 0.22);
      background: #09090F;
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.65);
    }
    .coach-option.active .coach-thumb {
      border-color: var(--crimson);
      box-shadow: 0 0 16px rgba(255, 30, 60, 0.55);
    }
    .coach-stage-avatar {
      position: relative;
      width: 152px;
      height: 152px;
      margin: 0 auto 12px;
      border-radius: 28px;
      overflow: hidden;
      border: 2px solid rgba(255, 30, 60, 0.85);
      background: #08080E;
      box-shadow:
        0 0 32px rgba(255, 30, 60, 0.45),
        0 14px 28px rgba(0, 0, 0, 0.85),
        inset 0 0 18px rgba(255, 30, 60, 0.25);
      animation: coachBreathe 3.8s ease-in-out infinite;
    }
    .coach-stage-avatar::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 26px;
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.16) 0%, transparent 38%, transparent 72%, rgba(255, 30, 60, 0.18) 100%);
      pointer-events: none;
    }
    @keyframes coachBreathe {
      0%, 100% { transform: translateY(0) scale(1); }
      50% { transform: translateY(-3px) scale(1.018); }
    }
    .speech-bubble {
      margin-top: 12px;
      padding: 14px;
      border-radius: 16px;
      background: rgba(7, 7, 11, 0.78);
      border: 1px solid rgba(255, 30, 60, 0.36);
      font-size: 13px;
      color: var(--text-primary);
      text-align: center;
      line-height: 1.5;
    }
    .prompt-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-top: 12px;
    }

    /* ==========================================================================
       FORMS, FILTERS & INPUTS
       ========================================================================== */
    .form-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }
    .form-label {
      font-size: 11px;
      font-weight: 700;
      color: var(--text-secondary);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }
    .form-input, .form-select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.15);
      background: #0B0B12;
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 13px;
      outline: none;
    }
    .form-input:focus, .form-select:focus {
      border-color: var(--crimson);
    }
    .form-input::placeholder {
      color: var(--text-muted);
    }
    .form-error {
      margin: 0;
      font-size: 11px;
      font-weight: 600;
      color: #FF5A72;
      display: none;
    }
    .form-error.show { display: block; }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    .chip-row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }
    .filter-chip {
      padding: 6px 10px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      background: #0E0E17;
      color: var(--text-secondary);
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }
    .filter-chip.active {
      background: var(--crimson);
      border-color: var(--crimson);
      color: #FFFFFF;
    }

    /* ==========================================================================
       FIXED BOTTOM NAVIGATION DOCK + RAISED 3D '+' FAB
       ========================================================================== */
    .bottom-nav-wrap {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 480px;
      z-index: 40;
      padding: 8px 12px 12px;
      background: linear-gradient(to top, #07070B 65%, transparent);
      pointer-events: none;
    }
    .bottom-nav {
      pointer-events: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 6px 8px;
      border-radius: 22px;
      background: rgba(18, 18, 28, 0.96);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.85);
    }
    .nav-btn {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 3px;
      padding: 7px 4px;
      border-radius: 14px;
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      transition: color 0.18s ease, background 0.18s ease;
    }
    .nav-btn.active {
      color: var(--crimson);
      background: rgba(255, 30, 60, 0.14);
    }
    .fab-slot {
      margin: -30px 6px 0;
    }
    .fab-btn {
      width: 56px;
      height: 56px;
      border-radius: 18px;
      border: 1px solid rgba(255, 190, 200, 0.55);
      background: linear-gradient(135deg, #FF1E3C, #B91C1C);
      color: #FFFFFF;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow:
        0 5px 0 var(--crimson-shadow),
        0 12px 24px -4px rgba(255, 30, 60, 0.65),
        inset 0 2px 2px rgba(255, 255, 255, 0.4);
      transition: transform 0.14s ease, box-shadow 0.14s ease;
    }
    .fab-btn:active {
      transform: translateY(4px) scale(0.95);
      box-shadow: 0 1px 0 var(--crimson-shadow);
    }

    /* ==========================================================================
       MODALS (SLIDE-UP BOTTOM SHEETS & CONFIRMATION) + TOAST
       ========================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      display: none;
      align-items: flex-end;
      justify-content: center;
      background: rgba(0, 0, 0, 0.78);
      backdrop-filter: blur(4px);
    }
    .modal-backdrop.open {
      display: flex;
    }
    .modal-backdrop.center {
      align-items: center;
      padding: 18px;
    }
    .sheet-panel {
      width: 100%;
      max-width: 480px;
      max-height: 92vh;
      overflow-y: auto;
      background: #14141F;
      border-top: 1px solid rgba(255, 30, 60, 0.45);
      border-radius: 26px 26px 0 0;
      padding: 18px 18px 24px;
      box-shadow: 0 -16px 40px rgba(0, 0, 0, 0.9);
      animation: sheetUp 0.22s ease-out;
    }
    @keyframes sheetUp {
      from { transform: translateY(40px); opacity: 0.4; }
      to { transform: translateY(0); opacity: 1; }
    }
    .sheet-handle {
      width: 42px;
      height: 4px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.22);
      margin: 0 auto 14px;
    }

    .type-toggle {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      padding: 4px;
      border-radius: 14px;
      background: #090910;
      border: 1px solid var(--border-subtle);
    }
    .type-toggle-btn {
      padding: 10px;
      border-radius: 10px;
      border: 1px solid transparent;
      background: transparent;
      color: var(--text-secondary);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }
    .type-toggle-btn.active-out {
      background: rgba(255, 30, 60, 0.20);
      border-color: rgba(255, 30, 60, 0.55);
      color: #FFD1D8;
    }
    .type-toggle-btn.active-in {
      background: rgba(16, 185, 129, 0.20);
      border-color: rgba(16, 185, 129, 0.55);
      color: #A7F3D0;
    }

    .toast-wrap {
      position: fixed;
      top: 72px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 80;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      pointer-events: none;
      width: calc(100% - 32px);
      max-width: 440px;
    }
    .toast-msg {
      padding: 10px 16px;
      border-radius: 14px;
      background: rgba(18, 18, 28, 0.96);
      border: 1px solid rgba(255, 30, 60, 0.65);
      color: #FFFFFF;
      font-size: 12.5px;
      font-weight: 700;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.8);
      transition: opacity 0.25s ease, transform 0.25s ease;
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       REAL NATIVE-FEEL MOBILE APP SHELL (NO FAKE PHONE FRAME OR STATUS BAR)
       ======================================================================== -->
  <div class="app-shell">

    <!-- COMPACT APP HEADER -->
    <header class="app-header">
      <div class="brand-wrap">
        <div class="brand-icon" aria-hidden="true">
          <svg viewBox="0 0 48 48" width="26" height="26" fill="none" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="cxLogoG" x1="0" y1="0" x2="48" y2="48" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#FF1E3C" />
                <stop offset="100%" stop-color="#991B1B" />
              </linearGradient>
            </defs>
            <polygon points="24,3 42,13.5 42,34.5 24,45 6,34.5 6,13.5" fill="#09090F" stroke="url(#cxLogoG)" stroke-width="3.2" />
            <path d="M27 10L15 25.5H23.5L20.5 38L33 21.5H24.5L27 10Z" fill="#FF1E3C" />
            <path d="M27 10L24.5 21.5H33L27 10Z" fill="#FECDD3" opacity="0.55" />
          </svg>
        </div>
        <div style="min-width:0;">
          <div class="brand-title-row">
            <h1 class="brand-title">CHILLAR<span>X</span></h1>
            <span id="headerTierBadge" class="tier-badge">CRIMSON START</span>
          </div>
          <p class="brand-sub" data-i18n="appSub">Pocket Money &amp; Savings Tracker</p>
        </div>
      </div>

      <div class="header-actions">
        <button id="btnLangToggle" type="button" class="icon-btn icon-btn-lang" title="Switch Language (English / বাংলা / हिन्दी)">EN</button>
        <button id="btnHeaderGoal" type="button" class="icon-btn" data-i18n="goalBtn">Goal</button>
        <button id="btnResetDemo" type="button" class="icon-btn icon-btn-crimson" title="Reset Demo Data" data-i18n="resetBtn">Reset</button>
      </div>
    </header>

    <!-- MAIN SCROLLABLE CONTENT -->
    <main class="app-main">

      <!-- ====================================================================
           TAB 1: HOME (Motivation, Balance + 3D Coin, Snapshot, Carousel, Goal)
           ==================================================================== -->
      <section id="tab-home" class="tab-view active">

        <!-- DAILY MOTIVATION LINE GRADIENT BANNER -->
        <div class="motivation-card">
          <div class="section-row">
            <span class="pill" style="background:linear-gradient(90deg, rgba(255,30,60,0.28), rgba(255,77,46,0.25));">
              <svg viewBox="0 0 24 24" width="11" height="11" fill="#FFB800"><path d="M13 2L4 14h7l-1 8 10-12h-7l0-8z"/></svg>
              <span data-i18n="mindsetPill">CHILLARX MINDSET</span>
            </span>
            <button id="btnNextQuote" type="button" class="icon-btn" style="height:26px; padding:0 9px; font-size:10.5px;" data-i18n="nextQuote">Next Quote ↻</button>
          </div>
          <p id="dailyMotivationText" class="motivation-quote">Small rupees saved today build the empire you dream of tomorrow.</p>
        </div>

        <!-- INTERACTIVE 3D BALANCE HERO + NATIVE CANVAS 3D COIN VAULT -->
        <div data-tilt-3d class="card card-crimson">
          <div class="balance-top">
            <div style="min-width:0; flex:1;">
              <span class="pill" data-i18n="coinVault">3D Coin Vault</span>
              <p class="section-sub" style="margin-top:8px; text-transform:uppercase; font-size:11px; font-weight:700;" data-i18n="currentBalance">Current Balance</p>
              <p id="kpiBalance" class="balance-value balance-gradient">₹0</p>
              <p id="kpiBalanceNote" class="section-sub" style="font-size:11.5px;">Available towards your goal</p>
            </div>
            <div class="coin-box">
              <canvas id="coinCanvas" title="Drag to spin 3D Chillarx Coin"></canvas>
              <span class="coin-hint" data-i18n="dragSpin">Drag to Spin</span>
            </div>
          </div>

          <div class="kpi-grid-3">
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="moneyIn">Money In</p>
              <p id="kpiReceived" class="kpi-mini-val text-emerald">₹0</p>
            </div>
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="moneyOut">Money Out</p>
              <p id="kpiSpent" class="kpi-mini-val text-crimson">₹0</p>
            </div>
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="thisWeek7d">This Week (7d)</p>
              <p id="kpiWeekSpent" class="kpi-mini-val" style="color:#FFD1D8;">₹0</p>
            </div>
          </div>

          <!-- LIVE INCOME VS EXPENSE RATIO BAR -->
          <div style="margin-top:10px;">
            <div class="section-row" style="font-size:10.5px; color:#C7CBD8;">
              <span data-i18n="inOutRatio">In vs Out Ratio</span>
              <span id="ratioLabel">0% In • 0% Out</span>
            </div>
            <div class="ratio-bar">
              <div id="ratioInBar" class="ratio-in" style="width:50%;"></div>
              <div id="ratioOutBar" class="ratio-out" style="width:50%;"></div>
            </div>
          </div>
        </div>

        <!-- QUICK DETAILED SNAPSHOT STRIP -->
        <div class="snapshot-grid">
          <div class="snapshot-card">
            <p class="kpi-mini-label" data-i18n="savingsRate">Savings Rate</p>
            <p id="snapSavingsRate" class="kpi-mini-val text-emerald">0%</p>
          </div>
          <div class="snapshot-card">
            <p class="kpi-mini-label" data-i18n="dailyAvgSpend">Daily Avg Spend</p>
            <p id="snapDailyAvg" class="kpi-mini-val" style="color:#FFD1D8;">₹0</p>
          </div>
          <div class="snapshot-card">
            <p class="kpi-mini-label" data-i18n="noSpendStreak">No-Spend Streak</p>
            <p id="snapStreak" class="kpi-mini-val text-amber">0d 🔥</p>
          </div>
        </div>

        <!-- 3-SLIDE INTERACTIVE RED & BLACK HERO BANNER CAROUSEL -->
        <div>
          <div id="heroCarouselViewport" class="carousel-viewport">
            <div id="heroCarouselTrack" class="carousel-track">

              <!-- Slide 1: Active Savings Goal Mission -->
              <div class="carousel-slide">
                <div class="card card-crimson banner-cyber" style="min-height:126px; display:flex; flex-direction:column; justify-content:space-between;">
                  <div class="section-row" style="align-items:flex-start;">
                    <div style="min-width:0;">
                      <span class="pill" data-i18n="goalMission">Goal Mission</span>
                      <h2 id="bannerGoalName" style="margin:6px 0 2px; font-size:17px; font-weight:800; color:#FFF;">Wireless Headphones</h2>
                      <p id="bannerGoalSub" class="section-sub" style="font-size:12px;">Target ₹2,000 • 20 days left</p>
                    </div>
                    <span id="bannerGoalPct" style="padding:5px 10px; border-radius:10px; background:rgba(7,7,11,0.75); border:1px solid rgba(255,30,60,0.55); font-size:15px; font-weight:800; color:#FF1E3C;">0%</span>
                  </div>
                  <div class="section-row" style="margin-top:10px;">
                    <span style="font-size:11px; color:#C7CBD8;">IAIB 2026 MoneyWise</span>
                    <button type="button" id="btnBannerGoal" class="btn-3d-red" style="padding:6px 12px; font-size:11.5px;" data-i18n="updateGoal">Update Goal</button>
                  </div>
                </div>
              </div>

              <!-- Slide 2: No-Spend Streak Arena -->
              <div class="carousel-slide">
                <div class="card card-crimson banner-ember" style="min-height:126px; display:flex; flex-direction:column; justify-content:space-between;">
                  <div class="section-row" style="align-items:flex-start;">
                    <div>
                      <span class="pill" data-i18n="streakArena">No-Spend Streak Arena</span>
                      <h2 style="margin:6px 0 2px; font-size:20px; font-weight:800; color:#FFF;"><span id="bannerStreakDays" class="text-crimson">0</span> <span data-i18n="dayStreak">Day Streak</span></h2>
                      <p class="section-sub" style="font-size:12px;" data-i18n="streakSub">Zero-spend days accelerate your savings!</p>
                    </div>
                    <div style="width:42px; height:42px; border-radius:12px; background:rgba(255,30,60,0.2); border:1px solid rgba(255,30,60,0.45); display:flex; align-items:center; justify-content:center; color:#FF1E3C;">
                      <svg viewBox="0 0 24 24" width="22" height="22" fill="currentColor"><path d="M12.7 2.2c.4 2.5-.8 4.4-2.2 5.9-1.3 1.4-2.5 2.7-2.5 4.9 0 2.5 2 4.5 4.5 4.5 2.9 0 5-2.3 5-5.3 0-2.1-.9-3.9-2.2-5.4.2 1.4-.3 2.6-1.2 3.3.3-2.6-.4-5.7-1.4-7.9zM12 22c-4.4 0-8-3.4-8-7.8 0-3.4 2.2-6 4.2-8.1C9.8 4.4 11 3 11 1c3.5 1.8 6 5.2 6.4 8.5.7-.9 1.2-2 1.3-3.2 1.4 2 2.3 4.3 2.3 6.9 0 4.9-3.9 8.8-9 8.8z"/></svg>
                    </div>
                  </div>
                  <div class="section-row" style="margin-top:8px;">
                    <span style="font-size:11.5px; color:#FFD1D8; font-weight:700;"><span data-i18n="bestStreakLabel">Best Streak</span>: <strong id="bannerBestStreak">0</strong> <span data-i18n="daysWord">days</span></span>
                    <button type="button" data-goto-tab="stats" class="btn-3d-dark" style="padding:5px 10px; font-size:11px;" data-i18n="viewBadges">View Badges</button>
                  </div>
                </div>
              </div>

              <!-- Slide 3: Meet Your Red & Black Coaches -->
              <div class="carousel-slide">
                <div class="card card-crimson banner-studio" style="min-height:126px; display:flex; align-items:center; justify-content:space-between; gap:12px;">
                  <div style="min-width:0; flex:1;">
                    <span class="pill" data-i18n="coachStudio">Coach Studio</span>
                    <h2 id="bannerCoachName" style="margin:6px 0 2px; font-size:16px; font-weight:800; color:#FFF;">Captain Veer Ready</h2>
                    <p class="section-sub" style="font-size:11.5px;" data-i18n="coachBannerSub">Live rupee advice from your real stats.</p>
                    <button type="button" data-goto-tab="coach" class="btn-3d-red" style="padding:6px 12px; font-size:11.5px; margin-top:8px;" data-i18n="openCoach">Open Coach</button>
                  </div>
                  <div id="bannerCoachAvatar" style="width:78px; height:78px; border-radius:18px; overflow:hidden; border:2px solid rgba(255,30,60,0.75); background:#08080E; flex-shrink:0; box-shadow:0 0 18px rgba(255,30,60,0.35);"></div>
                </div>
              </div>

            </div>
          </div>

          <div class="carousel-dots">
            <button type="button" class="carousel-dot active" data-slide="0" aria-label="Slide 1"></button>
            <button type="button" class="carousel-dot" data-slide="1" aria-label="Slide 2"></button>
            <button type="button" class="carousel-dot" data-slide="2" aria-label="Slide 3"></button>
          </div>
        </div>

        <!-- F5: SAVINGS GOAL PROGRESS CARD -->
        <div data-tilt-3d class="card">
          <div class="section-row" style="margin-bottom:10px;">
            <div style="min-width:0;">
              <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
                <span style="font-size:10px; font-weight:800; text-transform:uppercase; letter-spacing:0.06em; color:var(--crimson);" data-i18n="savingsGoalProgress">Savings Goal Progress</span>
                <span id="goalPaceBadge" class="pill" style="padding:1px 7px; font-size:9px;">ON TRACK</span>
              </div>
              <h2 id="goalTitleDisplay" style="margin:2px 0 0; font-size:17px; font-weight:800; color:#FFF;">Wireless Headphones</h2>
            </div>
            <div style="display:flex; gap:6px; flex-shrink:0;">
              <button type="button" id="btnShareGoal" class="btn-3d-dark" title="Copy savings progress to share" data-i18n="shareBtn">Share</button>
              <button type="button" id="btnCardGoal" class="btn-3d-dark" data-i18n="editBtn">Edit</button>
            </div>
          </div>

          <div class="section-row" style="font-size:12.5px; margin-bottom:6px;">
            <span class="text-muted"><span data-i18n="savedWord">Saved</span> <strong id="goalSavedAmount" style="color:#FFF;">₹0</strong> <span data-i18n="ofWord">of</span> <span id="goalTargetAmount">₹2,000</span></span>
            <span id="goalPercentText" style="font-weight:800; color:var(--tier-accent);">0%</span>
          </div>
          <div class="progress-track">
            <div id="goalProgressBar" class="progress-fill" style="width:0%;"></div>
          </div>
          <div class="milestone-markers">
            <span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span>
          </div>
          <div class="kpi-grid-3" style="margin-top:12px;">
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="stillNeeded">Still Needed</p>
              <p id="goalRemainingText" class="kpi-mini-val" style="color:#FFF;">₹0</p>
            </div>
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="targetDate">Target Date</p>
              <p id="goalDateText" class="kpi-mini-val" style="color:#FFD1D8;">--</p>
            </div>
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="timeLeft">Time Left</p>
              <p id="goalDaysLeftText" class="kpi-mini-val text-amber">--</p>
            </div>
          </div>

          <p class="micro-motivation" data-i18n="goalFooterQuote">"Consistency beats intensity — every ₹50 saved brings your goal closer."</p>
        </div>

        <!-- F6: SMART ALERTS -->
        <div>
          <div class="section-row" style="margin-bottom:8px; padding:0 2px;">
            <h3 class="section-title" data-i18n="smartAlerts">Smart Alerts</h3>
            <span style="font-size:11px; color:var(--text-secondary);" data-i18n="autoUpdated">Auto-updated</span>
          </div>
          <div id="smartAlertsContainer" class="alert-list"></div>
        </div>

        <!-- RECENT TRANSACTIONS PREVIEW -->
        <div class="card">
          <div class="section-row" style="margin-bottom:10px;">
            <h3 class="section-title" data-i18n="recentActivity">Recent Activity</h3>
            <button type="button" data-goto-tab="history" style="background:none; border:none; color:var(--crimson); font-size:12px; font-weight:700; cursor:pointer;" data-i18n="viewAll">View All →</button>
          </div>
          <div id="homeRecentList" class="tx-list"></div>
        </div>
      </section>

      <!-- ====================================================================
           TAB 2: STATS (Charts, Monthly Budget Banner, Streak & 7 Badges)
           ==================================================================== -->
      <section id="tab-stats" class="tab-view">
        <div>
          <h2 style="margin:0; font-size:19px; font-weight:800;" data-i18n="analyticsTitle">Analytics &amp; Milestones</h2>
          <p class="section-sub" data-i18n="analyticsSub">Interactive spending charts, budget &amp; badges</p>
        </div>

        <!-- MONTHLY BUDGET BANNER -->
        <div class="card card-crimson banner-cyber">
          <div class="section-row" style="margin-bottom:10px;">
            <div>
              <h3 style="margin:0; font-size:15px; font-weight:800; color:#FFF;" data-i18n="monthlyBudgetTitle">Monthly Spending Budget</h3>
              <span id="budgetStatusPill" class="pill" style="margin-top:5px;">SAFE</span>
            </div>
            <button id="btnEditBudget" type="button" class="btn-3d-dark" data-i18n="editBudgetBtn">Edit Budget</button>
          </div>
          <div class="section-row" style="font-size:12.5px; margin-bottom:6px;">
            <span class="text-muted"><span data-i18n="spentWord">Spent</span>: <strong id="budgetSpentText" style="color:#FFF;">₹0</strong> / <span id="budgetLimitText">₹1,500</span></span>
            <span id="budgetPercentText" style="font-weight:800; color:var(--crimson);">0%</span>
          </div>
          <div class="progress-track">
            <div id="budgetProgressBar" class="progress-fill" style="width:0%;"></div>
          </div>
          <p id="budgetStatusText" class="section-sub" style="margin-top:8px; font-size:12px;">₹1,500 remaining this month.</p>
        </div>

        <!-- NATIVE DOUGHNUT CHART: SPENDING BY CATEGORY -->
        <div class="card">
          <div class="section-row" style="margin-bottom:8px;">
            <div>
              <h3 style="margin:0; font-size:15px; font-weight:800;" data-i18n="spendingByCat">Spending by Category</h3>
              <p class="section-sub" style="font-size:11.5px;" data-i18n="doughnutHint">Tap or hover a slice for rupee breakdown</p>
            </div>
            <span class="pill" data-i18n="doughnutPill">Doughnut</span>
          </div>
          <div class="chart-wrap">
            <canvas id="doughnutCanvas"></canvas>
            <div id="doughnutTooltip" class="chart-tooltip"></div>
            <div id="doughnutEmpty" style="display:none; position:absolute; inset:0; align-items:center; justify-content:center; color:var(--text-secondary); font-size:12.5px;" data-i18n="noExpensesYet">No expenses recorded yet.</div>
          </div>
          <div id="doughnutLegend" class="legend-grid"></div>
          <div id="categoryBreakdownList" class="cat-breakdown-list"></div>
        </div>

        <!-- NATIVE BAR CHART: 7-DAY CASH FLOW -->
        <div class="card">
          <div class="section-row" style="margin-bottom:8px;">
            <div>
              <h3 style="margin:0; font-size:15px; font-weight:800;" data-i18n="cashFlowTitle">7-Day Cash Flow</h3>
              <p class="section-sub" style="font-size:11.5px;" data-i18n="cashFlowSub">Money In vs Money Out (Last 7 days)</p>
            </div>
            <div style="display:flex; gap:10px; font-size:11px; color:var(--text-secondary);">
              <span style="display:inline-flex; align-items:center; gap:4px;"><span style="width:9px; height:9px; border-radius:2px; background:#10B981;"></span><span data-i18n="inShort">In</span></span>
              <span style="display:inline-flex; align-items:center; gap:4px;"><span style="width:9px; height:9px; border-radius:2px; background:#FF1E3C;"></span><span data-i18n="outShort">Out</span></span>
            </div>
          </div>
          <div class="chart-wrap" style="height:190px;">
            <canvas id="barCanvas"></canvas>
            <div id="barTooltip" class="chart-tooltip"></div>
          </div>
          <div class="kpi-grid-3" style="margin-top:10px; padding-top:10px;">
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="sevenDayIn">7-Day In</p>
              <p id="weekInText" class="kpi-mini-val text-emerald">₹0</p>
            </div>
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="sevenDayOut">7-Day Out</p>
              <p id="weekOutText" class="kpi-mini-val text-crimson">₹0</p>
            </div>
            <div class="kpi-mini">
              <p class="kpi-mini-label" data-i18n="weeklyNet">Weekly Net</p>
              <p id="weekNetText" class="kpi-mini-val" style="color:#FFF;">₹0</p>
            </div>
          </div>
        </div>

        <!-- DETAILED FINANCIAL HEALTH METRICS -->
        <div class="card">
          <h3 class="section-title" style="margin-bottom:10px;" data-i18n="healthDetails">Financial Health Details</h3>
          <div class="health-grid">
            <div class="health-tile">
              <p class="kpi-mini-label" data-i18n="highestSpend">Highest Single Spend</p>
              <p id="healthMaxExpense" class="kpi-mini-val text-crimson">₹0</p>
            </div>
            <div class="health-tile">
              <p class="kpi-mini-label" data-i18n="topSpendCat">Top Spend Category</p>
              <p id="healthTopCat" class="kpi-mini-val" style="color:#FFF;">None</p>
            </div>
            <div class="health-tile">
              <p class="kpi-mini-label" data-i18n="totalRecords">Total Records</p>
              <p id="healthTotalTx" class="kpi-mini-val" style="color:#FFD1D8;">0</p>
            </div>
            <div class="health-tile">
              <p class="kpi-mini-label" data-i18n="avgExpenseSize">Avg Expense Size</p>
              <p id="healthAvgExpense" class="kpi-mini-val text-amber">₹0</p>
            </div>
          </div>
        </div>

        <!-- 7 SAVINGS MILESTONES & BADGES -->
        <div class="card">
          <div class="section-row" style="margin-bottom:10px;">
            <h3 class="section-title" data-i18n="milestonesBadges">Milestones &amp; Badges</h3>
            <span id="badgesUnlockedCount" class="pill">0 / 7</span>
          </div>
          <div id="badgesGrid" class="badges-grid"></div>
        </div>
      </section>

      <!-- ====================================================================
           TAB 3: COACH STUDIO (2 Cool Realistic Male Coaches ONLY)
           ==================================================================== -->
      <section id="tab-coach" class="tab-view">

        <!-- COACH STUDIO BANNER -->
        <div class="card card-crimson banner-studio">
          <div class="section-row">
            <div>
              <span class="pill" data-i18n="coachStudioBanner">Chillarx Coach Studio</span>
              <h2 style="margin:6px 0 2px; font-size:18px; font-weight:800;" data-i18n="proMentors">Pro Money Mentors</h2>
              <p class="section-sub" style="font-size:11.5px;" data-i18n="coachLocalSub">100% local • Powered by your live rupees</p>
            </div>
            <div style="text-align:right; background:rgba(7,7,11,0.7); border:1px solid rgba(255,30,60,0.45); border-radius:12px; padding:8px 12px;">
              <p style="margin:0; font-size:9px; text-transform:uppercase; color:var(--text-secondary); font-weight:700;" data-i18n="savingsRank">Savings Rank</p>
              <p id="coachArenaRank" style="margin:2px 0 0; font-size:14px; font-weight:800; color:var(--tier-accent);">ROOKIE</p>
            </div>
          </div>
        </div>

        <!-- 2-COLUMN REALISTIC MALE COACH SWITCHER -->
        <div id="coachSwitcher" class="coach-switcher"></div>

        <!-- ACTIVE COACH 3D STUDIO CARD -->
        <div id="coachShowcaseCard" class="card card-crimson" style="text-align:center;">
          <div id="coachAvatarBox" class="coach-stage-avatar"></div>
          <span id="coachRoleTag" class="pill">Indian Cricket Captain</span>
          <h3 id="coachName" style="margin:6px 0 0; font-size:19px; font-weight:800;">Captain Veer</h3>

          <div id="coachMessage" class="speech-bubble">
            Analyzing your Chillarx vault...
          </div>

          <div class="prompt-grid">
            <button type="button" class="btn-3d-dark coach-prompt-btn" data-prompt="goal" data-i18n="promptGoal">Plan My Goal</button>
            <button type="button" class="btn-3d-dark coach-prompt-btn" data-prompt="topspend" data-i18n="promptTopSpend">Analyze Top Spend</button>
            <button type="button" class="btn-3d-dark coach-prompt-btn" data-prompt="roast" data-i18n="promptRoast">Roast My Habits</button>
            <button type="button" class="btn-3d-dark coach-prompt-btn" data-prompt="hype" data-i18n="promptHype">Hype Me Up</button>
          </div>
          <p class="micro-motivation" data-i18n="coachFooterQuote">"Discipline with pocket money today builds unstoppable wealth habits tomorrow."</p>
        </div>
      </section>

      <!-- ====================================================================
           TAB 4: HISTORY (F2 Saved History, F3 Edit/Delete, F4 Filter/Search)
           ==================================================================== -->
      <section id="tab-history" class="tab-view">
        <div class="section-row">
          <div>
            <h2 style="margin:0; font-size:19px; font-weight:800;" data-i18n="savedHistory">Saved History</h2>
            <p class="section-sub" style="font-size:11.5px;" data-i18n="savedHistorySub">Newest first • Saved on this device</p>
          </div>
          <button id="btnClearAll" type="button" class="icon-btn icon-btn-crimson" data-i18n="clearAll">Clear All</button>
        </div>

        <!-- F4: SEARCH, CATEGORY & DATE RANGE FILTERS -->
        <div class="card" style="display:flex; flex-direction:column; gap:10px;">
          <input id="filterSearch" type="text" class="form-input" placeholder="Search note, category, amount..." data-i18n-placeholder="searchPlaceholder" />

          <div class="grid-2">
            <div class="form-group">
              <label for="filterCategory" class="form-label" data-i18n="categoryLabel">Category</label>
              <select id="filterCategory" class="form-select">
                <option value="ALL" data-i18n="allCategories">All Categories</option>
                <option value="Pocket Money" data-i18n-cat="Pocket Money">Pocket Money</option>
                <option value="Food & Snacks" data-i18n-cat="Food & Snacks">Food &amp; Snacks</option>
                <option value="Travel" data-i18n-cat="Travel">Travel</option>
                <option value="Books & Study" data-i18n-cat="Books & Study">Books &amp; Study</option>
                <option value="Entertainment" data-i18n-cat="Entertainment">Entertainment</option>
                <option value="Gift/Other" data-i18n-cat="Gift/Other">Gift/Other</option>
              </select>
            </div>
            <div class="form-group">
              <label for="filterType" class="form-label" data-i18n="typeLabel">Type</label>
              <select id="filterType" class="form-select">
                <option value="ALL" data-i18n="allTypes">All Types</option>
                <option value="in" data-i18n="moneyIn">Money In</option>
                <option value="out" data-i18n="moneyOut">Money Out</option>
              </select>
            </div>
          </div>

          <div class="chip-row">
            <button type="button" class="filter-chip active" data-preset="all" data-i18n="allTime">All Time</button>
            <button type="button" class="filter-chip" data-preset="week" data-i18n="thisWeek7d">This Week (7d)</button>
            <button type="button" class="filter-chip" data-preset="month" data-i18n="thisMonth">This Month</button>
            <button type="button" class="filter-chip" data-preset="custom" data-i18n="custom">Custom</button>
            <button type="button" id="btnResetFilters" class="filter-chip" style="margin-left:auto;" data-i18n="resetBtn">Reset</button>
          </div>

          <div id="customDateWrap" class="grid-2" style="display:none;">
            <div class="form-group">
              <label for="filterFrom" class="form-label" data-i18n="fromDate">From Date</label>
              <input id="filterFrom" type="date" class="form-input" />
            </div>
            <div class="form-group">
              <label for="filterTo" class="form-label" data-i18n="toDate">To Date</label>
              <input id="filterTo" type="date" class="form-input" />
            </div>
          </div>
          <p id="errCustomDate" class="form-error"></p>

          <div class="section-row" style="padding-top:6px; border-top:1px solid var(--border-subtle); font-size:12px;">
            <span id="filteredCountText" class="text-muted">0 records</span>
            <span id="filteredNetText" style="font-weight:800; color:#FFF;">Net ₹0</span>
          </div>
        </div>

        <div id="historyList" class="tx-list"></div>
      </section>
    </main>

    <!-- ======================================================================
         FIXED BOTTOM NAVIGATION BAR + RAISED 3D CRIMSON '+' BUTTON
         ====================================================================== -->
    <div class="bottom-nav-wrap">
      <nav class="bottom-nav" aria-label="App Navigation">
        <button type="button" class="nav-btn active" data-tab="home">
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 10.5L12 3l9 7.5"/><path d="M5 9.5V20h14V9.5"/></svg>
          <span data-i18n="navHome">Home</span>
        </button>
        <button type="button" class="nav-btn" data-tab="stats">
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12A9 9 0 1 1 12 3v9z"/><path d="M15.5 3.7A9 9 0 0 1 20.3 8.5"/></svg>
          <span data-i18n="navStats">Stats</span>
        </button>

        <div class="fab-slot">
          <button id="btnOpenAdd" type="button" class="fab-btn" aria-label="Add Transaction">
            <svg viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="2.8" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>
          </button>
        </div>

        <button type="button" class="nav-btn" data-tab="coach">
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2L4 14h7l-1 8 10-12h-7l0-8z"/></svg>
          <span data-i18n="navCoach">Coach</span>
        </button>
        <button type="button" class="nav-btn" data-tab="history">
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>
          <span data-i18n="navHistory">History</span>
        </button>
      </nav>
    </div>
  </div>

  <!-- ========================================================================
       MODAL 1: ADD / EDIT TRANSACTION (F1 & F3)
       ======================================================================== -->
  <div id="txModal" class="modal-backdrop">
    <div class="sheet-panel">
      <div class="sheet-handle"></div>
      <div class="section-row" style="margin-bottom:14px;">
        <div>
          <h3 id="txModalTitle" style="margin:0; font-size:18px; font-weight:800;">Add Transaction</h3>
          <p class="section-sub" style="font-size:11.5px;" data-i18n="txModalSub">Log pocket money received or expense spent</p>
        </div>
        <button type="button" class="icon-btn close-modal" aria-label="Close">✕</button>
      </div>

      <form id="txForm" novalidate style="display:flex; flex-direction:column; gap:12px;">
        <input type="hidden" id="txEditId" value="" />
        <input type="hidden" id="txType" value="out" />

        <div class="type-toggle">
          <button type="button" id="btnTypeOut" class="type-toggle-btn active-out" data-i18n="btnMoneyOut">− Money Out</button>
          <button type="button" id="btnTypeIn" class="type-toggle-btn" data-i18n="btnMoneyIn">+ Money In</button>
        </div>

        <div class="grid-2">
          <div class="form-group">
            <label for="txDate" class="form-label" data-i18n="dateReq">Date *</label>
            <input id="txDate" type="date" class="form-input" required />
            <p id="errTxDate" class="form-error"></p>
          </div>
          <div class="form-group">
            <label for="txAmount" class="form-label" data-i18n="amountReq">Amount (₹) *</label>
            <input id="txAmount" type="number" step="0.01" min="0.01" class="form-input" placeholder="e.g. 120" required />
            <p id="errTxAmount" class="form-error"></p>
          </div>
        </div>

        <div class="form-group">
          <label for="txCategory" class="form-label" data-i18n="categoryReq">Category *</label>
          <select id="txCategory" class="form-select" required>
            <option value="Food & Snacks" data-i18n-cat="Food & Snacks">Food &amp; Snacks</option>
            <option value="Pocket Money" data-i18n-cat="Pocket Money">Pocket Money</option>
            <option value="Travel" data-i18n-cat="Travel">Travel</option>
            <option value="Books & Study" data-i18n-cat="Books & Study">Books &amp; Study</option>
            <option value="Entertainment" data-i18n-cat="Entertainment">Entertainment</option>
            <option value="Gift/Other" data-i18n-cat="Gift/Other">Gift/Other</option>
          </select>
          <p id="errTxCategory" class="form-error"></p>
        </div>

        <div class="form-group">
          <label for="txNote" class="form-label" data-i18n="noteOpt">Note (Optional)</label>
          <input id="txNote" type="text" maxlength="80" class="form-input" placeholder="e.g. Canteen samosa & cold coffee" data-i18n-placeholder="notePlaceholder" />
        </div>

        <button type="submit" id="txSubmitBtn" class="btn-3d-red" style="width:100%; padding:13px; font-size:14px; margin-top:4px;">Save Transaction</button>
      </form>
    </div>
  </div>

  <!-- ========================================================================
       MODAL 2: EDIT SAVINGS GOAL (F5)
       ======================================================================== -->
  <div id="goalModal" class="modal-backdrop">
    <div class="sheet-panel">
      <div class="sheet-handle"></div>
      <div class="section-row" style="margin-bottom:14px;">
        <h3 style="margin:0; font-size:18px; font-weight:800;" data-i18n="setGoalTitle">Set Savings Goal</h3>
        <button type="button" class="icon-btn close-modal" aria-label="Close">✕</button>
      </div>
      <form id="goalForm" novalidate style="display:flex; flex-direction:column; gap:12px;">
        <div class="form-group">
          <label for="goalNameInput" class="form-label" data-i18n="goalNameReq">Goal Name *</label>
          <input id="goalNameInput" type="text" maxlength="50" class="form-input" required />
          <p id="errGoalName" class="form-error"></p>
        </div>
        <div class="grid-2">
          <div class="form-group">
            <label for="goalTargetInput" class="form-label" data-i18n="targetAmountReq">Target Amount (₹) *</label>
            <input id="goalTargetInput" type="number" step="1" min="1" class="form-input" required />
            <p id="errGoalTarget" class="form-error"></p>
          </div>
          <div class="form-group">
            <label for="goalDateInput" class="form-label" data-i18n="targetDateReq">Target Date *</label>
            <input id="goalDateInput" type="date" class="form-input" required />
            <p id="errGoalDate" class="form-error"></p>
          </div>
        </div>
        <button type="submit" class="btn-3d-red" style="width:100%; padding:13px;" data-i18n="saveGoalBtn">Save Goal</button>
      </form>
    </div>
  </div>

  <!-- ========================================================================
       MODAL 3: EDIT MONTHLY BUDGET
       ======================================================================== -->
  <div id="budgetModal" class="modal-backdrop">
    <div class="sheet-panel">
      <div class="sheet-handle"></div>
      <div class="section-row" style="margin-bottom:14px;">
        <h3 style="margin:0; font-size:18px; font-weight:800;" data-i18n="monthlyLimitTitle">Monthly Spending Limit</h3>
        <button type="button" class="icon-btn close-modal" aria-label="Close">✕</button>
      </div>
      <form id="budgetForm" novalidate style="display:flex; flex-direction:column; gap:12px;">
        <div class="form-group">
          <label for="budgetLimitInput" class="form-label" data-i18n="monthlyLimitReq">Monthly Limit (₹) *</label>
          <input id="budgetLimitInput" type="number" step="10" min="1" class="form-input" required />
          <p id="errBudgetLimit" class="form-error"></p>
        </div>
        <button type="submit" class="btn-3d-red" style="width:100%; padding:13px;" data-i18n="saveBudgetBtn">Save Budget</button>
      </form>
    </div>
  </div>

  <!-- ========================================================================
       MODAL 4: IN-APP CONFIRMATION (ZERO window.confirm)
       ======================================================================== -->
  <div id="confirmModal" class="modal-backdrop center">
    <div class="card card-crimson" style="width:100%; max-width:360px;">
      <h3 id="confirmTitle" style="margin:0 0 6px; font-size:17px; font-weight:800;">Confirm Action</h3>
      <p id="confirmMessage" class="section-sub" style="margin-bottom:16px;">Are you sure?</p>
      <div class="grid-2">
        <button type="button" id="confirmCancelBtn" class="btn-3d-dark" style="padding:10px;" data-i18n="cancelBtn">Cancel</button>
        <button type="button" id="confirmOkBtn" class="btn-3d-red" style="padding:10px;" data-i18n="confirmBtn">Confirm</button>
      </div>
    </div>
  </div>

  <!-- TOAST CONTAINER (ZERO window.alert) -->
  <div id="toastWrap" class="toast-wrap"></div>

  <!-- ========================================================================
       CHILLARX APPLICATION SCRIPT (100% SELF-CONTAINED VANILLA JS)
       ======================================================================== -->
  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'chillarx_iaib2026_v4';
      const CATEGORIES = ['Pocket Money', 'Food & Snacks', 'Travel', 'Books & Study', 'Entertainment', 'Gift/Other'];
      const CATEGORY_COLORS = {
        'Food & Snacks': '#FF1E3C',
        'Travel': '#FB7185',
        'Books & Study': '#FFB800',
        'Entertainment': '#B91C1C',
        'Pocket Money': '#10B981',
        'Gift/Other': '#64748B',
      };

      const MOTIVATION_QUOTES = [
        'Small rupees saved today build the empire you dream of tomorrow.',
        'Do not save what is left after spending; spend what is left after saving.',
        'Every skipped impulse snack is a direct deposit into your dream goal.',
        'Discipline with ₹100 today prepares you to master ₹1,00,000 tomorrow.',
        'Your future self is watching your spending choices today — make them proud.',
        'A goal without a daily savings plan is just a wish. Lock in your pace!',
        'No-spend days are your secret superpower. Protect the streak!',
        'Track every rupee, own every habit, crush every milestone.',
        'Big dreams are funded by quiet, consistent pocket-money wins.',
        'Smart students do not just earn pocket money — they command it.',
        'Delay one impulse today so you can afford something unforgettable soon.',
        'Wealth starts the moment you decide where your money goes before it leaves.',
      ];

      /* ----------------------------------------------------------------------
         MULTI-LANGUAGE ENGINE (English / বাংলা / हिन्दी)
         ---------------------------------------------------------------------- */
      const LANG_ORDER = ['en', 'bn', 'hi'];
      const LANG_BADGE = { en: 'EN', bn: 'বাং', hi: 'हिं' };
      const LANG_NAME = { en: 'English', bn: 'বাংলা', hi: 'हिन्दी' };

      const CAT_I18N = {
        en: {
          'Pocket Money': 'Pocket Money',
          'Food & Snacks': 'Food & Snacks',
          'Travel': 'Travel',
          'Books & Study': 'Books & Study',
          'Entertainment': 'Entertainment',
          'Gift/Other': 'Gift/Other',
        },
        bn: {
          'Pocket Money': 'পকেট মানি',
          'Food & Snacks': 'খাবার ও স্ন্যাকস',
          'Travel': 'যাতায়াত',
          'Books & Study': 'বই ও পড়াশোনা',
          'Entertainment': 'বিনোদন',
          'Gift/Other': 'উপহার / অন্যান্য',
        },
        hi: {
          'Pocket Money': 'पॉकेट मनी',
          'Food & Snacks': 'खाना और स्नैक्स',
          'Travel': 'यात्रा',
          'Books & Study': 'किताबें और पढ़ाई',
          'Entertainment': 'मनोरंजन',
          'Gift/Other': 'उपहार / अन्य',
        },
      };

      const MOTIVATION_I18N = {
        en: MOTIVATION_QUOTES,
        bn: [
          'আজকের ছোট্ট সঞ্চয়ই আগামী দিনের বড় স্বপ্ন পূরণ করে।',
          'খরচের পর যা বাঁচে তা নয়, আগে সঞ্চয় করে বাকিটা খরচ করো।',
          'প্রতিটি অপ্রয়োজনীয় খরচ কমানো মানেই লক্ষ্যের আরও কাছাকাছি যাওয়া।',
          'আজ ১০০ টাকা সামলাতে পারলে কাল ১ লাখ টাকাও সহজে সামলাতে পারবে।',
          'তোমার ভবিষ্যতের আমি আজকের খরচের দিকে তাকিয়ে আছে — তাকে গর্বিত করো।',
          'প্রতিদিনের সঞ্চয়ের হিসাব ছাড়া লক্ষ্য শুধু স্বপ্নই থেকে যায়।',
          'খরচহীন দিনগুলোই তোমার সুপারপাওয়ার — স্ট্রিক ধরে রাখো!',
          'প্রতিটি টাকার হিসাব রাখো, নিজের অভ্যাসের মালিক হও।',
          'বড় স্বপ্নগুলো পূরণ হয় প্রতিদিনের ছোট ছোট পকেট মানি জমানো থেকেই।',
          'স্মার্ট স্টুডেন্টরা শুধু পকেট মানি পায় না — সেটা বুদ্ধি করে কাজে লাগায়।',
          'আজ একটা অকারণ খরচ থামাও, যাতে কাল প্রিয় জিনিসটা কিনতে পারো।',
          'টাকা বেরিয়ে যাওয়ার আগেই তার গন্তব্য ঠিক করাই আসল সঞ্চয়ের শুরু।',
        ],
        hi: [
          'आज बचाए गए छोटे रुपये ही कल के बड़े सपने पूरे करते हैं।',
          'खर्च के बाद जो बचे वो मत बचाओ, पहले बचाओ और बाकी खर्च करो।',
          'हर बेवजह का स्नैक छोड़ना आपके सपने के गोल में सीधी बचत है।',
          'आज ₹100 संभालना सीखोगे तो कल ₹1,00,000 भी आसानी से संभाल लोगे।',
          'आपका भविष्य आज के आपके खर्च देख रहा है — उसे गर्व महसूस कराओ।',
          'बिना रोज़ की प्लानिंग के गोल सिर्फ एक ख्वाहिश रह जाता है।',
          'नो-स्पेंड दिन आपकी सुपरपावर हैं — अपनी स्ट्रीक बचाकर रखो!',
          'हर रुपये का हिसाब रखो और अपनी आदतों पर कंट्रोल पाओ।',
          'बड़े सपने रोज़ की छोटी-छोटी पॉकेट मनी बचत से ही पूरे होते हैं।',
          'स्मार्ट स्टूडेंट्स पॉकेट मनी सिर्फ खर्च नहीं करते — उसे मैनेज करते हैं।',
          'आज एक फालतू खर्च रोको ताकि कल अपनी मनपसंद चीज़ खरीद सको।',
          'असली बचत तब शुरू होती है जब आप पैसे खर्च होने से पहले प्लान करते हैं।',
        ],
      };

      const I18N = {
        en: {
          appSub: 'Pocket Money & Savings Tracker',
          goalBtn: 'Goal',
          resetBtn: 'Reset',
          mindsetPill: 'CHILLARX MINDSET',
          nextQuote: 'Next Quote ↻',
          coinVault: '3D Coin Vault',
          currentBalance: 'Current Balance',
          dragSpin: 'Drag to Spin',
          moneyIn: 'Money In',
          moneyOut: 'Money Out',
          thisWeek7d: 'This Week (7d)',
          inOutRatio: 'In vs Out Ratio',
          savingsRate: 'Savings Rate',
          dailyAvgSpend: 'Daily Avg Spend',
          noSpendStreak: 'No-Spend Streak',
          goalMission: 'Goal Mission',
          updateGoal: 'Update Goal',
          streakArena: 'No-Spend Streak Arena',
          dayStreak: 'Day Streak',
          streakSub: 'Zero-spend days accelerate your savings!',
          bestStreakLabel: 'Best Streak',
          daysWord: 'days',
          viewBadges: 'View Badges',
          coachStudio: 'Coach Studio',
          coachBannerSub: 'Live rupee advice from your real stats.',
          openCoach: 'Open Coach',
          savingsGoalProgress: 'Savings Goal Progress',
          shareBtn: 'Share',
          editBtn: 'Edit',
          delBtn: 'Del',
          savedWord: 'Saved',
          ofWord: 'of',
          stillNeeded: 'Still Needed',
          targetDate: 'Target Date',
          timeLeft: 'Time Left',
          goalFooterQuote: '"Consistency beats intensity — every ₹50 saved brings your goal closer."',
          smartAlerts: 'Smart Alerts',
          autoUpdated: 'Auto-updated',
          recentActivity: 'Recent Activity',
          viewAll: 'View All →',
          analyticsTitle: 'Analytics & Milestones',
          analyticsSub: 'Interactive spending charts, budget & badges',
          monthlyBudgetTitle: 'Monthly Spending Budget',
          editBudgetBtn: 'Edit Budget',
          spentWord: 'Spent',
          spendingByCat: 'Spending by Category',
          doughnutHint: 'Tap or hover a slice for rupee breakdown',
          doughnutPill: 'Doughnut',
          noExpensesYet: 'No expenses recorded yet.',
          cashFlowTitle: '7-Day Cash Flow',
          cashFlowSub: 'Money In vs Money Out (Last 7 days)',
          inShort: 'In',
          outShort: 'Out',
          sevenDayIn: '7-Day In',
          sevenDayOut: '7-Day Out',
          weeklyNet: 'Weekly Net',
          healthDetails: 'Financial Health Details',
          highestSpend: 'Highest Single Spend',
          topSpendCat: 'Top Spend Category',
          totalRecords: 'Total Records',
          avgExpenseSize: 'Avg Expense Size',
          milestonesBadges: 'Milestones & Badges',
          coachStudioBanner: 'Chillarx Coach Studio',
          proMentors: 'Pro Money Mentors',
          coachLocalSub: '100% local • Powered by your live rupees',
          savingsRank: 'Savings Rank',
          promptGoal: 'Plan My Goal',
          promptTopSpend: 'Analyze Top Spend',
          promptRoast: 'Roast My Habits',
          promptHype: 'Hype Me Up',
          coachFooterQuote: '"Discipline with pocket money today builds unstoppable wealth habits tomorrow."',
          savedHistory: 'Saved History',
          savedHistorySub: 'Newest first • Saved on this device',
          clearAll: 'Clear All',
          searchPlaceholder: 'Search note, category, amount...',
          categoryLabel: 'Category',
          allCategories: 'All Categories',
          typeLabel: 'Type',
          allTypes: 'All Types',
          allTime: 'All Time',
          thisMonth: 'This Month',
          custom: 'Custom',
          fromDate: 'From Date',
          toDate: 'To Date',
          navHome: 'Home',
          navStats: 'Stats',
          navCoach: 'Coach',
          navHistory: 'History',
          addTxTitle: 'Add Transaction',
          editTxTitle: 'Edit Transaction',
          txModalSub: 'Log pocket money received or expense spent',
          btnMoneyOut: '− Money Out',
          btnMoneyIn: '+ Money In',
          dateReq: 'Date *',
          amountReq: 'Amount (₹) *',
          categoryReq: 'Category *',
          noteOpt: 'Note (Optional)',
          notePlaceholder: 'e.g. Canteen samosa & cold coffee',
          saveTxBtn: 'Save Transaction',
          updateTxBtn: 'Update Transaction',
          setGoalTitle: 'Set Savings Goal',
          goalNameReq: 'Goal Name *',
          targetAmountReq: 'Target Amount (₹) *',
          targetDateReq: 'Target Date *',
          saveGoalBtn: 'Save Goal',
          monthlyLimitTitle: 'Monthly Spending Limit',
          monthlyLimitReq: 'Monthly Limit (₹) *',
          saveBudgetBtn: 'Save Budget',
          cancelBtn: 'Cancel',
          confirmBtn: 'Confirm',
          balAvailable: 'Available towards your goal',
          balExceed: 'Expenses exceed money received',
          noFlowYet: 'No flow yet',
          noneWord: 'None',
          totalSpentUpper: 'TOTAL SPENT',
          unlockedWord: 'UNLOCKED',
          lockedWord: 'LOCKED',
          noMatchingTx: 'No matching transactions found.',
          noTxYetHome: 'No transactions yet. Tap + to add your first entry!',
          readySuffix: 'Ready',
          langSwitched: 'Language switched to English',
        },
        bn: {
          appSub: 'পকেট মানি ও সঞ্চয় ট্র্যাকার',
          goalBtn: 'লক্ষ্য',
          resetBtn: 'রিসেট',
          mindsetPill: 'চিল্লারএক্স মাইন্ডসেট',
          nextQuote: 'পরের উক্তি ↻',
          coinVault: '৩ডি কয়েন ভল্ট',
          currentBalance: 'বর্তমান ব্যালেন্স',
          dragSpin: 'ঘোরাতে টানুন',
          moneyIn: 'আয় (+)',
          moneyOut: 'খরচ (−)',
          thisWeek7d: 'এই সপ্তাহ (৭ দিন)',
          inOutRatio: 'আয় বনাম খরচ',
          savingsRate: 'সঞ্চয়ের হার',
          dailyAvgSpend: 'দৈনিক গড় খরচ',
          noSpendStreak: 'খরচহীন স্ট্রিক',
          goalMission: 'সঞ্চয়ের লক্ষ্য',
          updateGoal: 'লক্ষ্য বদলান',
          streakArena: 'নো-স্পেন্ড স্ট্রিক',
          dayStreak: 'দিনের স্ট্রিক',
          streakSub: 'খরচহীন দিনগুলো তোমার সঞ্চয় দ্রুত বাড়ায়!',
          bestStreakLabel: 'সেরা স্ট্রিক',
          daysWord: 'দিন',
          viewBadges: 'ব্যাজ দেখুন',
          coachStudio: 'কোচ স্টুডিও',
          coachBannerSub: 'তোমার হিসাব দেখে লাইভ পরামর্শ।',
          openCoach: 'কোচ খুলুন',
          savingsGoalProgress: 'সঞ্চয়ের অগ্রগতি',
          shareBtn: 'শেয়ার',
          editBtn: 'এডিট',
          delBtn: 'মুছুন',
          savedWord: 'জমা',
          ofWord: '/',
          stillNeeded: 'আরও প্রয়োজন',
          targetDate: 'শেষ তারিখ',
          timeLeft: 'বাকি সময়',
          goalFooterQuote: '"ধারাবাহিকতাই আসল শক্তি — প্রতি ৫০ টাকা সঞ্চয় তোমাকে লক্ষ্যের কাছে নেয়।"',
          smartAlerts: 'স্মার্ট অ্যালার্ট',
          autoUpdated: 'অটো আপডেট',
          recentActivity: 'সাম্প্রতিক লেনদেন',
          viewAll: 'সব দেখুন →',
          analyticsTitle: 'বিশ্লেষণ ও মাইলস্টোন',
          analyticsSub: 'খরচের চার্ট, বাজেট ও ব্যাজ',
          monthlyBudgetTitle: 'মাসিক খরচের বাজেট',
          editBudgetBtn: 'বাজেট সেট',
          spentWord: 'খরচ হয়েছে',
          spendingByCat: 'ক্যাটাগরি অনুযায়ী খরচ',
          doughnutHint: 'বিস্তারিত দেখতে চার্টে ট্যাপ করুন',
          doughnutPill: 'ডোনাট',
          noExpensesYet: 'এখনো কোনো খরচ যোগ করা হয়নি।',
          cashFlowTitle: '৭ দিনের ক্যাশ ফ্লো',
          cashFlowSub: 'আয় বনাম খরচ (গত ৭ দিন)',
          inShort: 'আয়',
          outShort: 'খরচ',
          sevenDayIn: '৭ দিনের আয়',
          sevenDayOut: '৭ দিনের খরচ',
          weeklyNet: 'সাপ্তাহিক নেট',
          healthDetails: 'আর্থিক অবস্থার বিবরণ',
          highestSpend: 'সর্বোচ্চ একক খরচ',
          topSpendCat: 'সবচেয়ে বেশি খরচ',
          totalRecords: 'মোট হিসাব',
          avgExpenseSize: 'গড় খরচের পরিমাণ',
          milestonesBadges: 'মাইলস্টোন ও ব্যাজ',
          coachStudioBanner: 'চিল্লারএক্স কোচ স্টুডিও',
          proMentors: 'প্রো মানি মেন্টর',
          coachLocalSub: '১০০% লোকাল • তোমার লাইভ হিসাব থেকে তৈরি',
          savingsRank: 'সঞ্চয়ের র‍্যাঙ্ক',
          promptGoal: 'লক্ষ্যের প্ল্যান',
          promptTopSpend: 'বেশি খরচ দেখো',
          promptRoast: 'আমাকে রোস্ট করো',
          promptHype: 'মোটিভেট করো',
          coachFooterQuote: '"আজ পকেট মানিতে শৃঙ্খলা থাকলে কাল বড় সম্পদ গড়া সহজ হবে।"',
          savedHistory: 'সংরক্ষিত ইতিহাস',
          savedHistorySub: 'নতুনগুলো আগে • এই ডিভাইসে সেভ আছে',
          clearAll: 'সব মুছুন',
          searchPlaceholder: 'নোট, ক্যাটাগরি বা টাকা খুঁজুন...',
          categoryLabel: 'ক্যাটাগরি',
          allCategories: 'সব ক্যাটাগরি',
          typeLabel: 'ধরন',
          allTypes: 'সব ধরন',
          allTime: 'সব সময়',
          thisMonth: 'এই মাস',
          custom: 'কাস্টম',
          fromDate: 'শুরুর তারিখ',
          toDate: 'শেষ তারিখ',
          navHome: 'হোম',
          navStats: 'পরিসংখ্যান',
          navCoach: 'কোচ',
          navHistory: 'ইতিহাস',
          addTxTitle: 'নতুন হিসাব যোগ',
          editTxTitle: 'হিসাব এডিট করুন',
          txModalSub: 'পকেট মানি পাওয়া বা খরচের হিসাব লিখুন',
          btnMoneyOut: '− খরচ (Out)',
          btnMoneyIn: '+ আয় (In)',
          dateReq: 'তারিখ *',
          amountReq: 'টাকার পরিমাণ (₹) *',
          categoryReq: 'ক্যাটাগরি *',
          noteOpt: 'নোট (ঐচ্ছিক)',
          notePlaceholder: 'যেমন: ক্যান্টিনের সিঙ্গারা ও কফি',
          saveTxBtn: 'হিসাব সেভ করুন',
          updateTxBtn: 'আপডেট করুন',
          setGoalTitle: 'সঞ্চয়ের লক্ষ্য সেট করুন',
          goalNameReq: 'লক্ষ্যের নাম *',
          targetAmountReq: 'টার্গেট টাকা (₹) *',
          targetDateReq: 'টার্গেট তারিখ *',
          saveGoalBtn: 'লক্ষ্য সেভ করুন',
          monthlyLimitTitle: 'মাসিক খরচের সীমা',
          monthlyLimitReq: 'মাসিক সীমা (₹) *',
          saveBudgetBtn: 'বাজেট সেভ করুন',
          cancelBtn: 'বাতিল',
          confirmBtn: 'নিশ্চিত করুন',
          balAvailable: 'তোমার লক্ষ্যের জন্য জমা আছে',
          balExceed: 'আয়ের চেয়ে খরচ বেশি হয়ে গেছে',
          noFlowYet: 'এখনো কোনো লেনদেন নেই',
          noneWord: 'নেই',
          totalSpentUpper: 'মোট খরচ',
          unlockedWord: 'আনলকড',
          lockedWord: 'লকড',
          noMatchingTx: 'কোনো মিল থাকা হিসাব পাওয়া যায়নি।',
          noTxYetHome: 'কোনো হিসাব নেই। নতুন হিসাব যোগ করতে + চাপুন!',
          readySuffix: 'প্রস্তুত',
          langSwitched: 'ভাষা বাংলায় পরিবর্তন করা হয়েছে',
        },
        hi: {
          appSub: 'पॉकेट मनी और बचत ट्रैकर',
          goalBtn: 'लक्ष्य',
          resetBtn: 'रीसेट',
          mindsetPill: 'चिल्लरएक्स माइंडसेट',
          nextQuote: 'अगला विचार ↻',
          coinVault: '3D कॉइन वॉल्ट',
          currentBalance: 'मौजूदा बैलेंस',
          dragSpin: 'घुमाने के लिए खींचें',
          moneyIn: 'आय (+)',
          moneyOut: 'खर्च (−)',
          thisWeek7d: 'यह सप्ताह (7 दिन)',
          inOutRatio: 'आय बनाम खर्च',
          savingsRate: 'बचत दर',
          dailyAvgSpend: 'दैनिक औसत खर्च',
          noSpendStreak: 'नो-स्पेंड स्ट्रीक',
          goalMission: 'बचत लक्ष्य',
          updateGoal: 'लक्ष्य बदलें',
          streakArena: 'नो-स्पेंड स्ट्रीक',
          dayStreak: 'दिन की स्ट्रीक',
          streakSub: 'बिना खर्च वाले दिन आपकी बचत तेज़ करते हैं!',
          bestStreakLabel: 'बेस्ट स्ट्रीक',
          daysWord: 'दिन',
          viewBadges: 'बैज देखें',
          coachStudio: 'कोच स्टूडियो',
          coachBannerSub: 'आपके असली आंकड़ों पर लाइव सलाह।',
          openCoach: 'कोच खोलें',
          savingsGoalProgress: 'बचत लक्ष्य प्रगति',
          shareBtn: 'शेयर',
          editBtn: 'एडिट',
          delBtn: 'हटाएं',
          savedWord: 'बचत',
          ofWord: '/',
          stillNeeded: 'अभी और चाहिए',
          targetDate: 'लक्ष्य तिथि',
          timeLeft: 'बचा समय',
          goalFooterQuote: '"निरंतरता ही जीत दिलाती है — हर ₹50 की बचत आपको लक्ष्य के करीब लाती है।"',
          smartAlerts: 'स्मार्ट अलर्ट्स',
          autoUpdated: 'ऑटो-अपडेट',
          recentActivity: 'हाल के लेन-देन',
          viewAll: 'सभी देखें →',
          analyticsTitle: 'विश्लेषण और बैज',
          analyticsSub: 'इंटरैक्टिव चार्ट, बजट और माइलस्टोन',
          monthlyBudgetTitle: 'मासिक खर्च बजट',
          editBudgetBtn: 'बजट बदलें',
          spentWord: 'खर्च',
          spendingByCat: 'श्रेणी के अनुसार खर्च',
          doughnutHint: 'रुपये का विवरण देखने के लिए टैप करें',
          doughnutPill: 'डोनट',
          noExpensesYet: 'अभी तक कोई खर्च दर्ज नहीं है।',
          cashFlowTitle: '7-दिन का कैश फ्लो',
          cashFlowSub: 'आय बनाम खर्च (पिछले 7 दिन)',
          inShort: 'आय',
          outShort: 'खर्च',
          sevenDayIn: '7-दिन आय',
          sevenDayOut: '7-दिन खर्च',
          weeklyNet: 'साप्ताहिक नेट',
          healthDetails: 'वित्तीय स्थिति विवरण',
          highestSpend: 'सबसे बड़ा एकल खर्च',
          topSpendCat: 'सबसे ज़्यादा खर्च श्रेणी',
          totalRecords: 'कुल रिकॉर्ड्स',
          avgExpenseSize: 'औसत खर्च राशि',
          milestonesBadges: 'माइलस्टोन और बैज',
          coachStudioBanner: 'चिल्लरएक्स कोच स्टूडियो',
          proMentors: 'प्रो मनी मेंटर्स',
          coachLocalSub: '100% लोकल • आपके लाइव आंकड़ों पर आधारित',
          savingsRank: 'बचत रैंक',
          promptGoal: 'लक्ष्य प्लान',
          promptTopSpend: 'ज़्यादा खर्च देखें',
          promptRoast: 'मेरी आदतें रोस्ट करें',
          promptHype: 'मोटिवेट करें',
          coachFooterQuote: '"आज पॉकेट मनी में अनुशासन कल बड़ी सफलता की नींव रखता है।"',
          savedHistory: 'सहेजा गया इतिहास',
          savedHistorySub: 'नए पहले • इसी डिवाइस पर सेव',
          clearAll: 'सब हटाएं',
          searchPlaceholder: 'नोट, श्रेणी या राशि खोजें...',
          categoryLabel: 'श्रेणी',
          allCategories: 'सभी श्रेणियां',
          typeLabel: 'प्रकार',
          allTypes: 'सभी प्रकार',
          allTime: 'सभी समय',
          thisMonth: 'इस महीने',
          custom: 'कस्टम',
          fromDate: 'शुरू तिथि',
          toDate: 'अंतिम तिथि',
          navHome: 'होम',
          navStats: 'आंकड़े',
          navCoach: 'कोच',
          navHistory: 'इतिहास',
          addTxTitle: 'नया लेन-देन जोड़ें',
          editTxTitle: 'लेन-देन संपादित करें',
          txModalSub: 'पॉकेट मनी प्राप्त या खर्च दर्ज करें',
          btnMoneyOut: '− खर्च (Out)',
          btnMoneyIn: '+ आय (In)',
          dateReq: 'तारीख *',
          amountReq: 'राशि (₹) *',
          categoryReq: 'श्रेणी *',
          noteOpt: 'नोट (वैकल्पिक)',
          notePlaceholder: 'जैसे: कैंटीन समोसा और कोल्ड कॉफ़ी',
          saveTxBtn: 'लेन-देन सेव करें',
          updateTxBtn: 'अपडेट करें',
          setGoalTitle: 'बचत लक्ष्य सेट करें',
          goalNameReq: 'लक्ष्य का नाम *',
          targetAmountReq: 'लक्ष्य राशि (₹) *',
          targetDateReq: 'लक्ष्य तिथि *',
          saveGoalBtn: 'लक्ष्य सेव करें',
          monthlyLimitTitle: 'मासिक खर्च सीमा',
          monthlyLimitReq: 'मासिक सीमा (₹) *',
          saveBudgetBtn: 'बजट सेव करें',
          cancelBtn: 'रद्द करें',
          confirmBtn: 'पुष्टि करें',
          balAvailable: 'आपके लक्ष्य के लिए उपलब्ध',
          balExceed: 'खर्च प्राप्त पैसों से अधिक है',
          noFlowYet: 'अभी कोई लेन-देन नहीं',
          noneWord: 'कोई नहीं',
          totalSpentUpper: 'कुल खर्च',
          unlockedWord: 'अनलॉक्ड',
          lockedWord: 'लॉक्ड',
          noMatchingTx: 'कोई मेल खाता रिकॉर्ड नहीं मिला।',
          noTxYetHome: 'कोई रिकॉर्ड नहीं। नया जोड़ने के लिए + दबाएं!',
          readySuffix: 'तैयार',
          langSwitched: 'भाषा हिन्दी में बदल दी गई है',
        },
      };

      function t(key) {
        const lang = (state && I18N[state.lang]) ? state.lang : 'en';
        return I18N[lang][key] || I18N.en[key] || key;
      }

      function tCat(cat) {
        const lang = (state && CAT_I18N[state.lang]) ? state.lang : 'en';
        return (CAT_I18N[lang] && CAT_I18N[lang][cat]) || cat;
      }

      function applyLanguage() {
        const lang = (state && I18N[state.lang]) ? state.lang : 'en';
        document.documentElement.lang = lang;
        const langBtn = $('btnLangToggle');
        if (langBtn) langBtn.textContent = LANG_BADGE[lang] || 'EN';

        document.querySelectorAll('[data-i18n]').forEach((el) => {
          const k = el.getAttribute('data-i18n');
          if (k) el.textContent = t(k);
        });
        document.querySelectorAll('[data-i18n-placeholder]').forEach((el) => {
          const k = el.getAttribute('data-i18n-placeholder');
          if (k) el.setAttribute('placeholder', t(k));
        });
        document.querySelectorAll('[data-i18n-cat]').forEach((el) => {
          const cat = el.getAttribute('data-i18n-cat');
          if (cat) el.textContent = tCat(cat);
        });

        const quotes = MOTIVATION_I18N[lang] || MOTIVATION_I18N.en;
        const qEl = $('dailyMotivationText');
        if (qEl) qEl.textContent = quotes[quoteIndex % quotes.length];
      }
      let quoteIndex = 0;

      /* ----------------------------------------------------------------------
         1. SANDBOX-SAFE STORAGE WRAPPER (localStorage + In-Memory Fallback)
         ---------------------------------------------------------------------- */
      const memStore = {};
      const store = {
        get(key) {
          try {
            return window.localStorage.getItem(key);
          } catch (e) {
            return Object.prototype.hasOwnProperty.call(memStore, key) ? memStore[key] : null;
          }
        },
        set(key, val) {
          try {
            window.localStorage.setItem(key, val);
          } catch (e) {
            memStore[key] = String(val);
          }
        },
      };

      /* ----------------------------------------------------------------------
         2. LOCAL DATE & FORMATTING UTILITIES
         ---------------------------------------------------------------------- */
      function $(id) { return document.getElementById(id); }

      function formatLocalISO(d) {
        return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
      }
      function getTodayISO() { return formatLocalISO(new Date()); }
      function addDaysISO(baseISO, delta) {
        const p = String(baseISO).split('-').map(Number);
        const dt = new Date(p[0], p[1] - 1, p[2]);
        dt.setDate(dt.getDate() + delta);
        return formatLocalISO(dt);
      }
      function isValidDateISO(iso) {
        if (typeof iso !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(iso)) return false;
        const [y, m, d] = iso.split('-').map(Number);
        if (y < 2000 || y > 2100 || m < 1 || m > 12 || d < 1 || d > 31) return false;
        const dt = new Date(y, m - 1, d);
        return dt.getFullYear() === y && dt.getMonth() === m - 1 && dt.getDate() === d;
      }
      function diffDays(fromISO, toISO) {
        if (!isValidDateISO(fromISO) || !isValidDateISO(toISO)) return 0;
        const [y1, m1, d1] = fromISO.split('-').map(Number);
        const [y2, m2, d2] = toISO.split('-').map(Number);
        return Math.round((Date.UTC(y2, m2 - 1, d2) - Date.UTC(y1, m1 - 1, d1)) / 86400000);
      }
      function formatDisplayDate(iso) {
        if (!isValidDateISO(iso)) return escapeHTML(String(iso || ''));
        const [y, m, d] = iso.split('-').map(Number);
        return new Date(y, m - 1, d).toLocaleDateString('en-IN', { day: 'numeric', month: 'short' });
      }
      function formatINR(val) {
        const n = Number(val);
        return '₹' + Math.abs(isFinite(n) ? n : 0).toLocaleString('en-IN', { maximumFractionDigits: 2 });
      }
      function escapeHTML(str) {
        return String(str == null ? '' : str)
          .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
      }

      /* ----------------------------------------------------------------------
         3. TWO COOL CINEMATIC STUDIO MALE COACHES (Captain Veer & Coach Vikram)
         ---------------------------------------------------------------------- */
      function buildVeerSVG(uid) {
        return `
          <svg viewBox="0 0 120 120" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Captain Veer">
            <defs>
              <radialGradient id="${uid}_bg" cx="50%" cy="35%" r="68%">
                <stop offset="0%" stop-color="#4A0918"/>
                <stop offset="52%" stop-color="#170910"/>
                <stop offset="100%" stop-color="#050508"/>
              </radialGradient>
              <linearGradient id="${uid}_beam" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#FF1E3C" stop-opacity="0.28"/>
                <stop offset="50%" stop-color="#FF4D2E" stop-opacity="0.06"/>
                <stop offset="100%" stop-color="#FF1E3C" stop-opacity="0"/>
              </linearGradient>
              <linearGradient id="${uid}_skin" x1="22%" y1="12%" x2="84%" y2="92%">
                <stop offset="0%" stop-color="#EAB68E"/>
                <stop offset="52%" stop-color="#C98B62"/>
                <stop offset="100%" stop-color="#8C5333"/>
              </linearGradient>
              <linearGradient id="${uid}_jacket" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#222230"/>
                <stop offset="55%" stop-color="#111119"/>
                <stop offset="100%" stop-color="#08080D"/>
              </linearGradient>
              <linearGradient id="${uid}_crimson" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#FF2E4C"/>
                <stop offset="100%" stop-color="#991B1B"/>
              </linearGradient>
              <linearGradient id="${uid}_hair" x1="20%" y1="0%" x2="80%" y2="100%">
                <stop offset="0%" stop-color="#2A2733"/>
                <stop offset="45%" stop-color="#121118"/>
                <stop offset="100%" stop-color="#09090D"/>
              </linearGradient>
              <radialGradient id="${uid}_rim" cx="84%" cy="40%" r="48%">
                <stop offset="0%" stop-color="#FF1E3C" stop-opacity="0.82"/>
                <stop offset="65%" stop-color="#FF1E3C" stop-opacity="0.14"/>
                <stop offset="100%" stop-color="#FF1E3C" stop-opacity="0"/>
              </radialGradient>
            </defs>

            <!-- Dramatic Stadium Spotlight Backdrop -->
            <rect width="120" height="120" fill="url(#${uid}_bg)"/>
            <polygon points="-10,15 55,0 130,85 85,125" fill="url(#${uid}_beam)"/>
            <circle cx="60" cy="48" r="40" fill="none" stroke="#FF1E3C" stroke-opacity="0.22" stroke-width="1"/>
            <circle cx="90" cy="42" r="44" fill="url(#${uid}_rim)"/>
            <!-- Dynamic Speed Lines -->
            <line x1="8" y1="22" x2="28" y2="16" stroke="#FF1E3C" stroke-opacity="0.45" stroke-width="1.3" stroke-linecap="round"/>
            <line x1="94" y1="24" x2="112" y2="18" stroke="#FF4D2E" stroke-opacity="0.5" stroke-width="1.3" stroke-linecap="round"/>
            <circle cx="18" cy="36" r="1.3" fill="#FFB800" opacity="0.75"/>
            <circle cx="104" cy="64" r="1.4" fill="#FF1E3C" opacity="0.8"/>

            <!-- Pro-Athlete High-Collar Obsidian & Crimson Captain Jacket -->
            <path d="M10 120 C13 92, 30 82, 60 82 C90 82, 107 92, 110 120 Z" fill="url(#${uid}_jacket)"/>
            <!-- Bold Crimson Armor Shoulder Panels -->
            <path d="M12 120 C15 95, 29 85, 42 83 L34 120 Z" fill="url(#${uid}_crimson)"/>
            <path d="M108 120 C105 95, 91 85, 78 83 L86 120 Z" fill="url(#${uid}_crimson)"/>
            <!-- Sharp Metallic Accent Stripes on Shoulders -->
            <path d="M19 103 L37 92" stroke="#FFD1D8" stroke-opacity="0.55" stroke-width="1.6" stroke-linecap="round"/>
            <path d="M101 103 L83 92" stroke="#FFD1D8" stroke-opacity="0.45" stroke-width="1.6" stroke-linecap="round"/>
            <!-- Standing Pro Sport Collar -->
            <path d="M41 82 L47 76 L60 95 L73 76 L79 82 L60 105 Z" fill="#181824" stroke="#FF1E3C" stroke-width="1.4" stroke-linejoin="round"/>
            <!-- Inner Black Compression Tee & Metallic Zip -->
            <polygon points="48,80 60,101 72,80" fill="#0B0B10"/>
            <line x1="60" y1="101" x2="60" y2="120" stroke="#FF1E3C" stroke-width="2" stroke-linecap="round"/>
            <!-- Sleek Silver Chain Peeking at Collar -->
            <path d="M51 86 Q60 94 69 86" fill="none" stroke="#E2E8F0" stroke-width="1.2" stroke-dasharray="1.5 1" opacity="0.85"/>
            <!-- Captain Gold Chevron Crest -->
            <polygon points="78,104 83,101 88,104 83,109" fill="#FFB800" opacity="0.9"/>

            <!-- Muscular Neck & Under-Jaw Shadow -->
            <rect x="50" y="67" width="20" height="17" rx="7" fill="#AD714B"/>
            <path d="M50 72 Q60 80 70 72 L70 77 Q60 83 50 77 Z" fill="#5D331D" opacity="0.55"/>

            <!-- Sculpted Ears + Rim Highlight -->
            <ellipse cx="36.5" cy="52" rx="3.3" ry="6.2" fill="#C48760"/>
            <ellipse cx="83.5" cy="52" rx="3.3" ry="6.2" fill="#9E6240"/>
            <path d="M85.2 48 Q86.8 52 85 56" fill="none" stroke="#FF1E3C" stroke-width="1.2" opacity="0.7"/>

            <!-- Sculpted Angular Face -->
            <path d="M38 45 C38 26, 82 26, 82 45 C82 59, 76 70, 68 75 C64 77.5, 56 77.5, 52 75 C44 70, 38 59, 38 45 Z" fill="url(#${uid}_skin)"/>
            <!-- Cheekbone Contour & Crimson Studio Rim Light -->
            <path d="M41 52 Q46 57 50 56" fill="none" stroke="#9B603D" stroke-width="1.2" opacity="0.4"/>
            <path d="M78.5 40 C80.5 55, 74 68, 65 74.5" fill="none" stroke="#FF2E4C" stroke-width="2" opacity="0.72" stroke-linecap="round"/>

            <!-- Sharp Groomed Full Athletic Beard & Clean Cheek Line -->
            <path d="M38.8 53 C39.6 69, 49.5 78.5, 60 78.5 C70.5 78.5, 80.4 69, 81.2 53 C78 60, 72 63.5, 66.5 63 C63.5 62.6, 62 61.2, 60 61.2 C58 61.2, 56.5 62.6, 53.5 63 C48 63.5, 42 60, 38.8 53 Z" fill="#131116"/>
            <!-- Mustache & Confident Athletic Half-Smirk -->
            <path d="M51.5 62.5 Q60 59.5 68.5 62.5" stroke="#131116" stroke-width="2.7" fill="none" stroke-linecap="round"/>
            <path d="M54 66.8 Q60.5 69.8 66.8 66" stroke="#F4C7AA" stroke-width="1.6" fill="none" stroke-linecap="round"/>
            <path d="M57 68.4 Q60.5 69.8 64.5 67.8" stroke="#FFFFFF" stroke-width="0.9" fill="none" stroke-linecap="round" opacity="0.75"/>

            <!-- Defined Nose Bridge with Studio Highlight -->
            <path d="M59.5 44 L58.4 56.5 Q60.2 58.6 62.2 56.4" fill="none" stroke="#854D2F" stroke-width="1.4" stroke-linecap="round"/>
            <line x1="59.6" y1="45" x2="59.3" y2="54" stroke="#F7D2B6" stroke-width="1" opacity="0.55" stroke-linecap="round"/>

            <!-- Intense Focused Brows (Cool Athlete Brow Notch on Right) -->
            <path d="M43 42.5 Q49 39.8 55 42.8" stroke="#121015" stroke-width="2.7" fill="none" stroke-linecap="round"/>
            <path d="M65 42.8 Q71 39.8 77 42.5" stroke="#121015" stroke-width="2.7" fill="none" stroke-linecap="round"/>
            <line x1="73.2" y1="39.5" x2="72.4" y2="43.2" stroke="#D79E76" stroke-width="1.1"/>

            <!-- Sharp Confident Eyes with Catchlights -->
            <path d="M44.5 47.6 Q49.2 44.8 54 47.6 Q49.2 50.2 44.5 47.6 Z" fill="#F8FAFC"/>
            <path d="M66 47.6 Q70.8 44.8 75.5 47.6 Q70.8 50.2 66 47.6 Z" fill="#F8FAFC"/>
            <circle cx="49.5" cy="47.6" r="2.1" fill="#1C1412"/>
            <circle cx="70.5" cy="47.6" r="2.1" fill="#1C1412"/>
            <circle cx="50.3" cy="46.9" r="0.75" fill="#FFFFFF"/>
            <circle cx="71.3" cy="46.9" r="0.75" fill="#FFFFFF"/>
            <path d="M44.2 47.2 Q49.2 44.5 54.3 47.2" fill="none" stroke="#141116" stroke-width="1.2" stroke-linecap="round"/>
            <path d="M65.7 47.2 Q70.8 44.5 75.8 47.2" fill="none" stroke="#141116" stroke-width="1.2" stroke-linecap="round"/>

            <!-- Modern Textured Taper-Fade Hair with Styled Crown Volume -->
            <path d="M36 46 C34 32, 39 20, 52 15.5 C64 11.5, 79 16, 84 28 C86 34, 85.5 41, 83.8 46.5 C81.5 36.5, 76 30, 64 28.5 C51 27, 42 33.5, 36 46 Z" fill="url(#${uid}_hair)"/>
            <!-- Stylish Hair Highlight Strands -->
            <path d="M46 22 Q58 16 72 21" fill="none" stroke="#474254" stroke-width="1.8" stroke-linecap="round" opacity="0.75"/>
            <path d="M52 26 Q64 22 76 26.5" fill="none" stroke="#FF1E3C" stroke-width="1.1" stroke-linecap="round" opacity="0.45"/>
          </svg>`;
      }

      function buildVikramSVG(uid) {
        return `
          <svg viewBox="0 0 120 120" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Coach Vikram">
            <defs>
              <radialGradient id="${uid}_bg" cx="50%" cy="35%" r="68%">
                <stop offset="0%" stop-color="#350A18"/>
                <stop offset="58%" stop-color="#0E0E17"/>
                <stop offset="100%" stop-color="#050508"/>
              </radialGradient>
              <linearGradient id="${uid}_skin" x1="20%" y1="12%" x2="86%" y2="92%">
                <stop offset="0%" stop-color="#F2C8A5"/>
                <stop offset="52%" stop-color="#D49C75"/>
                <stop offset="100%" stop-color="#9A6442"/>
              </linearGradient>
              <linearGradient id="${uid}_suit" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#222230"/>
                <stop offset="55%" stop-color="#12121B"/>
                <stop offset="100%" stop-color="#08080D"/>
              </linearGradient>
              <linearGradient id="${uid}_lens" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#FF1E3C" stop-opacity="0.32"/>
                <stop offset="48%" stop-color="#0F172A" stop-opacity="0.62"/>
                <stop offset="100%" stop-color="#00E5FF" stop-opacity="0.22"/>
              </linearGradient>
              <linearGradient id="${uid}_hair" x1="15%" y1="0%" x2="85%" y2="100%">
                <stop offset="0%" stop-color="#2F303F"/>
                <stop offset="45%" stop-color="#14141E"/>
                <stop offset="100%" stop-color="#09090F"/>
              </linearGradient>
              <radialGradient id="${uid}_rimL" cx="18%" cy="42%" r="46%">
                <stop offset="0%" stop-color="#FF1E3C" stop-opacity="0.78"/>
                <stop offset="68%" stop-color="#FF1E3C" stop-opacity="0.12"/>
                <stop offset="100%" stop-color="#FF1E3C" stop-opacity="0"/>
              </radialGradient>
              <radialGradient id="${uid}_rimR" cx="88%" cy="35%" r="36%">
                <stop offset="0%" stop-color="#00E5FF" stop-opacity="0.32"/>
                <stop offset="100%" stop-color="#00E5FF" stop-opacity="0"/>
              </radialGradient>
            </defs>

            <!-- Cyber-Executive Studio Backdrop -->
            <rect width="120" height="120" fill="url(#${uid}_bg)"/>
            <!-- Subtle Geometric FinTech Grid & Glow Halo -->
            <path d="M0 30 H120 M0 60 H120 M0 90 H120 M30 0 V120 M90 0 V120" stroke="#FFFFFF" stroke-opacity="0.045" stroke-width="0.8"/>
            <polygon points="60,10 100,32 100,76 60,98 20,76 20,32" fill="none" stroke="#FF1E3C" stroke-opacity="0.24" stroke-width="1"/>
            <circle cx="24" cy="44" r="42" fill="url(#${uid}_rimL)"/>
            <circle cx="96" cy="36" r="34" fill="url(#${uid}_rimR)"/>

            <!-- Tailored Obsidian Boss Blazer + Sleek Jet-Black Turtleneck -->
            <path d="M12 120 C15 91, 32 82, 60 82 C88 82, 105 91, 108 120 Z" fill="url(#${uid}_suit)"/>
            <!-- Sleek High Turtleneck Collar -->
            <path d="M47 77 L73 77 L71 108 L49 108 Z" fill="#0B0B11"/>
            <path d="M48 83 Q60 87 72 83" fill="none" stroke="#242433" stroke-width="1.4"/>
            <path d="M48 88 Q60 92 72 88" fill="none" stroke="#1B1B27" stroke-width="1.2"/>
            <!-- Sharp Sculpted Blazer Lapels -->
            <polygon points="48,80 33,93 48,120 58,106" fill="#1C1C29" stroke="#323246" stroke-width="0.9"/>
            <polygon points="72,80 87,93 72,120 62,106" fill="#1C1C29" stroke="#323246" stroke-width="0.9"/>
            <!-- Crimson Silk Pocket Square + Gleaming Lapel Pin -->
            <polygon points="78,105 88,100 91,105 85,109 78,108" fill="#FF1E3C"/>
            <polygon points="81,105 87,102 88,105" fill="#FDA4AF" opacity="0.7"/>
            <circle cx="42" cy="95" r="2" fill="#FF1E3C" stroke="#FFD1D8" stroke-width="0.7"/>

            <!-- Neck & Jaw Shadow -->
            <rect x="52" y="67" width="16" height="14" rx="5" fill="#BF8660"/>
            <path d="M52 71 Q60 77 68 71 L68 75 Q60 80 52 75 Z" fill="#633A22" opacity="0.48"/>

            <!-- Ears -->
            <ellipse cx="37.5" cy="52" rx="3" ry="5.8" fill="#CE9670"/>
            <ellipse cx="82.5" cy="52" rx="3" ry="5.8" fill="#B17954"/>

            <!-- Sculpted Executive Face -->
            <path d="M39 45 C39 27, 81 27, 81 45 C81 61, 74 71, 66 75 C62.5 76.8, 57.5 76.8, 54 75 C46 71, 39 61, 39 45 Z" fill="url(#${uid}_skin)"/>
            <!-- Dramatic Left Crimson Rim Light -->
            <path d="M40.8 40 C39.5 55, 45 68, 55 74.5" fill="none" stroke="#FF2E4C" stroke-width="1.9" opacity="0.7" stroke-linecap="round"/>
            <!-- Neat Designer Stubble Shadow -->
            <path d="M40.5 55 C42 69, 50.5 76.5, 60 76.5 C69.5 76.5, 78 69, 79.5 55 C76 63.5, 69 68.5, 60 68.5 C51 68.5, 44 63.5, 40.5 55 Z" fill="#181620" opacity="0.44"/>

            <!-- Composed Sharp Brows -->
            <path d="M43 41.2 Q49.5 39.2 55.5 41.4" stroke="#14131B" stroke-width="2.2" fill="none" stroke-linecap="round"/>
            <path d="M77 41.2 Q70.5 39.2 64.5 41.4" stroke="#14131B" stroke-width="2.2" fill="none" stroke-linecap="round"/>

            <!-- Focused Eyes (behind sleek tinted tech glasses) -->
            <ellipse cx="49.5" cy="47.8" rx="3.8" ry="2.1" fill="#F1F5F9"/>
            <ellipse cx="70.5" cy="47.8" rx="3.8" ry="2.1" fill="#F1F5F9"/>
            <circle cx="49.7" cy="47.8" r="1.8" fill="#1A1514"/>
            <circle cx="70.3" cy="47.8" r="1.8" fill="#1A1514"/>
            <circle cx="50.4" cy="47.2" r="0.65" fill="#FFFFFF"/>
            <circle cx="71" cy="47.2" r="0.65" fill="#FFFFFF"/>

            <!-- Ultra-Cool Sleek Geometric Tinted Tech Glasses -->
            <g>
              <path d="M41 44.5 H57.5 L56.2 52.8 Q49 54 42.2 52 Z" fill="url(#${uid}_lens)" stroke="#0D0F18" stroke-width="1.7" stroke-linejoin="round"/>
              <path d="M62.5 44.5 H79 L77.8 52 Q71 54 63.8 52.8 Z" fill="url(#${uid}_lens)" stroke="#0D0F18" stroke-width="1.7" stroke-linejoin="round"/>
              <line x1="57.5" y1="46.2" x2="62.5" y2="46.2" stroke="#E2E8F0" stroke-width="1.6"/>
              <line x1="39" y1="46" x2="41.2" y2="46" stroke="#FF1E3C" stroke-width="1.6"/>
              <line x1="78.8" y1="46" x2="81" y2="46" stroke="#FF1E3C" stroke-width="1.6"/>
              <!-- Crisp Diagonal Glass Reflection Glint -->
              <line x1="44" y1="45.5" x2="47.5" y2="52" stroke="#FFFFFF" stroke-opacity="0.45" stroke-width="1.3" stroke-linecap="round"/>
              <line x1="65.5" y1="45.5" x2="69" y2="52" stroke="#FFFFFF" stroke-opacity="0.45" stroke-width="1.3" stroke-linecap="round"/>
              <!-- Subtle HUD Dot on Right Lens Corner -->
              <circle cx="75.8" cy="46.5" r="0.9" fill="#00E5FF" opacity="0.9"/>
            </g>

            <!-- Sculpted Nose & Confident Boss Smirk -->
            <path d="M60 46.5 L59 56.5 Q60.2 58.2 61.8 56.5" fill="none" stroke="#925C3B" stroke-width="1.3" stroke-linecap="round"/>
            <path d="M53.5 64.8 Q60.5 67.6 67.2 63.8" stroke="#6E3D2A" stroke-width="1.8" fill="none" stroke-linecap="round"/>
            <path d="M55.5 65.8 Q60.5 67.5 65.5 65.2" stroke="#F8D2B8" stroke-width="0.9" fill="none" stroke-linecap="round" opacity="0.65"/>

            <!-- Slicked-Back Executive Undercut + Silver Temple Streak -->
            <path d="M36.8 45 C35.5 23, 50 15.5, 68 17 C80 18, 85.2 28.5, 83.5 45 C80.5 34.5, 73.5 28.5, 60.5 27.5 C48.5 26.5, 42 32.5, 36.8 45 Z" fill="url(#${uid}_hair)"/>
            <!-- Glossy Crown & Silver Boss Temple Highlights -->
            <path d="M46 21.5 Q60 17.5 74 22.5" fill="none" stroke="#52546A" stroke-width="1.8" stroke-linecap="round" opacity="0.8"/>
            <path d="M38.5 39 Q40 34 42.5 32" fill="none" stroke="#CBD5E1" stroke-width="1.5" stroke-linecap="round" opacity="0.75"/>
            <path d="M81.5 39 Q80 34 77.5 32" fill="none" stroke="#CBD5E1" stroke-width="1.5" stroke-linecap="round" opacity="0.65"/>
          </svg>`;
      }

      const COACHES = {
        veer: { id: 'veer', name: 'Captain Veer', role: 'Indian Cricket Captain', renderSVG: buildVeerSVG },
        vikram: { id: 'vikram', name: 'Coach Vikram', role: 'Pro Finance Mentor', renderSVG: buildVikramSVG },
      };

      /* ----------------------------------------------------------------------
         4. STATE & DEMO DATA (Kabir saving ₹2,000 for Wireless Headphones)
         ---------------------------------------------------------------------- */
      function createDemoState() {
        const today = getTodayISO();
        const now = Date.now();
        return {
          lang: 'en',
          goal: { name: 'Wireless Headphones', target: 2000, targetDate: addDaysISO(today, 20) },
          monthlyBudget: 1500,
          selectedCoach: 'veer',
          transactions: [
            { id: 'tx_1', date: addDaysISO(today, -6), type: 'in',  category: 'Pocket Money',  amount: 1200, note: 'Weekly pocket money from parents', createdAt: now - 600000 },
            { id: 'tx_2', date: addDaysISO(today, -5), type: 'out', category: 'Food & Snacks', amount: 150,  note: 'Canteen samosa & cold coffee',     createdAt: now - 500000 },
            { id: 'tx_3', date: addDaysISO(today, -4), type: 'out', category: 'Travel',        amount: 90,   note: 'Metro & auto fare to coaching',    createdAt: now - 400000 },
            { id: 'tx_4', date: addDaysISO(today, -3), type: 'out', category: 'Books & Study', amount: 160,  note: 'Physics lab manual & pens',        createdAt: now - 300000 },
            { id: 'tx_5', date: addDaysISO(today, -2), type: 'out', category: 'Food & Snacks', amount: 140,  note: 'Evening momos with friends',       createdAt: now - 200000 },
            { id: 'tx_6', date: addDaysISO(today, -1), type: 'in',  category: 'Pocket Money',  amount: 350,  note: 'Bonus for helping at home',        createdAt: now - 100000 },
            { id: 'tx_7', date: addDaysISO(today, -1), type: 'out', category: 'Entertainment', amount: 110,  note: 'Arcade with friends',              createdAt: now - 50000  },
          ],
        };
      }

      function loadState() {
        const raw = store.get(STORAGE_KEY);
        if (!raw) {
          const demo = createDemoState();
          store.set(STORAGE_KEY, JSON.stringify(demo));
          return demo;
        }
        try {
          const parsed = JSON.parse(raw);
          const demo = createDemoState();
          return {
            lang: parsed && LANG_ORDER.includes(parsed.lang) ? parsed.lang : 'en',
            goal: parsed && parsed.goal ? {
              name: String(parsed.goal.name || demo.goal.name).slice(0, 50),
              target: Number(parsed.goal.target) > 0 ? Number(parsed.goal.target) : demo.goal.target,
              targetDate: isValidDateISO(parsed.goal.targetDate) ? parsed.goal.targetDate : demo.goal.targetDate,
            } : demo.goal,
            monthlyBudget: Number(parsed && parsed.monthlyBudget) > 0 ? Number(parsed.monthlyBudget) : demo.monthlyBudget,
            selectedCoach: parsed && COACHES[parsed.selectedCoach] ? parsed.selectedCoach : 'veer',
            transactions: Array.isArray(parsed && parsed.transactions) ? parsed.transactions.filter((t) =>
              t && isValidDateISO(t.date) && (t.type === 'in' || t.type === 'out') && Number(t.amount) > 0
            ) : demo.transactions,
          };
        } catch (e) {
          const demo = createDemoState();
          store.set(STORAGE_KEY, JSON.stringify(demo));
          return demo;
        }
      }

      let state = loadState();
      let activeTab = 'home';
      let activePrompt = 'default';
      let filters = { search: '', category: 'ALL', type: 'ALL', preset: 'all', from: '', to: '' };
      let pendingConfirm = null;
      let carouselIdx = 0;
      let carouselTimer = null;
      let currentTierColor = '#FF1E3C';

      function saveState() { store.set(STORAGE_KEY, JSON.stringify(state)); }

      /* ----------------------------------------------------------------------
         5. NATIVE 3D METALLIC COIN VAULT (HTML5 CANVAS)
         ---------------------------------------------------------------------- */
      const coin = {
        angleY: 0, velY: 0.022, dragging: false, lastX: 0,
        sparkles: Array.from({ length: 14 }, (_, i) => ({
          angle: (i / 14) * Math.PI * 2,
          speed: 0.012 + (i % 4) * 0.004,
          size: 1.4 + (i % 2) * 1.1,
        })),
      };

      function init3DCoin() {
        const canvas = $('coinCanvas');
        if (!canvas) return;
        const ctx = canvas.getContext('2d');
        if (!ctx) return;

        const onDown = (x) => { coin.dragging = true; coin.lastX = x; };
        const onMove = (x) => {
          if (!coin.dragging) return;
          const dx = x - coin.lastX;
          coin.velY = dx * 0.018;
          coin.angleY += dx * 0.024;
          coin.lastX = x;
        };
        const onUp = () => { coin.dragging = false; };

        canvas.addEventListener('mousedown', (e) => onDown(e.clientX));
        window.addEventListener('mousemove', (e) => onMove(e.clientX));
        window.addEventListener('mouseup', onUp);
        canvas.addEventListener('touchstart', (e) => { if (e.touches[0]) onDown(e.touches[0].clientX); }, { passive: true });
        canvas.addEventListener('touchmove', (e) => { if (e.touches[0]) onMove(e.touches[0].clientX); }, { passive: true });
        canvas.addEventListener('touchend', onUp, { passive: true });

        function frame(t) {
          const dpr = Math.min(window.devicePixelRatio || 1, 2);
          const rect = canvas.getBoundingClientRect();
          const w = Math.max(80, Math.round(rect.width || 112));
          const h = Math.max(80, Math.round(rect.height || 112));
          if (canvas.width !== w * dpr || canvas.height !== h * dpr) {
            canvas.width = w * dpr;
            canvas.height = h * dpr;
          }
          ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
          ctx.clearRect(0, 0, w, h);

          if (!coin.dragging) {
            coin.angleY += coin.velY;
            coin.velY = coin.velY * 0.96 + 0.02 * 0.04;
          }

          const cx = w / 2;
          const cy = h / 2 + Math.sin(t * 0.003) * 3;
          const R = Math.min(w, h) * 0.34;
          const cosA = Math.cos(coin.angleY);
          const sinA = Math.sin(coin.angleY);
          const scaleX = Math.max(0.08, Math.abs(cosA));
          const edge = 9 * Math.abs(sinA);

          const glow = ctx.createRadialGradient(cx, cy, R * 0.2, cx, cy, R * 1.45);
          glow.addColorStop(0, currentTierColor + '55');
          glow.addColorStop(1, 'transparent');
          ctx.fillStyle = glow;
          ctx.fillRect(0, 0, w, h);

          coin.sparkles.forEach((sp) => {
            sp.angle += sp.speed;
            const sx = cx + Math.cos(sp.angle) * (R * 1.26);
            const sy = cy + Math.sin(sp.angle) * (R * 0.44);
            const a = 0.35 + 0.55 * ((Math.sin(sp.angle) + 1) / 2);
            ctx.beginPath();
            ctx.arc(sx, sy, sp.size, 0, Math.PI * 2);
            ctx.fillStyle = `rgba(255, 200, 210, ${a.toFixed(2)})`;
            ctx.fill();
          });

          const dir = cosA >= 0 ? 1 : -1;
          ctx.fillStyle = '#7F1D1D';
          ctx.beginPath();
          ctx.ellipse(cx + dir * edge, cy, R * scaleX, R, 0, 0, Math.PI * 2);
          ctx.fill();
          if (edge > 1) ctx.fillRect(dir > 0 ? cx : cx - edge, cy - R, edge, R * 2);

          const face = ctx.createLinearGradient(cx - R, cy - R, cx + R, cy + R);
          face.addColorStop(0, '#2B2B3D');
          face.addColorStop(0.5, '#101018');
          face.addColorStop(1, '#201B29');
          ctx.beginPath();
          ctx.ellipse(cx, cy, R * scaleX, R, 0, 0, Math.PI * 2);
          ctx.fillStyle = face;
          ctx.fill();
          ctx.lineWidth = 3.2;
          ctx.strokeStyle = currentTierColor;
          ctx.stroke();

          if (scaleX > 0.22) {
            ctx.save();
            ctx.translate(cx, cy);
            ctx.scale(scaleX, 1);
            ctx.fillStyle = currentTierColor;
            ctx.font = `800 ${Math.round(R * 0.95)}px sans-serif`;
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.fillText('₹', 0, 2);
            ctx.restore();
          }
          requestAnimationFrame(frame);
        }
        requestAnimationFrame(frame);
      }

      /* ----------------------------------------------------------------------
         6. NATIVE HIGH-DPI CHARTS (Doughnut + 7-Day Cash Flow Bar)
         ---------------------------------------------------------------------- */
      let doughnutSlices = [];
      let barGroups = [];

      function renderDoughnut(m) {
        const canvas = $('doughnutCanvas');
        const emptyEl = $('doughnutEmpty');
        const legendEl = $('doughnutLegend');
        if (!canvas || !emptyEl || !legendEl) return;

        const entries = Object.entries(m.categoryTotals).filter(([, v]) => v > 0).sort((a, b) => b[1] - a[1]);
        if (entries.length === 0) {
          emptyEl.style.display = 'flex';
          legendEl.innerHTML = '';
          const breakdownEl = $('categoryBreakdownList');
          if (breakdownEl) breakdownEl.innerHTML = '';
          doughnutSlices = [];
          const ctx = canvas.getContext('2d');
          if (ctx) ctx.clearRect(0, 0, canvas.width, canvas.height);
          return;
        }
        emptyEl.style.display = 'none';

        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const rect = canvas.getBoundingClientRect();
        const w = Math.max(220, Math.round(rect.width || 300));
        const h = Math.max(180, Math.round(rect.height || 210));
        canvas.width = w * dpr;
        canvas.height = h * dpr;

        const ctx = canvas.getContext('2d');
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        ctx.clearRect(0, 0, w, h);

        const total = entries.reduce((s, [, v]) => s + v, 0);
        const cx = w / 2, cy = h / 2;
        const outerR = Math.min(w, h) * 0.42;
        const innerR = outerR * 0.62;

        let startA = -Math.PI / 2;
        doughnutSlices = [];

        entries.forEach(([cat, val]) => {
          const endA = startA + (val / total) * Math.PI * 2;
          const color = CATEGORY_COLORS[cat] || '#94A3B8';
          ctx.beginPath();
          ctx.arc(cx, cy, outerR, startA, endA);
          ctx.arc(cx, cy, innerR, endA, startA, true);
          ctx.closePath();
          ctx.fillStyle = color;
          ctx.fill();
          ctx.lineWidth = 2;
          ctx.strokeStyle = '#111119';
          ctx.stroke();

          doughnutSlices.push({ cat, val, pct: Math.round((val / total) * 100), color, startA, endA, cx, cy, innerR, outerR });
          startA = endA;
        });

        ctx.fillStyle = '#C7CBD8';
        ctx.font = '700 10px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(t('totalSpentUpper'), cx, cy - 9);
        ctx.fillStyle = '#FFFFFF';
        ctx.font = '800 15px sans-serif';
        ctx.fillText(formatINR(total), cx, cy + 9);

        legendEl.innerHTML = doughnutSlices.map((s) => `
          <div class="legend-item">
            <span style="display:flex; align-items:center; gap:6px; min-width:0;">
              <span class="legend-swatch" style="background:${s.color};"></span>
              <span style="overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">${escapeHTML(tCat(s.cat))}</span>
            </span>
            <strong>${s.pct}%</strong>
          </div>
        `).join('');

        const breakdownEl = $('categoryBreakdownList');
        if (breakdownEl) {
          breakdownEl.innerHTML = doughnutSlices.map((s) => {
            const count = state.transactions.filter((tx) => tx.type === 'out' && tx.category === s.cat).length;
            return `
              <div class="cat-breakdown-row">
                <div class="section-row" style="font-size:12px;">
                  <span style="font-weight:700; color:#FFF;">${escapeHTML(tCat(s.cat))} <span style="font-weight:500; color:#8E95A9;">(${count})</span></span>
                  <span style="font-weight:800; color:${s.color};">${formatINR(s.val)} • ${s.pct}%</span>
                </div>
                <div class="mini-bar-track">
                  <div class="mini-bar-fill" style="width:${s.pct}%; background:linear-gradient(90deg, ${s.color}, #FF4D2E);"></div>
                </div>
              </div>
            `;
          }).join('');
        }
      }

      function renderBarChart(m) {
        const canvas = $('barCanvas');
        if (!canvas) return;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const rect = canvas.getBoundingClientRect();
        const w = Math.max(240, Math.round(rect.width || 300));
        const h = Math.max(160, Math.round(rect.height || 190));
        canvas.width = w * dpr;
        canvas.height = h * dpr;

        const ctx = canvas.getContext('2d');
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        ctx.clearRect(0, 0, w, h);

        const days = [];
        for (let i = 6; i >= 0; i--) {
          const iso = addDaysISO(m.today, -i);
          let inAmt = 0, outAmt = 0;
          state.transactions.forEach((tx) => {
            if (tx.date === iso) {
              if (tx.type === 'in') inAmt += Number(tx.amount) || 0;
              else outAmt += Number(tx.amount) || 0;
            }
          });
          const [y, mo, d] = iso.split('-').map(Number);
          const label = new Date(y, mo - 1, d).toLocaleDateString('en-IN', { weekday: 'short' }).slice(0, 2);
          days.push({ iso, label, inAmt, outAmt });
        }

        const maxVal = Math.max(100, ...days.map((d) => Math.max(d.inAmt, d.outAmt)));
        const padL = 36, padR = 10, padT = 16, padB = 26;
        const plotW = w - padL - padR;
        const plotH = h - padT - padB;

        ctx.strokeStyle = 'rgba(255,255,255,0.08)';
        ctx.lineWidth = 1;
        ctx.fillStyle = '#8E95A9';
        ctx.font = '600 9.5px sans-serif';
        ctx.textAlign = 'right';
        ctx.textBaseline = 'middle';
        for (let step = 0; step <= 3; step++) {
          const y = padT + plotH - (plotH * step) / 3;
          ctx.beginPath();
          ctx.moveTo(padL, y);
          ctx.lineTo(w - padR, y);
          ctx.stroke();
          ctx.fillText('₹' + Math.round((maxVal * step) / 3), padL - 5, y);
        }

        const slotW = plotW / days.length;
        const barW = Math.max(6, Math.min(14, slotW * 0.28));
        barGroups = [];

        days.forEach((d, idx) => {
          const gx = padL + idx * slotW;
          const centerX = gx + slotW / 2;
          const inH = (d.inAmt / maxVal) * plotH;
          const outH = (d.outAmt / maxVal) * plotH;

          if (inH > 0) {
            ctx.fillStyle = '#10B981';
            ctx.fillRect(centerX - barW - 1.5, padT + plotH - inH, barW, inH);
          }
          if (outH > 0) {
            ctx.fillStyle = '#FF1E3C';
            ctx.fillRect(centerX + 1.5, padT + plotH - outH, barW, outH);
          }

          ctx.fillStyle = '#C7CBD8';
          ctx.font = '700 10px sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'top';
          ctx.fillText(d.label, centerX, padT + plotH + 7);

          barGroups.push({ x1: gx, x2: gx + slotW, iso: d.iso, inAmt: d.inAmt, outAmt: d.outAmt });
        });
      }

      function bindChartTooltips() {
        const dCanvas = $('doughnutCanvas');
        const dTip = $('doughnutTooltip');
        if (dCanvas && dTip) {
          const inspectDoughnut = (clientX, clientY) => {
            const rect = dCanvas.getBoundingClientRect();
            const x = clientX - rect.left;
            const y = clientY - rect.top;
            let hit = null;
            for (const s of doughnutSlices) {
              const dx = x - s.cx;
              const dy = y - s.cy;
              const dist = Math.hypot(dx, dy);
              if (dist >= s.innerR && dist <= s.outerR) {
                let ang = Math.atan2(dy, dx);
                if (ang < -Math.PI / 2) ang += Math.PI * 2;
                if (ang >= s.startA && ang <= s.endA) { hit = s; break; }
              }
            }
            if (hit) {
              dTip.textContent = `${tCat(hit.cat)}: ${formatINR(hit.val)} (${hit.pct}%)`;
              dTip.classList.add('show');
            } else {
              dTip.classList.remove('show');
            }
          };
          dCanvas.addEventListener('mousemove', (e) => inspectDoughnut(e.clientX, e.clientY));
          dCanvas.addEventListener('touchstart', (e) => { if (e.touches[0]) inspectDoughnut(e.touches[0].clientX, e.touches[0].clientY); }, { passive: true });
          dCanvas.addEventListener('mouseleave', () => dTip.classList.remove('show'));
        }

        const bCanvas = $('barCanvas');
        const bTip = $('barTooltip');
        if (bCanvas && bTip) {
          const inspectBar = (clientX) => {
            const rect = bCanvas.getBoundingClientRect();
            const x = clientX - rect.left;
            const hit = barGroups.find((g) => x >= g.x1 && x <= g.x2);
            if (hit) {
              bTip.textContent = `${formatDisplayDate(hit.iso)} • In ${formatINR(hit.inAmt)} / Out ${formatINR(hit.outAmt)}`;
              bTip.classList.add('show');
            } else {
              bTip.classList.remove('show');
            }
          };
          bCanvas.addEventListener('mousemove', (e) => inspectBar(e.clientX));
          bCanvas.addEventListener('touchstart', (e) => { if (e.touches[0]) inspectBar(e.touches[0].clientX); }, { passive: true });
          bCanvas.addEventListener('mouseleave', () => bTip.classList.remove('show'));
        }
      }

      /* ----------------------------------------------------------------------
         7. METRICS & DYNAMIC PROGRESS TIER ENGINE
         ---------------------------------------------------------------------- */
      function computeMetrics() {
        const today = getTodayISO();
        const weekStart = addDaysISO(today, -6);
        const monthPrefix = today.slice(0, 7);

        let totalIn = 0, totalOut = 0, weekIn = 0, weekSpent = 0, monthSpent = 0;
        let maxExpense = 0, expenseCount = 0;
        const categoryTotals = {};
        const expenseDates = new Set();

        state.transactions.forEach((tx) => {
          const amt = Number(tx.amount) || 0;
          if (tx.type === 'in') {
            totalIn += amt;
            if (tx.date >= weekStart && tx.date <= today) weekIn += amt;
          } else {
            totalOut += amt;
            expenseCount++;
            if (amt > maxExpense) maxExpense = amt;
            categoryTotals[tx.category] = (categoryTotals[tx.category] || 0) + amt;
            expenseDates.add(tx.date);
            if (tx.date >= weekStart && tx.date <= today) weekSpent += amt;
            if (tx.date.startsWith(monthPrefix)) monthSpent += amt;
          }
        });

        const balance = totalIn - totalOut;
        const saved = Math.max(0, balance);
        const goalTarget = Math.max(1, Number(state.goal.target) || 1);
        const progressPct = Math.min(100, Math.max(0, (saved / goalTarget) * 100));
        const remaining = Math.max(0, goalTarget - saved);
        const daysLeft = diffDays(today, state.goal.targetDate);

        let topCat = null, topAmt = 0;
        Object.entries(categoryTotals).forEach(([c, a]) => { if (a > topAmt) { topAmt = a; topCat = c; } });
        const topShare = totalOut > 0 ? Math.round((topAmt / totalOut) * 100) : 0;

        let currentStreak = 0, bestStreak = 0;
        if (state.transactions.length > 0) {
          const earliest = state.transactions.map((t) => t.date).sort()[0];
          const span = Math.min(365, Math.max(1, diffDays(earliest, today) + 1));
          for (let i = 0; i < span; i++) {
            if (!expenseDates.has(addDaysISO(today, -i))) currentStreak++;
            else break;
          }
          bestStreak = currentStreak;
          let run = 0;
          for (let i = 0; i < span; i++) {
            if (!expenseDates.has(addDaysISO(earliest, i))) { run++; if (run > bestStreak) bestStreak = run; }
            else run = 0;
          }
        }

        const latestDate = state.transactions.length > 0
          ? state.transactions.reduce((mx, t) => (t.date > mx ? t.date : mx), state.transactions[0].date)
          : null;
        const daysSinceLast = latestDate ? diffDays(latestDate, today) : null;

        let tier = { label: 'CRIMSON START', color: '#FF1E3C', glow: 'rgba(255, 30, 60, 0.35)', rank: 'ROOKIE' };
        if (progressPct >= 100) tier = { label: 'VICTORY GOLD', color: '#10B981', glow: 'rgba(16, 185, 129, 0.40)', rank: 'LEGEND' };
        else if (progressPct >= 75) tier = { label: 'GOLD RUSH', color: '#FFB800', glow: 'rgba(255, 184, 0, 0.38)', rank: 'PRO SAVER' };
        else if (progressPct >= 40) tier = { label: 'CYAN MOMENTUM', color: '#00E5FF', glow: 'rgba(0, 229, 255, 0.36)', rank: 'GRINDER' };

        return {
          today, weekStart, totalIn, totalOut, balance, weekIn, weekSpent, monthSpent,
          maxExpense, expenseCount,
          saved, goalTarget, progressPct, remaining, daysLeft,
          categoryTotals, topCat, topAmt, topShare,
          currentStreak, bestStreak, daysSinceLast, tier,
        };
      }

      /* ----------------------------------------------------------------------
         8. RENDER ALL SECTIONS
         ---------------------------------------------------------------------- */
      function renderSmartAlerts(m) {
        const lang = state.lang || 'en';
        const list = [];
        if (m.remaining <= 0) {
          list.push({
            cls: 'alert-emerald',
            text: lang === 'bn'
              ? `লক্ষ্য পূরণ হয়েছে! "${escapeHTML(state.goal.name)}"-এর জন্য ${formatINR(m.saved)} জমানো হয়ে গেছে।`
              : lang === 'hi'
              ? `लक्ष्य पूरा हुआ! "${escapeHTML(state.goal.name)}" के लिए ${formatINR(m.saved)} बचा लिए हैं।`
              : `Goal reached! You saved ${formatINR(m.saved)} for "${escapeHTML(state.goal.name)}".`,
          });
        } else if (m.daysLeft > 0) {
          const daily = Math.ceil(m.remaining / m.daysLeft);
          list.push({
            cls: 'alert-crimson',
            text: lang === 'bn'
              ? `${m.daysLeft} দিনে লক্ষ্যে পৌঁছাতে প্রতিদিন ${formatINR(daily)} করে জমাও।`
              : lang === 'hi'
              ? `${m.daysLeft} दिनों में लक्ष्य तक पहुंचने के लिए रोज़ ${formatINR(daily)} बचाएं।`
              : `Save ${formatINR(daily)} a day to reach your goal in ${m.daysLeft} day${m.daysLeft === 1 ? '' : 's'}.`,
          });
        } else if (m.daysLeft === 0) {
          list.push({
            cls: 'alert-amber',
            text: lang === 'bn'
              ? `লক্ষ্যের শেষ দিন আজ! আরও ${formatINR(m.remaining)} প্রয়োজন।`
              : lang === 'hi'
              ? `लक्ष्य की तारीख आज है! अभी ${formatINR(m.remaining)} और चाहिए।`
              : `Goal due today! ${formatINR(m.remaining)} still needed.`,
          });
        } else {
          list.push({
            cls: 'alert-crimson',
            text: lang === 'bn'
              ? `টার্গেট তারিখ ${Math.abs(m.daysLeft)} দিন আগে পার হয়েছে। আরও ${formatINR(m.remaining)} বাকি।`
              : lang === 'hi'
              ? `लक्ष्य तिथि ${Math.abs(m.daysLeft)} दिन पहले निकल चुकी है। ${formatINR(m.remaining)} अभी बाकी है।`
              : `Target date passed ${Math.abs(m.daysLeft)} day${Math.abs(m.daysLeft) === 1 ? '' : 's'} ago. ${formatINR(m.remaining)} still needed.`,
          });
        }

        if (m.topCat && m.totalOut > 0) {
          const catDisp = escapeHTML(tCat(m.topCat));
          list.push({
            cls: '',
            text: lang === 'bn'
              ? `${catDisp} তোমার মোট খরচের ${m.topShare}% (${formatINR(m.topAmt)})।`
              : lang === 'hi'
              ? `${catDisp} आपके कुल खर्च का ${m.topShare}% (${formatINR(m.topAmt)}) है।`
              : `${catDisp} is ${m.topShare}% of your spending (${formatINR(m.topAmt)}).`,
          });
        } else {
          list.push({
            cls: '',
            text: lang === 'bn'
              ? 'কোন খাতে সবচেয়ে বেশি খরচ হচ্ছে তা দেখতে একটি খরচ যোগ করো।'
              : lang === 'hi'
              ? 'शीर्ष खर्च श्रेणी देखने के लिए कोई खर्च दर्ज करें।'
              : 'Log an expense to see your top spending category share.',
          });
        }

        const bPct = Math.round((m.monthSpent / Math.max(1, state.monthlyBudget)) * 100);
        if (m.daysSinceLast !== null && m.daysSinceLast >= 3) {
          list.push({
            cls: 'alert-amber',
            text: lang === 'bn'
              ? `গত ${m.daysSinceLast} দিন কোনো হিসাব যোগ করা হয়নি — + চেপে নতুন এন্ট্রি দাও।`
              : lang === 'hi'
              ? `पिछले ${m.daysSinceLast} दिनों से कोई एंट्री नहीं हुई — + दबाकर रिकॉर्ड जोड़ें।`
              : `No activity for ${m.daysSinceLast} days — tap + to log your latest pocket money or expense.`,
          });
        } else if (bPct >= 100) {
          list.push({
            cls: 'alert-crimson',
            text: lang === 'bn'
              ? `মাসিক বাজেট ছাড়িয়ে গেছে! ${formatINR(state.monthlyBudget)} সীমার ${bPct}% খরচ হয়ে গেছে।`
              : lang === 'hi'
              ? `मासिक बजट पार हो गया! ${formatINR(state.monthlyBudget)} सीमा का ${bPct}% खर्च हो चुका है।`
              : `Monthly budget exceeded! You spent ${bPct}% of your ${formatINR(state.monthlyBudget)} limit.`,
          });
        } else if (bPct >= 80) {
          list.push({
            cls: 'alert-amber',
            text: lang === 'bn'
              ? `বাজেট সতর্কতা: মাসিক ${formatINR(state.monthlyBudget)} সীমার ${bPct}% ব্যবহৃত হয়েছে।`
              : lang === 'hi'
              ? `बजट चेतावनी: ${formatINR(state.monthlyBudget)} की मासिक सीमा का ${bPct}% खर्च हो गया।`
              : `Budget heads-up: ${bPct}% of your ${formatINR(state.monthlyBudget)} monthly limit used.`,
          });
        } else {
          list.push({
            cls: '',
            text: lang === 'bn'
              ? `এই সপ্তাহে (৭ দিন): ${formatINR(m.weekSpent)} খরচ • ${m.currentStreak} দিনের খরচহীন স্ট্রিক।`
              : lang === 'hi'
              ? `इस सप्ताह (7 दिन): ${formatINR(m.weekSpent)} खर्च • ${m.currentStreak} दिन की नो-स्पेंड स्ट्रीक।`
              : `This week (7d): ${formatINR(m.weekSpent)} spent • ${m.currentStreak}-day no-spend streak.`,
          });
        }

        $('smartAlertsContainer').innerHTML = list.map((a) => `
          <div class="alert-item ${a.cls}">
            <span class="alert-dot"></span>
            <span>${a.text}</span>
          </div>
        `).join('');
      }

      function renderCoach(m) {
        const lang = state.lang || 'en';
        const key = COACHES[state.selectedCoach] ? state.selectedCoach : 'veer';
        const c = COACHES[key];

        $('coachSwitcher').innerHTML = Object.values(COACHES).map((co) => `
          <button type="button" class="coach-option ${co.id === key ? 'active' : ''}" data-coach="${co.id}">
            <div class="coach-thumb">${co.renderSVG('sw_' + co.id)}</div>
            <div style="font-size:13px; font-weight:800;">${co.name}</div>
            <div style="font-size:11px; color:#C7CBD8; margin-top:2px;">${co.role}</div>
          </button>
        `).join('');

        $('coachAvatarBox').innerHTML = c.renderSVG('stage_' + c.id);
        $('coachName').textContent = c.name;
        $('coachRoleTag').textContent = c.role;
        $('coachArenaRank').textContent = m.tier.rank;

        const daily = m.daysLeft > 0 ? Math.ceil(m.remaining / m.daysLeft) : m.remaining;
        const topCat = m.topCat ? tCat(m.topCat) : (lang === 'bn' ? 'স্ন্যাকস' : lang === 'hi' ? 'स्नैक्स' : 'snacks');
        let msg = '';
        if (lang === 'bn') {
          if (activePrompt === 'goal') {
            msg = m.remaining <= 0
              ? `দারুণ জয়! "${state.goal.name}"-এর জন্য ${formatINR(m.goalTarget)} জমানো শেষ। এবার নতুন লক্ষ্য সেট করো!`
              : `প্ল্যান রেডি: "${state.goal.name}" কিনতে আগামী ${Math.max(1, m.daysLeft)} দিন প্রতিদিন ${formatINR(daily)} জমাও। ${topCat}-এ খরচ একটু কমাও!`;
          } else if (activePrompt === 'topspend') {
            msg = m.totalOut <= 0 ? 'এখনো কোনো খরচই করোনি — একদম ক্লিন স্কোরবোর্ড!'
              : `${topCat}-এ তোমার মোট খরচের ${m.topShare}% (${formatINR(m.topAmt)}) যাচ্ছে। এখানে একটু লাগাম টানো!`;
          } else if (activePrompt === 'roast') {
            msg = m.totalOut <= 0 ? 'রোস্ট করার কিছু নেই — তুমি তো এখনো এক টাকাও খরচ করোনি!'
              : `শুধু ${topCat}-এই ${formatINR(m.topAmt)} শেষ? ফোকাস রাখো ${formatINR(m.goalTarget)}-এর লক্ষ্যে!`;
          } else if (activePrompt === 'hype') {
            msg = `তুমি লক্ষ্যের ${Math.round(m.progressPct)}% পূরণ করে ফেলেছো আর ${m.currentStreak} দিনের স্ট্রিক চলছে! দারুণ খেলছো!`;
          } else {
            msg = `"${state.goal.name}"-এ ফোকাস রাখো! এখন ${Math.round(m.progressPct)}% হয়েছে — প্রতিদিন ${formatINR(daily)} জমাও।`;
          }
        } else if (lang === 'hi') {
          if (activePrompt === 'goal') {
            msg = m.remaining <= 0
              ? `शानदार जीत! "${state.goal.name}" के लिए ${formatINR(m.goalTarget)} पूरे हो गए। अब अगला बड़ा गोल सेट करो!`
              : `एक्शन प्लान: "${state.goal.name}" के लिए अगले ${Math.max(1, m.daysLeft)} दिन रोज़ ${formatINR(daily)} बचाओ और ${topCat} पर कंट्रोल रखो!`;
          } else if (activePrompt === 'topspend') {
            msg = m.totalOut <= 0 ? 'अब तक शून्य खर्च — एकदम क्लीन स्कोरबोर्ड!'
              : `${topCat} आपके कुल खर्च का ${m.topShare}% (${formatINR(m.topAmt)}) ले जा रहा है। इस पर थोड़ा ब्रेक लगाओ!`;
          } else if (activePrompt === 'roast') {
            msg = m.totalOut <= 0 ? 'रोस्ट करने जैसा कुछ नहीं — आपने एक रुपया भी खर्च नहीं किया!'
              : `सिर्फ ${topCat} पर ${formatINR(m.topAmt)} उड़ा दिए? अपना ध्यान ${formatINR(m.goalTarget)} के गोल पर रखो!`;
          } else if (activePrompt === 'hype') {
            msg = `आप ${Math.round(m.progressPct)}% लक्ष्य पूरा कर चुके हैं और ${m.currentStreak} दिन की स्ट्रीक जारी है! कमाल का प्रदर्शन!`;
          } else {
            msg = `"${state.goal.name}" पर नज़र रखो! अभी ${Math.round(m.progressPct)}% पूरा है — रोज़ ${formatINR(daily)} बचाते रहो।`;
          }
        } else if (activePrompt === 'goal') {
          msg = m.remaining <= 0
            ? (key === 'veer' ? `Match won! You chased down ${formatINR(m.goalTarget)} for "${state.goal.name}". Set your next big target!` : `Target achieved: ${formatINR(m.saved)} secured for "${state.goal.name}". Time to level up your next goal.`)
            : (key === 'veer' ? `Required run rate: save ${formatINR(daily)}/day over ${Math.max(1, m.daysLeft)} days for "${state.goal.name}". Guard your wicket on ${topCat}!` : `Action plan: save ${formatINR(daily)}/day for ${Math.max(1, m.daysLeft)} days to fund "${state.goal.name}". Cutting ${topCat} by 20% saves ~${formatINR(Math.round(m.topAmt * 0.2))}.`);
        } else if (activePrompt === 'topspend') {
          msg = m.totalOut <= 0 ? 'Zero expenses logged so far — a spotless scorecard!'
            : (key === 'veer' ? `${topCat} is leaking runs — ${m.topShare}% of your spending (${formatINR(m.topAmt)}). Tighten your field there!` : `Audit: ${topCat} is ${m.topShare}% of your outflows (${formatINR(m.topAmt)}). Cap it for 3 days to boost savings.`);
        } else if (activePrompt === 'roast') {
          msg = m.totalOut <= 0 ? 'Nothing to roast — you have not spent a single rupee yet!'
            : (key === 'veer' ? `${formatINR(m.topAmt)} gone on ${topCat}? That is a reckless slog! Focus on the ${formatINR(m.goalTarget)} chase!` : `Honest check: ${formatINR(m.weekSpent)} spent in the last 7 days. Discipline beats impulse every time.`);
        } else if (activePrompt === 'hype') {
          msg = key === 'veer'
            ? `You are ${Math.round(m.progressPct)}% into the chase with a ${m.currentStreak}-day no-spend streak! Finish strong!`
            : `Strong execution: ${Math.round(m.progressPct)}% funded, ${formatINR(m.balance)} balance, and ${m.tier.rank} rank unlocked.`;
        } else {
          msg = key === 'veer'
            ? `Eyes on "${state.goal.name}"! You are at ${Math.round(m.progressPct)}% — save ${formatINR(daily)}/day and protect your ${m.currentStreak}-day streak.`
            : `Vault synced. ${Math.round(m.progressPct)}% towards "${state.goal.name}". Target pace: ${formatINR(daily)}/day.`;
        }
        $('coachMessage').textContent = msg;
      }

      function renderBadges(m) {
        const badges = [
          { name: 'First Log',      desc: 'Add 1st record',    done: state.transactions.length > 0 },
          { name: 'Streak Starter', desc: '1+ no-spend day',   done: m.bestStreak >= 1 },
          { name: 'Budget Boss',    desc: 'Under 85% budget',  done: state.transactions.length > 0 && m.monthSpent <= state.monthlyBudget * 0.85 },
          { name: '25% Closer',     desc: '25% goal funded',   done: m.progressPct >= 25 },
          { name: 'Halfway Hero',   desc: '50% goal funded',   done: m.progressPct >= 50 },
          { name: '75% Gold Tier',  desc: '75% goal funded',   done: m.progressPct >= 75 },
          { name: 'Goal Crusher',   desc: '100% target saved', done: m.progressPct >= 100 },
        ];
        const count = badges.filter((b) => b.done).length;
        $('badgesUnlockedCount').textContent = `${count} / ${badges.length}`;
        $('badgesGrid').innerHTML = badges.map((b) => `
          <div class="badge-card ${b.done ? 'unlocked' : ''}">
            <div class="section-row">
              <strong style="font-size:12px;">${b.name}</strong>
              <span style="font-size:10px; font-weight:800; color:${b.done ? '#10B981' : '#8E95A9'};">${b.done ? t('unlockedWord') : t('lockedWord')}</span>
            </div>
            <p style="margin:3px 0 0; font-size:11px; color:#C7CBD8;">${b.desc}</p>
          </div>
        `).join('');
      }

      function renderHistory() {
        const today = getTodayISO();
        const weekStart = addDaysISO(today, -6);
        const monthPrefix = today.slice(0, 7);
        const q = filters.search.trim().toLowerCase();
        const errCustomEl = $('errCustomDate');

        if (filters.preset === 'custom' && filters.from && filters.to && filters.from > filters.to) {
          if (errCustomEl) {
            errCustomEl.textContent = 'From Date cannot be after To Date. Please adjust the range.';
            errCustomEl.classList.add('show');
          }
          $('filteredCountText').textContent = '0 records';
          $('filteredNetText').textContent = 'Net ₹0';
          $('filteredNetText').style.color = '#FFFFFF';
          $('historyList').innerHTML = `<div class="card" style="text-align:center; color:#FF5A72; font-size:13px;">Invalid date range: "From Date" is later than "To Date".</div>`;
          return;
        }
        if (errCustomEl) {
          errCustomEl.textContent = '';
          errCustomEl.classList.remove('show');
        }

        const list = state.transactions
          .filter((tx) => {
            if (filters.category !== 'ALL' && tx.category !== filters.category) return false;
            if (filters.type !== 'ALL' && tx.type !== filters.type) return false;
            if (q && !`${tx.note || ''} ${tx.category} ${tx.amount} ${tx.date}`.toLowerCase().includes(q)) return false;
            if (filters.preset === 'week' && (tx.date < weekStart || tx.date > today)) return false;
            if (filters.preset === 'month' && !tx.date.startsWith(monthPrefix)) return false;
            if (filters.preset === 'custom') {
              if (filters.from && tx.date < filters.from) return false;
              if (filters.to && tx.date > filters.to) return false;
            }
            return true;
          })
          .sort((a, b) => (b.date !== a.date ? b.date.localeCompare(a.date) : (b.createdAt || 0) - (a.createdAt || 0)));

        const net = list.reduce((acc, t) => acc + (t.type === 'in' ? t.amount : -t.amount), 0);
        $('filteredCountText').textContent = `${list.length} record${list.length === 1 ? '' : 's'}`;
        $('filteredNetText').textContent = `Net ${net >= 0 ? '+' : '-'}${formatINR(net)}`;
        $('filteredNetText').style.color = net >= 0 ? '#10B981' : '#FF1E3C';

        if (list.length === 0) {
          $('historyList').innerHTML = `<div class="card" style="text-align:center; color:#C7CBD8; font-size:13px;">${escapeHTML(t('noMatchingTx'))}</div>`;
          return;
        }

        $('historyList').innerHTML = list.map((tx) => {
          const isIn = tx.type === 'in';
          return `
            <div class="tx-item">
              <div class="tx-left">
                <div class="tx-cat-row">
                  <span class="tx-dot" style="background:${isIn ? '#10B981' : '#FF1E3C'};"></span>
                  <p class="tx-cat">${escapeHTML(tCat(tx.category))}</p>
                </div>
                <p class="tx-meta">${formatDisplayDate(tx.date)}${tx.note ? ' • ' + escapeHTML(tx.note) : ''}</p>
              </div>
              <div class="tx-right">
                <span class="tx-amt ${isIn ? 'text-emerald' : 'text-crimson'}">${isIn ? '+' : '-'}${formatINR(tx.amount)}</span>
                <button type="button" class="tx-btn" data-action="edit" data-id="${escapeHTML(tx.id)}">${escapeHTML(t('editBtn'))}</button>
                <button type="button" class="tx-btn tx-btn-del" data-action="delete" data-id="${escapeHTML(tx.id)}">${escapeHTML(t('delBtn'))}</button>
              </div>
            </div>
          `;
        }).join('');
      }

      function renderAll() {
        applyLanguage();
        const m = computeMetrics();

        currentTierColor = m.tier.color;
        document.documentElement.style.setProperty('--tier-accent', m.tier.color);
        document.documentElement.style.setProperty('--tier-glow', m.tier.glow);
        $('headerTierBadge').textContent = m.tier.label;

        $('kpiBalance').textContent = (m.balance < 0 ? '-' : '') + formatINR(m.balance);
        $('kpiBalanceNote').textContent = m.balance < 0 ? t('balExceed') : t('balAvailable');
        $('kpiReceived').textContent = formatINR(m.totalIn);
        $('kpiSpent').textContent = formatINR(m.totalOut);
        $('kpiWeekSpent').textContent = formatINR(m.weekSpent);

        const totalFlow = m.totalIn + m.totalOut;
        const inPct = totalFlow > 0 ? Math.round((m.totalIn / totalFlow) * 100) : 50;
        const outPct = totalFlow > 0 ? 100 - inPct : 50;
        $('ratioInBar').style.width = `${inPct}%`;
        $('ratioOutBar').style.width = `${outPct}%`;
        $('ratioLabel').textContent = totalFlow > 0 ? `${inPct}% ${t('inShort')} • ${outPct}% ${t('outShort')}` : t('noFlowYet');

        const savingsRate = m.totalIn > 0 ? Math.max(0, Math.round(((m.totalIn - m.totalOut) / m.totalIn) * 100)) : 0;
        const dailyAvg = Math.round(m.weekSpent / 7);
        $('snapSavingsRate').textContent = `${savingsRate}%`;
        $('snapDailyAvg').textContent = formatINR(dailyAvg);
        $('snapStreak').textContent = `${m.currentStreak}d 🔥`;

        const paceEl = $('goalPaceBadge');
        if (m.remaining <= 0) paceEl.textContent = 'ACHIEVED!';
        else if (m.daysLeft <= 0) paceEl.textContent = 'BOOST NEEDED';
        else paceEl.textContent = m.progressPct >= 40 ? 'ON TRACK' : 'BUILD PACE';

        const weekNet = m.weekIn - m.weekSpent;
        $('weekInText').textContent = formatINR(m.weekIn);
        $('weekOutText').textContent = formatINR(m.weekSpent);
        $('weekNetText').textContent = (weekNet >= 0 ? '+' : '-') + formatINR(weekNet);
        $('weekNetText').style.color = weekNet >= 0 ? '#10B981' : '#FF1E3C';

        $('healthMaxExpense').textContent = formatINR(m.maxExpense);
        $('healthTopCat').textContent = m.topCat ? tCat(m.topCat) : t('noneWord');
        $('healthTotalTx').textContent = String(state.transactions.length);
        $('healthAvgExpense').textContent = formatINR(m.expenseCount > 0 ? Math.round(m.totalOut / m.expenseCount) : 0);

        $('bannerGoalName').textContent = state.goal.name;
        $('bannerGoalSub').textContent = `${formatINR(m.goalTarget)} • ${m.daysLeft >= 0 ? m.daysLeft + ' ' + t('daysWord') : Math.abs(m.daysLeft) + 'd late'}`;
        $('bannerGoalPct').textContent = `${Math.round(m.progressPct)}%`;
        $('bannerStreakDays').textContent = String(m.currentStreak);
        $('bannerBestStreak').textContent = String(m.bestStreak);
        const activeCoach = COACHES[state.selectedCoach] || COACHES.veer;
        $('bannerCoachName').textContent = `${activeCoach.name} ${t('readySuffix')}`;
        $('bannerCoachAvatar').innerHTML = activeCoach.renderSVG('banner_' + activeCoach.id);

        $('goalTitleDisplay').textContent = state.goal.name;
        $('goalSavedAmount').textContent = formatINR(m.saved);
        $('goalTargetAmount').textContent = formatINR(m.goalTarget);
        $('goalPercentText').textContent = `${Math.round(m.progressPct)}%`;
        $('goalProgressBar').style.width = `${m.progressPct.toFixed(1)}%`;
        $('goalRemainingText').textContent = formatINR(m.remaining);
        $('goalDateText').textContent = formatDisplayDate(state.goal.targetDate);
        $('goalDaysLeftText').textContent = m.daysLeft > 0 ? `${m.daysLeft}d` : (m.daysLeft === 0 ? 'Today' : `${Math.abs(m.daysLeft)}d late`);

        const limit = Math.max(1, Number(state.monthlyBudget) || 1);
        const bPct = Math.round((m.monthSpent / limit) * 100);
        $('budgetSpentText').textContent = formatINR(m.monthSpent);
        $('budgetLimitText').textContent = formatINR(limit);
        $('budgetPercentText').textContent = `${bPct}%`;
        $('budgetProgressBar').style.width = `${Math.min(100, bPct)}%`;
        const bPill = $('budgetStatusPill');
        if (bPct >= 100) {
          bPill.textContent = 'EXCEEDED';
          $('budgetStatusText').textContent = `Over budget by ${formatINR(m.monthSpent - limit)} this month!`;
        } else if (bPct >= 80) {
          bPill.textContent = 'CAUTION';
          $('budgetStatusText').textContent = `Careful: only ${formatINR(limit - m.monthSpent)} left this month.`;
        } else {
          bPill.textContent = 'SAFE';
          $('budgetStatusText').textContent = `${formatINR(limit - m.monthSpent)} remaining this month.`;
        }

        const recent = [...state.transactions]
          .sort((a, b) => (b.date !== a.date ? b.date.localeCompare(a.date) : (b.createdAt || 0) - (a.createdAt || 0)))
          .slice(0, 4);
        if (recent.length === 0) {
          $('homeRecentList').innerHTML = `<div style="text-align:center; padding:12px; color:#8E95A9; font-size:12.5px;">${escapeHTML(t('noTxYetHome'))}</div>`;
        } else {
          $('homeRecentList').innerHTML = recent.map((tx) => {
            const isIn = tx.type === 'in';
            return `
              <div class="tx-item">
                <div class="tx-left">
                  <div class="tx-cat-row">
                    <span class="tx-dot" style="background:${isIn ? '#10B981' : '#FF1E3C'};"></span>
                    <p class="tx-cat">${escapeHTML(tCat(tx.category))}</p>
                  </div>
                  <p class="tx-meta">${formatDisplayDate(tx.date)}${tx.note ? ' • ' + escapeHTML(tx.note) : ''}</p>
                </div>
                <div class="tx-right">
                  <span class="tx-amt ${isIn ? 'text-emerald' : 'text-crimson'}">${isIn ? '+' : '-'}${formatINR(tx.amount)}</span>
                </div>
              </div>
            `;
          }).join('');
        }

        renderSmartAlerts(m);
        renderCoach(m);
        renderBadges(m);
        renderHistory();
        if (activeTab === 'stats') {
          renderDoughnut(m);
          renderBarChart(m);
        }
      }

      function copyTextSafe(text) {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.setAttribute('readonly', '');
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        let ok = false;
        try {
          ok = document.execCommand('copy');
        } catch (e) {
          ok = false;
        }
        document.body.removeChild(ta);
        return ok;
      }

      function setTxType(type) {
        $('txType').value = type;
        $('btnTypeOut').className = 'type-toggle-btn ' + (type === 'out' ? 'active-out' : '');
        $('btnTypeIn').className = 'type-toggle-btn ' + (type === 'in' ? 'active-in' : '');
        if (!$('txEditId').value) {
          if (type === 'in') {
            $('txCategory').value = 'Pocket Money';
          } else if ($('txCategory').value === 'Pocket Money') {
            $('txCategory').value = 'Food & Snacks';
          }
        }
      }

      /* ----------------------------------------------------------------------
         9. NAVIGATION, MODALS, CAROUSEL & 3D TILT
         ---------------------------------------------------------------------- */
      function switchTab(tab) {
        activeTab = tab;
        document.querySelectorAll('.tab-view').forEach((s) => s.classList.toggle('active', s.id === 'tab-' + tab));
        document.querySelectorAll('.nav-btn').forEach((b) => b.classList.toggle('active', b.dataset.tab === tab));
        window.scrollTo({ top: 0, behavior: 'smooth' });
        if (tab === 'stats') {
          setTimeout(() => {
            const m = computeMetrics();
            renderDoughnut(m);
            renderBarChart(m);
          }, 30);
        }
      }

      function closeModals() {
        ['txModal', 'goalModal', 'budgetModal', 'confirmModal'].forEach((id) => $(id).classList.remove('open'));
        pendingConfirm = null;
      }

      function openConfirm(title, message, onOk) {
        $('confirmTitle').textContent = title;
        $('confirmMessage').textContent = message;
        pendingConfirm = onOk;
        $('confirmModal').classList.add('open');
      }

      function showToast(msg) {
        const el = document.createElement('div');
        el.className = 'toast-msg';
        el.textContent = msg;
        $('toastWrap').appendChild(el);
        setTimeout(() => { el.style.opacity = '0'; el.style.transform = 'translateY(-6px)'; setTimeout(() => el.remove(), 260); }, 2200);
      }

      function openTxModal(tx) {
        ['errTxDate', 'errTxAmount', 'errTxCategory'].forEach((id) => $(id).classList.remove('show'));
        if (tx) {
          $('txModalTitle').textContent = t('editTxTitle');
          $('txSubmitBtn').textContent = t('updateTxBtn');
          $('txEditId').value = tx.id;
          $('txDate').value = tx.date;
          $('txAmount').value = tx.amount;
          $('txCategory').value = tx.category;
          $('txNote').value = tx.note || '';
          setTxType(tx.type);
        } else {
          $('txModalTitle').textContent = t('addTxTitle');
          $('txSubmitBtn').textContent = t('saveTxBtn');
          $('txEditId').value = '';
          $('txDate').value = getTodayISO();
          $('txAmount').value = '';
          $('txCategory').value = 'Food & Snacks';
          $('txNote').value = '';
          setTxType('out');
        }
        $('txModal').classList.add('open');
      }

      function openGoalModal() {
        ['errGoalName', 'errGoalTarget', 'errGoalDate'].forEach((id) => $(id).classList.remove('show'));
        $('goalNameInput').value = state.goal.name;
        $('goalTargetInput').value = state.goal.target;
        $('goalDateInput').value = state.goal.targetDate;
        $('goalModal').classList.add('open');
      }

      function initCarousel() {
        const go = (idx) => {
          carouselIdx = (idx + 3) % 3;
          $('heroCarouselTrack').style.transform = `translateX(-${carouselIdx * 100}%)`;
          document.querySelectorAll('.carousel-dot').forEach((d, i) => d.classList.toggle('active', i === carouselIdx));
        };
        const resetTimer = () => {
          if (carouselTimer) clearInterval(carouselTimer);
          carouselTimer = setInterval(() => { if (activeTab === 'home') go(carouselIdx + 1); }, 5500);
        };
        document.querySelectorAll('.carousel-dot').forEach((d) => d.addEventListener('click', () => { go(Number(d.dataset.slide) || 0); resetTimer(); }));

        const vp = $('heroCarouselViewport');
        let sx = 0, sy = 0;
        vp.addEventListener('touchstart', (e) => { if (e.touches[0]) { sx = e.touches[0].clientX; sy = e.touches[0].clientY; } }, { passive: true });
        vp.addEventListener('touchend', (e) => {
          if (!e.changedTouches[0]) return;
          const dx = e.changedTouches[0].clientX - sx, dy = e.changedTouches[0].clientY - sy;
          if (Math.abs(dx) > 40 && Math.abs(dx) > Math.abs(dy)) { go(dx < 0 ? carouselIdx + 1 : carouselIdx - 1); resetTimer(); }
        }, { passive: true });
        resetTimer();
      }

      function init3DTilt() {
        document.querySelectorAll('[data-tilt-3d]').forEach((card) => {
          card.addEventListener('mousemove', (e) => {
            if (e.target.id === 'coinCanvas') return;
            const r = card.getBoundingClientRect();
            const px = (e.clientX - r.left) / r.width;
            const py = (e.clientY - r.top) / r.height;
            card.style.transform = `perspective(900px) rotateX(${((0.5 - py) * 7).toFixed(2)}deg) rotateY(${((px - 0.5) * 8).toFixed(2)}deg)`;
          });
          card.addEventListener('mouseleave', () => { card.style.transform = 'perspective(900px) rotateX(0deg) rotateY(0deg)'; });
        });
      }

      /* ----------------------------------------------------------------------
         10. EVENT BINDINGS & BOOT
         ---------------------------------------------------------------------- */
      function bindEvents() {
        document.querySelectorAll('.nav-btn').forEach((b) => b.addEventListener('click', () => switchTab(b.dataset.tab)));
        document.querySelectorAll('[data-goto-tab]').forEach((b) => b.addEventListener('click', () => switchTab(b.dataset.gotoTab)));

        $('btnLangToggle').addEventListener('click', () => {
          const idx = LANG_ORDER.indexOf(state.lang || 'en');
          state.lang = LANG_ORDER[(idx + 1) % LANG_ORDER.length];
          saveState();
          renderAll();
          showToast(t('langSwitched'));
        });

        $('btnNextQuote').addEventListener('click', () => {
          const quotes = MOTIVATION_I18N[state.lang] || MOTIVATION_I18N.en;
          quoteIndex = (quoteIndex + 1) % quotes.length;
          const qEl = $('dailyMotivationText');
          qEl.style.opacity = '0';
          setTimeout(() => {
            qEl.textContent = quotes[quoteIndex];
            qEl.style.opacity = '1';
          }, 160);
        });

        $('btnOpenAdd').addEventListener('click', () => openTxModal(null));
        $('btnHeaderGoal').addEventListener('click', openGoalModal);
        $('btnBannerGoal').addEventListener('click', openGoalModal);
        $('btnCardGoal').addEventListener('click', openGoalModal);
        $('btnShareGoal').addEventListener('click', () => {
          const m = computeMetrics();
          const shareText = `🔥 Chillarx Progress Update!\n🎯 Goal: ${state.goal.name} — ${Math.round(m.progressPct)}% funded (${formatINR(m.saved)} / ${formatINR(m.goalTarget)})\n⚡ No-Spend Streak: ${m.currentStreak} day${m.currentStreak === 1 ? '' : 's'} | Rank: ${m.tier.rank}\nTrack pocket money smarter with Chillarx!`;
          const copied = copyTextSafe(shareText);
          showToast(copied ? 'Progress card copied! Paste & share anywhere.' : 'Could not copy — please try again.');
        });
        $('btnTypeOut').addEventListener('click', () => setTxType('out'));
        $('btnTypeIn').addEventListener('click', () => setTxType('in'));

        $('btnResetDemo').addEventListener('click', () => {
          openConfirm('Reset Demo Data?', 'Restore sample pocket money records, goal & budget?', () => {
            state = createDemoState();
            saveState();
            renderAll();
            showToast('Demo data restored!');
          });
        });

        $('btnClearAll').addEventListener('click', () => {
          openConfirm('Clear All Records?', 'Delete all saved transactions from this device?', () => {
            state.transactions = [];
            saveState();
            renderAll();
            showToast('All records cleared.');
          });
        });

        $('txForm').addEventListener('submit', (e) => {
          e.preventDefault();
          const editId = $('txEditId').value;
          const dateVal = $('txDate').value;
          const amtVal = $('txAmount').value;
          const catVal = $('txCategory').value;
          const typeVal = $('txType').value;
          const noteVal = $('txNote').value.trim();

          let valid = true;
          const setErr = (id, msg) => { const el = $(id); el.textContent = msg; el.classList.toggle('show', Boolean(msg)); if (msg) valid = false; };
          const maxFuture = addDaysISO(getTodayISO(), 365);
          if (!isValidDateISO(dateVal)) setErr('errTxDate', 'Enter a valid calendar date.');
          else if (dateVal > maxFuture) setErr('errTxDate', 'Date cannot be over 1 year ahead.');
          else setErr('errTxDate', '');

          const num = Number(amtVal);
          if (amtVal === '' || !isFinite(num) || num <= 0) setErr('errTxAmount', 'Enter a positive amount (> ₹0).');
          else if (num > 10000000) setErr('errTxAmount', 'Amount is too large.');
          else setErr('errTxAmount', '');

          if (!CATEGORIES.includes(catVal)) setErr('errTxCategory', 'Select a valid category.');
          else setErr('errTxCategory', '');

          if (!valid) return;

          const rounded = Math.round(num * 100) / 100;
          if (editId) {
            const idx = state.transactions.findIndex((t) => t.id === editId);
            if (idx !== -1) state.transactions[idx] = { ...state.transactions[idx], date: dateVal, type: typeVal, category: catVal, amount: rounded, note: noteVal };
            showToast('Transaction updated!');
          } else {
            state.transactions.push({
              id: 'tx_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
              date: dateVal, type: typeVal, category: catVal, amount: rounded, note: noteVal, createdAt: Date.now(),
            });
            showToast('Transaction saved!');
          }
          saveState();
          closeModals();
          renderAll();
        });

        $('historyList').addEventListener('click', (e) => {
          const btn = e.target.closest('button[data-action]');
          if (!btn) return;
          const { action, id } = btn.dataset;
          if (action === 'delete') {
            openConfirm('Delete Record?', 'Remove this transaction? All totals, charts & alerts update immediately.', () => {
              state.transactions = state.transactions.filter((t) => t.id !== id);
              saveState();
              renderAll();
              showToast('Transaction deleted.');
            });
          } else if (action === 'edit') {
            const tx = state.transactions.find((t) => t.id === id);
            if (tx) openTxModal(tx);
          }
        });

        $('goalForm').addEventListener('submit', (e) => {
          e.preventDefault();
          const name = $('goalNameInput').value.trim();
          const target = Number($('goalTargetInput').value);
          const dateVal = $('goalDateInput').value;
          let ok = true;
          const setErr = (id, msg) => { const el = $(id); el.textContent = msg; el.classList.toggle('show', Boolean(msg)); if (msg) ok = false; };
          setErr('errGoalName', name ? '' : 'Enter a goal name.');
          setErr('errGoalTarget', (isFinite(target) && target > 0) ? '' : 'Target must be > ₹0.');
          setErr('errGoalDate', isValidDateISO(dateVal) ? '' : 'Enter a valid date.');
          if (!ok) return;
          state.goal = { name, target, targetDate: dateVal };
          saveState();
          closeModals();
          renderAll();
          showToast('Savings goal updated!');
        });

        $('btnEditBudget').addEventListener('click', () => {
          $('errBudgetLimit').classList.remove('show');
          $('budgetLimitInput').value = state.monthlyBudget;
          $('budgetModal').classList.add('open');
        });

        $('budgetForm').addEventListener('submit', (e) => {
          e.preventDefault();
          const limit = Number($('budgetLimitInput').value);
          if (!isFinite(limit) || limit <= 0) {
            $('errBudgetLimit').textContent = 'Limit must be > ₹0.';
            $('errBudgetLimit').classList.add('show');
            return;
          }
          state.monthlyBudget = limit;
          saveState();
          closeModals();
          renderAll();
          showToast('Monthly budget updated!');
        });

        // Filters
        $('filterSearch').addEventListener('input', (e) => { filters.search = e.target.value; renderHistory(); });
        $('filterCategory').addEventListener('change', (e) => { filters.category = e.target.value; renderHistory(); });
        $('filterType').addEventListener('change', (e) => { filters.type = e.target.value; renderHistory(); });
        document.querySelectorAll('.filter-chip[data-preset]').forEach((btn) => {
          btn.addEventListener('click', () => {
            filters.preset = btn.dataset.preset;
            document.querySelectorAll('.filter-chip[data-preset]').forEach((b) => b.classList.toggle('active', b === btn));
            $('customDateWrap').style.display = filters.preset === 'custom' ? 'grid' : 'none';
            renderHistory();
          });
        });
        $('filterFrom').addEventListener('change', (e) => { filters.from = e.target.value; renderHistory(); });
        $('filterTo').addEventListener('change', (e) => { filters.to = e.target.value; renderHistory(); });
        $('btnResetFilters').addEventListener('click', () => {
          filters = { search: '', category: 'ALL', type: 'ALL', preset: 'all', from: '', to: '' };
          $('filterSearch').value = '';
          $('filterCategory').value = 'ALL';
          $('filterType').value = 'ALL';
          $('filterFrom').value = '';
          $('filterTo').value = '';
          $('customDateWrap').style.display = 'none';
          const errCustomEl = $('errCustomDate');
          if (errCustomEl) { errCustomEl.textContent = ''; errCustomEl.classList.remove('show'); }
          document.querySelectorAll('.filter-chip[data-preset]').forEach((b) => b.classList.toggle('active', b.dataset.preset === 'all'));
          renderHistory();
        });

        // Coach Switcher & Prompts
        $('coachSwitcher').addEventListener('click', (e) => {
          const btn = e.target.closest('button[data-coach]');
          if (!btn) return;
          state.selectedCoach = COACHES[btn.dataset.coach] ? btn.dataset.coach : 'veer';
          activePrompt = 'default';
          saveState();
          renderAll();
        });
        document.querySelectorAll('.coach-prompt-btn').forEach((b) => {
          b.addEventListener('click', () => { activePrompt = b.dataset.prompt; renderCoach(computeMetrics()); });
        });

        // Modals
        document.querySelectorAll('.close-modal').forEach((b) => b.addEventListener('click', closeModals));
        $('confirmCancelBtn').addEventListener('click', closeModals);
        $('confirmOkBtn').addEventListener('click', () => {
          const cb = pendingConfirm;
          closeModals();
          if (typeof cb === 'function') cb();
        });

        window.addEventListener('resize', () => {
          if (activeTab === 'stats') {
            const m = computeMetrics();
            renderDoughnut(m);
            renderBarChart(m);
          }
        });
      }

      window.onload = function () {
        try {
          bindEvents();
          bindChartTooltips();
          renderAll();
          initCarousel();
          init3DTilt();
          init3DCoin();
        } catch (err) {
          console.error('Chillarx init error:', err);
        }
      };
    })();
  </script>
</body>
</html>
