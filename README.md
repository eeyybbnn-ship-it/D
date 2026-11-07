<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>CEFR A1 • 30-Day English Dialogues</title>
  <style>
    :root {
      --bg-primary: #0f172a;
      --bg-secondary: #1e293b;
      --bg-card: #1e293b;
      --bg-card-hover: #26354d;
      --bg-elevated: #334155;
      --border-subtle: rgba(148, 163, 184, 0.14);
      --border-focus: rgba(99, 102, 241, 0.55);
      --text-primary: #f8fafc;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --indigo-primary: #6366f1;
      --indigo-glow: rgba(99, 102, 241, 0.25);
      --indigo-soft: rgba(99, 102, 241, 0.14);
      --amber-primary: #f59e0b;
      --amber-bright: #fbbf24;
      --amber-soft: rgba(245, 158, 11, 0.16);
      --amber-border: rgba(245, 158, 11, 0.42);
      --emerald-accent: #10b981;
      --radius-lg: 18px;
      --radius-md: 14px;
      --radius-sm: 10px;
      --shadow-card: 0 8px 24px -4px rgba(2, 6, 23, 0.5);
      --shadow-bar: 0 -8px 32px rgba(2, 6, 23, 0.78);
      --transition-fast: 0.18s cubic-bezier(0.4, 0, 0.2, 1);
      --transition-smooth: 0.28s cubic-bezier(0.16, 1, 0.3, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      height: 100%;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.5;
      overflow-x: hidden;
      user-select: none;
    }

    /* App Container */
    .app-shell {
      max-width: 600px;
      margin: 0 auto;
      min-height: 100vh;
      position: relative;
      padding-bottom: 195px;
      background: radial-gradient(circle at 50% 0%, rgba(99, 102, 241, 0.12), transparent 55%), var(--bg-primary);
    }

    /* Screen Transitions */
    .screen {
      display: none;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity var(--transition-smooth), transform var(--transition-smooth);
    }

    .screen.active {
      display: block;
      opacity: 1;
      transform: translateY(0);
    }

    /* Sticky Top Header */
    .top-header {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border-subtle);
      padding: 16px 18px 14px;
    }

    .brand-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--indigo-soft);
      color: #a5b4fc;
      border: 1px solid rgba(99, 102, 241, 0.3);
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 6px;
    }

    .app-title {
      font-size: 1.3rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text-primary);
    }

    .app-subtitle {
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .stats-pill {
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 8px 12px;
      text-align: center;
      min-width: 78px;
    }

    .stats-pill .num {
      display: block;
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--amber-bright);
    }

    .stats-pill .lbl {
      font-size: 0.68rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    /* Filter Bar */
    .filter-bar {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding: 12px 18px 4px;
      scrollbar-width: none;
    }

    .filter-bar::-webkit-scrollbar {
      display: none;
    }

    .stage-tab {
      background: var(--bg-secondary);
      color: var(--text-secondary);
      border: 1px solid var(--border-subtle);
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      white-space: nowrap;
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .stage-tab.active {
      background: var(--indigo-primary);
      color: #ffffff;
      border-color: var(--indigo-primary);
      box-shadow: 0 4px 12px var(--indigo-glow);
    }

    /* Directory List (Screen 1) */
    .days-list {
      padding: 12px 16px 24px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .day-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 15px 16px;
      display: flex;
      align-items: center;
      gap: 14px;
      cursor: pointer;
      box-shadow: var(--shadow-card);
      transition: transform var(--transition-fast), border-color var(--transition-fast), background-color var(--transition-fast);
    }

    .day-card:hover {
      background: var(--bg-card-hover);
      border-color: var(--border-focus);
    }

    .day-card:active {
      transform: scale(0.985);
    }

    .day-num-badge {
      width: 48px;
      height: 48px;
      border-radius: 14px;
      background: linear-gradient(135deg, rgba(99, 102, 241, 0.24), rgba(79, 70, 229, 0.1));
      border: 1px solid rgba(99, 102, 241, 0.35);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .day-num-badge span:first-child {
      font-size: 0.62rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: #a5b4fc;
      font-weight: 700;
      line-height: 1;
    }

    .day-num-badge span:last-child {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--text-primary);
      line-height: 1.15;
    }

    .day-card-body {
      flex: 1;
      min-width: 0;
    }

    .day-card-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 3px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .day-card-summary {
      font-size: 0.8rem;
      color: var(--text-muted);
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .day-card-meta {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 6px;
      flex-shrink: 0;
    }

    .word-count-pill {
      background: var(--amber-soft);
      color: var(--amber-bright);
      border: 1px solid var(--amber-border);
      font-size: 0.72rem;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .chevron-icon {
      color: var(--text-muted);
      width: 18px;
      height: 18px;
    }

    /* Screen 2: Detail Header */
    .detail-header {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(15, 23, 42, 0.9);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border-subtle);
      padding: 12px 16px;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .back-btn {
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      height: 40px;
      padding: 0 13px;
      border-radius: 12px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: all var(--transition-fast);
      flex-shrink: 0;
    }

    .back-btn:hover {
      background: var(--bg-elevated);
      border-color: var(--border-focus);
    }

    .back-btn:active {
      transform: scale(0.95);
    }

    .detail-title-wrap {
      flex: 1;
      min-width: 0;
    }

    .detail-day-label {
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: #a5b4fc;
    }

    .detail-title {
      font-size: 1.02rem;
      font-weight: 800;
      color: var(--text-primary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .nav-day-btns {
      display: flex;
      gap: 6px;
    }

    .icon-nav-btn {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .icon-nav-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    .icon-nav-btn:not(:disabled):hover {
      background: var(--bg-elevated);
      color: #fff;
    }

    /* Detail Content Container */
    .detail-content {
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    /* Section Card */
    .section-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 16px;
      box-shadow: var(--shadow-card);
    }

    .section-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .section-label {
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .section-hint {
      font-size: 0.74rem;
      color: var(--amber-bright);
      font-weight: 600;
    }

    /* Target Word Chips */
    .chips-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .word-chip {
      background: rgba(15, 23, 42, 0.65);
      border: 1px solid rgba(148, 163, 184, 0.22);
      color: var(--text-primary);
      padding: 8px 13px;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .word-chip:hover {
      border-color: var(--amber-primary);
      background: var(--amber-soft);
    }

    .word-chip:active {
      transform: scale(0.95);
    }

    .word-chip.active-word {
      background: var(--amber-soft);
      border-color: var(--amber-primary);
      color: var(--amber-bright);
      box-shadow: 0 0 0 2px rgba(245, 158, 11, 0.2);
    }

    .chip-speaker {
      width: 15px;
      height: 15px;
      color: var(--amber-primary);
      flex-shrink: 0;
    }

    /* Chat Bubble Script */
    .chat-list {
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .chat-row {
      display: flex;
      align-items: flex-end;
      gap: 10px;
    }

    .chat-row.speaker-b {
      flex-direction: row-reverse;
    }

    .avatar {
      width: 34px;
      height: 34px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.78rem;
      font-weight: 800;
      flex-shrink: 0;
    }

    .speaker-a .avatar {
      background: rgba(99, 102, 241, 0.2);
      color: #a5b4fc;
      border: 1px solid rgba(99, 102, 241, 0.4);
    }

    .speaker-b .avatar {
      background: rgba(16, 185, 129, 0.18);
      color: #6ee7b7;
      border: 1px solid rgba(16, 185, 129, 0.35);
    }

    .chat-bubble {
      max-width: 84%;
      padding: 12px 15px;
      border-radius: 16px;
      font-size: 0.98rem;
      line-height: 1.6;
      position: relative;
      border: 1px solid var(--border-subtle);
    }

    .speaker-a .chat-bubble {
      background: rgba(30, 41, 59, 0.95);
      border-bottom-left-radius: 4px;
      color: var(--text-primary);
    }

    .speaker-b .chat-bubble {
      background: rgba(49, 46, 129, 0.38);
      border-color: rgba(99, 102, 241, 0.28);
      border-bottom-right-radius: 4px;
      color: var(--text-primary);
    }

    .speaker-name {
      font-size: 0.68rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      margin-bottom: 4px;
      display: block;
    }

    .speaker-a .speaker-name {
      color: #818cf8;
    }

    .speaker-b .speaker-name {
      color: #34d399;
      text-align: right;
    }

    /* Highlighted Target Word inside Dialogue */
    .target-word {
      color: var(--amber-bright);
      background: var(--amber-soft);
      border: 1px solid var(--amber-border);
      padding: 1px 7px;
      margin: 0 1px;
      border-radius: 7px;
      font-weight: 700;
      cursor: pointer;
      display: inline-block;
      transition: all var(--transition-fast);
    }

    .target-word:hover {
      background: rgba(245, 158, 11, 0.28);
      transform: translateY(-1px);
    }

    .target-word:active,
    .target-word.active-word {
      background: var(--amber-primary);
      color: #0f172a;
      border-color: var(--amber-bright);
      box-shadow: 0 0 12px rgba(245, 158, 11, 0.5);
    }

    /* Persistent Floating Bottom Audio Player Bar */
    .audio-player-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 50;
      background: rgba(15, 23, 42, 0.96);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border-top: 1px solid rgba(99, 102, 241, 0.32);
      box-shadow: var(--shadow-bar);
      padding: 12px 16px calc(12px + env(safe-area-inset-bottom, 0px));
      transition: transform var(--transition-smooth);
    }

    .player-inner {
      max-width: 568px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .player-top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .word-display-box {
      flex: 1;
      min-width: 0;
      background: rgba(30, 41, 59, 0.9);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 8px 13px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .word-pair {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      min-width: 0;
    }

    .player-en-word {
      font-size: 1.1rem;
      font-weight: 800;
      color: var(--amber-bright);
      letter-spacing: -0.01em;
    }

    .player-dot {
      color: var(--text-muted);
      font-weight: 700;
    }

    .player-ar-word {
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--text-primary);
      direction: rtl;
      font-family: Tahoma, "Segoe UI", Arial, sans-serif;
    }

    .audio-status-tag {
      font-size: 0.68rem;
      color: var(--text-muted);
      white-space: nowrap;
      padding: 2px 7px;
      border-radius: 6px;
      background: rgba(15, 23, 42, 0.6);
    }

    .replay-btn {
      background: linear-gradient(135deg, var(--indigo-primary), #4f46e5);
      color: #ffffff;
      border: none;
      height: 44px;
      padding: 0 16px;
      border-radius: 12px;
      font-size: 0.86rem;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      cursor: pointer;
      box-shadow: 0 4px 14px var(--indigo-glow);
      transition: all var(--transition-fast);
      flex-shrink: 0;
    }

    .replay-btn:hover {
      filter: brightness(1.08);
    }

    .replay-btn:active {
      transform: scale(0.95);
    }

    .replay-btn.playing {
      background: linear-gradient(135deg, var(--amber-primary), #d97706);
      color: #0f172a;
    }

    /* Speed Controls Row */
    .player-controls-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .speed-presets {
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .speed-btn {
      background: var(--bg-secondary);
      color: var(--text-secondary);
      border: 1px solid var(--border-subtle);
      padding: 5px 9px;
      border-radius: 8px;
      font-size: 0.74rem;
      font-weight: 700;
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .speed-btn.active {
      background: var(--indigo-soft);
      color: #a5b4fc;
      border-color: var(--indigo-primary);
    }

    .slider-wrap {
      flex: 1;
      min-width: 135px;
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-subtle);
      padding: 5px 10px;
      border-radius: 8px;
    }

    .slider-label {
      font-size: 0.72rem;
      color: var(--text-muted);
      font-weight: 700;
      min-width: 36px;
      text-align: right;
    }

    .speed-slider {
      flex: 1;
      -webkit-appearance: none;
      appearance: none;
      height: 5px;
      border-radius: 999px;
      background: var(--bg-elevated);
      outline: none;
    }

    .speed-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: var(--amber-bright);
      border: 2px solid #0f172a;
      cursor: pointer;
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.5);
    }

    .speed-slider::-moz-range-thumb {
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: var(--amber-bright);
      border: 2px solid #0f172a;
      cursor: pointer;
    }

    @media (max-width: 420px) {
      .player-controls-row {
        flex-direction: column;
        align-items: stretch;
      }
      .speed-presets {
        justify-content: space-between;
      }
      .speed-btn {
        flex: 1;
        text-align: center;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- SCREEN 1: 30-DAY DIRECTORY -->
    <main id="home-screen" class="screen active">
      <header class="top-header">
        <div class="brand-row">
          <div>
            <div class="brand-badge">CEFR A1 Curriculum</div>
            <h1 class="app-title">30-Day English Dialogues</h1>
            <p class="app-subtitle">Tap any day to practice active recall & native audio</p>
          </div>
          <div class="stats-pill">
            <span class="num" id="total-words-stat">243</span>
            <span class="lbl">A1 Words</span>
          </div>
        </div>
      </header>

      <nav class="filter-bar" aria-label="Curriculum Stages">
        <button class="stage-tab active" data-stage="all">All 30 Days</button>
        <button class="stage-tab" data-stage="1">Days 1–10 • Core</button>
        <button class="stage-tab" data-stage="2">Days 11–20 • Routine</button>
        <button class="stage-tab" data-stage="3">Days 21–30 • Functional</button>
      </nav>

      <section id="days-directory" class="days-list" aria-label="30-Day Directory"></section>
    </main>

    <!-- SCREEN 2: DIALOGUE DETAIL VIEW -->
    <section id="detail-screen" class="screen" aria-live="polite">
      <header class="detail-header">
        <button id="back-btn" class="back-btn" type="button" aria-label="Back to 30-Day Directory">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <path d="M15 18l-6-6 6-6"/>
          </svg>
          <span>Back</span>
        </button>

        <div class="detail-title-wrap">
          <div id="detail-day-label" class="detail-day-label">DAY 1 • STAGE 1</div>
          <h2 id="detail-title" class="detail-title">Morning Breakfast at Home</h2>
        </div>

        <div class="nav-day-btns">
          <button id="prev-day-btn" class="icon-nav-btn" type="button" title="Previous Day" aria-label="Previous Day">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
              <path d="M15 18l-6-6 6-6"/>
            </svg>
          </button>
          <button id="next-day-btn" class="icon-nav-btn" type="button" title="Next Day" aria-label="Next Day">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
              <path d="M9 18l6-6-6-6"/>
            </svg>
          </button>
        </div>
      </header>

      <div class="detail-content">
        <!-- Top Section: Target Learning Goals -->
        <div class="section-card">
          <div class="section-header">
            <span class="section-label">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2"/>
              </svg>
              Target Learning Goals (<span id="target-count-label">9</span>)
            </span>
            <span class="section-hint">Tap word for Arabic & Audio</span>
          </div>
          <div id="target-chips-container" class="chips-grid"></div>
        </div>

        <!-- Bottom Section: Dialogue Script -->
        <div class="section-card">
          <div class="section-header">
            <span class="section-label">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
              </svg>
              Interactive Dialogue Script
            </span>
            <span class="section-hint">Tap highlighted words</span>
          </div>
          <div id="dialogue-chat-container" class="chat-list"></div>
        </div>
      </div>
    </section>
  </div>

  <!-- PERSISTENT FLOATING AUDIO & SPEED PLAYER (BOTTOM BAR) -->
  <aside id="audio-player-bar" class="audio-player-bar" aria-label="Audio & Translation Player">
    <div class="player-inner">
      <div class="player-top-row">
        <div class="word-display-box">
          <div class="word-pair">
            <span id="player-en" class="player-en-word">breakfast</span>
            <span class="player-dot">•</span>
            <span id="player-ar" class="player-ar-word">إفطار</span>
          </div>
          <span id="audio-status" class="audio-status-tag">Ready</span>
        </div>

        <button id="replay-btn" class="replay-btn" type="button">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/>
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"/>
            <path d="M19.07 4.93a10 10 0 0 1 0 14.14"/>
          </svg>
          <span>Replay</span>
        </button>
      </div>

      <div class="player-controls-row">
        <div class="speed-presets" role="group" aria-label="Playback Speed Presets">
          <button type="button" class="speed-btn" data-speed="0.4">[0.4x]</button>
          <button type="button" class="speed-btn" data-speed="0.5">[0.5x]</button>
          <button type="button" class="speed-btn" data-speed="0.75">[0.75x]</button>
          <button type="button" class="speed-btn active" data-speed="1.0">[1.0x]</button>
        </div>

        <div class="slider-wrap">
          <input
            id="speed-slider"
            class="speed-slider"
            type="range"
            min="0.3"
            max="1.5"
            step="0.05"
            value="1.0"
            aria-label="Precision playback speed"
          />
          <span id="speed-value-display" class="slider-label">1.00x</span>
        </div>
      </div>
    </div>
  </aside>

  <script>
    (function () {
      "use strict";

      /* ==========================================================================
         1. COMPLETE ARABIC DICTIONARY FOR ALL 243 TARGET A1 WORDS
         ========================================================================== */
      const ARABIC_TRANSLATIONS = {
        "a": "أداة نكرة (واحد)",
        "an": "أداة نكرة (قبل حرف متحرك)",
        "about": "عن / حول",
        "above": "فوق / أعلى",
        "across": "عبر / في الجهة المقابلة",
        "action": "حركة / حدث",
        "activity": "نشاط",
        "actor": "ممثل",
        "actress": "ممثلة",
        "add": "يضيف",
        "address": "عنوان",
        "adult": "بالغ / راشد",
        "advice": "نصيحة",
        "afraid": "خائف",
        "after": "بعد",
        "afternoon": "بعد الظهر",
        "again": "مرة أخرى",
        "age": "عمر",
        "ago": "مضى / قبل",
        "agree": "يوافق / يتفق",
        "air": "هواء",
        "airport": "مطار",
        "all": "كل / جميع",
        "also": "أيضاً",
        "always": "دائماً",
        "amazing": "مذهل / رائع",
        "and": "و",
        "angry": "غاضب",
        "animal": "حيوان",
        "another": "آخر / أخرى",
        "answer": "يجيب / إجابة",
        "any": "أي",
        "anyone": "أي شخص",
        "anything": "أي شيء",
        "apartment": "شقة",
        "apple": "تفاحة",
        "April": "أبريل (نيسان)",
        "area": "منطقة",
        "arm": "ذراع",
        "around": "حوالي / حول",
        "arrive": "يصل",
        "art": "فن",
        "article": "مقال",
        "artist": "فنان",
        "as": "كـ / بصفتنا",
        "ask": "يسأل",
        "at": "في / عند",
        "August": "أغسطس (آب)",
        "aunt": "عمة / خالة",
        "fall": "فصل الخريف",
        "away": "بعيداً",
        "baby": "طفل رضيع",
        "back": "عودة / خلف",
        "bad": "سيئ / مؤلم",
        "bag": "حقيبة",
        "ball": "كرة",
        "banana": "موزة",
        "band": "فرقة موسيقية",
        "bank": "بنك / مصرف",
        "bath": "حمام / استحمام",
        "bathroom": "دورة مياه / حمام",
        "be": "يكون",
        "beach": "شاطئ",
        "beautiful": "جميل",
        "because": "لأن",
        "become": "يصبح",
        "bed": "سرير",
        "bedroom": "غرفة نوم",
        "beer": "شراب الشعير / جعة",
        "before": "قبل",
        "begin": "يبدأ",
        "beginning": "بداية",
        "behind": "خلف / وراء",
        "believe": "يصدق / يعتقد",
        "below": "تحت / أسفل",
        "best": "الأفضل",
        "better": "أفضل / بتحسن",
        "between": "بين",
        "bicycle": "دراجة هوائية",
        "big": "كبير",
        "bike": "دراجة",
        "bill": "فاتورة / ورقة نقدية",
        "bird": "طائر / عصفور",
        "birthday": "عيد ميلاد",
        "black": "أسود",
        "blog": "مدونة إلكترونية",
        "blonde": "أشقر",
        "blue": "أزرق",
        "boat": "قارب",
        "body": "جسم",
        "book": "كتاب",
        "boot": "حذاء طويل الرقبة",
        "bored": "يشعر بالملل",
        "boring": "ممل",
        "born": "مولود / وُلِد",
        "both": "كلاهما",
        "bottle": "زجاجة / قارورة",
        "box": "صندوق / علبة",
        "boy": "ولد",
        "boyfriend": "صديق / حبيب",
        "bread": "خبز",
        "break": "استراحة",
        "breakfast": "إفطار",
        "bring": "يحضر",
        "brother": "أخ",
        "brown": "بني",
        "build": "يبني",
        "building": "مبنى",
        "bus": "حافلة / باص",
        "business": "أعمال / تجارة",
        "busy": "مزدحم / مشغول",
        "but": "لكن",
        "butter": "زبدة",
        "buy": "يشتري",
        "by": "بواسطة / عبر",
        "bye": "مع السلامة",
        "cafe": "مقهى",
        "cake": "كعكة",
        "call": "يتصل",
        "camera": "كاميرا",
        "can": "يستطيع",
        "cannot": "لا يستطيع",
        "capital": "عاصمة",
        "car": "سيارة",
        "card": "بطاقة",
        "career": "مسيرة مهنية",
        "carrot": "جزرة",
        "carry": "يحمل",
        "cat": "قطة",
        "CD": "قرص مدمج (CD)",
        "cent": "سنت (عملة صغيرة)",
        "center": "وسط / مركز",
        "century": "قرن (100 عام)",
        "chair": "كرسي",
        "change": "باقي النقود / تغيير",
        "chart": "رسم بياني",
        "cheap": "رخيص",
        "check": "يتحقق / يفحص",
        "cheese": "جبن",
        "chicken": "دجاج",
        "child": "طفل",
        "chocolate": "شوكولاتة",
        "choose": "يختار",
        "movie theater": "صالة سينما",
        "city": "مدينة",
        "class": "حصة / صف",
        "classroom": "غرفة الصف",
        "clean": "نظيف",
        "climb": "يتسلق",
        "clock": "ساعة حائط",
        "close": "يغلق",
        "clothes": "ملابس",
        "club": "نادٍ",
        "coat": "معطف",
        "coffee": "قهوة",
        "cold": "بارد",
        "college": "كلية / جامعة",
        "color": "لون",
        "come": "يأتي",
        "common": "شائع",
        "company": "شركة",
        "compare": "يقارن",
        "complete": "يكمل",
        "computer": "حاسوب / كمبيوتر",
        "concert": "حفلة موسيقية",
        "conversation": "محادثة",
        "cook": "يطبخ",
        "cooking": "الطبخ",
        "cool": "معتدل البرودة / لطيف",
        "correct": "صحيح",
        "cost": "يكلف / تكلفة",
        "could": "يمكن / استطاع",
        "country": "ريف / بلد",
        "course": "دورة تدريبية",
        "cousin": "ابن أو ابنة العم/الخال",
        "cow": "بقرة",
        "cream": "كريمة / قشطة",
        "create": "يبتكر / يصنع",
        "culture": "ثقافة",
        "cup": "فنجان / كوب",
        "customer": "زبون / عميل",
        "cut": "جرح / يقطع",
        "dad": "أب",
        "dance": "يرقص / رقصة",
        "dancer": "راقص",
        "dancing": "الرقص",
        "dangerous": "خطير",
        "dark": "مظلم",
        "date": "تاريخ",
        "daughter": "ابنة",
        "day": "يوم",
        "dear": "عزيز / غالٍ",
        "December": "ديسمبر (كانون الأول)",
        "decide": "يقرر",
        "delicious": "لذيذ",
        "describe": "يصف",
        "description": "وصف",
        "design": "تصميم",
        "desk": "مكتب / طاولة دراسة",
        "detail": "تفصيل",
        "dialogue": "حوار",
        "dictionary": "قاموس",
        "die": "يموت",
        "diet": "نظام غذائي / حمية",
        "difference": "فرق / اختلاف",
        "different": "مختلف",
        "difficult": "صعب",
        "dinner": "عشاء",
        "dirty": "متسخ",
        "discuss": "يناقش",
        "dish": "طبق / وجبة",
        "do": "يفعل",
        "doctor": "طبيب",
        "dog": "كلب",
        "dollar": "دولار",
        "door": "باب",
        "down": "إلى الأسفل",
        "downstairs": "الطابق السفلي",
        "draw": "يرسم",
        "dress": "فستان",
        "drink": "يشرب",
        "drive": "يقود",
        "driver": "سائق",
        "during": "خلال / أثناء",
        "DVD": "قرص فيديو (DVD)",
        "each": "كل",
        "ear": "أذن",
        "early": "مبكراً",
        "east": "شرق",
        "easy": "سهل",
        "eat": "يأكل",
        "egg": "بيضة",
        "eight": "ثمانية (8)",
        "eighteen": "ثمانية عشر (18)",
        "eighty": "ثمانون (80)",
        "elephant": "فيل",
        "eleven": "أحد عشر (11)",
        "else": "آخر / غير ذلك",
        "email": "بريد إلكتروني",
        "end": "نهاية",
        "enjoy": "يستمتع",
        "enough": "كافٍ",
        "euro": "يورو (عملة أوروبا)"
      };

      /* ==========================================================================
         2. RAW CURRICULUM BLUEPRINT FOR ALL 30 DAYS (CEFR A1)
         ========================================================================== */
      const RAW_CURRICULUM = [
        {
          day: 1,
          title: "Morning Breakfast at Home",
          summary: "Choosing fresh fruit and warm bread with butter in the morning.",
          targets: ["a", "an", "and", "apple", "banana", "bread", "breakfast", "butter", "eat"],
          lines: [
            ["Person A", "Good morning! What do you want to **eat** for **breakfast** today?"],
            ["Person B", "I want **a** **banana** **and** **an** **apple**, please."],
            ["Person A", "Do you want some warm **bread** with **butter** too?"],
            ["Person B", "Yes, thank you! Warm **bread** is great in the morning."]
          ]
        },
        {
          day: 2,
          title: "Coffee and Cake",
          summary: "Ordering a hot cup of coffee and sweet cake at a local cafe.",
          targets: ["be", "but", "cafe", "cake", "coffee", "cold", "cup", "drink"],
          lines: [
            ["Person A", "Welcome to our **cafe**! What would you like to **drink**?"],
            ["Person B", "I want a **cup** of **coffee**, **but** can it **be** hot, not **cold**?"],
            ["Person A", "Yes, of course! Would you like some sweet **cake** with your **coffee**?"],
            ["Person B", "Yes, please. One piece of **cake** sounds wonderful."]
          ]
        },
        {
          day: 3,
          title: "My Family at Home",
          summary: "Talking about dad, a baby brother, and the family dog resting indoors.",
          targets: ["at", "baby", "bed", "bedroom", "boy", "brother", "dad", "dog"],
          lines: [
            ["Person A", "Where is your **dad** right now? Is he **at** home?"],
            ["Person B", "Yes, he is in the **bedroom** with my little **baby** **brother**."],
            ["Person A", "Is the little **boy** sleeping in his **bed**?"],
            ["Person B", "Yes, and our friendly **dog** is sleeping next to the **bed** too."]
          ]
        },
        {
          day: 4,
          title: "Packing a School Bag",
          summary: "Checking books, pens, and a lunch box before heading to school.",
          targets: ["all", "bag", "big", "black", "blue", "book", "box", "bring"],
          lines: [
            ["Person A", "Did you put **all** your school things in your **big** **bag**?"],
            ["Person B", "I have my **blue** **book**, my **black** pen, and my lunch **box**."],
            ["Person A", "Do you need to **bring** anything else to school today?"],
            ["Person B", "No, everything I need is inside my **bag** now."]
          ]
        },
        {
          day: 5,
          title: "Playing Outside in the Park",
          summary: "Planning an afternoon bike ride and ball game in the sunny park.",
          targets: ["after", "afternoon", "ball", "bicycle", "bike", "bird", "cat", "day"],
          lines: [
            ["Person A", "Today is a sunny **day**! What do you want to do this **afternoon**?"],
            ["Person B", "Let's play with a **ball** in the park **after** lunch."],
            ["Person A", "Good idea! I can ride my new **bicycle** to the park."],
            ["Person B", "I will ride my **bike** too. Look, there is a small **bird** and a **cat** by the tree!"]
          ]
        },
        {
          day: 6,
          title: "Cooking Dinner Together",
          summary: "Making hot chicken soup with carrots and egg-and-cheese sandwiches.",
          targets: ["add", "carrot", "cheese", "chicken", "cook", "cooking", "dinner", "egg"],
          lines: [
            ["Person A", "What are you **cooking** for **dinner** tonight?"],
            ["Person B", "I want to **cook** hot soup with **chicken** and one orange **carrot**."],
            ["Person A", "Can we also make a sandwich with an **egg** and yellow **cheese**?"],
            ["Person B", "Sure! Let's **add** some **cheese** on top of the warm sandwich."]
          ]
        },
        {
          day: 7,
          title: "Leaving the House",
          summary: "Driving the car to the store in town and promising to call back.",
          targets: ["back", "bye", "call", "car", "come", "do", "door", "drive"],
          lines: [
            ["Person A", "What do you need to **do** in town today?"],
            ["Person B", "I need to **drive** my **car** to the store, and then I will **come** **back** home."],
            ["Person A", "Please close the front **door** when you leave and **call** me on my phone later."],
            ["Person B", "Okay, I will **call** you soon. **Bye**!"]
          ]
        },
        {
          day: 8,
          title: "Bathroom and Bedtime Routine",
          summary: "Washing up and taking a warm bath before going to sleep early.",
          targets: ["always", "bath", "bathroom", "before", "body", "can", "dark", "early"],
          lines: [
            ["Person A", "It is **dark** outside now, and I want to go to sleep **early** tonight."],
            ["Person B", "**Can** I use the **bathroom** first? I **always** wash my face at night."],
            ["Person A", "Yes, go ahead. A warm **bath** is good for your **body** **before** sleep."],
            ["Person B", "Thank you! I will take a quick **bath** now."]
          ]
        },
        {
          day: 9,
          title: "Visiting Aunt and Cousin",
          summary: "Looking at a family photo of Cousin Lily and talking about Aunt Sarah.",
          targets: ["also", "aunt", "beautiful", "brown", "child", "cousin", "daughter", "dear"],
          lines: [
            ["Person A", "Who is that **child** in the photo with the **beautiful** **brown** eyes?"],
            ["Person B", "That is my little **cousin**, Lily. She is the **daughter** of my **aunt** Sarah."],
            ["Person A", "She is so cute! Does your **aunt** **also** live near your house?"],
            ["Person B", "Yes, she is a very **dear** friend to my mother, and we visit her every week."]
          ]
        },
        {
          day: 10,
          title: "Birthday Party Fun",
          summary: "Celebrating a twentieth birthday with chocolate and bottles of juice.",
          targets: ["again", "age", "another", "birthday", "both", "bottle", "chocolate", "enjoy"],
          lines: [
            ["Person A", "Happy **birthday**! What is your **age** today? Are you twenty?"],
            ["Person B", "Yes, I am twenty today! Please have some sweet **chocolate** and a **bottle** of juice."],
            ["Person A", "Thank you! Can I have **another** piece of **chocolate** **again**?"],
            ["Person B", "Of course! I hope we **both** **enjoy** the party tonight."]
          ]
        },
        {
          day: 11,
          title: "In the Classroom",
          summary: "Sitting at a desk with a dictionary and asking about the classroom clock.",
          targets: ["answer", "ask", "chair", "class", "classroom", "clock", "close", "desk", "dictionary"],
          lines: [
            ["Person A", "Welcome to English **class**! Please sit on your **chair** and put your **dictionary** on the **desk**."],
            ["Person B", "Excuse me, teacher. Can I **ask** a question about the **clock** on the **classroom** wall?"],
            ["Person A", "Yes, I can **answer** your question, but first please **close** the window."],
            ["Person B", "Okay! Does our lesson start at nine o'clock?"]
          ]
        },
        {
          day: 12,
          title: "Shopping for Clothes",
          summary: "Buying affordable winter clothes, leather boots, and a red dress.",
          targets: ["boot", "buy", "cheap", "choose", "clothes", "coat", "color", "dress"],
          lines: [
            ["Person A", "I need to **buy** some new winter **clothes** today, like a warm **coat**."],
            ["Person B", "Look at this nice **dress** and this leather **boot**! Which **color** do you like?"],
            ["Person A", "I want to **choose** the red **dress** because it is very **cheap**."],
            ["Person B", "Great choice! That **coat** is **cheap** too."]
          ]
        },
        {
          day: 13,
          title: "Paying at the Store",
          summary: "Checking the fruit bill in dollars and cents and paying by bank card.",
          targets: ["bill", "card", "carry", "cent", "change", "check", "cost", "dollar"],
          lines: [
            ["Person A", "Excuse me, how much does this fruit **cost**? Can I see the **bill**?"],
            ["Person B", "Let me **check** the price for you. It is ten **dollar** bills and fifty **cent** coins."],
            ["Person A", "Can I pay with my bank **card**, or do I need cash for **change**?"],
            ["Person B", "You can use your **card**, and I can help you **carry** your bags to the exit."]
          ]
        },
        {
          day: 14,
          title: "Taking the Bus to the Airport",
          summary: "Asking the bus driver about traffic and arrival time at the airport.",
          targets: ["airport", "around", "arrive", "away", "bus", "busy", "by", "driver"],
          lines: [
            ["Person A", "Excuse me, **driver**, does this **bus** go to the **airport**?"],
            ["Person B", "Yes, it does. The **airport** is not far **away**, so we travel **by** the main road."],
            ["Person A", "The street looks very **busy** today. What time will we **arrive**?"],
            ["Person B", "We will **arrive** **around** three o'clock."]
          ]
        },
        {
          day: 15,
          title: "Going to the Bank and City Center",
          summary: "Finding a bank address across the street between the post office and hotel.",
          targets: ["across", "address", "area", "bank", "behind", "between", "building", "center"],
          lines: [
            ["Person A", "Excuse me, I am looking for a **bank** in the city **center**. Do you know this **address**?"],
            ["Person B", "Yes, I know this **area** well. Walk **across** the street to that tall white **building**."],
            ["Person A", "Is the **bank** **behind** the post office?"],
            ["Person B", "No, it is right **between** the post office and the hotel."]
          ]
        },
        {
          day: 16,
          title: "At the Doctor's Office",
          summary: "Examining a small cut on the arm and an earache during a checkup.",
          targets: ["adult", "afraid", "arm", "bad", "better", "cut", "doctor", "ear"],
          lines: [
            ["Person A", "Hello, I am the **doctor**. Don't be **afraid**! Tell me what feels **bad** today."],
            ["Person B", "I have a small **cut** on my left **arm**, and my right **ear** hurts too."],
            ["Person A", "Let me look at your **ear**. Take this medicine twice a day like any **adult**."],
            ["Person B", "Thank you. I hope I feel **better** tomorrow!"]
          ]
        },
        {
          day: 17,
          title: "Renting an Apartment",
          summary: "Checking upstairs and downstairs neighbors and viewing the garden.",
          targets: ["above", "any", "anyone", "anything", "apartment", "below", "down", "downstairs"],
          lines: [
            ["Person A", "Does **anyone** live in the **apartment** **above** this one?"],
            ["Person B", "No, nobody lives up there, and the family in the unit **below** is very quiet."],
            ["Person A", "Do you have **any** rooms **downstairs**, or is there **anything** else to see?"],
            ["Person B", "Let's walk **down** the stairs so you can see the garden **downstairs**."]
          ]
        },
        {
          day: 18,
          title: "Ordering at a Restaurant",
          summary: "Ordering delicious pasta with cream sauce and replacing a dirty fork.",
          targets: ["beer", "best", "clean", "cream", "customer", "delicious", "dirty", "dish"],
          lines: [
            ["Person A", "Every **customer** says our pasta is the **best** **dish** on the menu!"],
            ["Person B", "It smells **delicious**! I would like the pasta with white **cream** sauce and a cold **beer**."],
            ["Person A", "Right away! Oh, your fork looks a little **dirty**. Let me bring you a **clean** one."],
            ["Person B", "Thank you very much for the **clean** fork."]
          ]
        },
        {
          day: 19,
          title: "A Trip to the Beach in Summer and Fall",
          summary: "Comparing August boat rides at the beach with cool fall country photos.",
          targets: ["air", "August", "beach", "boat", "camera", "cool", "country", "fall"],
          lines: [
            ["Person A", "I love going to the **beach** in **August** to ride on a small **boat**."],
            ["Person B", "Summer is nice, but I prefer the **cool** fresh **air** in the **fall**."],
            ["Person A", "Where do you go in the **fall**? Do you take your **camera** for photos?"],
            ["Person B", "Yes, I visit my grandparents in the **country** and take many photos of the trees."]
          ]
        },
        {
          day: 20,
          title: "Music and Movies Night",
          summary: "Going to the movie theater and seeing a live band concert at a club.",
          targets: ["actor", "actress", "band", "CD", "club", "concert", "DVD", "movie theater"],
          lines: [
            ["Person A", "Do you want to go to the **movie theater** tonight, or watch a **DVD** at home?"],
            ["Person B", "Let's watch a movie at the **movie theater**! My favorite **actor** and **actress** are in the new film."],
            ["Person A", "Great! Tomorrow night, a famous music **band** is playing a live **concert** at the music **club**."],
            ["Person B", "I love that **band**! I listen to their music **CD** every day."]
          ]
        },
        {
          day: 21,
          title: "Farm and Zoo Animals",
          summary: "Comparing an amazing zoo elephant with a farm cow and climbing monkeys.",
          targets: ["about", "amazing", "animal", "climb", "cow", "dangerous", "die", "different", "elephant"],
          lines: [
            ["Person A", "Tell me **about** your trip to the zoo! What is your favorite **animal**?"],
            ["Person B", "I love the **amazing** gray **elephant**, which is very **different** from a farm **cow**."],
            ["Person A", "Did you see the monkeys **climb** up the tall trees?"],
            ["Person B", "Yes! The zookeeper said wild tigers are **dangerous**, and old trees can **die** in winter."]
          ]
        },
        {
          day: 22,
          title: "Art Class and Design",
          summary: "Drawing houses with small details and writing a short description.",
          targets: ["art", "artist", "create", "describe", "description", "design", "detail", "draw"],
          lines: [
            ["Person A", "You are a great **artist**! What kind of **art** do you like to **create**?"],
            ["Person B", "I like to **draw** houses and make a new **design** with every small **detail**."],
            ["Person A", "Can you **describe** your new picture to me?"],
            ["Person B", "Sure, I wrote a short **description** under the picture so everyone can read it."]
          ]
        },
        {
          day: 23,
          title: "Starting a Dance Course",
          summary: "Learning step-by-step dance moves from the beginning of a new course.",
          targets: ["action", "activity", "begin", "beginning", "course", "dance", "dancer", "dancing"],
          lines: [
            ["Person A", "I want to start a fun new **activity** this week, so I joined a **dancing** **course**."],
            ["Person B", "When does the class **begin**? Do you want to be a good **dancer**?"],
            ["Person A", "Yes! From the **beginning** of the lesson, the teacher shows us how to **dance** step by step."],
            ["Person B", "There is a lot of fast **action** in music class, so you will have fun!"]
          ]
        },
        {
          day: 24,
          title: "College and Career Plans",
          summary: "Getting friendly advice on studying business and working for a company.",
          targets: ["advice", "become", "business", "career", "college", "company", "decide", "difficult"],
          lines: [
            ["Person A", "It is **difficult** for me to **decide** what to study at **college** next year."],
            ["Person B", "Can I give you some friendly **advice** about your future **career**?"],
            ["Person A", "Yes, please! I want to study **business** and work for a big **company**."],
            ["Person B", "That is a great plan if you want to **become** a manager one day."]
          ]
        },
        {
          day: 25,
          title: "Writing a Blog and Emails",
          summary: "Writing a short dialogue on a computer to complete a travel blog article.",
          targets: ["article", "blog", "complete", "computer", "correct", "dialogue", "easy", "email"],
          lines: [
            ["Person A", "Are you using your **computer** to write a new **article** for your travel **blog**?"],
            ["Person B", "Yes, it is very **easy**! I just need to write one short **dialogue** to **complete** the page."],
            ["Person A", "Check that all the words are **correct** before you put it online."],
            ["Person B", "I will! Then I will send an **email** to my friends so they can read it."]
          ]
        },
        {
          day: 26,
          title: "A Boring Movie and a Boyfriend",
          summary: "Feeling bored during a slow television film while waiting for food.",
          targets: ["ago", "angry", "because", "believe", "blonde", "bored", "boring", "boyfriend"],
          lines: [
            ["Person A", "Where is your **boyfriend**? He left an hour **ago** with his **blonde** friend."],
            ["Person B", "I am not **angry**, **because** he went to buy food while we watch this **boring** movie."],
            ["Person A", "I **believe** you! I feel very **bored** watching this slow film too."],
            ["Person B", "Let's turn off the television and play a game when he gets here."]
          ]
        },
        {
          day: 27,
          title: "Numbers, Dates, and Birthdays",
          summary: "Talking about birth dates in April and December and family ages.",
          targets: ["April", "born", "date", "December", "eight", "eighteen", "eighty", "eleven"],
          lines: [
            ["Person A", "What is your birth **date**? Were you **born** in **April** or **December**?"],
            ["Person B", "I was **born** on **April** **eight**, and now I am **eighteen** years old."],
            ["Person A", "My sister is **eleven**, and my grandfather is **eighty** years old!"],
            ["Person B", "Does your grandfather have his birthday in **December**?"]
          ]
        },
        {
          day: 28,
          title: "Work Meeting and Charts",
          summary: "Discussing a monthly sales chart as a team before a coffee break.",
          targets: ["agree", "as", "break", "chart", "compare", "conversation", "discuss", "during"],
          lines: [
            ["Person A", "Let's look at this sales **chart** and **discuss** our plans **during** the meeting."],
            ["Person B", "If we **compare** this month **as** a team, our numbers look much higher."],
            ["Person A", "I **agree** with you! This is a very helpful **conversation**."],
            ["Person B", "Let's take a ten-minute coffee **break** now and finish at noon."]
          ]
        },
        {
          day: 29,
          title: "Healthy Diet and Daily Life",
          summary: "Avoiding sugar and eating enough fresh fruit and vegetables each day.",
          targets: ["cannot", "common", "could", "diet", "difference", "each", "else", "enough"],
          lines: [
            ["Person A", "A healthy **diet** is very **common** now, and it makes a big **difference** in your life."],
            ["Person B", "I **cannot** eat a lot of sugar, so what **else** **could** I eat for energy?"],
            ["Person A", "You should eat **enough** fresh fruit and vegetables **each** morning and evening."],
            ["Person B", "Thank you! I will buy fresh fruit at the market today."]
          ]
        },
        {
          day: 30,
          title: "European Travel and History",
          summary: "Buying a train ticket in euros and visiting a sixteenth-century castle.",
          targets: ["build", "capital", "century", "city", "culture", "east", "end", "euro"],
          lines: [
            ["Person A", "Paris is a famous **capital** **city** with a rich **culture** and old history."],
            ["Person B", "How much does a train ticket cost in **euro** coins to travel to the **east**?"],
            ["Person A", "It costs twenty euros, and at the **end** of the road you can see a castle from the sixteenth **century**."],
            ["Person B", "Did it take many years to **build** that old castle?"]
          ]
        }
      ];

      /* ==========================================================================
         3. AUTOMATED PROGRAMMATIC LOOP TO POPULATE ALL 30 DAYS DATASET
         ========================================================================== */
      const DAYS_DATA = [];
      const WORD_LOOKUP = {};

      for (let i = 1; i <= 30; i++) {
        const blueprint = RAW_CURRICULUM.find(item => item.day === i) || {
          day: i,
          title: "Day " + i + " Practice Dialogue",
          summary: "Daily A1 conversational practice and active vocabulary recall.",
          targets: ["day", "do", "good"],
          lines: [
            ["Person A", "Hello! How is your **day** going today?"],
            ["Person B", "It is going very well! What will you **do** now?"]
          ]
        };

        const stageNum = i <= 10 ? 1 : (i <= 20 ? 2 : 3);
        const wordsObjects = blueprint.targets.map(wordEn => {
          const ar = ARABIC_TRANSLATIONS[wordEn] || ARABIC_TRANSLATIONS[wordEn.toLowerCase()] || "مفردة أساسية";
          const entry = { en: wordEn, ar: ar };
          WORD_LOOKUP[wordEn.toLowerCase()] = entry;
          return entry;
        });

        DAYS_DATA.push({
          day: i,
          stage: stageNum,
          title: blueprint.title,
          summary: blueprint.summary,
          words: wordsObjects,
          dialogue: blueprint.lines.map(pair => ({
            speaker: pair[0],
            text: pair[1]
          }))
        });
      }

      /* ==========================================================================
         4. APPLICATION STATE & AUDIO ENGINE
         ========================================================================== */
      let currentStageFilter = "all";
      let currentDayNumber = 1;
      let currentSpeed = 1.0;
      let activeWordEntry = DAYS_DATA[0].words[6]; // Default: "breakfast"

      const audioElement = new Audio();
      audioElement.preload = "auto";

      // DOM Elements
      const homeScreen = document.getElementById("home-screen");
      const detailScreen = document.getElementById("detail-screen");
      const daysDirectory = document.getElementById("days-directory");
      const stageTabs = document.querySelectorAll(".stage-tab");

      const backBtn = document.getElementById("back-btn");
      const prevDayBtn = document.getElementById("prev-day-btn");
      const nextDayBtn = document.getElementById("next-day-btn");
      const detailDayLabel = document.getElementById("detail-day-label");
      const detailTitle = document.getElementById("detail-title");
      const targetCountLabel = document.getElementById("target-count-label");
      const targetChipsContainer = document.getElementById("target-chips-container");
      const dialogueChatContainer = document.getElementById("dialogue-chat-container");

      const playerEn = document.getElementById("player-en");
      const playerAr = document.getElementById("player-ar");
      const audioStatus = document.getElementById("audio-status");
      const replayBtn = document.getElementById("replay-btn");
      const speedBtns = document.querySelectorAll(".speed-btn");
      const speedSlider = document.getElementById("speed-slider");
      const speedValueDisplay = document.getElementById("speed-value-display");

      /* ==========================================================================
         5. AUDIO PLAYBACK (LOCAL MP3 + WEB SPEECH API FALLBACK)
         ========================================================================== */
      function setReplayButtonState(isPlaying) {
        if (isPlaying) {
          replayBtn.classList.add("playing");
        } else {
          replayBtn.classList.remove("playing");
        }
      }

      function speakWithFallback(wordText) {
        if (!("speechSynthesis" in window)) {
          audioStatus.textContent = "Offline Text";
          setReplayButtonState(false);
          return;
        }
        try {
          window.speechSynthesis.cancel();
          const utterance = new SpeechSynthesisUtterance(wordText);
          utterance.lang = "en-US";
          utterance.rate = Math.max(0.3, Math.min(1.5, currentSpeed));
          audioStatus.textContent = "Voice Synth • " + currentSpeed.toFixed(2) + "x";
          setReplayButtonState(true);
          utterance.onend = function () {
            setReplayButtonState(false);
            audioStatus.textContent = "Ready • " + currentSpeed.toFixed(2) + "x";
          };
          utterance.onerror = function () {
            setReplayButtonState(false);
            audioStatus.textContent = "Ready";
          };
          window.speechSynthesis.speak(utterance);
        } catch (err) {
          setReplayButtonState(false);
          audioStatus.textContent = "Ready";
        }
      }

      function playWordAudio(wordObj) {
        if (!wordObj) return;
        activeWordEntry = wordObj;

        // Update Persistent Floating Bar Text
        playerEn.textContent = wordObj.en;
        playerAr.textContent = wordObj.ar;

        // Highlight active word in UI
        document.querySelectorAll("[data-word-key]").forEach(el => {
          if (el.getAttribute("data-word-key") === wordObj.en.toLowerCase()) {
            el.classList.add("active-word");
          } else {
            el.classList.remove("active-word");
          }
        });

        // Stop ongoing speech or audio
        if ("speechSynthesis" in window) {
          window.speechSynthesis.cancel();
        }
        audioElement.pause();

        const fileName = wordObj.en + ".mp3";
        const audioPath = "audio/" + encodeURIComponent(fileName);

        audioElement.src = audioPath;
        audioElement.playbackRate = currentSpeed;
        audioElement.defaultPlaybackRate = currentSpeed;

        audioStatus.textContent = "Playing MP3 • " + currentSpeed.toFixed(2) + "x";
        setReplayButtonState(true);

        const playPromise = audioElement.play();
        if (playPromise !== undefined) {
          playPromise
            .then(() => {
              audioElement.playbackRate = currentSpeed;
            })
            .catch(() => {
              // Fallback to Web Speech API if audio/[word_name].mp3 is unavailable
              speakWithFallback(wordObj.en);
            });
        }
      }

      audioElement.addEventListener("ended", function () {
        setReplayButtonState(false);
        audioStatus.textContent = "Ready • " + currentSpeed.toFixed(2) + "x";
      });

      audioElement.addEventListener("error", function () {
        if (activeWordEntry) {
          speakWithFallback(activeWordEntry.en);
        }
      });

      function updatePlaybackSpeed(newSpeed) {
        const clamped = Math.max(0.3, Math.min(1.5, parseFloat(newSpeed) || 1.0));
        currentSpeed = Math.round(clamped * 100) / 100;

        speedSlider.value = currentSpeed;
        speedValueDisplay.textContent = currentSpeed.toFixed(2) + "x";
        audioElement.playbackRate = currentSpeed;
        audioElement.defaultPlaybackRate = currentSpeed;

        speedBtns.forEach(btn => {
          const preset = parseFloat(btn.getAttribute("data-speed"));
          if (Math.abs(preset - currentSpeed) < 0.01) {
            btn.classList.add("active");
          } else {
            btn.classList.remove("active");
          }
        });

        audioStatus.textContent = "Speed • " + currentSpeed.toFixed(2) + "x";
      }

      /* ==========================================================================
         6. RENDERING SCREEN 1: 30-DAY DIRECTORY
         ========================================================================== */
      function renderDirectory() {
        daysDirectory.innerHTML = "";
        const filtered = DAYS_DATA.filter(d =>
          currentStageFilter === "all" ? true : String(d.stage) === String(currentStageFilter)
        );

        filtered.forEach(dayObj => {
          const card = document.createElement("article");
          card.className = "day-card";
          card.setAttribute("role", "button");
          card.setAttribute("tabindex", "0");
          card.setAttribute("aria-label", "Day " + dayObj.day + ": " + dayObj.title);

          card.innerHTML = `
            <div class="day-num-badge">
              <span>Day</span>
              <span>${dayObj.day}</span>
            </div>
            <div class="day-card-body">
              <h3 class="day-card-title">${dayObj.title}</h3>
              <p class="day-card-summary">${dayObj.summary}</p>
            </div>
            <div class="day-card-meta">
              <span class="word-count-pill">${dayObj.words.length} words</span>
              <svg class="chevron-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M9 18l6-6-6-6"/>
              </svg>
            </div>
          `;

          card.addEventListener("click", () => openDayDetail(dayObj.day));
          card.addEventListener("keydown", e => {
            if (e.key === "Enter" || e.key === " ") {
              e.preventDefault();
              openDayDetail(dayObj.day);
            }
          });

          daysDirectory.appendChild(card);
        });
      }

      /* ==========================================================================
         7. RENDERING SCREEN 2: DIALOGUE DETAIL VIEW
         ========================================================================== */
      function parseDialogueLine(rawText, dayWordsMap) {
        // Replace **word** with interactive <span class="target-word">
        return rawText.replace(/\*\*(.*?)\*\*/g, function (_, capturedText) {
          const cleanKey = capturedText.trim().toLowerCase();
          const matchedEntry = dayWordsMap[cleanKey] || WORD_LOOKUP[cleanKey] || {
            en: capturedText.trim(),
            ar: ARABIC_TRANSLATIONS[cleanKey] || "مفردة مستهدفة"
          };
          return `<span class="target-word" role="button" tabindex="0" data-word-key="${matchedEntry.en.toLowerCase()}">${capturedText}</span>`;
        });
      }

      function openDayDetail(dayNumber) {
        const dayObj = DAYS_DATA.find(d => d.day === dayNumber);
        if (!dayObj) return;

        currentDayNumber = dayNumber;

        // Header Updates
        detailDayLabel.textContent = `DAY ${dayObj.day} • STAGE ${dayObj.stage}`;
        detailTitle.textContent = dayObj.title;
        targetCountLabel.textContent = dayObj.words.length;

        prevDayBtn.disabled = dayObj.day <= 1;
        nextDayBtn.disabled = dayObj.day >= 30;

        // Build lookup map for this day's words
        const dayWordsMap = {};
        dayObj.words.forEach(w => {
          dayWordsMap[w.en.toLowerCase()] = w;
        });

        // Render Target Learning Goal Chips (English word + speaker icon only)
        targetChipsContainer.innerHTML = "";
        dayObj.words.forEach(wordObj => {
          const chip = document.createElement("button");
          chip.type = "button";
          chip.className = "word-chip";
          chip.setAttribute("data-word-key", wordObj.en.toLowerCase());
          chip.innerHTML = `
            <span>${wordObj.en}</span>
            <svg class="chip-speaker" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
              <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/>
              <path d="M15.54 8.46a5 5 0 0 1 0 7.07"/>
            </svg>
          `;
          chip.addEventListener("click", () => playWordAudio(wordObj));
          targetChipsContainer.appendChild(chip);
        });

        // Render Chat Bubbles
        dialogueChatContainer.innerHTML = "";
        dayObj.dialogue.forEach((lineObj, idx) => {
          const isSpeakerA = lineObj.speaker.indexOf("A") !== -1 || idx % 2 === 0;
          const row = document.createElement("div");
          row.className = "chat-row " + (isSpeakerA ? "speaker-a" : "speaker-b");

          const parsedHTML = parseDialogueLine(lineObj.text, dayWordsMap);
          row.innerHTML = `
            <div class="avatar">${isSpeakerA ? "A" : "B"}</div>
            <div class="chat-bubble">
              <span class="speaker-name">${lineObj.speaker}</span>
              <div class="bubble-text">${parsedHTML}</div>
            </div>
          `;
          dialogueChatContainer.appendChild(row);
        });

        // Attach click & keyboard listeners to highlighted words inside chat bubbles
        dialogueChatContainer.querySelectorAll(".target-word").forEach(wordSpan => {
          const key = wordSpan.getAttribute("data-word-key");
          const targetObj = dayWordsMap[key] || WORD_LOOKUP[key];
          wordSpan.addEventListener("click", e => {
            e.stopPropagation();
            playWordAudio(targetObj);
          });
          wordSpan.addEventListener("keydown", e => {
            if (e.key === "Enter" || e.key === " ") {
              e.preventDefault();
              playWordAudio(targetObj);
            }
          });
        });

        // Pre-populate bottom bar with the first word of the day (without auto-playing until tapped)
        if (dayObj.words.length > 0) {
          activeWordEntry = dayObj.words[0];
          playerEn.textContent = activeWordEntry.en;
          playerAr.textContent = activeWordEntry.ar;
          audioStatus.textContent = "Tap a word";
        }

        // Switch screens smoothly
        homeScreen.classList.remove("active");
        detailScreen.classList.add("active");
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function goHome() {
        detailScreen.classList.remove("active");
        homeScreen.classList.add("active");
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      /* ==========================================================================
         8. EVENT LISTENERS & INITIALIZATION
         ========================================================================== */
      stageTabs.forEach(tab => {
        tab.addEventListener("click", () => {
          stageTabs.forEach(t => t.classList.remove("active"));
          tab.classList.add("active");
          currentStageFilter = tab.getAttribute("data-stage");
          renderDirectory();
        });
      });

      backBtn.addEventListener("click", goHome);

      prevDayBtn.addEventListener("click", () => {
        if (currentDayNumber > 1) {
          openDayDetail(currentDayNumber - 1);
        }
      });

      nextDayBtn.addEventListener("click", () => {
        if (currentDayNumber < 30) {
          openDayDetail(currentDayNumber + 1);
        }
      });

      replayBtn.addEventListener("click", () => {
        if (activeWordEntry) {
          playWordAudio(activeWordEntry);
        }
      });

      speedBtns.forEach(btn => {
        btn.addEventListener("click", () => {
          const spd = parseFloat(btn.getAttribute("data-speed"));
          updatePlaybackSpeed(spd);
        });
      });

      speedSlider.addEventListener("input", e => {
        updatePlaybackSpeed(e.target.value);
      });

      // Initial Render
      renderDirectory();
    })();
  </script>
</body>
</html>
.