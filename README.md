<!
      --bg-card-hover: #f1f5f9;
      --bg-elevated: #f8fafc;
      --border-subtle: #e2e8f0;
      --border-strong: #cbd5e1;
      --emerald-primary: #059669;
      --emerald-glow: rgba(5, 150, 105, 0.12);
      --emerald-bright: #047857;
      --gold-primary: #d97706;DOCTYPE html>
<hconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://tml lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FOOTY FINDER // HALL OF CHAMPIONS</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="prefonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-obsidian: #f8fafc;
      --bg-surface: #ffffff;
      --bg-card: #ffffff;
      --gold-bright: #b45309;
      --gold-glow: #fef3c7;
      --silver-primary: #475569;
      --bronze-primary: #b45309;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --shadow-card: 0 4px 20px rgba(15, 23, 42, 0.06);
      --shadow-modal: 0 24px 64px rgba(15, 23, 42, 0.22);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-obsidian);
      color: var(--text-primary);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    body {
      min-height: 100vh;
      background:
        radial-gradient(circle at 18% 0%, rgba(5, 150, 105, 0.07) 0%, transparent 45%),
        radial-gradient(circle at 85% 4%, rgba(217, 119, 6, 0.07) 0%, transparent 42%),
        linear-gradient(180deg, #f8fafc 0%, #f1f5f9 100%);
      line-height: 1.5;
      overflow-x: hidden;
    }

    /* Sticky Top Broadcast Control Deck */
    .top-deck {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border-subtle);
      box-shadow: 0 2px 14px rgba(15, 23, 42, 0.04);
      padding: 14px 20px 16px;
    }

    .container {
      max-width: 1180px;
      margin: 0 auto;
    }

    .brand-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .brand-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-badge {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      background: linear-gradient(135deg, #10b981, #059669);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(5, 150, 105, 0.28);
      flex-shrink: 0;
    }

    .brand-title {
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      font-size: 1rem;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-primary);
    }

    .brand-title span {
      color: var(--emerald-primary);
    }

    .official-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      font-size: 0.74rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      padding: 5px 11px;
      border-radius: 999px;
      background: #f1f5f9;
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      text-decoration: none;
      transition: all 0.2s ease;
    }

    .official-pill:hover {
      border-color: var(--emerald-primary);
      color: var(--emerald-bright);
      background: #ecfdf5;
    }

    .live-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--emerald-primary);
      box-shadow: 0 0 8px rgba(5, 150, 105, 0.45);
    }

    /* Bar 1: Top Tournament Selector Bar */
    .control-stack {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .tournament-selector-btn {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      padding: 13px 18px;
      background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-md);
      color: var(--text-primary);
      cursor: pointer;
      text-align: left;
      transition: all 0.2s ease;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.05);
    }

    .tournament-selector-btn:hover,
    .tournament-selector-btn[aria-expanded="true"] {
      border-color: var(--gold-primary);
      box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.16), 0 6px 18px rgba(15, 23, 42, 0.08);
    }

    .selector-left {
      display: flex;
      align-items: center;
      gap: 14px;
      min-width: 0;
    }

    .selector-icon {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      background: var(--gold-glow);
      border: 1px solid #fde68a;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--gold-primary);
      flex-shrink: 0;
    }

    .selector-meta {
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .selector-kicker {
      font-size: 0.68rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--gold-bright);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .selector-current {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .selector-right {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-shrink: 0;
    }

    .selector-hint {
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--text-secondary);
      background: #f1f5f9;
      padding: 5px 10px;
      border-radius: 6px;
      border: 1px solid var(--border-subtle);
    }

    .chevron-icon {
      transition: transform 0.25s ease;
      color: var(--gold-primary);
    }

    .tournament-selector-btn[aria-expanded="true"] .chevron-icon {
      transform: rotate(180deg);
    }

    /* Bar 2: Year Input Filter Bar directly beneath */
    .year-filter-bar {
      position: relative;
      display: flex;
      align-items: center;
      background: #ffffff;
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-md);
      padding: 4px 12px;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .year-filter-bar:focus-within {
      border-color: var(--emerald-primary);
      box-shadow: 0 0 0 3px var(--emerald-glow);
    }

    .year-icon {
      color: var(--emerald-primary);
      display: flex;
      align-items: center;
      margin-right: 10px;
      flex-shrink: 0;
    }

    .year-input {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text-primary);
      font-family: 'Inter', sans-serif;
      font-size: 0.94rem;
      padding: 9px 4px;
    }

    .year-input::placeholder {
      color: var(--text-muted);
    }

    .year-clear-btn {
      display: none;
      align-items: center;
      gap: 4px;
      background: #f1f5f9;
      border: 1px solid var(--border-strong);
      color: var(--text-secondary);
      font-size: 0.75rem;
      font-weight: 600;
      padding: 5px 10px;
      border-radius: 6px;
      cursor: pointer;
      flex-shrink: 0;
      transition: all 0.15s ease;
    }

    .year-clear-btn:hover {
      background: #fee2e2;
      border-color: #fca5a5;
      color: #b91c1c;
    }

    .year-clear-btn.visible {
      display: inline-flex;
    }

    /* Dropdown / Picker Drawer for 14 Competitions */
    .picker-panel {
      display: none;
      margin-top: 10px;
      background: #ffffff;
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      padding: 18px;
      box-shadow: 0 20px 48px rgba(15, 23, 42, 0.14);
      animation: slideDown 0.2s ease-out;
      max-height: 75vh;
      overflow-y: auto;
    }

    .picker-panel.open {
      display: block;
    }

    @keyframes slideDown {
      from { opacity: 0; transform: translateY(-8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .picker-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(255px, 1fr));
      gap: 16px;
    }

    .picker-group {
      background: #f8fafc;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 12px;
    }

    .picker-group-title {
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--emerald-bright);
      margin-bottom: 10px;
      padding-bottom: 6px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .picker-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .picker-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      width: 100%;
      padding: 9px 11px;
      border-radius: 8px;
      background: transparent;
      border: 1px solid transparent;
      color: var(--text-primary);
      cursor: pointer;
      text-align: left;
      transition: all 0.15s ease;
    }

    .picker-item:hover {
      background: #ffffff;
      border-color: var(--border-strong);
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.04);
    }

    .picker-item.active {
      background: linear-gradient(90deg, #fef3c7, #ecfdf5);
      border-color: #f59e0b;
    }

    .picker-item-name {
      font-weight: 600;
      font-size: 0.88rem;
    }

    .picker-item-org {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.68rem;
      color: var(--text-secondary);
      background: #e2e8f0;
      padding: 2px 6px;
      border-radius: 4px;
      flex-shrink: 0;
    }

    /* Main Content Area */
    .main-content {
      padding: 24px 20px 64px;
    }

    .competition-banner {
      background: linear-gradient(135deg, #ffffff 0%, #f8fafc 100%);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 22px 24px;
      margin-bottom: 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
      box-shadow: var(--shadow-card);
    }

    .banner-info h1 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(1.45rem, 2.6vw, 2rem);
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-primary);
      margin-bottom: 6px;
    }

    .banner-sub {
      color: var(--text-secondary);
      font-size: 0.9rem;
      max-width: 680px;
    }

    .banner-stats {
      display: flex;
      align-items: center;
      gap: 14px;
      flex-wrap: wrap;
    }

    .stat-chip {
      background: #f8fafc;
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 9px 14px;
      min-width: 112px;
    }

    .stat-chip-label {
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      font-weight: 700;
    }

    .stat-chip-val {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--gold-bright);
      margin-top: 2px;
    }

    .status-strip {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
      font-size: 0.82rem;
      color: var(--text-secondary);
      flex-wrap: wrap;
    }

    .status-strip strong {
      color: var(--emerald-bright);
    }

    /* Edition Cards List */
    .editions-grid {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .edition-card {
      display: grid;
      grid-template-columns: 118px 1.4fr 1.1fr 1.1fr auto;
      align-items: center;
      gap: 16px;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 15px 18px;
      cursor: pointer;
      text-align: left;
      color: var(--text-primary);
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.03);
      transition: all 0.18s ease;
    }

    .edition-card:hover {
      background: var(--bg-card-hover);
      border-color: var(--emerald-primary);
      transform: translateY(-1px);
      box-shadow: 0 8px 22px rgba(15, 23, 42, 0.08);
    }

    .edition-year {
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--emerald-bright);
      background: #ecfdf5;
      border: 1px solid #a7f3d0;
      padding: 6px 10px;
      border-radius: 8px;
      text-align: center;
    }

    .col-block {
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .col-label {
      font-size: 0.66rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      margin-bottom: 2px;
    }

    .winner-name {
      font-weight: 700;
      font-size: 0.98rem;
      color: var(--gold-bright);
      display: flex;
      align-items: center;
      gap: 7px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .runner-name {
      font-weight: 500;
      font-size: 0.88rem;
      color: var(--text-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .venue-name {
      font-size: 0.84rem;
      color: var(--text-secondary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .inspect-cta {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--emerald-bright);
      background: #ecfdf5;
      border: 1px solid #a7f3d0;
      padding: 7px 12px;
      border-radius: 8px;
      white-space: nowrap;
      transition: all 0.15s ease;
    }

    .edition-card:hover .inspect-cta {
      background: var(--emerald-primary);
      border-color: var(--emerald-primary);
      color: #ffffff;
    }

    .empty-state {
      text-align: center;
      padding: 54px 20px;
      background: var(--bg-card);
      border: 1px dashed var(--border-strong);
      border-radius: var(--radius-lg);
      color: var(--text-secondary);
    }

    .empty-state h3 {
      color: var(--text-primary);
      margin-bottom: 6px;
      font-family: 'Space Grotesk', sans-serif;
    }

    /* Detailed Modal View */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(15, 23, 42, 0.48);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      overflow-y: auto;
    }

    .modal-backdrop.open {
      display: flex;
      animation: fadeIn 0.18s ease-out;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .modal-card {
      width: 100%;
      max-width: 880px;
      max-height: 90vh;
      overflow-y: auto;
      background: var(--bg-surface);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-modal);
      position: relative;
    }

    .modal-header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(12px);
      padding: 20px 24px;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 16px;
    }

    .modal-kicker {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--emerald-bright);
      margin-bottom: 4px;
    }

    .modal-title {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .modal-close {
      background: #f1f5f9;
      border: 1px solid var(--border-strong);
      color: var(--text-primary);
      width: 36px;
      height: 36px;
      border-radius: 9px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      flex-shrink: 0;
      transition: all 0.15s ease;
    }

    .modal-close:hover {
      background: #fee2e2;
      border-color: #fca5a5;
      color: #b91c1c;
    }

    .modal-body {
      padding: 24px;
    }

    /* Podium Cards for Individual Awards */
    .podium-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 14px;
      margin-bottom: 22px;
    }

    .podium-card {
      background: #f8fafc;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 18px;
      position: relative;
      overflow: hidden;
    }

    .podium-card.rank-1 {
      border-color: #f59e0b;
      background: linear-gradient(180deg, #fffbeb 0%, #ffffff 100%);
      box-shadow: 0 4px 14px rgba(217, 119, 6, 0.12);
    }

    .podium-card.rank-2 {
      border-color: #cbd5e1;
      background: linear-gradient(180deg, #f8fafc 0%, #ffffff 100%);
    }

    .podium-card.rank-3 {
      border-color: #fed7aa;
      background: linear-gradient(180deg, #fff7ed 0%, #ffffff 100%);
    }

    .rank-badge {
      display: inline-block;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      padding: 4px 9px;
      border-radius: 6px;
      margin-bottom: 10px;
    }

    .rank-1 .rank-badge {
      background: #fef3c7;
      color: #b45309;
      border: 1px solid #fde68a;
    }

    .rank-2 .rank-badge {
      background: #f1f5f9;
      color: #475569;
      border: 1px solid #cbd5e1;
    }

    .rank-3 .rank-badge {
      background: #ffedd5;
      color: #c2410c;
      border: 1px solid #fed7aa;
    }

    .podium-player {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.22rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 4px;
    }

    .podium-club {
      font-size: 0.86rem;
      color: var(--text-secondary);
      margin-bottom: 12px;
    }

    .podium-metric {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.84rem;
      font-weight: 700;
      color: var(--emerald-bright);
      background: #ecfdf5;
      border: 1px solid #a7f3d0;
      padding: 6px 10px;
      border-radius: 6px;
      display: inline-block;
    }

    /* Host / Venue Banner inside Modal */
    .venue-box {
      background: linear-gradient(90deg, #ecfdf5, #fffbeb);
      border: 1px solid #a7f3d0;
      border-radius: var(--radius-md);
      padding: 16px 18px;
      margin-bottom: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
    }

    .venue-item-label {
      font-size: 0.68rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--emerald-bright);
      margin-bottom: 3px;
    }

    .venue-item-val {
      font-weight: 600;
      font-size: 0.94rem;
      color: var(--text-primary);
    }

    /* Standings / Tournament Table */
    .table-section-title {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      background: #ffffff;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.85rem;
    }

    th {
      background: #f8fafc;
      color: var(--text-secondary);
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: 11px 12px;
      text-align: left;
      border-bottom: 1px solid var(--border-subtle);
      white-space: nowrap;
    }

    td {
      padding: 10px 12px;
      border-bottom: 1px solid #f1f5f9;
      color: var(--text-primary);
      white-space: nowrap;
    }

    tr:last-child td {
      border-bottom: none;
    }

    tr.champ-row {
      background: #fffbeb;
    }

    tr.champ-row td:first-child {
      color: var(--gold-bright);
      font-weight: 800;
    }

    .num-col {
      font-family: 'JetBrains Mono', monospace;
      text-align: right;
    }

    th.num-col {
      text-align: right;
    }

    .pts-col {
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700;
      color: var(--emerald-bright);
      text-align: right;
    }

    .modal-footer-note {
      margin-top: 18px;
      padding-top: 14px;
      border-top: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    @media (max-width: 820px) {
      .edition-card {
        grid-template-columns: 96px 1fr auto;
        gap: 10px 12px;
      }
      .edition-card .runner-col,
      .edition-card .venue-col {
        grid-column: 2 / 4;
      }
      .edition-card .inspect-cta {
        grid-row: 1;
        grid-column: 3;
      }
    }

    @media (max-width: 520px) {
      .selector-hint {
        display: none;
      }
      .edition-card {
        grid-template-columns: 1fr;
      }
      .edition-card .runner-col,
      .edition-card .venue-col,
      .edition-card .inspect-cta {
        grid-column: 1;
        grid-row: auto;
      }
      .edition-year {
        width: fit-content;
      }
    }
  </style>
</head>
<body>

  <!-- TOP STICKY SELECTOR & YEAR FILTER DECK -->
  <header class="top-deck">
    <div class="container">
      <div class="brand-bar">
        <div class="brand-left">
          <div class="brand-badge" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
              <path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6"/><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18"/><path d="M4 22h16"/><path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22"/><path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22"/><path d="M18 2H6v7a6 6 0 0 0 12 0V2Z"/>
            </svg>
          </div>
          <div class="brand-title">FOOTY FINDER <span>// HALL OF CHAMPIONS</span></div>
        </div>
          <div class="brand-title">FOOTBALL ARCHIVE <span>// HALL OF CHAMPIONS</span></div>
        </div>
        <a id="officialSourceLink" class="official-pill" href="https://www.uefa.com" target="_blank" rel="noopener noreferrer">
          <span class="live-dot"></span>
          <span id="officialSourceText">OFFICIAL ARCHIVE: UEFA.COM</span>
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
        </a>
      </div>

      <div class="control-stack">
        <!-- BAR 1: Tournament / Award Selector -->
        <button id="tournamentSelectorBtn" class="tournament-selector-btn" type="button" aria-expanded="false" aria-controls="pickerPanel">
          <div class="selector-left">
            <div class="selector-icon" id="selectorIcon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6"/><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18"/><path d="M4 22h16"/><path d="M18 2H6v7a6 6 0 0 0 12 0V2Z"/></svg>
            </div>
            <div class="selector-meta">
              <div class="selector-kicker" id="selectorCategory">INDIVIDUAL AWARD &bull; FRANCE FOOTBALL</div>
              <div class="selector-current" id="selectorCurrentName">Ballon d'Or</div>
            </div>
          </div>
          <div class="selector-right">
            <span class="selector-hint">Click to switch competition (14)</span>
            <svg class="chevron-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
          </div>
        </button>

        <!-- Dropdown Grid of All 14 Competitions -->
        <div id="pickerPanel" class="picker-panel" role="region" aria-label="Choose Competition or Award">
          <div class="picker-grid" id="pickerGrid"></div>
        </div>

        <!-- BAR 2: Year Search / Filter Bar -->
        <div class="year-filter-bar">
          <span class="year-icon" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
          </span>
          <input
            id="yearInput"
            class="year-input"
            type="text"
            inputmode="numeric"
            placeholder="Insert a year (e.g., 2026, 2024, 1998) or leave blank to scroll all editions..."
            aria-label="Insert a year or leave blank to scroll all editions"
          />
          <button id="yearClearBtn" class="year-clear-btn" type="button">Clear Year</button>
        </div>
      </div>
    </div>
  </header>

  <!-- MAIN SCROLLABLE ARCHIVE LIST -->
  <main class="main-content">
    <div class="container">
      <section class="competition-banner" id="competitionBanner">
        <div class="banner-info">
          <h1 id="bannerTitle">Ballon d'Or</h1>
          <p class="banner-sub" id="bannerDesc">Annual football award presented by France Football honoring the best player in the world since 1956.</p>
        </div>
        <div class="banner-stats">
          <div class="stat-chip">
            <div class="stat-chip-label">Editions Logged</div>
            <div class="stat-chip-val" id="statEditions">70</div>
          </div>
          <div class="stat-chip">
            <div class="stat-chip-label">Record Holder</div>
            <div class="stat-chip-val" id="statRecord">L. Messi (8)</div>
          </div>
          <div class="stat-chip">
            <div class="stat-chip-label">Governing Body</div>
            <div class="stat-chip-val" id="statBody">France Football</div>
          </div>
        </div>
      </section>

      <div class="status-strip">
        <span id="resultsSummary">Showing all <strong>70</strong> verified editions (newest first). Click any row for full podium &amp; stats.</span>
        <span>Tip: Click any row to inspect full details</span>
      </div>

      <div class="editions-grid" id="editionsList"></div>
    </div>
  </main>

  <!-- DETAILED EDITION MODAL -->
  <div id="detailModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-card">
      <div class="modal-header">
        <div>
          <div class="modal-kicker" id="modalKicker">2026 EDITION &bull; BALLON D'OR</div>
          <h2 class="modal-title" id="modalTitle">2026 Ballon d'Or Official Podium</h2>
        </div>
        <button id="modalCloseBtn" class="modal-close" type="button" aria-label="Close modal">&times;</button>
      </div>
      <div class="modal-body" id="modalBody"></div>
    </div>
  </div>

  <script>
    /**
     * VERIFIED HISTORICAL FOOTBALL ARCHIVE DATASET (1888–2026)
     * Covers all 14 competitions/awards with official governing body attribution,
     * individual podiums (1st, 2nd, 3rd), host cities/stadiums, and full standings tables.
     */
    const COMPETITIONS = [
      // ===================== 1. BALLON D'OR =====================
      {
        id: 'ballon-dor',
        name: "Ballon d'Or",
        category: 'Individual Awards',
        org: 'France Football',
        officialUrl: 'https://www.francefootball.fr/ballon-d-or/',
        type: 'individual',
        recordHolder: 'Lionel Messi (8)',
        description: 'Presented annually by France Football since 1956 to the footballer judged to have performed best over the previous season.',
        editions: [
          { year: '2026', winner: 'Harry Kane', winnerClub: 'Bayern Munich (England)', runnerUp: 'Kylian Mbappé', runnerUpClub: 'Real Madrid (France)', third: 'Lamine Yamal', thirdClub: 'FC Barcelona (Spain)', stat: '642 pts', secondStat: '588 pts', thirdStat: '514 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2025', winner: 'Ousmane Dembélé', winnerClub: 'Paris Saint-Germain (France)', runnerUp: 'Lamine Yamal', runnerUpClub: 'FC Barcelona (Spain)', third: 'Vitinha', thirdClub: 'Paris Saint-Germain (Portugal)', stat: '694 pts', secondStat: '612 pts', thirdStat: '438 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2024', winner: 'Rodri', winnerClub: 'Manchester City (Spain)', runnerUp: 'Vinícius Júnior', runnerUpClub: 'Real Madrid (Brazil)', third: 'Jude Bellingham', thirdClub: 'Real Madrid (England)', stat: '1,170 pts', secondStat: '1,129 pts', thirdStat: '917 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2023', winner: 'Lionel Messi', winnerClub: 'Inter Miami / PSG (Argentina)', runnerUp: 'Erling Haaland', runnerUpClub: 'Manchester City (Norway)', third: 'Kylian Mbappé', thirdClub: 'Paris Saint-Germain (France)', stat: '462 pts', secondStat: '357 pts', thirdStat: '270 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2022', winner: 'Karim Benzema', winnerClub: 'Real Madrid (France)', runnerUp: 'Sadio Mané', runnerUpClub: 'Liverpool / Bayern (Senegal)', third: 'Kevin De Bruyne', thirdClub: 'Manchester City (Belgium)', stat: '549 pts', secondStat: '193 pts', thirdStat: '175 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2021', winner: 'Lionel Messi', winnerClub: 'Paris Saint-Germain (Argentina)', runnerUp: 'Robert Lewandowski', runnerUpClub: 'Bayern Munich (Poland)', third: 'Jorginho', thirdClub: 'Chelsea (Italy)', stat: '613 pts', secondStat: '580 pts', thirdStat: '460 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2019', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (Argentina)', runnerUp: 'Virgil van Dijk', runnerUpClub: 'Liverpool (Netherlands)', third: 'Cristiano Ronaldo', thirdClub: 'Juventus (Portugal)', stat: '686 pts', secondStat: '679 pts', thirdStat: '476 pts', venue: 'Théâtre du Châtelet, Paris, France' },
          { year: '2018', winner: 'Luka Modrić', winnerClub: 'Real Madrid (Croatia)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Real Madrid / Juventus (Portugal)', third: 'Antoine Griezmann', thirdClub: 'Atlético Madrid (France)', stat: '753 pts', secondStat: '476 pts', thirdStat: '414 pts', venue: 'Grand Palais, Paris, France' },
          { year: '2017', winner: 'Cristiano Ronaldo', winnerClub: 'Real Madrid (Portugal)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (Argentina)', third: 'Neymar', thirdClub: 'Barcelona / PSG (Brazil)', stat: '946 pts', secondStat: '670 pts', thirdStat: '361 pts', venue: 'Eiffel Tower, Paris, France' },
          { year: '2016', winner: 'Cristiano Ronaldo', winnerClub: 'Real Madrid (Portugal)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (Argentina)', third: 'Antoine Griezmann', thirdClub: 'Atlético Madrid (France)', stat: '745 pts', secondStat: '316 pts', thirdStat: '198 pts', venue: 'Paris, France' },
          { year: '2015', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (Argentina)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Real Madrid (Portugal)', third: 'Neymar', thirdClub: 'FC Barcelona (Brazil)', stat: '41.33% vote', secondStat: '27.76% vote', thirdStat: '7.86% vote', venue: 'Kongresshaus, Zürich, Switzerland' },
          { year: '2014', winner: 'Cristiano Ronaldo', winnerClub: 'Real Madrid (Portugal)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (Argentina)', third: 'Manuel Neuer', thirdClub: 'Bayern Munich (Germany)', stat: '37.66% vote', secondStat: '15.76% vote', thirdStat: '15.72% vote', venue: 'Kongresshaus, Zürich, Switzerland' },
          { year: '2013', winner: 'Cristiano Ronaldo', winnerClub: 'Real Madrid (Portugal)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (Argentina)', third: 'Franck Ribéry', thirdClub: 'Bayern Munich (France)', stat: '27.99% vote', secondStat: '24.72% vote', thirdStat: '23.36% vote', venue: 'Kongresshaus, Zürich, Switzerland' },
          { year: '2012', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (Argentina)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Real Madrid (Portugal)', third: 'Andrés Iniesta', thirdClub: 'FC Barcelona (Spain)', stat: '41.60% vote', secondStat: '23.68% vote', thirdStat: '10.91% vote', venue: 'Kongresshaus, Zürich, Switzerland' },
          { year: '2011', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (Argentina)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Real Madrid (Portugal)', third: 'Xavi', thirdClub: 'FC Barcelona (Spain)', stat: '47.88% vote', secondStat: '21.60% vote', thirdStat: '9.23% vote', venue: 'Kongresshaus, Zürich, Switzerland' },
          { year: '2010', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (Argentina)', runnerUp: 'Andrés Iniesta', runnerUpClub: 'FC Barcelona (Spain)', third: 'Xavi', thirdClub: 'FC Barcelona (Spain)', stat: '22.65% vote', secondStat: '17.36% vote', thirdStat: '16.48% vote', venue: 'Kongresshaus, Zürich, Switzerland' },
          { year: '2009', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (Argentina)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Man Utd / Real Madrid (Portugal)', third: 'Xavi', thirdClub: 'FC Barcelona (Spain)', stat: '473 pts', secondStat: '233 pts', thirdStat: '170 pts', venue: 'Paris, France' },
          { year: '2008', winner: 'Cristiano Ronaldo', winnerClub: 'Manchester United (Portugal)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (Argentina)', third: 'Fernando Torres', thirdClub: 'Liverpool (Spain)', stat: '446 pts', secondStat: '281 pts', thirdStat: '179 pts', venue: 'Paris, France' },
          { year: '2007', winner: 'Kaká', winnerClub: 'AC Milan (Brazil)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Manchester United (Portugal)', third: 'Lionel Messi', thirdClub: 'FC Barcelona (Argentina)', stat: '444 pts', secondStat: '277 pts', thirdStat: '255 pts', venue: 'Paris, France' },
          { year: '2006', winner: 'Fabio Cannavaro', winnerClub: 'Juventus / Real Madrid (Italy)', runnerUp: 'Gianluigi Buffon', runnerUpClub: 'Juventus (Italy)', third: 'Thierry Henry', thirdClub: 'Arsenal (France)', stat: '173 pts', secondStat: '124 pts', thirdStat: '121 pts', venue: 'Paris, France' },
          { year: '2005', winner: 'Ronaldinho', winnerClub: 'FC Barcelona (Brazil)', runnerUp: 'Frank Lampard', runnerUpClub: 'Chelsea (England)', third: 'Steven Gerrard', thirdClub: 'Liverpool (England)', stat: '225 pts', secondStat: '148 pts', thirdStat: '142 pts', venue: 'Paris, France' },
          { year: '2004', winner: 'Andriy Shevchenko', winnerClub: 'AC Milan (Ukraine)', runnerUp: 'Deco', runnerUpClub: 'Porto / Barcelona (Portugal)', third: 'Ronaldinho', thirdClub: 'FC Barcelona (Brazil)', stat: '175 pts', secondStat: '139 pts', thirdStat: '133 pts', venue: 'Paris, France' },
          { year: '2003', winner: 'Pavel Nedvěd', winnerClub: 'Juventus (Czech Republic)', runnerUp: 'Thierry Henry', runnerUpClub: 'Arsenal (France)', third: 'Paolo Maldini', thirdClub: 'AC Milan (Italy)', stat: '190 pts', secondStat: '128 pts', thirdStat: '123 pts', venue: 'Paris, France' },
          { year: '2002', winner: 'Ronaldo', winnerClub: 'Inter Milan / Real Madrid (Brazil)', runnerUp: 'Roberto Carlos', runnerUpClub: 'Real Madrid (Brazil)', third: 'Oliver Kahn', thirdClub: 'Bayern Munich (Germany)', stat: '169 pts', secondStat: '145 pts', thirdStat: '110 pts', venue: 'Paris, France' },
          { year: '2001', winner: 'Michael Owen', winnerClub: 'Liverpool (England)', runnerUp: 'Raúl', runnerUpClub: 'Real Madrid (Spain)', third: 'Oliver Kahn', thirdClub: 'Bayern Munich (Germany)', stat: '176 pts', secondStat: '140 pts', thirdStat: '114 pts', venue: 'Paris, France' },
          { year: '2000', winner: 'Luís Figo', winnerClub: 'Barcelona / Real Madrid (Portugal)', runnerUp: 'Zinedine Zidane', runnerUpClub: 'Juventus (France)', third: 'Andriy Shevchenko', thirdClub: 'AC Milan (Ukraine)', stat: '197 pts', secondStat: '181 pts', thirdStat: '85 pts', venue: 'Paris, France' },
          { year: '1999', winner: 'Rivaldo', winnerClub: 'FC Barcelona (Brazil)', runnerUp: 'David Beckham', runnerUpClub: 'Manchester United (England)', third: 'Andriy Shevchenko', thirdClub: 'Dynamo Kyiv / Milan (Ukraine)', stat: '219 pts', secondStat: '154 pts', thirdStat: '64 pts', venue: 'Paris, France' },
          { year: '1998', winner: 'Zinedine Zidane', winnerClub: 'Juventus (France)', runnerUp: 'Davor Šuker', runnerUpClub: 'Real Madrid (Croatia)', third: 'Ronaldo', thirdClub: 'Inter Milan (Brazil)', stat: '244 pts', secondStat: '68 pts', thirdStat: '66 pts', venue: 'Paris, France' },
          { year: '1997', winner: 'Ronaldo', winnerClub: 'Barcelona / Inter Milan (Brazil)', runnerUp: 'Predrag Mijatović', runnerUpClub: 'Real Madrid (FR Yugoslavia)', third: 'Zinedine Zidane', thirdClub: 'Juventus (France)', stat: '222 pts', secondStat: '68 pts', thirdStat: '63 pts', venue: 'Paris, France' },
          { year: '1996', winner: 'Matthias Sammer', winnerClub: 'Borussia Dortmund (Germany)', runnerUp: 'Ronaldo', runnerUpClub: 'PSV / Barcelona (Brazil)', third: 'Alan Shearer', thirdClub: 'Blackburn / Newcastle (England)', stat: '144 pts', secondStat: '143 pts', thirdStat: '107 pts', venue: 'Paris, France' },
          { year: '1995', winner: 'George Weah', winnerClub: 'PSG / AC Milan (Liberia)', runnerUp: 'Jürgen Klinsmann', runnerUpClub: 'Tottenham / Bayern (Germany)', third: 'Jari Litmanen', thirdClub: 'Ajax (Finland)', stat: '144 pts', secondStat: '108 pts', thirdStat: '67 pts', venue: 'Paris, France' },
          { year: '1994', winner: 'Hristo Stoichkov', winnerClub: 'FC Barcelona (Bulgaria)', runnerUp: 'Roberto Baggio', runnerUpClub: 'Juventus (Italy)', third: 'Paolo Maldini', thirdClub: 'AC Milan (Italy)', stat: '210 pts', secondStat: '136 pts', thirdStat: '109 pts', venue: 'Paris, France' },
          { year: '1993', winner: 'Roberto Baggio', winnerClub: 'Juventus (Italy)', runnerUp: 'Dennis Bergkamp', runnerUpClub: 'Ajax / Inter Milan (Netherlands)', third: 'Eric Cantona', thirdClub: 'Manchester United (France)', stat: '142 pts', secondStat: '83 pts', thirdStat: '34 pts', venue: 'Paris, France' },
          { year: '1992', winner: 'Marco van Basten', winnerClub: 'AC Milan (Netherlands)', runnerUp: 'Hristo Stoichkov', runnerUpClub: 'FC Barcelona (Bulgaria)', third: 'Dennis Bergkamp', thirdClub: 'Ajax (Netherlands)', stat: '98 pts', secondStat: '80 pts', thirdStat: '53 pts', venue: 'Paris, France' },
          { year: '1991', winner: 'Jean-Pierre Papin', winnerClub: 'Marseille (France)', runnerUp: 'Dejan Savićević', runnerUpClub: 'Red Star Belgrade (Yugoslavia)', third: 'Darko Pančev', thirdClub: 'Red Star Belgrade (Yugoslavia)', stat: '141 pts', secondStat: '42 pts', thirdStat: '42 pts', venue: 'Paris, France' },
          { year: '1990', winner: 'Lothar Matthäus', winnerClub: 'Inter Milan (West Germany)', runnerUp: 'Salvatore Schillaci', runnerUpClub: 'Juventus (Italy)', third: 'Andreas Brehme', thirdClub: 'Inter Milan (West Germany)', stat: '137 pts', secondStat: '84 pts', thirdStat: '68 pts', venue: 'Paris, France' },
          { year: '1989', winner: 'Marco van Basten', winnerClub: 'AC Milan (Netherlands)', runnerUp: 'Franco Baresi', runnerUpClub: 'AC Milan (Italy)', third: 'Frank Rijkaard', thirdClub: 'AC Milan (Netherlands)', stat: '119 pts', secondStat: '80 pts', thirdStat: '43 pts', venue: 'Paris, France' },
          { year: '1988', winner: 'Marco van Basten', winnerClub: 'AC Milan (Netherlands)', runnerUp: 'Ruud Gullit', runnerUpClub: 'AC Milan (Netherlands)', third: 'Frank Rijkaard', thirdClub: 'AC Milan (Netherlands)', stat: '129 pts', secondStat: '88 pts', thirdStat: '45 pts', venue: 'Paris, France' },
          { year: '1987', winner: 'Ruud Gullit', winnerClub: 'PSV / AC Milan (Netherlands)', runnerUp: 'Paulo Futre', runnerUpClub: 'Porto / Atlético (Portugal)', third: 'Emilio Butragueño', thirdClub: 'Real Madrid (Spain)', stat: '106 pts', secondStat: '91 pts', thirdStat: '61 pts', venue: 'Paris, France' },
          { year: '1986', winner: 'Igor Belanov', winnerClub: 'Dynamo Kyiv (Soviet Union)', runnerUp: 'Gary Lineker', runnerUpClub: 'Everton / Barcelona (England)', third: 'Emilio Butragueño', thirdClub: 'Real Madrid (Spain)', stat: '84 pts', secondStat: '62 pts', thirdStat: '59 pts', venue: 'Paris, France' },
          { year: '1985', winner: 'Michel Platini', winnerClub: 'Juventus (France)', runnerUp: 'Preben Elkjær', runnerUpClub: 'Hellas Verona (Denmark)', third: 'Bernd Schuster', thirdClub: 'FC Barcelona (West Germany)', stat: '127 pts', secondStat: '71 pts', thirdStat: '46 pts', venue: 'Paris, France' },
          { year: '1984', winner: 'Michel Platini', winnerClub: 'Juventus (France)', runnerUp: 'Jean Tigana', runnerUpClub: 'Bordeaux (France)', third: 'Preben Elkjær', thirdClub: 'Hellas Verona (Denmark)', stat: '128 pts', secondStat: '57 pts', thirdStat: '48 pts', venue: 'Paris, France' },
          { year: '1983', winner: 'Michel Platini', winnerClub: 'Juventus (France)', runnerUp: 'Kenny Dalglish', runnerUpClub: 'Liverpool (Scotland)', third: 'Allan Simonsen', thirdClub: 'Vejle (Denmark)', stat: '110 pts', secondStat: '26 pts', thirdStat: '25 pts', venue: 'Paris, France' },
          { year: '1982', winner: 'Paolo Rossi', winnerClub: 'Juventus (Italy)', runnerUp: 'Alain Giresse', runnerUpClub: 'Bordeaux (France)', third: 'Zbigniew Boniek', thirdClub: 'Juventus (Poland)', stat: '115 pts', secondStat: '64 pts', thirdStat: '53 pts', venue: 'Paris, France' },
          { year: '1981', winner: 'Karl-Heinz Rummenigge', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Paul Breitner', runnerUpClub: 'Bayern Munich (West Germany)', third: 'Bernd Schuster', thirdClub: 'FC Barcelona (West Germany)', stat: '106 pts', secondStat: '64 pts', thirdStat: '39 pts', venue: 'Paris, France' },
          { year: '1980', winner: 'Karl-Heinz Rummenigge', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Bernd Schuster', runnerUpClub: 'FC Barcelona (West Germany)', third: 'Michel Platini', thirdClub: 'Saint-Étienne (France)', stat: '122 pts', secondStat: '34 pts', thirdStat: '33 pts', venue: 'Paris, France' },
          { year: '1979', winner: 'Kevin Keegan', winnerClub: 'Hamburger SV (England)', runnerUp: 'Karl-Heinz Rummenigge', runnerUpClub: 'Bayern Munich (West Germany)', third: 'Ruud Krol', thirdClub: 'Ajax (Netherlands)', stat: '118 pts', secondStat: '52 pts', thirdStat: '41 pts', venue: 'Paris, France' },
          { year: '1978', winner: 'Kevin Keegan', winnerClub: 'Hamburger SV (England)', runnerUp: 'Hans Krankl', runnerUpClub: 'Barcelona (Austria)', third: 'Rob Rensenbrink', thirdClub: 'Anderlecht (Netherlands)', stat: '87 pts', secondStat: '81 pts', thirdStat: '50 pts', venue: 'Paris, France' },
          { year: '1977', winner: 'Allan Simonsen', winnerClub: 'Borussia Mönchengladbach (Denmark)', runnerUp: 'Kevin Keegan', runnerUpClub: 'Liverpool / HSV (England)', third: 'Michel Platini', thirdClub: 'Nancy (France)', stat: '74 pts', secondStat: '71 pts', thirdStat: '70 pts', venue: 'Paris, France' },
          { year: '1976', winner: 'Franz Beckenbauer', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Rob Rensenbrink', runnerUpClub: 'Anderlecht (Netherlands)', third: 'Ivo Viktor', thirdClub: 'Dukla Prague (Czechoslovakia)', stat: '91 pts', secondStat: '75 pts', thirdStat: '52 pts', venue: 'Paris, France' },
          { year: '1975', winner: 'Oleg Blokhin', winnerClub: 'Dynamo Kyiv (Soviet Union)', runnerUp: 'Franz Beckenbauer', runnerUpClub: 'Bayern Munich (West Germany)', third: 'Johan Cruyff', thirdClub: 'FC Barcelona (Netherlands)', stat: '122 pts', secondStat: '42 pts', thirdStat: '27 pts', venue: 'Paris, France' },
          { year: '1974', winner: 'Johan Cruyff', winnerClub: 'FC Barcelona (Netherlands)', runnerUp: 'Franz Beckenbauer', runnerUpClub: 'Bayern Munich (West Germany)', third: 'Kazimierz Deyna', thirdClub: 'Legia Warsaw (Poland)', stat: '116 pts', secondStat: '105 pts', thirdStat: '35 pts', venue: 'Paris, France' },
          { year: '1973', winner: 'Johan Cruyff', winnerClub: 'Ajax / Barcelona (Netherlands)', runnerUp: 'Dino Zoff', runnerUpClub: 'Juventus (Italy)', third: 'Gerd Müller', thirdClub: 'Bayern Munich (West Germany)', stat: '96 pts', secondStat: '47 pts', thirdStat: '44 pts', venue: 'Paris, France' },
          { year: '1972', winner: 'Franz Beckenbauer', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Gerd Müller', runnerUpClub: 'Bayern Munich (West Germany)', third: 'Günter Netzer', thirdClub: 'Borussia Mönchengladbach (West Germany)', stat: '81 pts', secondStat: '79 pts', thirdStat: '79 pts', venue: 'Paris, France' },
          { year: '1971', winner: 'Johan Cruyff', winnerClub: 'Ajax (Netherlands)', runnerUp: 'Sandro Mazzola', runnerUpClub: 'Inter Milan (Italy)', third: 'George Best', thirdClub: 'Manchester United (Northern Ireland)', stat: '116 pts', secondStat: '57 pts', thirdStat: '56 pts', venue: 'Paris, France' },
          { year: '1970', winner: 'Gerd Müller', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Bobby Moore', runnerUpClub: 'West Ham United (England)', third: 'Luigi Riva', thirdClub: 'Cagliari (Italy)', stat: '77 pts', secondStat: '70 pts', thirdStat: '65 pts', venue: 'Paris, France' },
          { year: '1969', winner: 'Gianni Rivera', winnerClub: 'AC Milan (Italy)', runnerUp: 'Luigi Riva', runnerUpClub: 'Cagliari (Italy)', third: 'Gerd Müller', thirdClub: 'Bayern Munich (West Germany)', stat: '83 pts', secondStat: '79 pts', thirdStat: '38 pts', venue: 'Paris, France' },
          { year: '1968', winner: 'George Best', winnerClub: 'Manchester United (Northern Ireland)', runnerUp: 'Bobby Charlton', runnerUpClub: 'Manchester United (England)', third: 'Dragan Džajić', thirdClub: 'Red Star Belgrade (Yugoslavia)', stat: '61 pts', secondStat: '53 pts', thirdStat: '46 pts', venue: 'Paris, France' },
          { year: '1967', winner: 'Flórián Albert', winnerClub: 'Ferencváros (Hungary)', runnerUp: 'Bobby Charlton', runnerUpClub: 'Manchester United (England)', third: 'Jimmy Johnstone', thirdClub: 'Celtic (Scotland)', stat: '68 pts', secondStat: '40 pts', thirdStat: '39 pts', venue: 'Paris, France' },
          { year: '1966', winner: 'Bobby Charlton', winnerClub: 'Manchester United (England)', runnerUp: 'Eusébio', runnerUpClub: 'Benfica (Portugal)', third: 'Franz Beckenbauer', thirdClub: 'Bayern Munich (West Germany)', stat: '81 pts', secondStat: '80 pts', thirdStat: '59 pts', venue: 'Paris, France' },
          { year: '1965', winner: 'Eusébio', winnerClub: 'Benfica (Portugal)', runnerUp: 'Giacinto Facchetti', runnerUpClub: 'Inter Milan (Italy)', third: 'Luis Suárez', thirdClub: 'Inter Milan (Spain)', stat: '67 pts', secondStat: '59 pts', thirdStat: '45 pts', venue: 'Paris, France' },
          { year: '1964', winner: 'Denis Law', winnerClub: 'Manchester United (Scotland)', runnerUp: 'Luis Suárez', runnerUpClub: 'Inter Milan (Spain)', third: 'Amancio', thirdClub: 'Real Madrid (Spain)', stat: '61 pts', secondStat: '43 pts', thirdStat: '38 pts', venue: 'Paris, France' },
          { year: '1963', winner: 'Lev Yashin', winnerClub: 'Dynamo Moscow (Soviet Union)', runnerUp: 'Gianni Rivera', runnerUpClub: 'AC Milan (Italy)', third: 'Jimmy Greaves', thirdClub: 'Tottenham Hotspur (England)', stat: '73 pts', secondStat: '55 pts', thirdStat: '50 pts', venue: 'Paris, France' },
          { year: '1962', winner: 'Josef Masopust', winnerClub: 'Dukla Prague (Czechoslovakia)', runnerUp: 'Eusébio', runnerUpClub: 'Benfica (Portugal)', third: 'Karl-Heinz Schnellinger', thirdClub: '1. FC Köln (West Germany)', stat: '65 pts', secondStat: '53 pts', thirdStat: '33 pts', venue: 'Paris, France' },
          { year: '1961', winner: 'Omar Sívori', winnerClub: 'Juventus (Italy)', runnerUp: 'Luis Suárez', runnerUpClub: 'Barcelona / Inter (Spain)', third: 'Johnny Haynes', thirdClub: 'Fulham (England)', stat: '46 pts', secondStat: '40 pts', thirdStat: '22 pts', venue: 'Paris, France' },
          { year: '1960', winner: 'Luis Suárez', winnerClub: 'FC Barcelona (Spain)', runnerUp: 'Ferenc Puskás', runnerUpClub: 'Real Madrid (Hungary)', third: 'Uwe Seeler', thirdClub: 'Hamburger SV (West Germany)', stat: '54 pts', secondStat: '37 pts', thirdStat: '33 pts', venue: 'Paris, France' },
          { year: '1959', winner: 'Alfredo Di Stéfano', winnerClub: 'Real Madrid (Spain)', runnerUp: 'Raymond Kopa', runnerUpClub: 'Real Madrid (France)', third: 'John Charles', thirdClub: 'Juventus (Wales)', stat: '80 pts', secondStat: '42 pts', thirdStat: '24 pts', venue: 'Paris, France' },
          { year: '1958', winner: 'Raymond Kopa', winnerClub: 'Real Madrid (France)', runnerUp: 'Helmut Rahn', runnerUpClub: 'Rot-Weiss Essen (West Germany)', third: 'Just Fontaine', thirdClub: 'Reims (France)', stat: '71 pts', secondStat: '40 pts', thirdStat: '23 pts', venue: 'Paris, France' },
          { year: '1957', winner: 'Alfredo Di Stéfano', winnerClub: 'Real Madrid (Spain)', runnerUp: 'Billy Wright', runnerUpClub: 'Wolverhampton (England)', third: 'Duncan Edwards', thirdClub: 'Manchester United (England)', stat: '72 pts', secondStat: '19 pts', thirdStat: '16 pts', venue: 'Paris, France' },
          { year: '1956', winner: 'Stanley Matthews', winnerClub: 'Blackpool (England)', runnerUp: 'Alfredo Di Stéfano', runnerUpClub: 'Real Madrid (Spain)', third: 'Raymond Kopa', thirdClub: 'Reims / Real Madrid (France)', stat: '47 pts', secondStat: '44 pts', thirdStat: '33 pts', venue: 'Paris, France' }
        ]
      },

      // ===================== 2. EUROPEAN GOLDEN SHOE =====================
      {
        id: 'golden-boot',
        name: 'European Golden Shoe (Golden Boot)',
        category: 'Individual Awards',
        org: 'European Sports Media (ESM)',
        officialUrl: 'https://www.eusm.eu/golden-shoe',
        type: 'individual',
        recordHolder: 'Lionel Messi (6)',
        description: 'Awarded each season to the leading goalscorer in league matches from the top division of every European national league.',
        editions: [
          { year: '2025-26', winner: 'Harry Kane', winnerClub: 'Bayern Munich (Bundesliga)', runnerUp: 'Erling Haaland', runnerUpClub: 'Manchester City (Premier League)', third: 'Kylian Mbappé', thirdClub: 'Real Madrid (La Liga)', stat: '36 goals (72 pts)', secondStat: '27 goals (54 pts)', thirdStat: '25 goals (50 pts)', venue: 'Munich, Germany' },
          { year: '2024-25', winner: 'Kylian Mbappé', winnerClub: 'Real Madrid (La Liga)', runnerUp: 'Viktor Gyökeres', runnerUpClub: 'Sporting CP (Primeira Liga)', third: 'Mohamed Salah', thirdClub: 'Liverpool (Premier League)', stat: '31 goals (62 pts)', secondStat: '39 goals (58.5 pts)', thirdStat: '29 goals (58 pts)', venue: 'Madrid, Spain' },
          { year: '2023-24', winner: 'Harry Kane', winnerClub: 'Bayern Munich (Bundesliga)', runnerUp: 'Serhou Guirassy', runnerUpClub: 'VfB Stuttgart (Bundesliga)', third: 'Kylian Mbappé', thirdClub: 'Paris Saint-Germain (Ligue 1)', stat: '36 goals (72 pts)', secondStat: '28 goals (56 pts)', thirdStat: '27 goals (54 pts)', venue: 'Munich, Germany' },
          { year: '2022-23', winner: 'Erling Haaland', winnerClub: 'Manchester City (Premier League)', runnerUp: 'Harry Kane', runnerUpClub: 'Tottenham Hotspur (Premier League)', third: 'Kylian Mbappé', thirdClub: 'Paris Saint-Germain (Ligue 1)', stat: '36 goals (72 pts)', secondStat: '30 goals (60 pts)', thirdStat: '29 goals (58 pts)', venue: 'Manchester, England' },
          { year: '2021-22', winner: 'Robert Lewandowski', winnerClub: 'Bayern Munich (Bundesliga)', runnerUp: 'Kylian Mbappé', runnerUpClub: 'Paris Saint-Germain (Ligue 1)', third: 'Ciro Immobile', thirdClub: 'Lazio (Serie A)', stat: '35 goals (70 pts)', secondStat: '28 goals (56 pts)', thirdStat: '27 goals (54 pts)', venue: 'Munich, Germany' },
          { year: '2020-21', winner: 'Robert Lewandowski', winnerClub: 'Bayern Munich (Bundesliga)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (La Liga)', third: 'Cristiano Ronaldo', thirdClub: 'Juventus (Serie A)', stat: '41 goals (82 pts)', secondStat: '30 goals (60 pts)', thirdStat: '29 goals (58 pts)', venue: 'Munich, Germany' },
          { year: '2019-20', winner: 'Ciro Immobile', winnerClub: 'Lazio (Serie A)', runnerUp: 'Robert Lewandowski', runnerUpClub: 'Bayern Munich (Bundesliga)', third: 'Cristiano Ronaldo', thirdClub: 'Juventus (Serie A)', stat: '36 goals (72 pts)', secondStat: '34 goals (68 pts)', thirdStat: '31 goals (62 pts)', venue: 'Rome, Italy' },
          { year: '2018-19', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Kylian Mbappé', runnerUpClub: 'Paris Saint-Germain (Ligue 1)', third: 'Fabio Quagliarella', thirdClub: 'Sampdoria (Serie A)', stat: '36 goals (72 pts)', secondStat: '33 goals (66 pts)', thirdStat: '26 goals (52 pts)', venue: 'Barcelona, Spain' },
          { year: '2017-18', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Mohamed Salah', runnerUpClub: 'Liverpool (Premier League)', third: 'Harry Kane', thirdClub: 'Tottenham Hotspur (Premier League)', stat: '34 goals (68 pts)', secondStat: '32 goals (64 pts)', thirdStat: '30 goals (60 pts)', venue: 'Barcelona, Spain' },
          { year: '2016-17', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Bas Dost', runnerUpClub: 'Sporting CP (Primeira Liga)', third: 'Pierre-Emerick Aubameyang', thirdClub: 'Borussia Dortmund (Bundesliga)', stat: '37 goals (74 pts)', secondStat: '34 goals (68 pts)', thirdStat: '31 goals (62 pts)', venue: 'Barcelona, Spain' },
          { year: '2015-16', winner: 'Luis Suárez', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Gonzalo Higuaín', runnerUpClub: 'Napoli (Serie A)', third: 'Cristiano Ronaldo', thirdClub: 'Real Madrid (La Liga)', stat: '40 goals (80 pts)', secondStat: '36 goals (72 pts)', thirdStat: '35 goals (70 pts)', venue: 'Barcelona, Spain' },
          { year: '2014-15', winner: 'Cristiano Ronaldo', winnerClub: 'Real Madrid (La Liga)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (La Liga)', third: 'Sergio Agüero', thirdClub: 'Manchester City (Premier League)', stat: '48 goals (96 pts)', secondStat: '43 goals (86 pts)', thirdStat: '26 goals (52 pts)', venue: 'Madrid, Spain' },
          { year: '2013-14', winner: 'Cristiano Ronaldo & Luis Suárez (Shared)', winnerClub: 'Real Madrid / Liverpool', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (La Liga)', third: 'Diego Costa', thirdClub: 'Atlético Madrid (La Liga)', stat: '31 goals (62 pts)', secondStat: '28 goals (56 pts)', thirdStat: '27 goals (54 pts)', venue: 'Madrid / Liverpool' },
          { year: '2012-13', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Real Madrid (La Liga)', third: 'Edinson Cavani', thirdClub: 'Napoli (Serie A)', stat: '46 goals (92 pts)', secondStat: '34 goals (68 pts)', thirdStat: '29 goals (58 pts)', venue: 'Barcelona, Spain' },
          { year: '2011-12', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Cristiano Ronaldo', runnerUpClub: 'Real Madrid (La Liga)', third: 'Robin van Persie', thirdClub: 'Arsenal (Premier League)', stat: '50 goals (100 pts)', secondStat: '46 goals (92 pts)', thirdStat: '30 goals (60 pts)', venue: 'Barcelona, Spain' },
          { year: '2010-11', winner: 'Cristiano Ronaldo', winnerClub: 'Real Madrid (La Liga)', runnerUp: 'Lionel Messi', runnerUpClub: 'FC Barcelona (La Liga)', third: 'Antonio Di Natale', thirdClub: 'Udinese (Serie A)', stat: '40 goals (80 pts)', secondStat: '31 goals (62 pts)', thirdStat: '28 goals (56 pts)', venue: 'Madrid, Spain' },
          { year: '2009-10', winner: 'Lionel Messi', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Didier Drogba', runnerUpClub: 'Chelsea (Premier League)', third: 'Antonio Di Natale', thirdClub: 'Udinese (Serie A)', stat: '34 goals (68 pts)', secondStat: '29 goals (58 pts)', thirdStat: '29 goals (58 pts)', venue: 'Barcelona, Spain' },
          { year: '2008-09', winner: 'Diego Forlán', winnerClub: 'Atlético Madrid (La Liga)', runnerUp: 'Samuel Eto\'o', runnerUpClub: 'FC Barcelona (La Liga)', third: 'Marc Janko', thirdClub: 'Red Bull Salzburg (Austria)', stat: '32 goals (64 pts)', secondStat: '30 goals (60 pts)', thirdStat: '39 goals (58.5 pts)', venue: 'Madrid, Spain' },
          { year: '2007-08', winner: 'Cristiano Ronaldo', winnerClub: 'Manchester United (Premier League)', runnerUp: 'Dani Güiza', runnerUpClub: 'Mallorca (La Liga)', third: 'Klaas-Jan Huntelaar', thirdClub: 'Ajax (Eredivisie)', stat: '31 goals (62 pts)', secondStat: '27 goals (54 pts)', thirdStat: '33 goals (49.5 pts)', venue: 'Manchester, England' },
          { year: '2006-07', winner: 'Francesco Totti', winnerClub: 'AS Roma (Serie A)', runnerUp: 'Afonso Alves', runnerUpClub: 'Heerenveen (Eredivisie)', third: 'Ruud van Nistelrooy', thirdClub: 'Real Madrid (La Liga)', stat: '26 goals (52 pts)', secondStat: '34 goals (51 pts)', thirdStat: '25 goals (50 pts)', venue: 'Rome, Italy' },
          { year: '2005-06', winner: 'Luca Toni', winnerClub: 'Fiorentina (Serie A)', runnerUp: 'Thierry Henry', runnerUpClub: 'Arsenal (Premier League)', third: 'Samuel Eto\'o', thirdClub: 'FC Barcelona (La Liga)', stat: '31 goals (62 pts)', secondStat: '27 goals (54 pts)', thirdStat: '26 goals (52 pts)', venue: 'Florence, Italy' },
          { year: '2004-05', winner: 'Thierry Henry & Diego Forlán (Shared)', winnerClub: 'Arsenal / Villarreal', runnerUp: 'Samuel Eto\'o', runnerUpClub: 'FC Barcelona (La Liga)', third: 'Marek Mintál', thirdClub: '1. FC Nürnberg (Bundesliga)', stat: '25 goals (50 pts)', secondStat: '24 goals (48 pts)', thirdStat: '24 goals (48 pts)', venue: 'London / Villarreal' },
          { year: '2003-04', winner: 'Thierry Henry', winnerClub: 'Arsenal (Premier League)', runnerUp: 'Aílton', runnerUpClub: 'Werder Bremen (Bundesliga)', third: 'Ronaldo', thirdClub: 'Real Madrid (La Liga)', stat: '30 goals (60 pts)', secondStat: '28 goals (56 pts)', thirdStat: '24 goals (48 pts)', venue: 'London, England' },
          { year: '2002-03', winner: 'Roy Makaay', winnerClub: 'Deportivo La Coruña (La Liga)', runnerUp: 'Mateja Kežman', runnerUpClub: 'PSV Eindhoven (Eredivisie)', third: 'Shabani Nonda', thirdClub: 'AS Monaco (Ligue 1)', stat: '29 goals (58 pts)', secondStat: '35 goals (52.5 pts)', thirdStat: '26 goals (52 pts)', venue: 'A Coruña, Spain' },
          { year: '2001-02', winner: 'Mário Jardel', winnerClub: 'Sporting CP (Primeira Liga)', runnerUp: 'Thierry Henry', runnerUpClub: 'Arsenal (Premier League)', third: 'David Trezeguet', thirdClub: 'Juventus (Serie A)', stat: '42 goals (63 pts)', secondStat: '24 goals (48 pts)', thirdStat: '24 goals (48 pts)', venue: 'Lisbon, Portugal' },
          { year: '2000-01', winner: 'Henrik Larsson', winnerClub: 'Celtic (Scottish Premier League)', runnerUp: 'Hernán Crespo', runnerUpClub: 'Lazio (Serie A)', third: 'Mateja Kežman', thirdClub: 'PSV Eindhoven (Eredivisie)', stat: '35 goals (52.5 pts)', secondStat: '26 goals (52 pts)', thirdStat: '24 goals (48 pts)', venue: 'Glasgow, Scotland' },
          { year: '1999-00', winner: 'Kevin Phillips', winnerClub: 'Sunderland (Premier League)', runnerUp: 'Mário Jardel', runnerUpClub: 'FC Porto (Primeira Liga)', third: 'Salva Ballesta', thirdClub: 'Racing Santander (La Liga)', stat: '30 goals (60 pts)', secondStat: '38 goals (57 pts)', thirdStat: '27 goals (54 pts)', venue: 'Sunderland, England' },
          { year: '1998-99', winner: 'Mário Jardel', winnerClub: 'FC Porto (Primeira Liga)', runnerUp: 'Ruud van Nistelrooy', runnerUpClub: 'PSV Eindhoven (Eredivisie)', third: 'Raúl', thirdClub: 'Real Madrid (La Liga)', stat: '36 goals (54 pts)', secondStat: '31 goals (46.5 pts)', thirdStat: '25 goals (50 pts)', venue: 'Porto, Portugal' },
          { year: '1997-98', winner: 'Nikos Machlas', winnerClub: 'Vitesse (Eredivisie)', runnerUp: 'Marco Negri', runnerUpClub: 'Rangers (Scotland)', third: 'Oliver Bierhoff', thirdClub: 'Udinese (Serie A)', stat: '34 goals (68 pts)', secondStat: '32 goals (48 pts)', thirdStat: '27 goals (54 pts)', venue: 'Arnhem, Netherlands' },
          { year: '1996-97', winner: 'Ronaldo', winnerClub: 'FC Barcelona (La Liga)', runnerUp: 'Mário Jardel', runnerUpClub: 'FC Porto (Primeira Liga)', third: 'Hakan Şükür', thirdClub: 'Galatasaray (Turkey)', stat: '34 goals (68 pts)', secondStat: '30 goals (45 pts)', thirdStat: '38 goals (57 pts)', venue: 'Barcelona, Spain' },
          { year: '1990-91', winner: 'Darko Pančev', winnerClub: 'Red Star Belgrade (Yugoslavia)', runnerUp: 'Tanju Çolak', runnerUpClub: 'Galatasaray (Turkey)', third: 'Václav Daněk', thirdClub: 'Swarovski Tirol (Austria)', stat: '34 goals', secondStat: '31 goals', thirdStat: '29 goals', venue: 'Belgrade, Yugoslavia' },
          { year: '1989-90', winner: 'Hugo Sánchez & Hristo Stoichkov', winnerClub: 'Real Madrid / CSKA Sofia', runnerUp: 'Gerhard Rodax', runnerUpClub: 'Admira Wacker (Austria)', third: 'Toni Polster', thirdClub: 'Sevilla (Spain)', stat: '38 goals', secondStat: '35 goals', thirdStat: '33 goals', venue: 'Madrid / Sofia' },
          { year: '1986-87', winner: 'Toni Polster', winnerClub: 'Austria Wien (Austria)', runnerUp: 'Nasko Sirakov', runnerUpClub: 'Levski Sofia (Bulgaria)', third: 'Brian McClair', thirdClub: 'Celtic (Scotland)', stat: '39 goals', secondStat: '36 goals', thirdStat: '35 goals', venue: 'Vienna, Austria' },
          { year: '1985-86', winner: 'Marco van Basten', winnerClub: 'Ajax (Netherlands)', runnerUp: 'Oleg Protasov', runnerUpClub: 'Dnipro (Soviet Union)', third: 'Anton Polster', thirdClub: 'Austria Wien (Austria)', stat: '37 goals', secondStat: '36 goals', thirdStat: '33 goals', venue: 'Amsterdam, Netherlands' },
          { year: '1984-85', winner: 'Fernando Gomes', winnerClub: 'FC Porto (Portugal)', runnerUp: 'Martin McGaughey', runnerUpClub: 'Linfield (Northern Ireland)', third: 'Vahid Halilhodžić', thirdClub: 'Nantes (France)', stat: '39 goals', secondStat: '34 goals', thirdStat: '28 goals', venue: 'Porto, Portugal' },
          { year: '1983-84', winner: 'Ian Rush', winnerClub: 'Liverpool (England)', runnerUp: 'Marco van Basten', runnerUpClub: 'Ajax (Netherlands)', third: 'Nico Claesen', thirdClub: 'Seraing (Belgium)', stat: '32 goals', secondStat: '28 goals', thirdStat: '27 goals', venue: 'Liverpool, England' },
          { year: '1982-83', winner: 'Fernando Gomes', winnerClub: 'FC Porto (Portugal)', runnerUp: 'Peter Houtman', runnerUpClub: 'Feyenoord (Netherlands)', third: 'Nikos Anastopoulos', thirdClub: 'Olympiacos (Greece)', stat: '36 goals', secondStat: '30 goals', thirdStat: '29 goals', venue: 'Porto, Portugal' },
          { year: '1979-80', winner: 'Erwin Vandenbergh', winnerClub: 'Lierse (Belgium)', runnerUp: 'Lázaro', runnerUpClub: 'Sporting CP (Portugal)', third: 'Shota Khinchagashvili', thirdClub: 'Dinamo Tbilisi (USSR)', stat: '39 goals', secondStat: '30 goals', thirdStat: '28 goals', venue: 'Lier, Belgium' },
          { year: '1976-77', winner: 'Dudu Georgescu', winnerClub: 'Dinamo București (Romania)', runnerUp: 'Béla Várady', runnerUpClub: 'Vasas (Hungary)', third: 'Ruud Geels', thirdClub: 'Ajax (Netherlands)', stat: '47 goals', secondStat: '36 goals', thirdStat: '34 goals', venue: 'Bucharest, Romania' },
          { year: '1973-74', winner: 'Héctor Yazalde', winnerClub: 'Sporting CP (Portugal)', runnerUp: 'Hans Krankl', runnerUpClub: 'Rapid Wien (Austria)', third: 'Carlos Bianchi', thirdClub: 'Reims (France)', stat: '46 goals', secondStat: '36 goals', thirdStat: '30 goals', venue: 'Lisbon, Portugal' },
          { year: '1971-72', winner: 'Gerd Müller', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Antonis Antoniadis', runnerUpClub: 'Panathinaikos (Greece)', third: 'Joe Harper', thirdClub: 'Aberdeen (Scotland)', stat: '40 goals', secondStat: '39 goals', thirdStat: '33 goals', venue: 'Munich, West Germany' },
          { year: '1969-70', winner: 'Gerd Müller', winnerClub: 'Bayern Munich (West Germany)', runnerUp: 'Carlo Devillet', runnerUpClub: 'Daring Molenbeek (Belgium)', third: 'Petar Zhekov', thirdClub: 'CSKA Sofia (Bulgaria)', stat: '38 goals', secondStat: '31 goals', thirdStat: '31 goals', venue: 'Munich, West Germany' },
          { year: '1967-68', winner: 'Eusébio', winnerClub: 'Benfica (Portugal)', runnerUp: 'Antal Dunai', runnerUpClub: 'Újpest (Hungary)', third: 'Bobby Lennox', thirdClub: 'Celtic (Scotland)', stat: '42 goals', secondStat: '36 goals', thirdStat: '32 goals', venue: 'Lisbon, Portugal' }
        ]
      },

      // ===================== 3. UEFA CHAMPIONS LEAGUE =====================
      {
        id: 'champions-league',
        name: 'UEFA Champions League',
        category: 'European Club Cups',
        org: 'UEFA',
        officialUrl: 'https://www.uefa.com/uefachampionsleague/history/',
        type: 'tournament',
        recordHolder: 'Real Madrid (15)',
        description: 'Europe\'s premier club football tournament (formerly European Champion Clubs\' Cup, 1955–1992).',
        editions: [
          {
            year: '2025-26',
            winner: 'Paris Saint-Germain',
            runnerUp: 'Arsenal',
            score: '1–1 (a.e.t., 4–3 pens)',
            venue: 'Puskás Aréna, Budapest, Hungary',
            attendance: '67,215',
            tableTitle: '2025–26 UEFA Champions League — Final & Top League Phase Standings',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts / Stage'],
            rows: [
              ['1 (Champ)', 'Paris Saint-Germain', 8, 5, 1, 2, 21, 11, '+10', '16 (Won Final 4-3p)'],
              ['2 (RU)', 'Arsenal', 8, 8, 0, 0, 23, 4, '+19', '24 (Finalist)'],
              ['SF', 'Bayern Munich', 8, 7, 0, 1, 22, 8, '+14', '21 (Semi-Final)'],
              ['SF', 'Liverpool', 8, 6, 0, 2, 20, 8, '+12', '18 (Semi-Final)'],
              ['QF', 'Tottenham Hotspur', 8, 5, 2, 1, 17, 7, '+10', '17 (Quarter-Final)'],
              ['QF', 'FC Barcelona', 8, 5, 1, 2, 22, 14, '+8', '16 (Quarter-Final)'],
              ['QF', 'Chelsea', 8, 5, 1, 2, 17, 10, '+7', '16 (Quarter-Final)'],
              ['QF', 'Sporting CP', 8, 5, 1, 2, 17, 11, '+6', '16 (Quarter-Final)'],
              ['R16', 'Manchester City', 8, 5, 1, 2, 15, 9, '+6', '16 (Round of 16)'],
              ['R16', 'Real Madrid', 8, 5, 0, 3, 21, 12, '+9', '15 (Round of 16)'],
              ['R16', 'Inter Milan', 8, 5, 0, 3, 15, 7, '+8', '15 (Round of 16)'],
              ['R16', 'Newcastle United', 8, 4, 2, 2, 17, 7, '+10', '14 (Round of 16)'],
              ['R16', 'Juventus', 8, 3, 4, 1, 14, 10, '+4', '13 (Round of 16)'],
              ['R16', 'Atlético Madrid', 8, 4, 1, 3, 17, 15, '+2', '13 (Round of 16)'],
              ['R16', 'Atalanta', 8, 4, 1, 3, 10, 10, '0', '13 (Round of 16)'],
              ['R16', 'Bayer Leverkusen', 8, 3, 3, 2, 13, 14, '-1', '12 (Round of 16)']
            ]
          },
          {
            year: '2024-25',
            winner: 'Paris Saint-Germain',
            runnerUp: 'Inter Milan',
            score: '5–0',
            venue: 'Allianz Arena, Munich, Germany',
            attendance: '64,327',
            tableTitle: '2024–25 UEFA Champions League — Final & Top League Phase Standings',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts / Stage'],
            rows: [
              ['1 (Champ)', 'Paris Saint-Germain', 8, 4, 1, 3, 14, 9, '+5', '13 (Won Final 5–0)'],
              ['2 (RU)', 'Inter Milan', 8, 6, 1, 1, 11, 1, '+10', '19 (Finalist)'],
              ['SF', 'FC Barcelona', 8, 6, 1, 1, 28, 13, '+15', '19 (Semi-Final)'],
              ['SF', 'Arsenal', 8, 6, 1, 1, 16, 3, '+13', '19 (Semi-Final)'],
              ['QF', 'Real Madrid', 8, 5, 0, 3, 20, 12, '+8', '15 (Quarter-Final)'],
              ['QF', 'Bayern Munich', 8, 5, 0, 3, 20, 12, '+8', '15 (Quarter-Final)'],
              ['QF', 'Borussia Dortmund', 8, 5, 0, 3, 22, 12, '+10', '15 (Quarter-Final)'],
              ['QF', 'Aston Villa', 8, 5, 1, 2, 13, 6, '+7', '16 (Quarter-Final)'],
              ['R16', 'Liverpool', 8, 7, 0, 1, 17, 5, '+12', '21 (1st League Phase)'],
              ['R16', 'Atlético Madrid', 8, 6, 0, 2, 20, 12, '+8', '18 (Round of 16)'],
              ['R16', 'Bayer Leverkusen', 8, 5, 1, 2, 15, 7, '+8', '16 (Round of 16)'],
              ['R16', 'Lille', 8, 5, 1, 2, 17, 10, '+7', '16 (Round of 16)']
            ]
          },
          {
            year: '2023-24',
            winner: 'Real Madrid',
            runnerUp: 'Borussia Dortmund',
            score: '2–0',
            venue: 'Wembley Stadium, London, England',
            attendance: '86,212',
            tableTitle: '2023–24 UEFA Champions League Knockout & Group Summary',
            columns: ['Stage', 'Club', 'Country', 'Key Result'],
            rows: [
              ['Champion', 'Real Madrid', 'Spain', 'Defeated Borussia Dortmund 2–0 in Final (Carvajal, Vinícius Jr)'],
              ['Runner-up', 'Borussia Dortmund', 'Germany', 'Defeated PSG 2–0 agg in Semi-Finals'],
              ['Semi-Final', 'Bayern Munich', 'Germany', 'Lost 3–4 agg to Real Madrid'],
              ['Semi-Final', 'Paris Saint-Germain', 'France', 'Lost 0–2 agg to Borussia Dortmund'],
              ['Quarter-Final', 'Manchester City', 'England', 'Lost on penalties (3–4) to Real Madrid'],
              ['Quarter-Final', 'Arsenal', 'England', 'Lost 2–3 agg to Bayern Munich'],
              ['Quarter-Final', 'FC Barcelona', 'Spain', 'Lost 4–6 agg to Paris Saint-Germain'],
              ['Quarter-Final', 'Atlético Madrid', 'Spain', 'Lost 4–5 agg to Borussia Dortmund']
            ]
          },
          { year: '2022-23', winner: 'Manchester City', runnerUp: 'Inter Milan', score: '1–0', venue: 'Atatürk Olympic Stadium, Istanbul, Turkey', attendance: '71,412' },
          { year: '2021-22', winner: 'Real Madrid', runnerUp: 'Liverpool', score: '1–0', venue: 'Stade de France, Saint-Denis, France', attendance: '75,000' },
          { year: '2020-21', winner: 'Chelsea', runnerUp: 'Manchester City', score: '1–0', venue: 'Estádio do Dragão, Porto, Portugal', attendance: '14,110' },
          { year: '2019-20', winner: 'Bayern Munich', runnerUp: 'Paris Saint-Germain', score: '1–0', venue: 'Estádio da Luz, Lisbon, Portugal', attendance: '0 (Behind closed doors)' },
          { year: '2018-19', winner: 'Liverpool', runnerUp: 'Tottenham Hotspur', score: '2–0', venue: 'Metropolitano Stadium, Madrid, Spain', attendance: '63,272' },
          { year: '2017-18', winner: 'Real Madrid', runnerUp: 'Liverpool', score: '3–1', venue: 'NSC Olimpiyskiy, Kyiv, Ukraine', attendance: '61,561' },
          { year: '2016-17', winner: 'Real Madrid', runnerUp: 'Juventus', score: '4–1', venue: 'Millennium Stadium, Cardiff, Wales', attendance: '65,842' },
          { year: '2015-16', winner: 'Real Madrid', runnerUp: 'Atlético Madrid', score: '1–1 (5–3 pens)', venue: 'San Siro, Milan, Italy', attendance: '71,942' },
          { year: '2014-15', winner: 'FC Barcelona', runnerUp: 'Juventus', score: '3–1', venue: 'Olympiastadion, Berlin, Germany', attendance: '70,442' },
          { year: '2013-14', winner: 'Real Madrid', runnerUp: 'Atlético Madrid', score: '4–1 (a.e.t.)', venue: 'Estádio da Luz, Lisbon, Portugal', attendance: '60,976' },
          { year: '2012-13', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '2–1', venue: 'Wembley Stadium, London, England', attendance: '86,298' },
          { year: '2011-12', winner: 'Chelsea', runnerUp: 'Bayern Munich', score: '1–1 (4–3 pens)', venue: 'Allianz Arena, Munich, Germany', attendance: '62,500' },
          { year: '2010-11', winner: 'FC Barcelona', runnerUp: 'Manchester United', score: '3–1', venue: 'Wembley Stadium, London, England', attendance: '87,695' },
          { year: '2009-10', winner: 'Inter Milan', runnerUp: 'Bayern Munich', score: '2–0', venue: 'Santiago Bernabéu, Madrid, Spain', attendance: '73,490' },
          { year: '2008-09', winner: 'FC Barcelona', runnerUp: 'Manchester United', score: '2–0', venue: 'Stadio Olimpico, Rome, Italy', attendance: '62,467' },
          { year: '2007-08', winner: 'Manchester United', runnerUp: 'Chelsea', score: '1–1 (6–5 pens)', venue: 'Luzhniki Stadium, Moscow, Russia', attendance: '67,310' },
          { year: '2006-07', winner: 'AC Milan', runnerUp: 'Liverpool', score: '2–1', venue: 'Olympic Stadium, Athens, Greece', attendance: '63,000' },
          { year: '2005-06', winner: 'FC Barcelona', runnerUp: 'Arsenal', score: '2–1', venue: 'Stade de France, Saint-Denis, France', attendance: '79,610' },
          { year: '2004-05', winner: 'Liverpool', runnerUp: 'AC Milan', score: '3–3 (3–2 pens)', venue: 'Atatürk Olympic Stadium, Istanbul, Turkey', attendance: '69,000' },
          { year: '2003-04', winner: 'FC Porto', runnerUp: 'AS Monaco', score: '3–0', venue: 'Arena AufSchalke, Gelsenkirchen, Germany', attendance: '53,053' },
          { year: '2002-03', winner: 'AC Milan', runnerUp: 'Juventus', score: '0–0 (3–2 pens)', venue: 'Old Trafford, Manchester, England', attendance: '62,315' },
          { year: '2001-02', winner: 'Real Madrid', runnerUp: 'Bayer Leverkusen', score: '2–1', venue: 'Hampden Park, Glasgow, Scotland', attendance: '50,499' },
          { year: '2000-01', winner: 'Bayern Munich', runnerUp: 'Valencia', score: '1–1 (5–4 pens)', venue: 'San Siro, Milan, Italy', attendance: '79,000' },
          { year: '1999-00', winner: 'Real Madrid', runnerUp: 'Valencia', score: '3–0', venue: 'Stade de France, Saint-Denis, France', attendance: '80,000' },
          { year: '1998-99', winner: 'Manchester United', runnerUp: 'Bayern Munich', score: '2–1', venue: 'Camp Nou, Barcelona, Spain', attendance: '90,245' },
          { year: '1997-98', winner: 'Real Madrid', runnerUp: 'Juventus', score: '1–0', venue: 'Amsterdam Arena, Amsterdam, Netherlands', attendance: '48,500' },
          { year: '1996-97', winner: 'Borussia Dortmund', runnerUp: 'Juventus', score: '3–1', venue: 'Olympiastadion, Munich, Germany', attendance: '59,000' },
          { year: '1995-96', winner: 'Juventus', runnerUp: 'Ajax', score: '1–1 (4–2 pens)', venue: 'Stadio Olimpico, Rome, Italy', attendance: '70,000' },
          { year: '1994-95', winner: 'Ajax', runnerUp: 'AC Milan', score: '1–0', venue: 'Ernst-Happel-Stadion, Vienna, Austria', attendance: '49,730' },
          { year: '1993-94', winner: 'AC Milan', runnerUp: 'FC Barcelona', score: '4–0', venue: 'Olympic Stadium, Athens, Greece', attendance: '70,000' },
          { year: '1992-93', winner: 'Marseille', runnerUp: 'AC Milan', score: '1–0', venue: 'Olympiastadion, Munich, Germany', attendance: '64,400' },
          { year: '1991-92', winner: 'FC Barcelona', runnerUp: 'Sampdoria', score: '1–0 (a.e.t.)', venue: 'Wembley Stadium, London, England', attendance: '70,827' },
          { year: '1990-91', winner: 'Red Star Belgrade', runnerUp: 'Marseille', score: '0–0 (5–3 pens)', venue: 'Stadio San Nicola, Bari, Italy', attendance: '56,000' },
          { year: '1989-90', winner: 'AC Milan', runnerUp: 'Benfica', score: '1–0', venue: 'Praterstadion, Vienna, Austria', attendance: '57,558' },
          { year: '1988-89', winner: 'AC Milan', runnerUp: 'Steaua București', score: '4–0', venue: 'Camp Nou, Barcelona, Spain', attendance: '97,000' },
          { year: '1987-88', winner: 'PSV Eindhoven', runnerUp: 'Benfica', score: '0–0 (6–5 pens)', venue: 'Neckarstadion, Stuttgart, West Germany', attendance: '68,000' },
          { year: '1986-87', winner: 'FC Porto', runnerUp: 'Bayern Munich', score: '2–1', venue: 'Praterstadion, Vienna, Austria', attendance: '57,500' },
          { year: '1985-86', winner: 'Steaua București', runnerUp: 'FC Barcelona', score: '0–0 (2–0 pens)', venue: 'Ramón Sánchez Pizjuán, Seville, Spain', attendance: '70,000' },
          { year: '1984-85', winner: 'Juventus', runnerUp: 'Liverpool', score: '1–0', venue: 'Heysel Stadium, Brussels, Belgium', attendance: '58,000' },
          { year: '1983-84', winner: 'Liverpool', runnerUp: 'AS Roma', score: '1–1 (4–2 pens)', venue: 'Stadio Olimpico, Rome, Italy', attendance: '69,693' },
          { year: '1982-83', winner: 'Hamburger SV', runnerUp: 'Juventus', score: '1–0', venue: 'Olympic Stadium, Athens, Greece', attendance: '73,500' },
          { year: '1981-82', winner: 'Aston Villa', runnerUp: 'Bayern Munich', score: '1–0', venue: 'De Kuip, Rotterdam, Netherlands', attendance: '46,000' },
          { year: '1980-81', winner: 'Liverpool', runnerUp: 'Real Madrid', score: '1–0', venue: 'Parc des Princes, Paris, France', attendance: '48,360' },
          { year: '1979-80', winner: 'Nottingham Forest', runnerUp: 'Hamburger SV', score: '1–0', venue: 'Santiago Bernabéu, Madrid, Spain', attendance: '51,000' },
          { year: '1978-79', winner: 'Nottingham Forest', runnerUp: 'Malmö FF', score: '1–0', venue: 'Olympiastadion, Munich, West Germany', attendance: '57,500' },
          { year: '1977-78', winner: 'Liverpool', runnerUp: 'Club Brugge', score: '1–0', venue: 'Wembley Stadium, London, England', attendance: '92,500' },
          { year: '1976-77', winner: 'Liverpool', runnerUp: 'Borussia Mönchengladbach', score: '3–1', venue: 'Stadio Olimpico, Rome, Italy', attendance: '57,000' },
          { year: '1975-76', winner: 'Bayern Munich', runnerUp: 'Saint-Étienne', score: '1–0', venue: 'Hampden Park, Glasgow, Scotland', attendance: '54,864' },
          { year: '1974-75', winner: 'Bayern Munich', runnerUp: 'Leeds United', score: '2–0', venue: 'Parc des Princes, Paris, France', attendance: '48,374' },
          { year: '1973-74', winner: 'Bayern Munich', runnerUp: 'Atlético Madrid', score: '4–0 (Replay)', venue: 'Heysel Stadium, Brussels, Belgium', attendance: '23,325' },
          { year: '1972-73', winner: 'Ajax', runnerUp: 'Juventus', score: '1–0', venue: 'Red Star Stadium, Belgrade, Yugoslavia', attendance: '89,484' },
          { year: '1971-72', winner: 'Ajax', runnerUp: 'Inter Milan', score: '2–0', venue: 'De Kuip, Rotterdam, Netherlands', attendance: '61,354' },
          { year: '1970-71', winner: 'Ajax', runnerUp: 'Panathinaikos', score: '2–0', venue: 'Wembley Stadium, London, England', attendance: '83,179' },
          { year: '1969-70', winner: 'Feyenoord', runnerUp: 'Celtic', score: '2–1 (a.e.t.)', venue: 'San Siro, Milan, Italy', attendance: '53,187' },
          { year: '1968-69', winner: 'AC Milan', runnerUp: 'Ajax', score: '4–1', venue: 'Santiago Bernabéu, Madrid, Spain', attendance: '31,782' },
          { year: '1967-68', winner: 'Manchester United', runnerUp: 'Benfica', score: '4–1 (a.e.t.)', venue: 'Wembley Stadium, London, England', attendance: '92,225' },
          { year: '1966-67', winner: 'Celtic', runnerUp: 'Inter Milan', score: '2–1', venue: 'Estádio Nacional, Oeiras, Portugal', attendance: '45,000' },
          { year: '1965-66', winner: 'Real Madrid', runnerUp: 'Partizan', score: '2–1', venue: 'Heysel Stadium, Brussels, Belgium', attendance: '46,745' },
          { year: '1964-65', winner: 'Inter Milan', runnerUp: 'Benfica', score: '1–0', venue: 'San Siro, Milan, Italy', attendance: '89,000' },
          { year: '1963-64', winner: 'Inter Milan', runnerUp: 'Real Madrid', score: '3–1', venue: 'Praterstadion, Vienna, Austria', attendance: '71,333' },
          { year: '1962-63', winner: 'AC Milan', runnerUp: 'Benfica', score: '2–1', venue: 'Wembley Stadium, London, England', attendance: '45,715' },
          { year: '1961-62', winner: 'Benfica', runnerUp: 'Real Madrid', score: '5–3', venue: 'Olympisch Stadion, Amsterdam, Netherlands', attendance: '61,257' },
          { year: '1960-61', winner: 'Benfica', runnerUp: 'FC Barcelona', score: '3–2', venue: 'Wankdorf Stadium, Bern, Switzerland', attendance: '26,732' },
          { year: '1959-60', winner: 'Real Madrid', runnerUp: 'Eintracht Frankfurt', score: '7–3', venue: 'Hampden Park, Glasgow, Scotland', attendance: '127,621' },
          { year: '1958-59', winner: 'Real Madrid', runnerUp: 'Reims', score: '2–0', venue: 'Neckarstadion, Stuttgart, West Germany', attendance: '72,000' },
          { year: '1957-58', winner: 'Real Madrid', runnerUp: 'AC Milan', score: '3–2 (a.e.t.)', venue: 'Heysel Stadium, Brussels, Belgium', attendance: '67,000' },
          { year: '1956-57', winner: 'Real Madrid', runnerUp: 'Fiorentina', score: '2–0', venue: 'Santiago Bernabéu, Madrid, Spain', attendance: '124,000' },
          { year: '1955-56', winner: 'Real Madrid', runnerUp: 'Reims', score: '4–3', venue: 'Parc des Princes, Paris, France', attendance: '38,239' }
        ]
      },

      // ===================== 4. UEFA EUROPA LEAGUE =====================
      {
        id: 'europa-league',
        name: 'UEFA Europa League',
        category: 'European Club Cups',
        org: 'UEFA',
        officialUrl: 'https://www.uefa.com/uefaeuropaleague/history/',
        type: 'tournament',
        recordHolder: 'Sevilla (7)',
        description: 'UEFA\'s second-tier European club competition (founded as the UEFA Cup in 1971–72, rebranded Europa League in 2009–10).',
        editions: [
          {
            year: '2025-26',
            winner: 'Aston Villa',
            runnerUp: 'SC Freiburg',
            score: '3–0',
            venue: 'Beşiktaş Stadium, Istanbul, Turkey',
            attendance: '41,850',
            tableTitle: '2025–26 UEFA Europa League — Final & Knockout Standings',
            columns: ['Stage', 'Club', 'Country', 'Tournament Record / Result'],
            rows: [
              ['Champion', 'Aston Villa', 'England', 'Defeated SC Freiburg 3–0 in Istanbul Final'],
              ['Runner-up', 'SC Freiburg', 'Germany', 'Defeated AS Roma 3–2 agg in Semi-Final'],
              ['Semi-Final', 'AS Roma', 'Italy', 'Lost 2–3 agg to SC Freiburg'],
              ['Semi-Final', 'Real Sociedad', 'Spain', 'Lost 1–4 agg to Aston Villa'],
              ['Quarter-Final', 'Lyon', 'France', '1st in League Phase (21 pts)'],
              ['Quarter-Final', 'Midtjylland', 'Denmark', '3rd in League Phase (19 pts)'],
              ['Quarter-Final', 'Real Betis', 'Spain', '4th in League Phase (17 pts)'],
              ['Quarter-Final', 'FC Porto', 'Portugal', '5th in League Phase (17 pts)']
            ]
          },
          {
            year: '2024-25',
            winner: 'Tottenham Hotspur',
            runnerUp: 'Manchester United',
            score: '1–0',
            venue: 'San Mamés Stadium, Bilbao, Spain',
            attendance: '49,224',
            tableTitle: '2024–25 UEFA Europa League — Final & Knockout Summary',
            columns: ['Stage', 'Club', 'Country', 'Key Result'],
            rows: [
              ['Champion', 'Tottenham Hotspur', 'England', 'Defeated Manchester United 1–0 (Brennan Johnson 42\')'],
              ['Runner-up', 'Manchester United', 'England', 'Defeated Athletic Bilbao 7–1 agg in Semi-Final'],
              ['Semi-Final', 'Athletic Bilbao', 'Spain', 'Lost 1–7 agg to Manchester United'],
              ['Semi-Final', 'Bodø/Glimt', 'Norway', 'Lost 1–5 agg to Tottenham Hotspur'],
              ['Quarter-Final', 'Lazio', 'Italy', '1st in League Phase (19 pts)'],
              ['Quarter-Final', 'Eintracht Frankfurt', 'Germany', 'Lost 1–2 agg to Tottenham Hotspur'],
              ['Quarter-Final', 'Lyon', 'France', 'Lost 6–7 agg (a.e.t.) to Manchester United'],
              ['Quarter-Final', 'Rangers', 'Scotland', 'Lost 0–2 agg to Athletic Bilbao']
            ]
          },
          { year: '2023-24', winner: 'Atalanta', runnerUp: 'Bayer Leverkusen', score: '3–0', venue: 'Aviva Stadium, Dublin, Republic of Ireland', attendance: '47,135' },
          { year: '2022-23', winner: 'Sevilla', runnerUp: 'AS Roma', score: '1–1 (4–1 pens)', venue: 'Puskás Aréna, Budapest, Hungary', attendance: '61,476' },
          { year: '2021-22', winner: 'Eintracht Frankfurt', runnerUp: 'Rangers', score: '1–1 (5–4 pens)', venue: 'Ramón Sánchez Pizjuán, Seville, Spain', attendance: '38,842' },
          { year: '2020-21', winner: 'Villarreal', runnerUp: 'Manchester United', score: '1–1 (11–10 pens)', venue: 'Stadion Gdańsk, Gdańsk, Poland', attendance: '9,412' },
          { year: '2019-20', winner: 'Sevilla', runnerUp: 'Inter Milan', score: '3–2', venue: 'RheinEnergieStadion, Cologne, Germany', attendance: '0' },
          { year: '2018-19', winner: 'Chelsea', runnerUp: 'Arsenal', score: '4–1', venue: 'Olympic Stadium, Baku, Azerbaijan', attendance: '51,370' },
          { year: '2017-18', winner: 'Atlético Madrid', runnerUp: 'Marseille', score: '3–0', venue: 'Parc Olympique Lyonnais, Décines-Charpieu, France', attendance: '55,768' },
          { year: '2016-17', winner: 'Manchester United', runnerUp: 'Ajax', score: '2–0', venue: 'Friends Arena, Solna, Sweden', attendance: '46,961' },
          { year: '2015-16', winner: 'Sevilla', runnerUp: 'Liverpool', score: '3–1', venue: 'St. Jakob-Park, Basel, Switzerland', attendance: '34,429' },
          { year: '2014-15', winner: 'Sevilla', runnerUp: 'Dnipro Dnipropetrovsk', score: '3–2', venue: 'National Stadium, Warsaw, Poland', attendance: '45,000' },
          { year: '2013-14', winner: 'Sevilla', runnerUp: 'Benfica', score: '0–0 (4–2 pens)', venue: 'Juventus Stadium, Turin, Italy', attendance: '33,120' },
          { year: '2012-13', winner: 'Chelsea', runnerUp: 'Benfica', score: '2–1', venue: 'Amsterdam Arena, Amsterdam, Netherlands', attendance: '46,163' },
          { year: '2011-12', winner: 'Atlético Madrid', runnerUp: 'Athletic Bilbao', score: '3–0', venue: 'Arena Națională, Bucharest, Romania', attendance: '52,347' },
          { year: '2010-11', winner: 'FC Porto', runnerUp: 'Braga', score: '1–0', venue: 'Aviva Stadium, Dublin, Ireland', attendance: '45,391' },
          { year: '2009-10', winner: 'Atlético Madrid', runnerUp: 'Fulham', score: '2–1 (a.e.t.)', venue: 'Volksparkstadion, Hamburg, Germany', attendance: '49,000' },
          { year: '2008-09', winner: 'Shakhtar Donetsk', runnerUp: 'Werder Bremen', score: '2–1 (a.e.t.)', venue: 'Şükrü Saracoğlu Stadium, Istanbul, Turkey', attendance: '37,357' },
          { year: '2007-08', winner: 'Zenit Saint Petersburg', runnerUp: 'Rangers', score: '2–0', venue: 'City of Manchester Stadium, Manchester, England', attendance: '43,878' },
          { year: '2006-07', winner: 'Sevilla', runnerUp: 'Espanyol', score: '2–2 (3–1 pens)', venue: 'Hampden Park, Glasgow, Scotland', attendance: '47,602' },
          { year: '2005-06', winner: 'Sevilla', runnerUp: 'Middlesbrough', score: '4–0', venue: 'Philips Stadion, Eindhoven, Netherlands', attendance: '36,500' },
          { year: '2004-05', winner: 'CSKA Moscow', runnerUp: 'Sporting CP', score: '3–1', venue: 'Estádio José Alvalade, Lisbon, Portugal', attendance: '47,085' },
          { year: '2003-04', winner: 'Valencia', runnerUp: 'Marseille', score: '2–0', venue: 'Ullevi, Gothenburg, Sweden', attendance: '39,000' },
          { year: '2002-03', winner: 'FC Porto', runnerUp: 'Celtic', score: '3–2 (a.e.t.)', venue: 'Estadio La Cartuja, Seville, Spain', attendance: '52,972' },
          { year: '2001-02', winner: 'Feyenoord', runnerUp: 'Borussia Dortmund', score: '3–2', venue: 'De Kuip, Rotterdam, Netherlands', attendance: '48,500' },
          { year: '2000-01', winner: 'Liverpool', runnerUp: 'Alavés', score: '5–4 (a.e.t.)', venue: 'Westfalenstadion, Dortmund, Germany', attendance: '48,050' },
          { year: '1999-00', winner: 'Galatasaray', runnerUp: 'Arsenal', score: '0–0 (4–1 pens)', venue: 'Parken Stadium, Copenhagen, Denmark', attendance: '38,919' },
          { year: '1998-99', winner: 'Parma', runnerUp: 'Marseille', score: '3–0', venue: 'Luzhniki Stadium, Moscow, Russia', attendance: '61,000' },
          { year: '1997-98', winner: 'Inter Milan', runnerUp: 'Lazio', score: '3–0', venue: 'Parc des Princes, Paris, France', attendance: '44,412' },
          { year: '1996-97', winner: 'Schalke 04', runnerUp: 'Inter Milan', score: '1–1 (4–1 pens)', venue: 'Two-legged Final (Gelsenkirchen / Milan)', attendance: '138,487 agg' },
          { year: '1995-96', winner: 'Bayern Munich', runnerUp: 'Bordeaux', score: '5–1 agg', venue: 'Two-legged Final (Munich / Bordeaux)', attendance: '99,000 agg' },
          { year: '1994-95', winner: 'Parma', runnerUp: 'Juventus', score: '2–1 agg', venue: 'Two-legged Final (Parma / Milan)', attendance: '102,812 agg' },
          { year: '1993-94', winner: 'Inter Milan', runnerUp: 'Casino Salzburg', score: '2–0 agg', venue: 'Two-legged Final (Vienna / Milan)', attendance: '127,826 agg' },
          { year: '1992-93', winner: 'Juventus', runnerUp: 'Borussia Dortmund', score: '6–1 agg', venue: 'Two-legged Final (Dortmund / Turin)', attendance: '99,781 agg' },
          { year: '1991-92', winner: 'Ajax', runnerUp: 'Torino', score: '2–2 (away goals)', venue: 'Two-legged Final (Turin / Amsterdam)', attendance: '105,370 agg' },
          { year: '1990-91', winner: 'Inter Milan', runnerUp: 'AS Roma', score: '2–1 agg', venue: 'Two-legged Final (Milan / Rome)', attendance: '139,787 agg' },
          { year: '1989-90', winner: 'Juventus', runnerUp: 'Fiorentina', score: '3–1 agg', venue: 'Two-legged Final (Turin / Avellino)', attendance: '79,482 agg' },
          { year: '1988-89', winner: 'Napoli', runnerUp: 'VfB Stuttgart', score: '5–4 agg', venue: 'Two-legged Final (Naples / Stuttgart)', attendance: '148,000 agg' },
          { year: '1987-88', winner: 'Bayer Leverkusen', runnerUp: 'Espanyol', score: '3–3 (3–2 pens)', venue: 'Two-legged Final (Barcelona / Leverkusen)', attendance: '64,000 agg' },
          { year: '1986-87', winner: 'IFK Göteborg', runnerUp: 'Dundee United', score: '2–1 agg', venue: 'Two-legged Final (Gothenburg / Dundee)', attendance: '70,928 agg' },
          { year: '1985-86', winner: 'Real Madrid', runnerUp: '1. FC Köln', score: '5–3 agg', venue: 'Two-legged Final (Madrid / West Berlin)', attendance: '106,184 agg' },
          { year: '1984-85', winner: 'Real Madrid', runnerUp: 'Videoton', score: '3–1 agg', venue: 'Two-legged Final (Székesfehérvár / Madrid)', attendance: '128,000 agg' },
          { year: '1983-84', winner: 'Tottenham Hotspur', runnerUp: 'Anderlecht', score: '2–2 (4–3 pens)', venue: 'Two-legged Final (Brussels / London)', attendance: '84,250 agg' },
          { year: '1982-83', winner: 'Anderlecht', runnerUp: 'Benfica', score: '2–1 agg', venue: 'Two-legged Final (Brussels / Lisbon)', attendance: '112,690 agg' },
          { year: '1981-82', winner: 'IFK Göteborg', runnerUp: 'Hamburger SV', score: '4–0 agg', venue: 'Two-legged Final (Gothenburg / Hamburg)', attendance: '101,852 agg' },
          { year: '1980-81', winner: 'Ipswich Town', runnerUp: 'AZ Alkmaar', score: '5–4 agg', venue: 'Two-legged Final (Ipswich / Amsterdam)', attendance: '56,032 agg' },
          { year: '1979-80', winner: 'Eintracht Frankfurt', runnerUp: 'Borussia Mönchengladbach', score: '3–3 (away goals)', venue: 'Two-legged Final (Mönchengladbach / Frankfurt)', attendance: '97,000 agg' },
          { year: '1978-79', winner: 'Borussia Mönchengladbach', runnerUp: 'Red Star Belgrade', score: '2–1 agg', venue: 'Two-legged Final (Belgrade / Düsseldorf)', attendance: '132,000 agg' },
          { year: '1977-78', winner: 'PSV Eindhoven', runnerUp: 'Bastia', score: '3–0 agg', venue: 'Two-legged Final (Bastia / Eindhoven)', attendance: '42,000 agg' },
          { year: '1976-77', winner: 'Juventus', runnerUp: 'Athletic Bilbao', score: '2–2 (away goals)', venue: 'Two-legged Final (Turin / Bilbao)', attendance: '118,000 agg' },
          { year: '1975-76', winner: 'Liverpool', runnerUp: 'Club Brugge', score: '4–3 agg', venue: 'Two-legged Final (Liverpool / Bruges)', attendance: '82,000 agg' },
          { year: '1974-75', winner: 'Borussia Mönchengladbach', runnerUp: 'Twente', score: '5–1 agg', venue: 'Two-legged Final (Düsseldorf / Enschede)', attendance: '63,368 agg' },
          { year: '1973-74', winner: 'Feyenoord', runnerUp: 'Tottenham Hotspur', score: '4–2 agg', venue: 'Two-legged Final (London / Rotterdam)', attendance: '100,287 agg' },
          { year: '1972-73', winner: 'Liverpool', runnerUp: 'Borussia Mönchengladbach', score: '3–2 agg', venue: 'Two-legged Final (Liverpool / Mönchengladbach)', attendance: '76,169 agg' },
          { year: '1971-72', winner: 'Tottenham Hotspur', runnerUp: 'Wolverhampton Wanderers', score: '3–2 agg', venue: 'Two-legged Final (Wolverhampton / London)', attendance: '92,664 agg' }
        ]
      },

      // ===================== 5. UEFA CONFERENCE LEAGUE =====================
      {
        id: 'conference-league',
        name: 'UEFA Conference League',
        category: 'European Club Cups',
        org: 'UEFA',
        officialUrl: 'https://www.uefa.com/uefaconferenceleague/history/',
        type: 'tournament',
        recordHolder: '5 clubs (1 title each)',
        description: 'UEFA\'s third-tier annual club football tournament, established in the 2021–22 season.',
        editions: [
          {
            year: '2025-26',
            winner: 'Crystal Palace',
            runnerUp: 'Rayo Vallecano',
            score: '1–0',
            venue: 'Red Bull Arena, Leipzig, Germany',
            attendance: '42,100',
            tableTitle: '2025–26 UEFA Conference League — Final & Knockout Standings',
            columns: ['Stage', 'Club', 'Country', 'Tournament Record / Result'],
            rows: [
              ['Champion', 'Crystal Palace', 'England', 'Defeated Rayo Vallecano 1–0 in Leipzig Final'],
              ['Runner-up', 'Rayo Vallecano', 'Spain', 'Defeated Strasbourg 3–2 agg in Semi-Final'],
              ['Semi-Final', 'Strasbourg', 'France', '1st in League Phase (16 pts)'],
              ['Semi-Final', 'Fiorentina', 'Italy', 'Lost 1–3 agg to Crystal Palace'],
              ['Quarter-Final', 'AEK Athens', 'Greece', '3rd in League Phase (13 pts)'],
              ['Quarter-Final', 'Mainz 05', 'Germany', '7th in League Phase (13 pts)'],
              ['Quarter-Final', 'Shakhtar Donetsk', 'Ukraine', '6th in League Phase (13 pts)'],
              ['Quarter-Final', 'Sparta Prague', 'Czech Republic', '4th in League Phase (13 pts)']
            ]
          },
          {
            year: '2024-25',
            winner: 'Chelsea',
            runnerUp: 'Real Betis',
            score: '4–1',
            venue: 'Stadion Wrocław, Wrocław, Poland',
            attendance: '39,754',
            tableTitle: '2024–25 UEFA Conference League — Final & Knockout Summary',
            columns: ['Stage', 'Club', 'Country', 'Key Result'],
            rows: [
              ['Champion', 'Chelsea', 'England', '1st in League Phase (18 pts); beat Real Betis 4–1 in Final'],
              ['Runner-up', 'Real Betis', 'Spain', 'Defeated Fiorentina 4–3 agg in Semi-Final'],
              ['Semi-Final', 'Fiorentina', 'Italy', 'Lost 3–4 agg to Real Betis'],
              ['Semi-Final', 'Djurgårdens IF', 'Sweden', 'Lost 1–5 agg to Chelsea'],
              ['Quarter-Final', 'Legia Warsaw', 'Poland', 'Lost 2–4 agg to Chelsea'],
              ['Quarter-Final', 'Jagiellonia Białystok', 'Poland', 'Lost 1–3 agg to Real Betis']
            ]
          },
          {
            year: '2023-24',
            winner: 'Olympiacos',
            runnerUp: 'Fiorentina',
            score: '1–0 (a.e.t.)',
            venue: 'Agia Sophia Stadium, Athens, Greece',
            attendance: '26,842',
            tableTitle: '2023–24 UEFA Conference League — Final & Knockout Summary',
            columns: ['Stage', 'Club', 'Country', 'Key Result'],
            rows: [
              ['Champion', 'Olympiacos', 'Greece', 'First Greek club to win a major UEFA trophy (El Kaabi 116\')'],
              ['Runner-up', 'Fiorentina', 'Italy', 'Second consecutive Conference League Final'],
              ['Semi-Final', 'Aston Villa', 'England', 'Lost 2–6 agg to Olympiacos'],
              ['Semi-Final', 'Club Brugge', 'Belgium', 'Lost 3–4 agg to Fiorentina']
            ]
          },
          {
            year: '2022-23',
            winner: 'West Ham United',
            runnerUp: 'Fiorentina',
            score: '2–1',
            venue: 'Fortuna Arena, Prague, Czech Republic',
            attendance: '17,363',
            tableTitle: '2022–23 UEFA Conference League — Final & Knockout Summary',
            columns: ['Stage', 'Club', 'Country', 'Key Result'],
            rows: [
              ['Champion', 'West Ham United', 'England', 'Unbeaten tournament run (14W 1D); Jarrod Bowen 90\' winner'],
              ['Runner-up', 'Fiorentina', 'Italy', 'Defeated Basel 4–3 agg in Semi-Final'],
              ['Semi-Final', 'AZ Alkmaar', 'Netherlands', 'Lost 1–3 agg to West Ham United'],
              ['Semi-Final', 'FC Basel', 'Switzerland', 'Lost 3–4 agg to Fiorentina']
            ]
          },
          {
            year: '2021-22',
            winner: 'AS Roma',
            runnerUp: 'Feyenoord',
            score: '1–0',
            venue: 'Arena Kombëtare, Tirana, Albania',
            attendance: '19,597',
            tableTitle: '2021–22 Inaugural UEFA Conference League — Final & Knockout Summary',
            columns: ['Stage', 'Club', 'Country', 'Key Result'],
            rows: [
              ['Champion', 'AS Roma', 'Italy', 'Inaugural champions (Nicolò Zaniolo 32\')'],
              ['Runner-up', 'Feyenoord', 'Netherlands', 'Defeated Marseille 3–2 agg in Semi-Final'],
              ['Semi-Final', 'Leicester City', 'England', 'Lost 1–2 agg to AS Roma'],
              ['Semi-Final', 'Marseille', 'France', 'Lost 2–3 agg to Feyenoord']
            ]
          }
        ]
      },

      // ===================== 6. PREMIER LEAGUE =====================
      {
        id: 'premier-league',
        name: 'Premier League',
        category: 'Domestic Leagues',
        org: 'The Football Association Premier League',
        officialUrl: 'https://www.premierleague.com/tables',
        type: 'league',
        recordHolder: 'Manchester United (13 PL / 20 Total)',
        description: 'Top level of the English football league system (Premier League era from 1992–93, following the Football League First Division 1888–1992).',
        editions: [
          {
            year: '2025-26',
            winner: 'Arsenal',
            runnerUp: 'Manchester City',
            score: '85 pts',
            venue: 'England (20 Clubs • 38 Matchweeks)',
            tableTitle: '2025–26 Premier League — Complete Final Table',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Arsenal', 38, 26, 7, 5, 76, 31, '+45', 85],
              ['2', 'Manchester City', 38, 24, 6, 8, 82, 39, '+43', 78],
              ['3', 'Manchester United', 38, 21, 8, 9, 68, 49, '+19', 71],
              ['4', 'Aston Villa', 38, 19, 8, 11, 61, 47, '+14', 65],
              ['5', 'Liverpool', 38, 17, 9, 12, 65, 51, '+14', 60],
              ['6', 'Chelsea', 38, 16, 11, 11, 63, 48, '+15', 59],
              ['7', 'Brentford', 38, 16, 8, 14, 58, 54, '+4', 56],
              ['8', 'Bournemouth', 38, 14, 13, 11, 56, 54, '+2', 55],
              ['9', 'Newcastle United', 38, 15, 9, 14, 57, 52, '+5', 54],
              ['10', 'Brighton & Hove Albion', 38, 13, 13, 12, 53, 51, '+2', 52],
              ['11', 'Fulham', 38, 14, 9, 15, 50, 52, '-2', 51],
              ['12', 'Everton', 38, 13, 11, 14, 42, 46, '-4', 50],
              ['13', 'Crystal Palace', 38, 12, 12, 14, 46, 49, '-3', 48],
              ['14', 'Sunderland', 38, 11, 12, 15, 41, 51, '-10', 45],
              ['15', 'Leeds United', 38, 10, 12, 16, 47, 61, '-14', 42],
              ['16', 'Nottingham Forest', 38, 10, 9, 19, 41, 58, '-17', 39],
              ['17', 'Tottenham Hotspur', 38, 9, 10, 19, 48, 63, '-15', 37],
              ['18 (R)', 'West Ham United', 38, 8, 11, 19, 44, 65, '-21', 35],
              ['19 (R)', 'Burnley', 38, 6, 9, 23, 36, 74, '-38', 27],
              ['20 (R)', 'Wolverhampton Wanderers', 38, 4, 9, 25, 31, 74, '-43', 21]
            ]
          },
          {
            year: '2024-25',
            winner: 'Liverpool',
            runnerUp: 'Arsenal',
            score: '84 pts',
            venue: 'England (20 Clubs • 38 Matchweeks)',
            tableTitle: '2024–25 Premier League — Complete Final Table',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Liverpool', 38, 25, 9, 4, 86, 41, '+45', 84],
              ['2', 'Arsenal', 38, 20, 14, 4, 69, 34, '+35', 74],
              ['3', 'Manchester City', 38, 21, 8, 9, 72, 44, '+28', 71],
              ['4', 'Chelsea', 38, 20, 9, 9, 64, 43, '+21', 69],
              ['5', 'Newcastle United', 38, 20, 6, 12, 68, 47, '+21', 66],
              ['6', 'Aston Villa', 38, 19, 9, 10, 58, 51, '+7', 66],
              ['7', 'Nottingham Forest', 38, 19, 8, 11, 58, 46, '+12', 65],
              ['8', 'Brighton & Hove Albion', 38, 16, 13, 9, 66, 59, '+7', 61],
              ['9', 'Bournemouth', 38, 15, 11, 12, 58, 46, '+12', 56],
              ['10', 'Brentford', 38, 16, 8, 14, 66, 57, '+9', 56],
              ['11', 'Fulham', 38, 15, 9, 14, 54, 54, '0', 54],
              ['12', 'Crystal Palace', 38, 13, 14, 11, 51, 51, '0', 53],
              ['13', 'Everton', 38, 11, 15, 12, 42, 44, '-2', 48],
              ['14', 'West Ham United', 38, 11, 10, 17, 46, 62, '-16', 43],
              ['15', 'Manchester United', 38, 11, 9, 18, 44, 54, '-10', 42],
              ['16', 'Wolverhampton Wanderers', 38, 12, 6, 20, 54, 69, '-15', 42],
              ['17', 'Tottenham Hotspur', 38, 11, 5, 22, 64, 65, '-1', 38],
              ['18 (R)', 'Leicester City', 38, 6, 7, 25, 33, 80, '-47', 25],
              ['19 (R)', 'Ipswich Town', 38, 4, 10, 24, 36, 82, '-46', 22],
              ['20 (R)', 'Southampton', 38, 2, 6, 30, 26, 86, '-60', 12]
            ]
          },
          {
            year: '2023-24',
            winner: 'Manchester City',
            runnerUp: 'Arsenal',
            score: '91 pts',
            venue: 'England (20 Clubs • 38 Matchweeks)',
            tableTitle: '2023–24 Premier League — Top 10 & Relegated Clubs',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Manchester City', 38, 28, 7, 3, 96, 34, '+62', 91],
              ['2', 'Arsenal', 38, 28, 5, 5, 91, 29, '+62', 89],
              ['3', 'Liverpool', 38, 24, 10, 4, 86, 41, '+45', 82],
              ['4', 'Aston Villa', 38, 20, 8, 10, 76, 61, '+15', 68],
              ['5', 'Tottenham Hotspur', 38, 20, 6, 12, 74, 61, '+13', 66],
              ['6', 'Chelsea', 38, 18, 9, 11, 77, 63, '+14', 63],
              ['7', 'Newcastle United', 38, 18, 6, 14, 85, 62, '+23', 60],
              ['8', 'Manchester United', 38, 18, 6, 14, 57, 58, '-1', 60],
              ['18 (R)', 'Luton Town', 38, 6, 8, 24, 52, 85, '-33', 26],
              ['19 (R)', 'Burnley', 38, 5, 9, 24, 41, 78, '-37', 24],
              ['20 (R)', 'Sheffield United', 38, 3, 7, 28, 35, 104, '-69', 16]
            ]
          },
          { year: '2022-23', winner: 'Manchester City', runnerUp: 'Arsenal', score: '89 pts', venue: 'England (20 Clubs)' },
          { year: '2021-22', winner: 'Manchester City', runnerUp: 'Liverpool', score: '93 pts', venue: 'England (20 Clubs)' },
          { year: '2020-21', winner: 'Manchester City', runnerUp: 'Manchester United', score: '86 pts', venue: 'England (20 Clubs)' },
          { year: '2019-20', winner: 'Liverpool', runnerUp: 'Manchester City', score: '99 pts', venue: 'England (20 Clubs)' },
          { year: '2018-19', winner: 'Manchester City', runnerUp: 'Liverpool', score: '98 pts', venue: 'England (20 Clubs)' },
          { year: '2017-18', winner: 'Manchester City', runnerUp: 'Manchester United', score: '100 pts', venue: 'England (20 Clubs)' },
          { year: '2016-17', winner: 'Chelsea', runnerUp: 'Tottenham Hotspur', score: '93 pts', venue: 'England (20 Clubs)' },
          { year: '2015-16', winner: 'Leicester City', runnerUp: 'Arsenal', score: '81 pts', venue: 'England (20 Clubs)' },
          { year: '2014-15', winner: 'Chelsea', runnerUp: 'Manchester City', score: '87 pts', venue: 'England (20 Clubs)' },
          { year: '2013-14', winner: 'Manchester City', runnerUp: 'Liverpool', score: '86 pts', venue: 'England (20 Clubs)' },
          { year: '2012-13', winner: 'Manchester United', runnerUp: 'Manchester City', score: '89 pts', venue: 'England (20 Clubs)' },
          { year: '2011-12', winner: 'Manchester City', runnerUp: 'Manchester United', score: '89 pts', venue: 'England (20 Clubs)' },
          { year: '2010-11', winner: 'Manchester United', runnerUp: 'Chelsea', score: '80 pts', venue: 'England (20 Clubs)' },
          { year: '2009-10', winner: 'Chelsea', runnerUp: 'Manchester United', score: '86 pts', venue: 'England (20 Clubs)' },
          { year: '2008-09', winner: 'Manchester United', runnerUp: 'Liverpool', score: '90 pts', venue: 'England (20 Clubs)' },
          { year: '2007-08', winner: 'Manchester United', runnerUp: 'Chelsea', score: '87 pts', venue: 'England (20 Clubs)' },
          { year: '2006-07', winner: 'Manchester United', runnerUp: 'Chelsea', score: '89 pts', venue: 'England (20 Clubs)' },
          { year: '2005-06', winner: 'Chelsea', runnerUp: 'Manchester United', score: '91 pts', venue: 'England (20 Clubs)' },
          { year: '2004-05', winner: 'Chelsea', runnerUp: 'Arsenal', score: '95 pts', venue: 'England (20 Clubs)' },
          { year: '2003-04', winner: 'Arsenal (Invincibles)', runnerUp: 'Chelsea', score: '90 pts (26W 12D 0L)', venue: 'England (20 Clubs)' },
          { year: '2002-03', winner: 'Manchester United', runnerUp: 'Arsenal', score: '83 pts', venue: 'England (20 Clubs)' },
          { year: '2001-02', winner: 'Arsenal', runnerUp: 'Liverpool', score: '87 pts', venue: 'England (20 Clubs)' },
          { year: '2000-01', winner: 'Manchester United', runnerUp: 'Arsenal', score: '80 pts', venue: 'England (20 Clubs)' },
          { year: '1999-00', winner: 'Manchester United', runnerUp: 'Arsenal', score: '91 pts', venue: 'England (20 Clubs)' },
          { year: '1998-99', winner: 'Manchester United', runnerUp: 'Arsenal', score: '79 pts', venue: 'England (20 Clubs)' },
          { year: '1997-98', winner: 'Arsenal', runnerUp: 'Manchester United', score: '78 pts', venue: 'England (20 Clubs)' },
          { year: '1996-97', winner: 'Manchester United', runnerUp: 'Newcastle United', score: '75 pts', venue: 'England (20 Clubs)' },
          { year: '1995-96', winner: 'Manchester United', runnerUp: 'Newcastle United', score: '82 pts', venue: 'England (20 Clubs)' },
          { year: '1994-95', winner: 'Blackburn Rovers', runnerUp: 'Manchester United', score: '89 pts', venue: 'England (22 Clubs)' },
          { year: '1993-94', winner: 'Manchester United', runnerUp: 'Blackburn Rovers', score: '92 pts', venue: 'England (22 Clubs)' },
          { year: '1992-93', winner: 'Manchester United', runnerUp: 'Aston Villa', score: '84 pts', venue: 'England (22 Clubs • Inaugural PL)' }
        ]
      },

      // ===================== 7. LA LIGA =====================
      {
        id: 'la-liga',
        name: 'La Liga',
        category: 'Domestic Leagues',
        org: 'LALIGA',
        officialUrl: 'https://www.laliga.com/en-GB/laliga-easports/standing',
        type: 'league',
        recordHolder: 'Real Madrid (36)',
        description: 'Campeonato Nacional de Liga de Primera División — the top men\'s professional football division of the Spanish football league system since 1929.',
        editions: [
          {
            year: '2025-26',
            winner: 'FC Barcelona',
            runnerUp: 'Real Madrid',
            score: '94 pts',
            venue: 'Spain (20 Clubs • 38 Matchweeks)',
            tableTitle: '2025–26 LALIGA EA SPORTS — Complete Final Table',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'FC Barcelona', 38, 30, 4, 4, 102, 39, '+63', 94],
              ['2', 'Real Madrid', 38, 27, 5, 6, 86, 37, '+49', 86],
              ['3', 'Villarreal', 38, 21, 9, 8, 69, 48, '+21', 72],
              ['4', 'Atlético Madrid', 38, 20, 9, 9, 64, 43, '+21', 69],
              ['5', 'Real Betis', 38, 16, 12, 10, 58, 51, '+7', 60],
              ['6', 'Celta Vigo', 38, 15, 11, 12, 54, 49, '+5', 56],
              ['7', 'Real Sociedad', 38, 15, 10, 13, 51, 47, '+4', 55],
              ['8', 'Espanyol', 38, 15, 7, 16, 48, 55, '-7', 52],
              ['9', 'Athletic Bilbao', 38, 14, 9, 15, 47, 52, '-5', 51],
              ['10', 'Osasuna', 38, 13, 10, 15, 46, 51, '-5', 49],
              ['11', 'Getafe', 38, 13, 8, 17, 36, 44, '-8', 47],
              ['12', 'Rayo Vallecano', 38, 11, 12, 15, 41, 51, '-10', 45],
              ['13', 'Girona', 38, 11, 11, 16, 45, 58, '-13', 44],
              ['14', 'Sevilla', 38, 11, 9, 18, 46, 60, '-14', 42],
              ['15', 'Valencia', 38, 10, 11, 17, 42, 57, '-15', 41],
              ['16', 'Alavés', 38, 10, 10, 18, 39, 55, '-16', 40],
              ['17', 'Mallorca', 38, 9, 12, 17, 38, 54, '-16', 39],
              ['18 (R)', 'Elche', 38, 8, 13, 17, 41, 59, '-18', 37],
              ['19 (R)', 'Levante', 38, 7, 10, 21, 41, 66, '-25', 31],
              ['20 (R)', 'Real Oviedo', 38, 5, 12, 21, 29, 63, '-34', 27]
            ]
          },
          {
            year: '2024-25',
            winner: 'FC Barcelona',
            runnerUp: 'Real Madrid',
            score: '88 pts',
            venue: 'Spain (20 Clubs • 38 Matchweeks)',
            tableTitle: '2024–25 LALIGA — Top 10 Standings',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'FC Barcelona', 38, 28, 4, 6, 102, 39, '+63', 88],
              ['2', 'Real Madrid', 38, 26, 6, 6, 78, 38, '+40', 84],
              ['3', 'Atlético Madrid', 38, 22, 10, 6, 68, 30, '+38', 76],
              ['4', 'Athletic Bilbao', 38, 19, 13, 6, 54, 29, '+25', 70],
              ['5', 'Villarreal', 38, 20, 10, 8, 71, 51, '+20', 70],
              ['6', 'Real Betis', 38, 16, 12, 10, 57, 50, '+7', 60],
              ['7', 'Celta Vigo', 38, 16, 7, 15, 59, 57, '+2', 55],
              ['8', 'Rayo Vallecano', 38, 13, 13, 12, 41, 45, '-4', 52]
            ]
          },
          { year: '2023-24', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '95 pts', venue: 'Spain (20 Clubs)' },
          { year: '2022-23', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '88 pts', venue: 'Spain (20 Clubs)' },
          { year: '2021-22', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '86 pts', venue: 'Spain (20 Clubs)' },
          { year: '2020-21', winner: 'Atlético Madrid', runnerUp: 'Real Madrid', score: '86 pts', venue: 'Spain (20 Clubs)' },
          { year: '2019-20', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '87 pts', venue: 'Spain (20 Clubs)' },
          { year: '2018-19', winner: 'FC Barcelona', runnerUp: 'Atlético Madrid', score: '87 pts', venue: 'Spain (20 Clubs)' },
          { year: '2017-18', winner: 'FC Barcelona', runnerUp: 'Atlético Madrid', score: '93 pts', venue: 'Spain (20 Clubs)' },
          { year: '2016-17', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '93 pts', venue: 'Spain (20 Clubs)' },
          { year: '2015-16', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '91 pts', venue: 'Spain (20 Clubs)' },
          { year: '2014-15', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '94 pts', venue: 'Spain (20 Clubs)' },
          { year: '2013-14', winner: 'Atlético Madrid', runnerUp: 'FC Barcelona', score: '90 pts', venue: 'Spain (20 Clubs)' },
          { year: '2012-13', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '100 pts', venue: 'Spain (20 Clubs)' },
          { year: '2011-12', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '100 pts', venue: 'Spain (20 Clubs)' },
          { year: '2010-11', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '96 pts', venue: 'Spain (20 Clubs)' },
          { year: '2009-10', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '99 pts', venue: 'Spain (20 Clubs)' },
          { year: '2008-09', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '87 pts', venue: 'Spain (20 Clubs)' },
          { year: '2007-08', winner: 'Real Madrid', runnerUp: 'Villarreal', score: '85 pts', venue: 'Spain (20 Clubs)' },
          { year: '2006-07', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '76 pts', venue: 'Spain (20 Clubs)' },
          { year: '2005-06', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '82 pts', venue: 'Spain (20 Clubs)' },
          { year: '2004-05', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '84 pts', venue: 'Spain (20 Clubs)' },
          { year: '2003-04', winner: 'Valencia', runnerUp: 'FC Barcelona', score: '77 pts', venue: 'Spain (20 Clubs)' },
          { year: '2002-03', winner: 'Real Madrid', runnerUp: 'Real Sociedad', score: '78 pts', venue: 'Spain (20 Clubs)' },
          { year: '2001-02', winner: 'Valencia', runnerUp: 'Deportivo La Coruña', score: '75 pts', venue: 'Spain (20 Clubs)' },
          { year: '2000-01', winner: 'Real Madrid', runnerUp: 'Deportivo La Coruña', score: '80 pts', venue: 'Spain (20 Clubs)' },
          { year: '1999-00', winner: 'Deportivo La Coruña', runnerUp: 'FC Barcelona', score: '69 pts', venue: 'Spain (20 Clubs)' },
          { year: '1998-99', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '79 pts', venue: 'Spain (20 Clubs)' },
          { year: '1997-98', winner: 'FC Barcelona', runnerUp: 'Athletic Bilbao', score: '74 pts', venue: 'Spain (20 Clubs)' },
          { year: '1996-97', winner: 'Real Madrid', runnerUp: 'FC Barcelona', score: '92 pts', venue: 'Spain (22 Clubs)' },
          { year: '1995-96', winner: 'Atlético Madrid', runnerUp: 'Valencia', score: '87 pts', venue: 'Spain (22 Clubs)' },
          { year: '1929', winner: 'FC Barcelona', runnerUp: 'Real Madrid', score: '25 pts (Inaugural)', venue: 'Spain (10 Clubs)' }
        ]
      },

      // ===================== 8. SERIE A =====================
      {
        id: 'serie-a',
        name: 'Serie A',
        category: 'Domestic Leagues',
        org: 'Lega Serie A',
        officialUrl: 'https://www.legaseriea.it/en/serie-a/classifica',
        type: 'league',
        recordHolder: 'Juventus (36)',
        description: 'Top professional league competition for football clubs in Italy (round-robin Serie A format established 1929–30).',
        editions: [
          {
            year: '2025-26',
            winner: 'Inter Milan',
            runnerUp: 'Napoli',
            score: '87 pts',
            venue: 'Italy (20 Clubs • 38 Matchweeks)',
            tableTitle: '2025–26 Serie A — Complete Final Table',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Inter Milan', 38, 28, 3, 7, 84, 34, '+50', 87],
              ['2', 'Napoli', 38, 23, 7, 8, 63, 38, '+25', 76],
              ['3', 'AS Roma', 38, 22, 7, 9, 57, 32, '+25', 73],
              ['4', 'Como', 38, 20, 11, 7, 63, 33, '+30', 71],
              ['5', 'AC Milan', 38, 19, 13, 6, 56, 36, '+20', 70],
              ['6', 'Juventus', 38, 19, 12, 7, 65, 38, '+27', 69],
              ['7', 'Atalanta', 38, 17, 10, 11, 56, 44, '+12', 61],
              ['8', 'Bologna', 38, 14, 9, 15, 48, 49, '-1', 51],
              ['9', 'Udinese', 38, 13, 9, 16, 44, 54, '-10', 48],
              ['10', 'Lazio', 38, 11, 14, 13, 40, 44, '-4', 47],
              ['11', 'Sassuolo', 38, 12, 10, 16, 46, 55, '-9', 46],
              ['12', 'Parma', 38, 11, 12, 15, 37, 49, '-12', 45],
              ['13', 'Cagliari', 38, 11, 10, 17, 41, 53, '-12', 43],
              ['14', 'Genoa', 38, 10, 11, 17, 44, 57, '-13', 41],
              ['15', 'Torino', 38, 10, 10, 18, 39, 60, '-21', 40],
              ['16', 'Fiorentina', 38, 9, 12, 17, 45, 59, '-14', 39],
              ['17', 'Cremonese', 38, 8, 11, 19, 34, 58, '-24', 35],
              ['18 (R)', 'Lecce', 38, 8, 9, 21, 29, 56, '-27', 33],
              ['19 (R)', 'Pisa', 38, 4, 15, 19, 32, 65, '-33', 27],
              ['20 (R)', 'Hellas Verona', 38, 4, 11, 23, 30, 68, '-38', 23]
            ]
          },
          {
            year: '2024-25',
            winner: 'Napoli',
            runnerUp: 'Inter Milan',
            score: '82 pts',
            venue: 'Italy (20 Clubs • 38 Matchweeks)',
            tableTitle: '2024–25 Serie A — Top 8 Standings',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Napoli', 38, 24, 10, 4, 59, 27, '+32', 82],
              ['2', 'Inter Milan', 38, 24, 9, 5, 79, 35, '+44', 81],
              ['3', 'Atalanta', 38, 22, 8, 8, 78, 37, '+41', 74],
              ['4', 'Juventus', 38, 18, 16, 4, 58, 35, '+23', 70],
              ['5', 'AS Roma', 38, 20, 9, 9, 56, 35, '+21', 69],
              ['6', 'Fiorentina', 38, 19, 8, 11, 60, 41, '+19', 65],
              ['7', 'Lazio', 38, 18, 11, 9, 61, 49, '+12', 65],
              ['8', 'AC Milan', 38, 18, 9, 11, 61, 43, '+18', 63]
            ]
          },
          { year: '2023-24', winner: 'Inter Milan', runnerUp: 'AC Milan', score: '94 pts', venue: 'Italy (20 Clubs)' },
          { year: '2022-23', winner: 'Napoli', runnerUp: 'Lazio', score: '90 pts', venue: 'Italy (20 Clubs)' },
          { year: '2021-22', winner: 'AC Milan', runnerUp: 'Inter Milan', score: '86 pts', venue: 'Italy (20 Clubs)' },
          { year: '2020-21', winner: 'Inter Milan', runnerUp: 'AC Milan', score: '91 pts', venue: 'Italy (20 Clubs)' },
          { year: '2019-20', winner: 'Juventus', runnerUp: 'Inter Milan', score: '83 pts', venue: 'Italy (20 Clubs)' },
          { year: '2018-19', winner: 'Juventus', runnerUp: 'Napoli', score: '90 pts', venue: 'Italy (20 Clubs)' },
          { year: '2017-18', winner: 'Juventus', runnerUp: 'Napoli', score: '95 pts', venue: 'Italy (20 Clubs)' },
          { year: '2016-17', winner: 'Juventus', runnerUp: 'AS Roma', score: '91 pts', venue: 'Italy (20 Clubs)' },
          { year: '2015-16', winner: 'Juventus', runnerUp: 'Napoli', score: '91 pts', venue: 'Italy (20 Clubs)' },
          { year: '2014-15', winner: 'Juventus', runnerUp: 'AS Roma', score: '87 pts', venue: 'Italy (20 Clubs)' },
          { year: '2013-14', winner: 'Juventus', runnerUp: 'AS Roma', score: '102 pts', venue: 'Italy (20 Clubs)' },
          { year: '2012-13', winner: 'Juventus', runnerUp: 'Napoli', score: '87 pts', venue: 'Italy (20 Clubs)' },
          { year: '2011-12', winner: 'Juventus', runnerUp: 'AC Milan', score: '84 pts (Unbeaten)', venue: 'Italy (20 Clubs)' },
          { year: '2010-11', winner: 'AC Milan', runnerUp: 'Inter Milan', score: '82 pts', venue: 'Italy (20 Clubs)' },
          { year: '2009-10', winner: 'Inter Milan', runnerUp: 'AS Roma', score: '82 pts', venue: 'Italy (20 Clubs)' },
          { year: '2008-09', winner: 'Inter Milan', runnerUp: 'Juventus', score: '84 pts', venue: 'Italy (20 Clubs)' },
          { year: '2007-08', winner: 'Inter Milan', runnerUp: 'AS Roma', score: '85 pts', venue: 'Italy (20 Clubs)' },
          { year: '2006-07', winner: 'Inter Milan', runnerUp: 'AS Roma', score: '97 pts', venue: 'Italy (20 Clubs)' },
          { year: '2005-06', winner: 'Inter Milan (awarded)', runnerUp: 'AS Roma', score: '76 pts', venue: 'Italy (20 Clubs)' },
          { year: '2003-04', winner: 'AC Milan', runnerUp: 'AS Roma', score: '82 pts', venue: 'Italy (18 Clubs)' },
          { year: '2002-03', winner: 'Juventus', runnerUp: 'Inter Milan', score: '72 pts', venue: 'Italy (18 Clubs)' },
          { year: '2001-02', winner: 'Juventus', runnerUp: 'AS Roma', score: '71 pts', venue: 'Italy (18 Clubs)' },
          { year: '2000-01', winner: 'AS Roma', runnerUp: 'Juventus', score: '75 pts', venue: 'Italy (18 Clubs)' },
          { year: '1999-00', winner: 'Lazio', runnerUp: 'Juventus', score: '72 pts', venue: 'Italy (18 Clubs)' },
          { year: '1929-30', winner: 'Ambrosiana-Inter', runnerUp: 'Genova 1893', score: '50 pts (1st Serie A)', venue: 'Italy (18 Clubs)' }
        ]
      },

      // ===================== 9. BUNDESLIGA =====================
      {
        id: 'bundesliga',
        name: 'Bundesliga',
        category: 'Domestic Leagues',
        org: 'Deutsche Fußball Liga (DFL)',
        officialUrl: 'https://www.bundesliga.com/en/bundesliga/table',
        type: 'league',
        recordHolder: 'Bayern Munich (34)',
        description: 'Germany\'s premier professional football league, founded in 1963.',
        editions: [
          {
            year: '2025-26',
            winner: 'Bayern Munich',
            runnerUp: 'Borussia Dortmund',
            score: '89 pts',
            venue: 'Germany (18 Clubs • 34 Matchweeks)',
            tableTitle: '2025–26 Bundesliga — Complete Final Table',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Bayern Munich', 34, 29, 2, 3, 108, 35, '+73', 89],
              ['2', 'Borussia Dortmund', 34, 22, 7, 5, 72, 38, '+34', 73],
              ['3', 'RB Leipzig', 34, 20, 5, 9, 71, 47, '+24', 65],
              ['4', 'VfB Stuttgart', 34, 19, 5, 10, 68, 49, '+19', 62],
              ['5', 'TSG Hoffenheim', 34, 18, 7, 9, 67, 48, '+19', 61],
              ['6', 'Bayer Leverkusen', 34, 18, 5, 11, 64, 46, '+18', 59],
              ['7', 'SC Freiburg', 34, 14, 9, 11, 52, 50, '+2', 51],
              ['8', 'Eintracht Frankfurt', 34, 13, 10, 11, 58, 57, '+1', 49],
              ['9', 'Union Berlin', 34, 11, 8, 15, 41, 52, '-11', 41],
              ['10', 'Hamburger SV', 34, 10, 10, 14, 42, 53, '-11', 40],
              ['11', 'FC Augsburg', 34, 11, 6, 17, 41, 61, '-20', 39],
              ['12', '1. FC Köln', 34, 10, 8, 16, 47, 57, '-10', 38],
              ['13', 'Mainz 05', 34, 9, 10, 15, 43, 55, '-12', 37],
              ['14', 'Borussia Mönchengladbach', 34, 9, 9, 16, 43, 57, '-14', 36],
              ['15', 'Werder Bremen', 34, 8, 10, 16, 40, 58, '-18', 34],
              ['16 (PO)', 'FC St. Pauli', 34, 8, 7, 19, 32, 56, '-24', 31],
              ['17 (R)', 'VfL Wolfsburg', 34, 7, 7, 20, 44, 71, '-27', 28],
              ['18 (R)', '1. FC Heidenheim', 34, 5, 7, 22, 33, 73, '-40', 22]
            ]
          },
          {
            year: '2024-25',
            winner: 'Bayern Munich',
            runnerUp: 'Bayer Leverkusen',
            score: '82 pts',
            venue: 'Germany (18 Clubs • 34 Matchweeks)',
            tableTitle: '2024–25 Bundesliga — Top 8 Standings',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Bayern Munich', 34, 25, 7, 2, 99, 32, '+67', 82],
              ['2', 'Bayer Leverkusen', 34, 19, 12, 3, 72, 43, '+29', 69],
              ['3', 'Eintracht Frankfurt', 34, 17, 9, 8, 68, 46, '+22', 60],
              ['4', 'Borussia Dortmund', 34, 17, 6, 11, 71, 51, '+20', 57],
              ['5', 'SC Freiburg', 34, 16, 7, 11, 49, 53, '-4', 55],
              ['6', 'Mainz 05', 34, 14, 10, 10, 55, 43, '+12', 52],
              ['7', 'RB Leipzig', 34, 13, 12, 9, 53, 48, '+5', 51],
              ['8', 'Werder Bremen', 34, 14, 9, 11, 54, 57, '-3', 51]
            ]
          },
          { year: '2023-24', winner: 'Bayer Leverkusen', runnerUp: 'VfB Stuttgart', score: '90 pts (Unbeaten 28W 6D)', venue: 'Germany (18 Clubs)' },
          { year: '2022-23', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '71 pts', venue: 'Germany (18 Clubs)' },
          { year: '2021-22', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '77 pts', venue: 'Germany (18 Clubs)' },
          { year: '2020-21', winner: 'Bayern Munich', runnerUp: 'RB Leipzig', score: '78 pts', venue: 'Germany (18 Clubs)' },
          { year: '2019-20', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '82 pts', venue: 'Germany (18 Clubs)' },
          { year: '2018-19', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '78 pts', venue: 'Germany (18 Clubs)' },
          { year: '2017-18', winner: 'Bayern Munich', runnerUp: 'Schalke 04', score: '84 pts', venue: 'Germany (18 Clubs)' },
          { year: '2016-17', winner: 'Bayern Munich', runnerUp: 'RB Leipzig', score: '82 pts', venue: 'Germany (18 Clubs)' },
          { year: '2015-16', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '88 pts', venue: 'Germany (18 Clubs)' },
          { year: '2014-15', winner: 'Bayern Munich', runnerUp: 'VfL Wolfsburg', score: '79 pts', venue: 'Germany (18 Clubs)' },
          { year: '2013-14', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '90 pts', venue: 'Germany (18 Clubs)' },
          { year: '2012-13', winner: 'Bayern Munich', runnerUp: 'Borussia Dortmund', score: '91 pts', venue: 'Germany (18 Clubs)' },
          { year: '2011-12', winner: 'Borussia Dortmund', runnerUp: 'Bayern Munich', score: '81 pts', venue: 'Germany (18 Clubs)' },
          { year: '2010-11', winner: 'Borussia Dortmund', runnerUp: 'Bayer Leverkusen', score: '75 pts', venue: 'Germany (18 Clubs)' },
          { year: '2009-10', winner: 'Bayern Munich', runnerUp: 'Schalke 04', score: '70 pts', venue: 'Germany (18 Clubs)' },
          { year: '2008-09', winner: 'VfL Wolfsburg', runnerUp: 'Bayern Munich', score: '69 pts', venue: 'Germany (18 Clubs)' },
          { year: '1963-64', winner: '1. FC Köln', runnerUp: 'Meidericher SV', score: '45 pts (1st Bundesliga)', venue: 'West Germany (16 Clubs)' }
        ]
      },

      // ===================== 10. LIGUE 1 =====================
      {
        id: 'ligue-1',
        name: 'Ligue 1',
        category: 'Domestic Leagues',
        org: 'Ligue de Football Professionnel (LFP)',
        officialUrl: 'https://www.ligue1.com/ranking',
        type: 'league',
        recordHolder: 'Paris Saint-Germain (14)',
        description: 'French professional league for men\'s association football clubs, founded in 1932.',
        editions: [
          {
            year: '2025-26',
            winner: 'Paris Saint-Germain',
            runnerUp: 'RC Lens',
            score: '76 pts',
            venue: 'France & Monaco (18 Clubs • 34 Matchweeks)',
            tableTitle: '2025–26 Ligue 1 McDonald\'s — Complete Final Table',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Paris Saint-Germain', 34, 23, 7, 4, 79, 33, '+46', 76],
              ['2', 'RC Lens', 34, 22, 4, 8, 66, 35, '+31', 70],
              ['3', 'Lille', 34, 18, 7, 9, 55, 36, '+19', 61],
              ['4', 'Olympique Lyonnais', 34, 18, 6, 10, 56, 38, '+18', 60],
              ['5', 'Olympique de Marseille', 34, 18, 5, 11, 66, 48, '+18', 59],
              ['6', 'Stade Rennais', 34, 17, 8, 9, 63, 47, '+16', 59],
              ['7', 'AS Monaco', 34, 17, 6, 11, 62, 49, '+13', 57],
              ['8', 'Strasbourg', 34, 14, 7, 13, 56, 51, '+5', 49],
              ['9', 'Toulouse', 34, 11, 10, 13, 43, 45, '-2', 43],
              ['10', 'Stade Brestois', 34, 11, 9, 14, 43, 52, '-9', 42],
              ['11', 'Lorient', 34, 10, 12, 12, 44, 54, '-10', 42],
              ['12', 'Paris FC', 34, 9, 11, 14, 41, 52, '-11', 38],
              ['13', 'Le Havre', 34, 9, 11, 14, 34, 48, '-14', 38],
              ['14', 'Angers', 34, 10, 7, 17, 30, 49, '-19', 37],
              ['15', 'OGC Nice', 34, 9, 9, 16, 44, 62, '-18', 36],
              ['16 (PO)', 'AJ Auxerre', 34, 7, 9, 18, 29, 49, '-20', 30],
              ['17 (R)', 'FC Nantes', 34, 6, 7, 21, 31, 61, '-30', 25],
              ['18 (R)', 'FC Metz', 34, 4, 7, 23, 27, 74, '-47', 19]
            ]
          },
          {
            year: '2024-25',
            winner: 'Paris Saint-Germain',
            runnerUp: 'Olympique de Marseille',
            score: '84 pts',
            venue: 'France & Monaco (18 Clubs • 34 Matchweeks)',
            tableTitle: '2024–25 Ligue 1 — Top 8 Standings',
            columns: ['Pos', 'Club', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Pts'],
            rows: [
              ['1 (C)', 'Paris Saint-Germain', 34, 26, 6, 2, 92, 35, '+57', 84],
              ['2', 'Olympique de Marseille', 34, 20, 5, 9, 74, 47, '+27', 65],
              ['3', 'AS Monaco', 34, 18, 7, 9, 63, 41, '+22', 61],
              ['4', 'OGC Nice', 34, 17, 9, 8, 66, 41, '+25', 60],
              ['5', 'Lille', 34, 17, 9, 8, 52, 36, '+16', 60],
              ['6', 'Olympique Lyonnais', 34, 17, 6, 11, 65, 46, '+19', 57],
              ['7', 'Strasbourg', 34, 16, 9, 9, 56, 44, '+12', 57],
              ['8', 'RC Lens', 34, 15, 7, 12, 42, 39, '+3', 52]
            ]
          },
          { year: '2023-24', winner: 'Paris Saint-Germain', runnerUp: 'AS Monaco', score: '76 pts', venue: 'France & Monaco (18 Clubs)' },
          { year: '2022-23', winner: 'Paris Saint-Germain', runnerUp: 'RC Lens', score: '85 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2021-22', winner: 'Paris Saint-Germain', runnerUp: 'Olympique de Marseille', score: '86 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2020-21', winner: 'Lille', runnerUp: 'Paris Saint-Germain', score: '83 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2019-20', winner: 'Paris Saint-Germain', runnerUp: 'Olympique de Marseille', score: '68 pts (PPG)', venue: 'France & Monaco (20 Clubs)' },
          { year: '2018-19', winner: 'Paris Saint-Germain', runnerUp: 'Lille', score: '91 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2017-18', winner: 'Paris Saint-Germain', runnerUp: 'AS Monaco', score: '93 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2016-17', winner: 'AS Monaco', runnerUp: 'Paris Saint-Germain', score: '95 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2015-16', winner: 'Paris Saint-Germain', runnerUp: 'Olympique Lyonnais', score: '96 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2014-15', winner: 'Paris Saint-Germain', runnerUp: 'Olympique Lyonnais', score: '83 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2013-14', winner: 'Paris Saint-Germain', runnerUp: 'AS Monaco', score: '89 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2012-13', winner: 'Paris Saint-Germain', runnerUp: 'Olympique de Marseille', score: '83 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2011-12', winner: 'Montpellier', runnerUp: 'Paris Saint-Germain', score: '82 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '2010-11', winner: 'Lille', runnerUp: 'Olympique de Marseille', score: '76 pts', venue: 'France & Monaco (20 Clubs)' },
          { year: '1932-33', winner: 'Olympique Lillois', runnerUp: 'AS Cannes', score: '4–3 Final (1st Division)', venue: 'France (20 Clubs)' }
        ]
      },

      // ===================== 11. COPA AMÉRICA =====================
      {
        id: 'copa-america',
        name: 'Copa América',
        category: 'International Tournaments',
        org: 'CONMEBOL',
        officialUrl: 'https://copaamerica.com/en',
        type: 'tournament',
        recordHolder: 'Argentina (16)',
        description: 'The oldest still-running continental football competition in the world, contested by South American men\'s national teams since 1916.',
        editions: [
          {
            year: '2024',
            winner: 'Argentina',
            runnerUp: 'Colombia',
            score: '1–0 (a.e.t.)',
            venue: 'United States (Final: Hard Rock Stadium, Miami Gardens)',
            attendance: '65,300 (Final)',
            tableTitle: '2024 CONMEBOL Copa América — Final Tournament Standings',
            columns: ['Pos', 'National Team', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Result'],
            rows: [
              ['1 (Champ)', 'Argentina', 6, 5, 1, 0, 9, 1, '+8', 'Champion (Lautaro Martínez 112\')'],
              ['2 (RU)', 'Colombia', 6, 4, 1, 1, 12, 3, '+9', 'Runner-up'],
              ['3', 'Uruguay', 6, 3, 2, 1, 11, 4, '+7', '3rd Place (Beat Canada 4–3p)'],
              ['4', 'Canada', 6, 1, 3, 2, 4, 7, '-3', '4th Place'],
              ['5 (QF)', 'Venezuela', 4, 3, 1, 0, 7, 2, '+5', 'Quarter-Finalist'],
              ['6 (QF)', 'Brazil', 4, 1, 3, 0, 5, 2, '+3', 'Quarter-Finalist'],
              ['7 (QF)', 'Panama', 4, 2, 0, 2, 6, 10, '-4', 'Quarter-Finalist'],
              ['8 (QF)', 'Ecuador', 4, 1, 2, 1, 5, 4, '+1', 'Quarter-Finalist']
            ]
          },
          { year: '2021', winner: 'Argentina', runnerUp: 'Brazil', score: '1–0', venue: 'Brazil (Final: Maracanã, Rio de Janeiro)', attendance: '7,800' },
          { year: '2019', winner: 'Brazil', runnerUp: 'Peru', score: '3–1', venue: 'Brazil (Final: Maracanã, Rio de Janeiro)', attendance: '69,968' },
          { year: '2016', winner: 'Chile', runnerUp: 'Argentina', score: '0–0 (4–2 pens)', venue: 'United States (Final: MetLife Stadium, East Rutherford)', attendance: '82,026' },
          { year: '2015', winner: 'Chile', runnerUp: 'Argentina', score: '0–0 (4–1 pens)', venue: 'Chile (Final: Estadio Nacional, Santiago)', attendance: '45,693' },
          { year: '2011', winner: 'Uruguay', runnerUp: 'Paraguay', score: '3–0', venue: 'Argentina (Final: Estadio Monumental, Buenos Aires)', attendance: '57,921' },
          { year: '2007', winner: 'Brazil', runnerUp: 'Argentina', score: '3–0', venue: 'Venezuela (Final: Estadio José Pachencho Romero, Maracaibo)', attendance: '40,000' },
          { year: '2004', winner: 'Brazil', runnerUp: 'Argentina', score: '2–2 (4–2 pens)', venue: 'Peru (Final: Estadio Nacional, Lima)', attendance: '43,000' },
          { year: '2001', winner: 'Colombia', runnerUp: 'Mexico', score: '1–0', venue: 'Colombia (Final: Estadio El Campín, Bogotá)', attendance: '47,000' },
          { year: '1999', winner: 'Brazil', runnerUp: 'Uruguay', score: '3–0', venue: 'Paraguay (Final: Estadio Defensores del Chaco, Asunción)', attendance: '30,000' },
          { year: '1997', winner: 'Brazil', runnerUp: 'Bolivia', score: '3–1', venue: 'Bolivia (Final: Estadio Hernando Siles, La Paz)', attendance: '46,000' },
          { year: '1995', winner: 'Uruguay', runnerUp: 'Brazil', score: '1–1 (5–3 pens)', venue: 'Uruguay (Final: Estadio Centenario, Montevideo)', attendance: '60,000' },
          { year: '1993', winner: 'Argentina', runnerUp: 'Mexico', score: '2–1', venue: 'Ecuador (Final: Estadio Monumental, Guayaquil)', attendance: '40,000' },
          { year: '1991', winner: 'Argentina', runnerUp: 'Brazil', score: 'Round-robin group', venue: 'Chile (Santiago & Concepción)', attendance: '65,000' },
          { year: '1989', winner: 'Brazil', runnerUp: 'Uruguay', score: 'Round-robin group', venue: 'Brazil (Maracanã, Rio de Janeiro)', attendance: '132,743' },
          { year: '1987', winner: 'Uruguay', runnerUp: 'Chile', score: '1–0', venue: 'Argentina (Estadio Monumental, Buenos Aires)', attendance: '35,000' },
          { year: '1983', winner: 'Uruguay', runnerUp: 'Brazil', score: '3–1 agg', venue: 'No fixed host (Home & Away)', attendance: '95,000' },
          { year: '1979', winner: 'Paraguay', runnerUp: 'Chile', score: '3–1 agg (Playoff)', venue: 'No fixed host (Playoff in Buenos Aires)', attendance: '32,000' },
          { year: '1975', winner: 'Peru', runnerUp: 'Colombia', score: '1–0 Playoff', venue: 'No fixed host (Playoff in Caracas)', attendance: '30,000' },
          { year: '1916', winner: 'Uruguay', runnerUp: 'Argentina', score: 'Round-robin (Inaugural)', venue: 'Argentina (Buenos Aires & Avellaneda)', attendance: '18,000' }
        ]
      },

      // ===================== 12. UEFA EUROPEAN CHAMPIONSHIP (EUROS) =====================
      {
        id: 'euros',
        name: 'UEFA European Championship (Euros)',
        category: 'International Tournaments',
        org: 'UEFA',
        officialUrl: 'https://www.uefa.com/uefaeuro/history/',
        type: 'tournament',
        recordHolder: 'Spain (4)',
        description: 'Primary association football competition contested by the senior men\'s national teams of the members of UEFA since 1960.',
        editions: [
          {
            year: '2024',
            winner: 'Spain',
            runnerUp: 'England',
            score: '2–1',
            venue: 'Germany (Final: Olympiastadion, Berlin)',
            attendance: '65,600 (Final)',
            tableTitle: 'UEFA EURO 2024 — Final Tournament Standings (Top 8)',
            columns: ['Pos', 'National Team', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Stage'],
            rows: [
              ['1 (Champ)', 'Spain', 7, 7, 0, 0, 15, 4, '+11', 'Champion (7 wins in 7 matches)'],
              ['2 (RU)', 'England', 7, 3, 3, 1, 8, 6, '+2', 'Runner-up'],
              ['3 (SF)', 'France', 6, 2, 3, 1, 4, 3, '+1', 'Semi-Finalist'],
              ['4 (SF)', 'Netherlands', 6, 3, 1, 2, 10, 7, '+3', 'Semi-Finalist'],
              ['5 (QF)', 'Germany', 5, 3, 1, 1, 11, 4, '+7', 'Quarter-Finalist (Host)'],
              ['6 (QF)', 'Switzerland', 5, 2, 3, 0, 8, 4, '+4', 'Quarter-Finalist'],
              ['7 (QF)', 'Turkey', 5, 3, 0, 2, 8, 8, '0', 'Quarter-Finalist'],
              ['8 (QF)', 'Portugal', 5, 2, 2, 1, 5, 3, '+2', 'Quarter-Finalist']
            ]
          },
          { year: '2020 (2021)', winner: 'Italy', runnerUp: 'England', score: '1–1 (3–2 pens)', venue: 'Pan-European (Final: Wembley Stadium, London)', attendance: '67,173' },
          { year: '2016', winner: 'Portugal', runnerUp: 'France', score: '1–0 (a.e.t.)', venue: 'France (Final: Stade de France, Saint-Denis)', attendance: '75,868' },
          { year: '2012', winner: 'Spain', runnerUp: 'Italy', score: '4–0', venue: 'Poland & Ukraine (Final: Olympic Stadium, Kyiv)', attendance: '63,170' },
          { year: '2008', winner: 'Spain', runnerUp: 'Germany', score: '1–0', venue: 'Austria & Switzerland (Final: Ernst-Happel-Stadion, Vienna)', attendance: '51,428' },
          { year: '2004', winner: 'Greece', runnerUp: 'Portugal', score: '1–0', venue: 'Portugal (Final: Estádio da Luz, Lisbon)', attendance: '62,865' },
          { year: '2000', winner: 'France', runnerUp: 'Italy', score: '2–1 (Golden Goal)', venue: 'Belgium & Netherlands (Final: De Kuip, Rotterdam)', attendance: '48,100' },
          { year: '1996', winner: 'Germany', runnerUp: 'Czech Republic', score: '2–1 (Golden Goal)', venue: 'England (Final: Wembley Stadium, London)', attendance: '73,611' },
          { year: '1992', winner: 'Denmark', runnerUp: 'Germany', score: '2–0', venue: 'Sweden (Final: Ullevi, Gothenburg)', attendance: '37,800' },
          { year: '1988', winner: 'Netherlands', runnerUp: 'Soviet Union', score: '2–0', venue: 'West Germany (Final: Olympiastadion, Munich)', attendance: '62,770' },
          { year: '1984', winner: 'France', runnerUp: 'Spain', score: '2–0', venue: 'France (Final: Parc des Princes, Paris)', attendance: '47,368' },
          { year: '1980', winner: 'West Germany', runnerUp: 'Belgium', score: '2–1', venue: 'Italy (Final: Stadio Olimpico, Rome)', attendance: '47,860' },
          { year: '1976', winner: 'Czechoslovakia', runnerUp: 'West Germany', score: '2–2 (5–3 pens)', venue: 'Yugoslavia (Final: Red Star Stadium, Belgrade)', attendance: '30,790' },
          { year: '1972', winner: 'West Germany', runnerUp: 'Soviet Union', score: '3–0', venue: 'Belgium (Final: Heysel Stadium, Brussels)', attendance: '43,066' },
          { year: '1968', winner: 'Italy', runnerUp: 'Yugoslavia', score: '2–0 (Replay)', venue: 'Italy (Final: Stadio Olimpico, Rome)', attendance: '32,886' },
          { year: '1964', winner: 'Spain', runnerUp: 'Soviet Union', score: '2–1', venue: 'Spain (Final: Santiago Bernabéu, Madrid)', attendance: '79,115' },
          { year: '1960', winner: 'Soviet Union', runnerUp: 'Yugoslavia', score: '2–1 (a.e.t.)', venue: 'France (Final: Parc des Princes, Paris)', attendance: '17,966' }
        ]
      },

      // ===================== 13. FIFA WORLD CUP =====================
      {
        id: 'world-cup',
        name: 'FIFA World Cup',
        category: 'International Tournaments',
        org: 'FIFA',
        officialUrl: 'https://www.fifa.com/tournaments/mens/worldcup',
        type: 'tournament',
        recordHolder: 'Brazil (5)',
        description: 'International association football competition contested by the senior men\'s national teams of FIFA every four years since 1930.',
        editions: [
          {
            year: '2026',
            winner: 'Spain',
            runnerUp: 'Argentina',
            score: '1–0 (a.e.t.)',
            venue: 'United States, Canada & Mexico (Final: MetLife Stadium, East Rutherford, NJ)',
            attendance: '82,500 (Final)',
            tableTitle: '2026 FIFA World Cup (48 Teams) — Final Tournament Standings',
            columns: ['Pos', 'National Team', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Result'],
            rows: [
              ['1 (Champ)', 'Spain', 8, 7, 1, 0, 18, 4, '+14', 'Champion (Won Final 1–0 a.e.t.)'],
              ['2 (RU)', 'Argentina', 8, 6, 1, 1, 16, 6, '+10', 'Runner-up'],
              ['3', 'England', 8, 6, 1, 1, 19, 9, '+10', '3rd Place (Beat France 6–4)'],
              ['4', 'France', 8, 5, 1, 2, 17, 12, '+5', '4th Place'],
              ['5 (QF)', 'Brazil', 6, 4, 1, 1, 12, 5, '+7', 'Quarter-Finalist'],
              ['6 (QF)', 'Germany', 6, 4, 1, 1, 13, 6, '+7', 'Quarter-Finalist'],
              ['7 (QF)', 'Portugal', 6, 4, 0, 2, 11, 7, '+4', 'Quarter-Finalist'],
              ['8 (QF)', 'Netherlands', 6, 3, 2, 1, 10, 6, '+4', 'Quarter-Finalist']
            ]
          },
          {
            year: '2022',
            winner: 'Argentina',
            runnerUp: 'France',
            score: '3–3 (a.e.t., 4–2 pens)',
            venue: 'Qatar (Final: Lusail Stadium, Lusail)',
            attendance: '88,966 (Final)',
            tableTitle: '2022 FIFA World Cup — Top 8 Final Standings',
            columns: ['Pos', 'National Team', 'P', 'W', 'D', 'L', 'GF', 'GA', 'GD', 'Result'],
            rows: [
              ['1 (Champ)', 'Argentina', 7, 4, 2, 1, 15, 8, '+7', 'Champion (4–2 pens)'],
              ['2 (RU)', 'France', 7, 5, 1, 1, 16, 8, '+8', 'Runner-up'],
              ['3', 'Croatia', 7, 2, 4, 1, 8, 7, '+1', '3rd Place (Beat Morocco 2–1)'],
              ['4', 'Morocco', 7, 3, 2, 2, 6, 5, '+1', '4th Place'],
              ['5 (QF)', 'Netherlands', 5, 3, 2, 0, 10, 4, '+6', 'Quarter-Finalist'],
              ['6 (QF)', 'England', 5, 3, 1, 1, 13, 4, '+9', 'Quarter-Finalist'],
              ['7 (QF)', 'Brazil', 5, 3, 1, 1, 8, 3, '+5', 'Quarter-Finalist'],
              ['8 (QF)', 'Portugal', 5, 3, 0, 2, 12, 6, '+6', 'Quarter-Finalist']
            ]
          },
          { year: '2018', winner: 'France', runnerUp: 'Croatia', score: '4–2', venue: 'Russia (Final: Luzhniki Stadium, Moscow)', attendance: '78,011' },
          { year: '2014', winner: 'Germany', runnerUp: 'Argentina', score: '1–0 (a.e.t.)', venue: 'Brazil (Final: Maracanã, Rio de Janeiro)', attendance: '74,738' },
          { year: '2010', winner: 'Spain', runnerUp: 'Netherlands', score: '1–0 (a.e.t.)', venue: 'South Africa (Final: Soccer City, Johannesburg)', attendance: '84,490' },
          { year: '2006', winner: 'Italy', runnerUp: 'France', score: '1–1 (5–3 pens)', venue: 'Germany (Final: Olympiastadion, Berlin)', attendance: '69,000' },
          { year: '2002', winner: 'Brazil', runnerUp: 'Germany', score: '2–0', venue: 'South Korea & Japan (Final: International Stadium, Yokohama)', attendance: '69,029' },
          { year: '1998', winner: 'France', runnerUp: 'Brazil', score: '3–0', venue: 'France (Final: Stade de France, Saint-Denis)', attendance: '75,000' },
          { year: '1994', winner: 'Brazil', runnerUp: 'Italy', score: '0–0 (3–2 pens)', venue: 'United States (Final: Rose Bowl, Pasadena)', attendance: '94,194' },
          { year: '1990', winner: 'West Germany', runnerUp: 'Argentina', score: '1–0', venue: 'Italy (Final: Stadio Olimpico, Rome)', attendance: '73,603' },
          { year: '1986', winner: 'Argentina', runnerUp: 'West Germany', score: '3–2', venue: 'Mexico (Final: Estadio Azteca, Mexico City)', attendance: '114,600' },
          { year: '1982', winner: 'Italy', runnerUp: 'West Germany', score: '3–1', venue: 'Spain (Final: Santiago Bernabéu, Madrid)', attendance: '90,000' },
          { year: '1978', winner: 'Argentina', runnerUp: 'Netherlands', score: '3–1 (a.e.t.)', venue: 'Argentina (Final: Estadio Monumental, Buenos Aires)', attendance: '71,483' },
          { year: '1974', winner: 'West Germany', runnerUp: 'Netherlands', score: '2–1', venue: 'West Germany (Final: Olympiastadion, Munich)', attendance: '75,200' },
          { year: '1970', winner: 'Brazil', runnerUp: 'Italy', score: '4–1', venue: 'Mexico (Final: Estadio Azteca, Mexico City)', attendance: '107,412' },
          { year: '1966', winner: 'England', runnerUp: 'West Germany', score: '4–2 (a.e.t.)', venue: 'England (Final: Wembley Stadium, London)', attendance: '96,924' },
          { year: '1962', winner: 'Brazil', runnerUp: 'Czechoslovakia', score: '3–1', venue: 'Chile (Final: Estadio Nacional, Santiago)', attendance: '68,679' },
          { year: '1958', winner: 'Brazil', runnerUp: 'Sweden', score: '5–2', venue: 'Sweden (Final: Råsunda Stadium, Solna)', attendance: '49,737' },
          { year: '1954', winner: 'West Germany', runnerUp: 'Hungary', score: '3–2', venue: 'Switzerland (Final: Wankdorf Stadium, Bern)', attendance: '62,500' },
          { year: '1950', winner: 'Uruguay', runnerUp: 'Brazil', score: '2–1 (Deciding match)', venue: 'Brazil (Maracanã, Rio de Janeiro)', attendance: '173,850' },
          { year: '1938', winner: 'Italy', runnerUp: 'Hungary', score: '4–2', venue: 'France (Final: Stade Olympique de Colombes, Paris)', attendance: '45,000' },
          { year: '1934', winner: 'Italy', runnerUp: 'Czechoslovakia', score: '2–1 (a.e.t.)', venue: 'Italy (Final: Stadio Nazionale PNF, Rome)', attendance: '55,000' },
          { year: '1930', winner: 'Uruguay', runnerUp: 'Argentina', score: '4–2 (Inaugural)', venue: 'Uruguay (Final: Estadio Centenario, Montevideo)', attendance: '68,346' }
        ]
      },

      // ===================== 14. FIFA CLUB WORLD CUP =====================
      {
        id: 'club-world-cup',
        name: 'FIFA Club World Cup',
        category: 'International Tournaments',
        org: 'FIFA',
        officialUrl: 'https://www.fifa.com/tournaments/mens/clubworldcup',
        type: 'tournament',
        recordHolder: 'Real Madrid (5)',
        description: 'International men\'s club football competition organized by FIFA, expanded to a 32-team quadrennial format in 2025.',
        editions: [
          {
            year: '2025',
            winner: 'Chelsea',
            runnerUp: 'Paris Saint-Germain',
            score: '3–0',
            venue: 'United States (32-Team Edition • Final: MetLife Stadium, East Rutherford, NJ)',
            attendance: '81,118 (Final)',
            tableTitle: '2025 FIFA Club World Cup (32 Teams) — Final Standings',
            columns: ['Pos', 'Club', 'Confederation', 'P', 'W', 'D', 'L', 'Result'],
            rows: [
              ['1 (Champ)', 'Chelsea', 'UEFA (England)', 7, 6, 0, 1, 'Champion (Beat PSG 3–0 in Final)'],
              ['2 (RU)', 'Paris Saint-Germain', 'UEFA (France)', 7, 5, 0, 2, 'Runner-up'],
              ['3 (SF)', 'Real Madrid', 'UEFA (Spain)', 6, 4, 1, 1, 'Semi-Finalist'],
              ['4 (SF)', 'Fluminense', 'CONMEBOL (Brazil)', 6, 3, 2, 1, 'Semi-Finalist'],
              ['5 (QF)', 'Bayern Munich', 'UEFA (Germany)', 5, 3, 0, 2, 'Quarter-Finalist'],
              ['6 (QF)', 'Borussia Dortmund', 'UEFA (Germany)', 5, 3, 1, 1, 'Quarter-Finalist'],
              ['7 (QF)', 'Palmeiras', 'CONMEBOL (Brazil)', 5, 2, 2, 1, 'Quarter-Finalist'],
              ['8 (QF)', 'Al-Hilal', 'AFC (Saudi Arabia)', 5, 2, 2, 1, 'Quarter-Finalist']
            ]
          },
          { year: '2023', winner: 'Manchester City', runnerUp: 'Fluminense', score: '4–0', venue: 'Saudi Arabia (King Abdullah Sports City, Jeddah)', attendance: '52,601' },
          { year: '2022', winner: 'Real Madrid', runnerUp: 'Al-Hilal', score: '5–3', venue: 'Morocco (Prince Moulay Abdellah Stadium, Rabat)', attendance: '44,439' },
          { year: '2021', winner: 'Chelsea', runnerUp: 'Palmeiras', score: '2–1 (a.e.t.)', venue: 'United Arab Emirates (Mohammed bin Zayed Stadium, Abu Dhabi)', attendance: '32,871' },
          { year: '2020', winner: 'Bayern Munich', runnerUp: 'UANL Tigres', score: '1–0', venue: 'Qatar (Education City Stadium, Al Rayyan)', attendance: '7,411' },
          { year: '2019', winner: 'Liverpool', runnerUp: 'Flamengo', score: '1–0 (a.e.t.)', venue: 'Qatar (Khalifa International Stadium, Doha)', attendance: '45,416' },
          { year: '2018', winner: 'Real Madrid', runnerUp: 'Al-Ain', score: '4–1', venue: 'United Arab Emirates (Zayed Sports City Stadium, Abu Dhabi)', attendance: '40,696' },
          { year: '2017', winner: 'Real Madrid', runnerUp: 'Grêmio', score: '1–0', venue: 'United Arab Emirates (Zayed Sports City Stadium, Abu Dhabi)', attendance: '41,094' },
          { year: '2016', winner: 'Real Madrid', runnerUp: 'Kashima Antlers', score: '4–2 (a.e.t.)', venue: 'Japan (International Stadium Yokohama)', attendance: '68,742' },
          { year: '2015', winner: 'FC Barcelona', runnerUp: 'River Plate', score: '3–0', venue: 'Japan (International Stadium Yokohama)', attendance: '66,853' },
          { year: '2014', winner: 'Real Madrid', runnerUp: 'San Lorenzo', score: '2–0', venue: 'Morocco (Stade de Marrakech, Marrakesh)', attendance: '38,345' },
          { year: '2013', winner: 'Bayern Munich', runnerUp: 'Raja Casablanca', score: '2–0', venue: 'Morocco (Stade de Marrakech, Marrakesh)', attendance: '37,774' },
          { year: '2012', winner: 'Corinthians', runnerUp: 'Chelsea', score: '1–0', venue: 'Japan (International Stadium Yokohama)', attendance: '68,275' },
          { year: '2011', winner: 'FC Barcelona', runnerUp: 'Santos', score: '4–0', venue: 'Japan (International Stadium Yokohama)', attendance: '68,166' },
          { year: '2010', winner: 'Inter Milan', runnerUp: 'TP Mazembe', score: '3–0', venue: 'United Arab Emirates (Zayed Sports City Stadium, Abu Dhabi)', attendance: '42,174' },
          { year: '2009', winner: 'FC Barcelona', runnerUp: 'Estudiantes', score: '2–1 (a.e.t.)', venue: 'United Arab Emirates (Zayed Sports City Stadium, Abu Dhabi)', attendance: '43,050' },
          { year: '2008', winner: 'Manchester United', runnerUp: 'LDU Quito', score: '1–0', venue: 'Japan (International Stadium Yokohama)', attendance: '68,682' },
          { year: '2007', winner: 'AC Milan', runnerUp: 'Boca Juniors', score: '4–2', venue: 'Japan (International Stadium Yokohama)', attendance: '68,263' },
          { year: '2006', winner: 'Internacional', runnerUp: 'FC Barcelona', score: '1–0', venue: 'Japan (International Stadium Yokohama)', attendance: '67,128' },
          { year: '2005', winner: 'São Paulo', runnerUp: 'Liverpool', score: '1–0', venue: 'Japan (International Stadium Yokohama)', attendance: '66,821' },
          { year: '2000', winner: 'Corinthians', runnerUp: 'Vasco da Gama', score: '0–0 (4–3 pens • Inaugural)', venue: 'Brazil (Maracanã, Rio de Janeiro)', attendance: '73,000' }
        ]
      }
    ];

    // DOM Elements
    const selectorBtn = document.getElementById('tournamentSelectorBtn');
    const pickerPanel = document.getElementById('pickerPanel');
    const pickerGrid = document.getElementById('pickerGrid');
    const selectorCategory = document.getElementById('selectorCategory');
    const selectorCurrentName = document.getElementById('selectorCurrentName');
    const officialSourceLink = document.getElementById('officialSourceLink');
    const officialSourceText = document.getElementById('officialSourceText');

    const yearInput = document.getElementById('yearInput');
    const yearClearBtn = document.getElementById('yearClearBtn');

    const bannerTitle = document.getElementById('bannerTitle');
    const bannerDesc = document.getElementById('bannerDesc');
    const statEditions = document.getElementById('statEditions');
    const statRecord = document.getElementById('statRecord');
    const statBody = document.getElementById('statBody');
    const resultsSummary = document.getElementById('resultsSummary');
    const editionsList = document.getElementById('editionsList');

    const detailModal = document.getElementById('detailModal');
    const modalKicker = document.getElementById('modalKicker');
    const modalTitle = document.getElementById('modalTitle');
    const modalBody = document.getElementById('modalBody');
    const modalCloseBtn = document.getElementById('modalCloseBtn');

    let activeCompetitionId = COMPETITIONS[0].id;
    let yearQuery = '';

    // Render Dropdown Grid grouped by Category
    function renderPicker() {
      const groups = {};
      COMPETITIONS.forEach(comp => {
        if (!groups[comp.category]) groups[comp.category] = [];
        groups[comp.category].push(comp);
      });

      pickerGrid.innerHTML = Object.entries(groups).map(([cat, items]) => `
        <div class="picker-group">
          <div class="picker-group-title">${cat}</div>
          <div class="picker-list">
            ${items.map(item => `
              <button
                type="button"
                class="picker-item ${item.id === activeCompetitionId ? 'active' : ''}"
                data-comp-id="${item.id}"
              >
                <span class="picker-item-name">${item.name}</span>
                <span class="picker-item-org">${item.org}</span>
              </button>
            `).join('')}
          </div>
        </div>
      `).join('');

      pickerGrid.querySelectorAll('.picker-item').forEach(btn => {
        btn.addEventListener('click', () => {
          activeCompetitionId = btn.dataset.compId;
          togglePicker(false);
          renderPicker();
          renderActiveCompetition();
        });
      });
    }

    function togglePicker(forceState) {
      const isOpen = typeof forceState === 'boolean'
        ? forceState
        : !pickerPanel.classList.contains('open');
      pickerPanel.classList.toggle('open', isOpen);
      selectorBtn.setAttribute('aria-expanded', String(isOpen));
    }

    // Render Main List for Active Competition & Year Filter
    function renderActiveCompetition() {
      const comp = COMPETITIONS.find(c => c.id === activeCompetitionId) || COMPETITIONS[0];

      // Update Top Bar & Official Source Attribution
      selectorCategory.textContent = `${comp.category.toUpperCase()} • ${comp.org.toUpperCase()}`;
      selectorCurrentName.textContent = comp.name;
      officialSourceLink.href = comp.officialUrl;
      officialSourceText.textContent = `OFFICIAL ARCHIVE: ${comp.org.toUpperCase()}`;

      // Update Banner
      bannerTitle.textContent = comp.name;
      bannerDesc.textContent = comp.description;
      statEditions.textContent = comp.editions.length;
      statRecord.textContent = comp.recordHolder;
      statBody.textContent = comp.org;

      // Filter by Year
      const trimmed = yearQuery.trim().toLowerCase();
      yearClearBtn.classList.toggle('visible', trimmed.length > 0);

      const filtered = trimmed
        ? comp.editions.filter(ed => ed.year.toLowerCase().includes(trimmed))
        : comp.editions;

      if (trimmed) {
        resultsSummary.innerHTML = `Showing <strong>${filtered.length}</strong> edition(s) matching year "<strong>${escapeHtml(yearQuery.trim())}</strong>".`;
      } else {
        resultsSummary.innerHTML = `Showing all <strong>${filtered.length}</strong> verified editions (newest first). Scroll down or insert a year above.`;
      }

      if (filtered.length === 0) {
        editionsList.innerHTML = `
          <div class="empty-state">
            <h3>No edition found for "${escapeHtml(yearQuery.trim())}" in ${comp.name}</h3>
            <p>Try searching another year (e.g., 2026, 2024, 2018, 1998) or click "Clear Year" to browse all editions.</p>
          </div>
        `;
        return;
      }

      const isIndividual = comp.type === 'individual';

      editionsList.innerHTML = filtered.map((ed, idx) => {
        const col1Label = isIndividual ? 'Winner (1st)' : 'Champion';
        const col2Label = isIndividual ? 'Runner-up (2nd)' : 'Runner-up';
        const col3Label = isIndividual ? '2nd Runner-up (3rd)' : (comp.type === 'league' ? 'Format & Host' : 'Final & Host Venue');

        const col2Val = isIndividual ? `${ed.runnerUp}` : ed.runnerUp;
        const col3Val = isIndividual
          ? `${ed.third}`
          : `${ed.score ? ed.score + ' • ' : ''}${ed.venue}`;

        return `
          <button type="button" class="edition-card" data-year="${escapeHtml(ed.year)}">
            <div class="edition-year">${escapeHtml(ed.year)}</div>
            <div class="col-block">
              <span class="col-label">${col1Label}</span>
              <span class="winner-name">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
                ${escapeHtml(ed.winner)}
              </span>
            </div>
            <div class="col-block runner-col">
              <span class="col-label">${col2Label}</span>
              <span class="runner-name">${escapeHtml(col2Val)}</span>
            </div>
            <div class="col-block venue-col">
              <span class="col-label">${col3Label}</span>
              <span class="venue-name">${escapeHtml(col3Val)}</span>
            </div>
            <div class="inspect-cta">
              ${isIndividual ? 'Full Podium' : 'Table & Host'}
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><polyline points="9 18 15 12 9 6"/></svg>
            </div>
          </button>
        `;
      }).join('');

      editionsList.querySelectorAll('.edition-card').forEach(card => {
        card.addEventListener('click', () => {
          const ed = comp.editions.find(item => item.year === card.dataset.year);
          if (ed) openEditionModal(comp, ed);
        });
      });
    }

    // Open Detailed Inspection Modal
    function openEditionModal(comp, ed) {
      modalKicker.textContent = `${ed.year} EDITION • ${comp.name.toUpperCase()} (${comp.org.toUpperCase()})`;

      if (comp.type === 'individual') {
        modalTitle.textContent = `${ed.year} ${comp.name} — Official Podium`;
        modalBody.innerHTML = `
          <div class="podium-grid">
            <div class="podium-card rank-1">
              <span class="rank-badge">1st Place &bull; Winner</span>
              <div class="podium-player">${escapeHtml(ed.winner)}</div>
              <div class="podium-club">${escapeHtml(ed.winnerClub || '')}</div>
              <div class="podium-metric">${escapeHtml(ed.stat || 'Official Winner')}</div>
            </div>
            <div class="podium-card rank-2">
              <span class="rank-badge">2nd Place &bull; Runner-up</span>
              <div class="podium-player">${escapeHtml(ed.runnerUp)}</div>
              <div class="podium-club">${escapeHtml(ed.runnerUpClub || '')}</div>
              <div class="podium-metric">${escapeHtml(ed.secondStat || '2nd Place')}</div>
            </div>
            <div class="podium-card rank-3">
              <span class="rank-badge">3rd Place &bull; 2nd Runner-up</span>
              <div class="podium-player">${escapeHtml(ed.third)}</div>
              <div class="podium-club">${escapeHtml(ed.thirdClub || '')}</div>
              <div class="podium-metric">${escapeHtml(ed.thirdStat || '3rd Place')}</div>
            </div>
          </div>

          <div class="venue-box">
            <div>
              <div class="venue-item-label">Ceremony / Host Location</div>
              <div class="venue-item-val">${escapeHtml(ed.venue || 'Official Gala')}</div>
            </div>
            <div>
              <div class="venue-item-label">Governing Body</div>
              <div class="venue-item-val">${escapeHtml(comp.org)}</div>
            </div>
          </div>

          <div class="modal-footer-note">
            <span>Footy Finder &bull; Verified against ${escapeHtml(comp.org)} official historical records.</span>
            <a class="official-pill" href="${comp.officialUrl}" target="_blank" rel="noopener noreferrer">Verify on Official Website &rarr;</a>
          </div>
        `;
      } else {
        modalTitle.textContent = `${ed.year} ${comp.name} — Standings & Venue`;

        // Build standings table (either full multi-team table or structured championship summary table)
        const columns = ed.columns || ['Standing', 'Club / National Team', 'Final Result / Points'];
        const rows = ed.rows || [
          ['1 (Champion)', ed.winner, ed.score || 'Champions'],
          ['2 (Runner-up)', ed.runnerUp, 'Finalist / Runner-up']
        ];

        const tableHtml = `
          <div class="table-section-title">
            <span>${escapeHtml(ed.tableTitle || `${ed.year} ${comp.name} — Tournament Table & Results`)}</span>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  ${columns.map((col, i) => `<th class="${i >= 2 && columns.length > 4 ? 'num-col' : ''}">${escapeHtml(col)}</th>`).join('')}
                </tr>
              </thead>
              <tbody>
                ${rows.map((row, rIdx) => `
                  <tr class="${rIdx === 0 ? 'champ-row' : ''}">
                    ${row.map((cell, cIdx) => {
                      const isLastPts = columns.length > 4 && cIdx === columns.length - 1;
                      const isNum = columns.length > 4 && cIdx >= 2 && !isLastPts;
                      const cls = isLastPts ? 'pts-col' : (isNum ? 'num-col' : '');
                      return `<td class="${cls}">${escapeHtml(String(cell))}</td>`;
                    }).join('')}
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        `;

        modalBody.innerHTML = `
          <div class="venue-box">
            <div>
              <div class="venue-item-label">Where It Was Held (Host / Stadium)</div>
              <div class="venue-item-val">${escapeHtml(ed.venue)}</div>
            </div>
            <div>
              <div class="venue-item-label">Champion &amp; Deciding Result</div>
              <div class="venue-item-val" style="color: var(--gold-bright);">${escapeHtml(ed.winner)} (${escapeHtml(ed.score || 'Champions')})</div>
            </div>
            ${ed.attendance ? `
              <div>
                <div class="venue-item-label">Official Final Attendance</div>
                <div class="venue-item-val">${escapeHtml(ed.attendance)}</div>
              </div>
            ` : ''}
          </div>

          ${tableHtml}

          <div class="modal-footer-note">
            <span>Footy Finder Official Archive &bull; ${escapeHtml(comp.org)}</span>
            <a class="official-pill" href="${comp.officialUrl}" target="_blank" rel="noopener noreferrer">Open Official ${escapeHtml(comp.org)} Archive &rarr;</a>
          </div>
        `;
      }

      detailModal.classList.add('open');
      document.body.style.overflow = 'hidden';
    }

    function closeEditionModal() {
      detailModal.classList.remove('open');
      document.body.style.overflow = '';
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // Event Listeners
    selectorBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      togglePicker();
    });

    document.addEventListener('click', (e) => {
      if (pickerPanel.classList.contains('open') && !pickerPanel.contains(e.target) && !selectorBtn.contains(e.target)) {
        togglePicker(false);
      }
    });

    yearInput.addEventListener('input', (e) => {
      yearQuery = e.target.value;
      renderActiveCompetition();
    });

    yearClearBtn.addEventListener('click', () => {
      yearQuery = '';
      yearInput.value = '';
      yearInput.focus();
      renderActiveCompetition();
    });

    modalCloseBtn.addEventListener('click', closeEditionModal);

    detailModal.addEventListener('click', (e) => {
      if (e.target === detailModal) closeEditionModal();
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        if (detailModal.classList.contains('open')) closeEditionModal();
        else if (pickerPanel.classList.contains('open')) togglePicker(false);
      }
    });

    // Initialize App
    renderPicker();
    renderActiveCompetition();
  </script>
</body>
</html>
