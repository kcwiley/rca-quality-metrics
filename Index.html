<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Root Cause Analysis (RCA) Quality Metrics and Outcome Evaluation in ITIL Incident and Problem Management by Erich Harris, IT Service Delivery Specialist." />
  <title>RCA Quality Metrics &amp; Outcome Evaluation — Erich Harris</title>
  <style>
    /* =====================================================================
       DESIGN TOKENS & RESET
       Editorial / technical ITSM & academic showcase aesthetic
       Ground: #f8fafc / #ffffff | Text: #0f172a / #334155
       Borders: #e2e8f0 | Accent: #0f766e (deep teal)
       ===================================================================== */
    :root {
      --bg-page: #f8fafc;
      --bg-surface: #ffffff;
      --bg-subtle: #f1f5f9;
      --bg-accent-soft: #f0fdfa;
      --bg-accent-tint: #ccfbf1;

      --text-primary: #0f172a;
      --text-secondary: #334155;
      --text-muted: #64748b;
      --text-on-accent: #ffffff;

      --border-hairline: #e2e8f0;
      --border-strong: #cbd5e1;
      --accent: #0f766e;
      --accent-hover: #115e59;
      --accent-border: #99f6e4;

      --status-low: #991b1b;
      --status-low-bg: #fef2f2;
      --status-mid: #92400e;
      --status-mid-bg: #fffbeb;
      --status-good: #115e59;
      --status-good-bg: #f0fdfa;

      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --font-serif: Georgia, Cambria, "Times New Roman", Times, serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;

      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 14px;
      --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-sm: 0 4px 14px -2px rgba(15, 23, 42, 0.06);
      --max-width: 1060px;
      --transition: 180ms ease;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      font-size: 16px;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: var(--font-sans);
      background-color: var(--bg-page);
      color: var(--text-primary);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }

    a:hover, a:focus-visible {
      color: var(--accent-hover);
      text-decoration: underline;
    }

    :focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 2px;
    }

    /* =====================================================================
       LAYOUT CONTAINERS
       ===================================================================== */
    .container {
      width: 100%;
      max-width: var(--max-width);
      margin: 0 auto;
      padding-left: clamp(1rem, 4vw, 2.25rem);
      padding-right: clamp(1rem, 4vw, 2.25rem);
    }

    main {
      padding-top: 2.5rem;
      padding-bottom: 4rem;
    }

    section.doc-section {
      margin-top: 3.5rem;
      scroll-margin-top: 4.5rem;
    }

    section.doc-section:first-of-type {
      margin-top: 0;
    }

    /* =====================================================================
       HEADER, BYLINE & ATTRIBUTION
       ===================================================================== */
    .site-header {
      background-color: var(--bg-surface);
      border-bottom: 1px solid var(--border-hairline);
      padding-top: 2.25rem;
      padding-bottom: 2rem;
    }

    .eyebrow-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.6rem;
      margin-bottom: 0.9rem;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.03em;
      text-transform: uppercase;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      background-color: var(--bg-accent-soft);
      color: var(--accent-hover);
      border: 1px solid var(--accent-border);
    }

    .pub-context {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .site-title {
      margin: 0;
      font-size: clamp(1.75rem, 3.8vw, 2.5rem);
      line-height: 1.2;
      letter-spacing: -0.02em;
      font-weight: 750;
      color: var(--text-primary);
      max-width: 24ch;
    }

    .site-subtitle {
      margin: 0.75rem 0 0;
      font-size: clamp(1rem, 1.8vw, 1.15rem);
      color: var(--text-secondary);
      max-width: 68ch;
      line-height: 1.55;
    }

    .byline-bar {
      margin-top: 1.5rem;
      padding-top: 1.25rem;
      border-top: 1px solid var(--border-hairline);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: 1rem;
    }

    .author-block {
      display: flex;
      flex-direction: column;
      gap: 0.2rem;
    }

    .author-name {
      font-weight: 700;
      font-size: 1.02rem;
      color: var(--text-primary);
    }

    .author-role {
      font-size: 0.9rem;
      color: var(--text-secondary);
    }

    .meta-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .meta-pill {
      background: var(--bg-subtle);
      padding: 0.25rem 0.6rem;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-hairline);
    }

    .attribution-note {
      margin-top: 1.35rem;
      background-color: var(--bg-subtle);
      border-left: 3.5px solid var(--accent);
      border-radius: 0 var(--radius-md) var(--radius-md) 0;
      padding: 1rem 1.25rem;
      font-size: 0.93rem;
      color: var(--text-secondary);
    }

    .attribution-note strong {
      color: var(--text-primary);
    }

    /* =====================================================================
       STICKY SECTION NAVIGATION
       ===================================================================== */
    .toc-nav {
      position: sticky;
      top: 0;
      z-index: 30;
      background-color: rgba(248, 250, 252, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border-hairline);
    }

    .toc-inner {
      display: flex;
      align-items: center;
      gap: 0.35rem;
      overflow-x: auto;
      scrollbar-width: thin;
      padding-top: 0.6rem;
      padding-bottom: 0.6rem;
    }

    .toc-label {
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-right: 0.4rem;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .toc-link {
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--text-secondary);
      padding: 0.38rem 0.7rem;
      border-radius: var(--radius-sm);
      white-space: nowrap;
      flex-shrink: 0;
      transition: background-color var(--transition), color var(--transition);
    }

    .toc-link:hover, .toc-link:focus-visible {
      background-color: var(--bg-surface);
      color: var(--accent-hover);
      text-decoration: none;
      box-shadow: var(--shadow-xs);
    }

    .toc-link.is-active {
      background-color: var(--accent);
      color: var(--text-on-accent);
    }

    /* =====================================================================
       TYPOGRAPHY & SECTION HEADINGS
       ===================================================================== */
    .section-header {
      margin-bottom: 1.5rem;
      border-bottom: 1px solid var(--border-hairline);
      padding-bottom: 0.85rem;
    }

    .section-kicker {
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--accent);
      margin-bottom: 0.25rem;
    }

    .section-title {
      margin: 0;
      font-size: clamp(1.35rem, 2.5vw, 1.8rem);
      line-height: 1.25;
      letter-spacing: -0.015em;
      color: var(--text-primary);
    }

    .section-lead {
      margin: 0.5rem 0 0;
      color: var(--text-secondary);
      font-size: 1rem;
      max-width: 72ch;
    }

    p {
      margin-top: 0;
      margin-bottom: 1rem;
      max-width: 74ch;
    }

    /* =====================================================================
       CARDS, THESIS CALLOUT & COMPARISON TABLE
       ===================================================================== */
    .card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      padding: clamp(1.25rem, 2.5vw, 1.75rem);
      box-shadow: var(--shadow-xs);
    }

    .thesis-box {
      background: linear-gradient(135deg, var(--bg-accent-soft) 0%, var(--bg-surface) 100%);
      border: 1px solid var(--accent-border);
      border-radius: var(--radius-lg);
      padding: clamp(1.25rem, 2.5vw, 1.75rem);
      margin-bottom: 1.75rem;
    }

    .thesis-label {
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--accent-hover);
      margin-bottom: 0.45rem;
    }

    .thesis-statement {
      margin: 0;
      font-family: var(--font-serif);
      font-size: clamp(1.08rem, 1.8vw, 1.25rem);
      line-height: 1.55;
      color: var(--text-primary);
      max-width: none;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-xs);
    }

    table.comparison-table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.92rem;
    }

    table.comparison-table th {
      background-color: var(--bg-subtle);
      color: var(--text-primary);
      font-weight: 700;
      padding: 0.9rem 1rem;
      border-bottom: 1px solid var(--border-strong);
      white-space: nowrap;
    }

    table.comparison-table td {
      padding: 0.95rem 1rem;
      border-bottom: 1px solid var(--border-hairline);
      vertical-align: top;
      color: var(--text-secondary);
    }

    table.comparison-table tr:last-child td {
      border-bottom: none;
    }

    table.comparison-table td:first-child {
      font-weight: 600;
      color: var(--text-primary);
    }

    .tag-superficial {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--status-mid);
      background-color: var(--status-mid-bg);
      padding: 0.15rem 0.5rem;
      border-radius: 4px;
      margin-bottom: 0.25rem;
    }

    .tag-outcome {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--status-good);
      background-color: var(--status-good-bg);
      padding: 0.15rem 0.5rem;
      border-radius: 4px;
      margin-bottom: 0.25rem;
    }

    /* =====================================================================
       FOUR CORE METRICS GRID & RUBRICS
       ===================================================================== */
    .metrics-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }

    @media (min-width: 820px) {
      .metrics-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .metric-card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: var(--shadow-xs);
    }

    .metric-num {
      font-family: var(--font-mono);
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--accent);
      background: var(--bg-accent-soft);
      border: 1px solid var(--accent-border);
      display: inline-block;
      padding: 0.18rem 0.55rem;
      border-radius: var(--radius-sm);
      margin-bottom: 0.65rem;
    }

    .metric-title {
      margin: 0 0 0.5rem;
      font-size: 1.2rem;
      line-height: 1.3;
      color: var(--text-primary);
    }

    .metric-def {
      color: var(--text-secondary);
      font-size: 0.94rem;
      margin-bottom: 1.1rem;
    }

    .rubric-box {
      background-color: var(--bg-subtle);
      border-radius: var(--radius-md);
      padding: 0.9rem 1rem;
      margin-bottom: 1rem;
      border: 1px solid var(--border-hairline);
    }

    .rubric-heading {
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-bottom: 0.6rem;
    }

    .rubric-list {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
      font-size: 0.86rem;
    }

    .rubric-item {
      display: grid;
      grid-template-columns: 6.4rem 1fr;
      gap: 0.5rem;
      align-items: baseline;
    }

    .rubric-level {
      font-weight: 700;
      color: var(--text-primary);
      font-size: 0.8rem;
    }

    .rubric-level span {
      color: var(--accent);
      font-family: var(--font-mono);
    }

    .rubric-desc {
      color: var(--text-secondary);
    }

    .failure-modes {
      border-top: 1px dashed var(--border-strong);
      padding-top: 0.85rem;
      font-size: 0.88rem;
    }

    .failure-modes-title {
      font-weight: 700;
      color: var(--status-low);
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      margin-bottom: 0.35rem;
    }

    .failure-modes ul {
      margin: 0;
      padding-left: 1.15rem;
      color: var(--text-secondary);
    }

    .failure-modes li {
      margin-bottom: 0.25rem;
    }

    /* =====================================================================
       INTERACTIVE SELF-ASSESSMENT TOOL
       ===================================================================== */
    .assessment-layout {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.75rem;
      align-items: start;
    }

    @media (min-width: 900px) {
      .assessment-layout {
        grid-template-columns: 1.35fr 0.95fr;
      }
    }

    .toolbar-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
      margin-bottom: 1.25rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      font-family: var(--font-sans);
      font-size: 0.88rem;
      font-weight: 600;
      padding: 0.6rem 1rem;
      border-radius: var(--radius-sm);
      border: 1px solid transparent;
      cursor: pointer;
      transition: background-color var(--transition), border-color var(--transition), color var(--transition);
      min-height: 40px;
    }

    .btn-primary {
      background-color: var(--accent);
      color: var(--text-on-accent);
    }

    .btn-primary:hover, .btn-primary:focus-visible {
      background-color: var(--accent-hover);
    }

    .btn-secondary {
      background-color: var(--bg-surface);
      color: var(--text-primary);
      border-color: var(--border-strong);
    }

    .btn-secondary:hover, .btn-secondary:focus-visible {
      background-color: var(--bg-subtle);
    }

    .form-group {
      margin-bottom: 1.25rem;
    }

    .form-label {
      display: block;
      font-weight: 600;
      font-size: 0.92rem;
      color: var(--text-primary);
      margin-bottom: 0.4rem;
    }

    .form-hint {
      display: block;
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-bottom: 0.5rem;
    }

    .text-input, .textarea-input {
      width: 100%;
      font-family: var(--font-sans);
      font-size: 0.92rem;
      color: var(--text-primary);
      background-color: var(--bg-surface);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      padding: 0.65rem 0.8rem;
      transition: border-color var(--transition);
    }

    .text-input:focus, .textarea-input:focus {
      border-color: var(--accent);
      outline: 2px solid rgba(15, 118, 110, 0.18);
      outline-offset: 0;
    }

    .textarea-input {
      min-height: 110px;
      resize: vertical;
    }

    .dimension-scorer {
      border: 1px solid var(--border-hairline);
      background-color: var(--bg-subtle);
      border-radius: var(--radius-md);
      padding: 1rem;
      margin-bottom: 1rem;
    }

    .dimension-scorer-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 0.5rem;
      margin-bottom: 0.65rem;
    }

    .dimension-scorer-title {
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--text-primary);
    }

    .dimension-weight {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    .score-options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.5rem;
    }

    @media (min-width: 540px) {
      .score-options {
        grid-template-columns: repeat(4, 1fr);
      }
    }

    .score-choice {
      position: relative;
    }

    .score-choice input[type="radio"] {
      position: absolute;
      opacity: 0;
      width: 100%;
      height: 100%;
      margin: 0;
      cursor: pointer;
    }

    .score-tile {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 0.15rem;
      padding: 0.6rem 0.65rem;
      border-radius: var(--radius-sm);
      background-color: var(--bg-surface);
      border: 1px solid var(--border-strong);
      font-size: 0.82rem;
      transition: all var(--transition);
      min-height: 58px;
    }

    .score-tile strong {
      font-size: 0.85rem;
      color: var(--text-primary);
    }

    .score-tile span {
      font-size: 0.75rem;
      color: var(--text-muted);
      line-height: 1.25;
    }

    .score-choice input[type="radio"]:checked + .score-tile {
      background-color: var(--bg-accent-soft);
      border-color: var(--accent);
      box-shadow: inset 0 0 0 1px var(--accent);
    }

    .score-choice input[type="radio"]:checked + .score-tile strong {
      color: var(--accent-hover);
    }

    .score-choice input[type="radio"]:focus-visible + .score-tile {
      outline: 2px solid var(--accent);
      outline-offset: 2px;
    }

    /* Live Results Panel */
    .results-panel {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-lg);
      padding: 1.5rem;
      box-shadow: var(--shadow-sm);
    }

    @media (min-width: 900px) {
      .results-panel.sticky-results {
        position: sticky;
        top: 3.8rem;
      }
    }

    .score-hero {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      padding-bottom: 1rem;
      border-bottom: 1px solid var(--border-hairline);
      margin-bottom: 1rem;
    }

    .composite-score {
      font-family: var(--font-mono);
      font-size: 2.1rem;
      font-weight: 700;
      line-height: 1;
      color: var(--accent-hover);
    }

    .composite-sub {
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-top: 0.25rem;
    }

    .tier-badge {
      font-size: 0.82rem;
      font-weight: 700;
      padding: 0.35rem 0.7rem;
      border-radius: 999px;
      text-align: right;
    }

    .tier-emerging {
      background-color: var(--status-low-bg);
      color: var(--status-low);
    }

    .tier-developing {
      background-color: var(--status-mid-bg);
      color: var(--status-mid);
    }

    .tier-proficient, .tier-exemplary {
      background-color: var(--status-good-bg);
      color: var(--status-good);
    }

    .breakdown-list {
      list-style: none;
      margin: 0 0 1.15rem;
      padding: 0;
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
    }

    .breakdown-row-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.84rem;
      font-weight: 600;
      margin-bottom: 0.25rem;
    }

    .progress-track {
      height: 7px;
      background-color: var(--bg-subtle);
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background-color: var(--accent);
      border-radius: 999px;
      transition: width 220ms ease;
    }

    .diagnostic-box {
      background-color: var(--bg-subtle);
      border-radius: var(--radius-md);
      padding: 0.9rem 1rem;
      font-size: 0.88rem;
      color: var(--text-secondary);
      margin-bottom: 1rem;
    }

    .diagnostic-box h4 {
      margin: 0 0 0.35rem;
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-primary);
    }

    .diagnostic-box ul {
      margin: 0;
      padding-left: 1.1rem;
    }

    .diagnostic-box li {
      margin-bottom: 0.3rem;
    }

    .reflection-preview {
      border-top: 1px solid var(--border-hairline);
      padding-top: 0.9rem;
      font-size: 0.88rem;
    }

    .reflection-preview-label {
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-bottom: 0.3rem;
    }

    .reflection-text-display {
      color: var(--text-secondary);
      font-style: italic;
      white-space: pre-wrap;
      word-break: break-word;
    }

    /* =====================================================================
       SECTION 4: ACE & AUTHENTIC INTERACTIVE LEARNING
       ===================================================================== */
    .pedagogy-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.25rem;
      margin-top: 1rem;
    }

    @media (min-width: 760px) {
      .pedagogy-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .pedagogy-card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-hairline);
      border-radius: var(--radius-md);
      padding: 1.25rem;
    }

    .pedagogy-card h3 {
      margin: 0 0 0.45rem;
      font-size: 1.05rem;
      color: var(--text-primary);
    }

    .pedagogy-card p {
      margin: 0;
      font-size: 0.92rem;
      color: var(--text-secondary);
    }

    /* =====================================================================
       SECTION 5: PRINTABLE / SHAREABLE SUMMARY BLOCK
       ===================================================================== */
    .summary-block {
      background-color: var(--bg-surface);
      border: 1.5px solid var(--border-strong);
      border-radius: var(--radius-lg);
      padding: clamp(1.35rem, 2.5vw, 2rem);
    }

    .summary-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      border-bottom: 1px solid var(--border-hairline);
      padding-bottom: 1rem;
      margin-bottom: 1.25rem;
    }

    .summary-header h3 {
      margin: 0;
      font-size: 1.25rem;
      color: var(--text-primary);
    }

    .summary-meta {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .summary-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.25rem;
    }

    @media (min-width: 760px) {
      .summary-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    .summary-box {
      background-color: var(--bg-subtle);
      border-radius: var(--radius-md);
      padding: 1rem 1.15rem;
      font-size: 0.9rem;
    }

    .summary-box h4 {
      margin: 0 0 0.45rem;
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--accent-hover);
    }

    .summary-box ul {
      margin: 0;
      padding-left: 1.15rem;
      color: var(--text-secondary);
    }

    .summary-box li {
      margin-bottom: 0.3rem;
    }

    /* =====================================================================
       FOOTER
       ===================================================================== */
    footer.site-footer {
      background-color: var(--bg-surface);
      border-top: 1px solid var(--border-hairline);
      padding: 1.75rem 0;
      font-size: 0.86rem;
      color: var(--text-muted);
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
    }

    /* =====================================================================
       PRINT STYLESHEET (@media print)
       Clean PDF / print output without navigation chrome or clipped cards
       ===================================================================== */
    @media print {
      * {
        box-shadow: none !important;
        text-shadow: none !important;
      }

      html, body {
        background-color: #ffffff !important;
        color: #0f172a !important;
        font-size: 10.5pt;
        line-height: 1.45;
      }

      .toc-nav,
      .toolbar-row,
      .no-print {
        display: none !important;
      }

      .site-header {
        border-bottom: 1.5px solid #0f172a;
        padding-top: 0;
        padding-bottom: 1rem;
      }

      main {
        padding-top: 1rem;
        padding-bottom: 1rem;
      }

      section.doc-section {
        margin-top: 1.5rem;
        scroll-margin-top: 0;
      }

      .card,
      .metric-card,
      .results-panel,
      .summary-block,
      .pedagogy-card,
      .table-wrap,
      .thesis-box,
      .attribution-note {
        break-inside: avoid;
        page-break-inside: avoid;
        border: 1px solid #cbd5e1 !important;
        background: #ffffff !important;
      }

      .metrics-grid,
      .assessment-layout,
      .pedagogy-grid,
      .summary-grid {
        display: block;
      }

      .metric-card,
      .results-panel,
      .pedagogy-card,
      .summary-box {
        margin-bottom: 0.9rem;
      }

      .results-panel.sticky-results {
        position: static;
      }

      .progress-track {
        border: 1px solid #94a3b8;
      }

      .progress-fill {
        background-color: #0f766e !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      a {
        color: #0f172a !important;
        text-decoration: none !important;
      }
    }
  </style>
</head>
<body>
  <!-- =====================================================================
       HEADER, AUTHOR BYLINE & ACADEMIC/PRACTITIONER ATTRIBUTION
       ===================================================================== -->
  <header class="site-header" id="top">
    <div class="container">
      <div class="eyebrow-row">
        <span class="badge">ITIL Incident &amp; Problem Management</span>
        <span class="pub-context">GitHub Pages Practitioner &amp; Academic Showcase</span>
      </div>

      <h1 class="site-title">Beyond Closed Tickets: Measuring Root Cause Analysis Quality &amp; Real Outcomes</h1>
      <p class="site-subtitle">
        Why closing Problem tickets on time does not stop repeat outages—and how ITIL Problem Management can grade causal depth, lasting fixes, and real operational relief.
      </p>

      <div class="byline-bar" aria-label="Author and publication metadata">
        <div class="author-block">
          <span class="author-name">Erich Harris — IT Service Delivery Specialist</span>
          <span class="author-role">Perspective: ITIL Incident &amp; Problem Manager &bull; Service Resilience, Causal Diagnostics &amp; Operational Outcomes</span>
        </div>
        <div class="meta-pills">
          <span class="meta-pill">Static Reference Edition</span>
          <span class="meta-pill">Includes Interactive Self-Assessment</span>
          <span class="meta-pill">Print / PDF Ready</span>
        </div>
      </div>

      <aside class="attribution-note" aria-label="Attribution and academic context">
        <strong>Attribution &amp; Academic Context:</strong> Written by Erich Harris as an original practitioner and academic contribution building on prior coursework and lessons from <strong>ACE</strong> on <em>authentic interactive learning</em> and <em>educating and engaging learners in their own learning outcomes</em>—applied here through practical rubrics, self-checks, and reflective review for IT Problem Management.
      </aside>
    </div>
  </header>

  <!-- =====================================================================
       STICKY SECTION NAVIGATION
       ===================================================================== -->
  <nav class="toc-nav" aria-label="Page sections">
    <div class="container toc-inner">
      <span class="toc-label">Sections</span>
      <a class="toc-link" href="#thesis">1. Thesis &amp; Metrics Gap</a>
      <a class="toc-link" href="#core-metrics">2. Four Core RCA Metrics</a>
      <a class="toc-link" href="#self-assessment">3. Interactive Assessment</a>
      <a class="toc-link" href="#ace-learning">4. ACE &amp; Interactive Learning</a>
      <a class="toc-link" href="#printable-summary">5. Shareable Summary</a>
    </div>
  </nav>

  <main class="container">
    <!-- ===================================================================
         SECTION 1: EXECUTIVE THESIS & WHY CURRENT RCA METRICS FALL SHORT
         =================================================================== -->
    <section id="thesis" class="doc-section" aria-labelledby="thesis-heading">
      <div class="section-header">
        <div class="section-kicker">Section 01 &bull; Problem Framing</div>
        <h2 id="thesis-heading" class="section-title">Executive Thesis &amp; Why Current RCA Metrics Fall Short</h2>
        <p class="section-lead">
          When Problem Management is judged by paperwork and ticket closure speed, teams get neat reports and the same outages again.
        </p>
      </div>

      <div class="thesis-box">
        <div class="thesis-label">Core Thesis</div>
        <p class="thesis-statement">
          Standard RCA reporting mistakes activity for results: closed Problem records, on-time post-mortems, and new Known Error entries show that someone filled out the form, whereas real resilience shows up in honest causal chains, fixes that hold in production, and fewer repeat disruptions.
        </p>
      </div>

      <p>
        In day-to-day ITIL Incident and Problem Management, major and repeat incidents rarely keep coming back because an analyst missed a deadline. They come back because leadership rewards clean queues and fast sign-offs while brittle dependencies, workarounds, and bad assumptions stay put. A post-mortem can hit every SLA target on paper and still blame a rushed operator or a "transient glitch"—setting up the exact same failure the next time load shifts or a config drifts.
      </p>
      <p>
        Logging a Known Error article or opening a corrective task does not settle the matter either. A workaround in the KEDB helps responders move faster during an incident, yet it leaves the underlying flaw standing until real engineering or process changes remove it and prove they work under load.
      </p>

      <div class="table-wrap" role="region" aria-label="Comparison of superficial completion metrics versus genuine RCA outcome metrics">
        <table class="comparison-table">
          <thead>
            <tr>
              <th scope="col">Reporting Dimension</th>
              <th scope="col">Superficial Completion Metric (What Teams Often Track)</th>
              <th scope="col">Outcome-Oriented RCA Evaluation (What Actually Matters)</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Problem Ticket Lifecycle</td>
              <td>
                <span class="tag-superficial">Activity</span><br />
                Count of Problem records moved to <em>Closed</em> or <em>Resolved</em> within a reporting period.
              </td>
              <td>
                <span class="tag-outcome">Outcome</span><br />
                Verified elimination or containment of the underlying structural failure mode so repeat incidents decline.
              </td>
            </tr>
            <tr>
              <td>Post-Mortem &amp; RCA Filing</td>
              <td>
                <span class="tag-superficial">Compliance</span><br />
                Percentage of RCA documents submitted within 48–72 hours or meeting template completeness checks.
              </td>
              <td>
                <span class="tag-outcome">Causal Rigor</span><br />
                Accuracy of the causal graph, separation of triggers from root causes, and evidence-backed state reconstruction.
              </td>
            </tr>
            <tr>
              <td>Known Error Database (KEDB)</td>
              <td>
                <span class="tag-superficial">Documentation</span><br />
                Number of new KEDB articles published or linked to active incident queues.
              </td>
              <td>
                <span class="tag-outcome">Resilience &amp; Toil</span><br />
                Faster diagnosis where workarounds are interim, paired with permanent fixes that retire recurring toil.
              </td>
            </tr>
            <tr>
              <td>Remediation &amp; Action Items</td>
              <td>
                <span class="tag-superficial">Output</span><br />
                Number of Jira/change tasks created or marked <em>Done</em> at sprint or ticket close.
              </td>
              <td>
                <span class="tag-outcome">Durability</span><br />
                Post-release verification in production, resistance to bypass/workaround, and sustained absence of recurrence.
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- ===================================================================
         SECTION 2: FOUR CORE RCA QUALITY & OUTCOME METRICS
         =================================================================== -->
    <section id="core-metrics" class="doc-section" aria-labelledby="metrics-heading">
      <div class="section-header">
        <div class="section-kicker">Section 02 &bull; Evaluation Framework</div>
        <h2 id="metrics-heading" class="section-title">Four Core RCA Quality &amp; Outcome Metrics</h2>
        <p class="section-lead">
          Each metric below pairs a clear operational definition with a four-level evaluation rubric (1 = Emerging, 2 = Developing, 3 = Proficient, 4 = Exemplary) and common failure modes observed in practice.
        </p>
      </div>

      <div class="metrics-grid">
        <!-- Metric 1 -->
        <article class="metric-card" aria-labelledby="m1-title">
          <div>
            <span class="metric-num">METRIC 01 &bull; WEIGHT 25%</span>
            <h3 id="m1-title" class="metric-title">Completeness of the Causal Graph</h3>
            <p class="metric-def">
              Checks whether the RCA traces upstream and downstream dependencies, system states, preconditions, and verified links instead of stopping at the first convenient explanation or blaming an individual.
            </p>

            <div class="rubric-box">
              <div class="rubric-heading">Evaluation Rubric</div>
              <ul class="rubric-list">
                <li class="rubric-item">
                  <span class="rubric-level"><span>1</span> Emerging</span>
                  <span class="rubric-desc">Single-cause narrative or blame statement; missing timeline/state evidence and dependency context.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>2</span> Developing</span>
                  <span class="rubric-desc">Chronological timeline present, but key upstream/downstream or config states are asserted without proof.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>3</span> Proficient</span>
                  <span class="rubric-desc">Multi-node causal chain linking dependencies, preconditions, and telemetry across affected services.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>4</span> Exemplary</span>
                  <span class="rubric-desc">Verified causal graph with counterfactual checks, hidden coupling exposed, and explicit uncertainty bounds.</span>
                </li>
              </ul>
            </div>
          </div>

          <div class="failure-modes">
            <div class="failure-modes-title">Common Failure Modes</div>
            <ul>
              <li><strong>Stopping at convenience:</strong> Halting analysis at the first anomalous log or manual operator mistake.</li>
              <li><strong>Unverified leaps:</strong> Assuming correlation ("deployment happened 10 minutes earlier") proves direct causation.</li>
              <li><strong>Blind spots across boundaries:</strong> Ignoring shared queues, DNS/auth dependencies, or batch data states.</li>
            </ul>
          </div>
        </article>

        <!-- Metric 2 -->
        <article class="metric-card" aria-labelledby="m2-title">
          <div>
            <span class="metric-num">METRIC 02 &bull; WEIGHT 25%</span>
            <h3 id="m2-title" class="metric-title">Distinction Between Root Cause, Contributing Factors, and Triggers</h3>
            <p class="metric-def">
              Looks at how clearly the write-up separates structural root causes from environmental or process conditions and from the specific trigger that set the incident off.
            </p>

            <div class="rubric-box">
              <div class="rubric-heading">Evaluation Rubric</div>
              <ul class="rubric-list">
                <li class="rubric-item">
                  <span class="rubric-level"><span>1</span> Emerging</span>
                  <span class="rubric-desc">Conflates trigger, symptom, and root cause (e.g., calling a traffic spike or alert the root cause).</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>2</span> Developing</span>
                  <span class="rubric-desc">Lists contributing factors loosely, but structural gaps remain vague or mixed with surface symptoms.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>3</span> Proficient</span>
                  <span class="rubric-desc">Clearly distinguishes initiating trigger, contributing conditions (tooling, runbooks, capacity), and systemic root cause.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>4</span> Exemplary</span>
                  <span class="rubric-desc">Pinpoints systemic design/governance conditions enabling failure while showing how triggers interact with latent weaknesses.</span>
                </li>
              </ul>
            </div>
          </div>

          <div class="failure-modes">
            <div class="failure-modes-title">Common Failure Modes</div>
            <ul>
              <li><strong>Trigger-as-cause fallacy:</strong> Treating a routine failover, cron job, or load burst as the root cause.</li>
              <li><strong>Symptom substitution:</strong> Labeling a cascading timeout or pool exhaustion as the structural cause.</li>
              <li><strong>Flattened factor lists:</strong> Dumping ten unrelated observations into one bucket without hierarchy.</li>
            </ul>
          </div>
        </article>

        <!-- Metric 3 -->
        <article class="metric-card" aria-labelledby="m3-title">
          <div>
            <span class="metric-num">METRIC 03 &bull; WEIGHT 25%</span>
            <h3 id="m3-title" class="metric-title">Preventive Action Durability ("Actions That Stick")</h3>
            <p class="metric-def">
              Tests whether follow-up actions actually finish, get verified in production, and stay effective over time instead of getting skipped, worked around, or forgotten.
            </p>

            <div class="rubric-box">
              <div class="rubric-heading">Evaluation Rubric</div>
              <ul class="rubric-list">
                <li class="rubric-item">
                  <span class="rubric-level"><span>1</span> Emerging</span>
                  <span class="rubric-desc">Vague or unowned actions ("be more careful," "remind team"); no production verification plan.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>2</span> Developing</span>
                  <span class="rubric-desc">Concrete tasks assigned, but actions rely solely on manual checklists easily bypassed under pressure.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>3</span> Proficient</span>
                  <span class="rubric-desc">Preventive controls, guardrails, or automation implemented and verified in production with clear owners.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>4</span> Exemplary</span>
                  <span class="rubric-desc">Structural safeguards (tests, policy/config guardrails, telemetry alerts) verified in prod and audited against drift.</span>
                </li>
              </ul>
            </div>
          </div>

          <div class="failure-modes">
            <div class="failure-modes-title">Common Failure Modes</div>
            <ul>
              <li><strong>Paper-only closures:</strong> Closing Problem tickets before preventive changes reach production or pass validation.</li>
              <li><strong>Fragile retraining:</strong> Relying on memory or static wiki updates instead of technical or process guardrails.</li>
              <li><strong>Quiet bypasses:</strong> Teams route around slow or brittle controls during urgent releases.</li>
            </ul>
          </div>
        </article>

        <!-- Metric 4 -->
        <article class="metric-card" aria-labelledby="m4-title">
          <div>
            <span class="metric-num">METRIC 04 &bull; WEIGHT 25%</span>
            <h3 id="m4-title" class="metric-title">Business-Impact Reduction Attributable to RCA</h3>
            <p class="metric-def">
              Tracks real post-fix drops in repeat incidents, customer or operational pain, outage minutes, or manual support toil that can be tied back to what the RCA changed.
            </p>

            <div class="rubric-box">
              <div class="rubric-heading">Evaluation Rubric</div>
              <ul class="rubric-list">
                <li class="rubric-item">
                  <span class="rubric-level"><span>1</span> Emerging</span>
                  <span class="rubric-desc">No baseline or follow-up tracking; outcome claims rest purely on assumption after closing the report.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>2</span> Developing</span>
                  <span class="rubric-desc">Anecdotal sense of improvement, but repeat incident rates, SLA/customer impact, or toil are unmeasured.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>3</span> Proficient</span>
                  <span class="rubric-desc">Tracks post-RCA window for repeat incidents, downtime, or manual toil with clear attribution to actions taken.</span>
                </li>
                <li class="rubric-item">
                  <span class="rubric-level"><span>4</span> Exemplary</span>
                  <span class="rubric-desc">Demonstrates sustained reduction in repeat failure/impact over time and feeds learnings into service design.</span>
                </li>
              </ul>
            </div>
          </div>

          <div class="failure-modes">
            <div class="failure-modes-title">Common Failure Modes</div>
            <ul>
              <li><strong>Set-and-forget governance:</strong> Treating RCA sign-off as the finish line with zero 30/60/90-day outcome check.</li>
              <li><strong>Unattributed credit:</strong> Claiming RCA success when traffic simply dropped or a service was decommissioned.</li>
              <li><strong>Hidden toil persistence:</strong> Eliminating P1 outages while leaving daily manual escalations intact.</li>
            </ul>
          </div>
        </article>
      </div>
    </section>

    <!-- ===================================================================
         SECTION 3: INTERACTIVE SELF-ASSESSMENT & LEARNER REFLECTION TOOL
         =================================================================== -->
    <section id="self-assessment" class="doc-section" aria-labelledby="assessment-heading">
      <div class="section-header">
        <div class="section-kicker">Section 03 &bull; Diagnostic &amp; Reflective Practice</div>
        <h2 id="assessment-heading" class="section-title">Interactive Self-Assessment: RCA Quality &amp; Learner Reflection</h2>
        <p class="section-lead">
          Score an actual or training RCA across the four quality dimensions, record incident context, and write a reflection on gaps and next steps. Your results update live and sync with the printable summary below.
        </p>
      </div>

      <div class="toolbar-row no-print">
        <button type="button" id="btn-sample" class="btn btn-primary">Populate Sample RCA Scenario</button>
        <button type="button" id="btn-reset" class="btn btn-secondary">Reset Assessment</button>
      </div>

      <div class="assessment-layout">
        <!-- Left: Scoring Form & Reflection -->
        <form id="rca-assessment-form" class="card" aria-label="RCA Quality Self-Assessment Form">
          <div class="form-group">
            <label for="rca-title" class="form-label">RCA Title or Incident Context (Optional)</label>
            <span class="form-hint">Example: PRB004182 — Checkout Token Cache Eviction During Peak Campaign</span>
            <input type="text" id="rca-title" class="text-input" placeholder="Enter Problem ID, service name, or learning case title..." />
          </div>

          <div id="scorer-container">
            <!-- Dimension 1 -->
            <fieldset class="dimension-scorer">
              <div class="dimension-scorer-head">
                <legend class="dimension-scorer-title">1. Completeness of the Causal Graph</legend>
                <span class="dimension-weight">Weight: 25%</span>
              </div>
              <div class="score-options" role="radiogroup" aria-label="Completeness of the Causal Graph">
                <label class="score-choice">
                  <input type="radio" name="causalGraph" value="1" />
                  <span class="score-tile"><strong>1 &bull; Emerging</strong><span>Single point / blame</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="causalGraph" value="2" checked />
                  <span class="score-tile"><strong>2 &bull; Developing</strong><span>Partial links / states</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="causalGraph" value="3" />
                  <span class="score-tile"><strong>3 &bull; Proficient</strong><span>Verified multi-node chain</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="causalGraph" value="4" />
                  <span class="score-tile"><strong>4 &bull; Exemplary</strong><span>Counterfactual &amp; coupling</span></span>
                </label>
              </div>
            </fieldset>

            <!-- Dimension 2 -->
            <fieldset class="dimension-scorer">
              <div class="dimension-scorer-head">
                <legend class="dimension-scorer-title">2. Root Cause vs. Contributing Factors vs. Triggers</legend>
                <span class="dimension-weight">Weight: 25%</span>
              </div>
              <div class="score-options" role="radiogroup" aria-label="Distinction Between Root Cause, Contributing Factors, and Triggers">
                <label class="score-choice">
                  <input type="radio" name="distinction" value="1" />
                  <span class="score-tile"><strong>1 &bull; Emerging</strong><span>Conflated terms</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="distinction" value="2" checked />
                  <span class="score-tile"><strong>2 &bull; Developing</strong><span>Loose factor list</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="distinction" value="3" />
                  <span class="score-tile"><strong>3 &bull; Proficient</strong><span>Clear structural split</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="distinction" value="4" />
                  <span class="score-tile"><strong>4 &bull; Exemplary</strong><span>Systemic + trigger dynamics</span></span>
                </label>
              </div>
            </fieldset>

            <!-- Dimension 3 -->
            <fieldset class="dimension-scorer">
              <div class="dimension-scorer-head">
                <legend class="dimension-scorer-title">3. Preventive Action Durability ("Actions That Stick")</legend>
                <span class="dimension-weight">Weight: 25%</span>
              </div>
              <div class="score-options" role="radiogroup" aria-label="Preventive Action Durability">
                <label class="score-choice">
                  <input type="radio" name="durability" value="1" />
                  <span class="score-tile"><strong>1 &bull; Emerging</strong><span>Vague / unverified</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="durability" value="2" />
                  <span class="score-tile"><strong>2 &bull; Developing</strong><span>Manual / bypassable</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="durability" value="3" checked />
                  <span class="score-tile"><strong>3 &bull; Proficient</strong><span>Prod-verified controls</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="durability" value="4" />
                  <span class="score-tile"><strong>4 &bull; Exemplary</strong><span>Guardrails &amp; drift checks</span></span>
                </label>
              </div>
            </fieldset>

            <!-- Dimension 4 -->
            <fieldset class="dimension-scorer">
              <div class="dimension-scorer-head">
                <legend class="dimension-scorer-title">4. Business-Impact Reduction Attributable to RCA</legend>
                <span class="dimension-weight">Weight: 25%</span>
              </div>
              <div class="score-options" role="radiogroup" aria-label="Business-Impact Reduction Attributable to RCA">
                <label class="score-choice">
                  <input type="radio" name="impactReduction" value="1" />
                  <span class="score-tile"><strong>1 &bull; Emerging</strong><span>No outcome tracking</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="impactReduction" value="2" checked />
                  <span class="score-tile"><strong>2 &bull; Developing</strong><span>Anecdotal / unmeasured</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="impactReduction" value="3" />
                  <span class="score-tile"><strong>3 &bull; Proficient</strong><span>Measured repeat/toil drop</span></span>
                </label>
                <label class="score-choice">
                  <input type="radio" name="impactReduction" value="4" />
                  <span class="score-tile"><strong>4 &bull; Exemplary</strong><span>Sustained outcome proof</span></span>
                </label>
              </div>
            </fieldset>
          </div>

          <div class="form-group">
            <label for="learner-reflection" class="form-label">Practitioner / Learner Reflection on Gaps &amp; Next Steps</label>
            <span class="form-hint">What assumption went unchallenged, which dependency needs verification, or what evidence will prove durability over the next 30–90 days?</span>
            <textarea id="learner-reflection" class="textarea-input" placeholder="Write your reflection here..."></textarea>
          </div>
        </form>

        <!-- Right: Live Score & Diagnostic Feedback -->
        <aside id="assessment-results" class="results-panel sticky-results" aria-live="polite" aria-label="Live RCA Quality Assessment Results">
          <div class="score-hero">
            <div>
              <div id="composite-score" class="composite-score">2.25 / 4.00</div>
              <div id="composite-pct" class="composite-sub">56% Composite Quality Index (Equal 25% Weights)</div>
            </div>
            <div id="maturity-tier" class="tier-badge tier-developing">Developing Rigor</div>
          </div>

          <ul class="breakdown-list" id="breakdown-list">
            <li>
              <div class="breakdown-row-top">
                <span>Causal Graph Completeness</span>
                <span id="val-causalGraph">2 / 4</span>
              </div>
              <div class="progress-track"><div id="bar-causalGraph" class="progress-fill" style="width: 50%;"></div></div>
            </li>
            <li>
              <div class="breakdown-row-top">
                <span>Root Cause vs. Trigger Distinction</span>
                <span id="val-distinction">2 / 4</span>
              </div>
              <div class="progress-track"><div id="bar-distinction" class="progress-fill" style="width: 50%;"></div></div>
            </li>
            <li>
              <div class="breakdown-row-top">
                <span>Preventive Action Durability</span>
                <span id="val-durability">3 / 4</span>
              </div>
              <div class="progress-track"><div id="bar-durability" class="progress-fill" style="width: 75%;"></div></div>
            </li>
            <li>
              <div class="breakdown-row-top">
                <span>Business-Impact Reduction</span>
                <span id="val-impactReduction">2 / 4</span>
              </div>
              <div class="progress-track"><div id="bar-impactReduction" class="progress-fill" style="width: 50%;"></div></div>
            </li>
          </ul>

          <div class="diagnostic-box">
            <h4>Targeted Diagnostic Feedback</h4>
            <ul id="diagnostic-list"></ul>
          </div>

          <div class="reflection-preview">
            <div class="reflection-preview-label">Current Reflection Excerpt</div>
            <div id="reflection-live-display" class="reflection-text-display">No reflection entered yet. Add notes on the left to capture your gap analysis and next steps.</div>
          </div>
        </aside>
      </div>
    </section>

    <!-- ===================================================================
         SECTION 4: ACE & AUTHENTIC INTERACTIVE LEARNING REFLECTION
         =================================================================== -->
    <section id="ace-learning" class="doc-section" aria-labelledby="ace-heading">
      <div class="section-header">
        <div class="section-kicker">Section 04 &bull; Pedagogy &amp; Practice</div>
        <h2 id="ace-heading" class="section-title">ACE &amp; Authentic Interactive Learning in IT Problem Management</h2>
        <p class="section-lead">
          Applying lessons from ACE on authentic interactive learning and learner ownership of outcomes to how RCA reviews and Problem Management are practiced.
        </p>
      </div>

      <p>
        Too often, Problem Management training and RCA reviews treat analysis like a fill-in-the-blank exercise: spot a trend, run a quick "5 Whys," file the report, and move on. People can learn the terms without ever wrestling with noisy alerts, partial logs, release pressure, or whether a fix still holds weeks later.
      </p>
      <p>
        Lessons from <strong>ACE</strong> around <em>authentic interactive learning</em> and <em>engaging learners in their own learning outcomes</em> point to a better way. When learners and analysts score realistic incident cases against plain criteria—and see right away where their causal chain or follow-up plan falls short—they own both the reasoning and the operational result.
      </p>

      <div class="pedagogy-grid">
        <article class="pedagogy-card">
          <h3>Realistic Cases Over Clean Examples</h3>
          <p>
            Real incidents come with missing timestamps, competing theories, and pressure to close fast. Practicing on messy cases builds judgment that sanitized examples never test.
          </p>
        </article>
        <article class="pedagogy-card">
          <h3>Shared Rubric Self-Checks</h3>
          <p>
            Clear criteria give reviewers and learners concrete language to spot when a "root cause" is really just a trigger or a guess, cutting down on vague feedback.
          </p>
        </article>
        <article class="pedagogy-card">
          <h3>Ownership of What Happens Next</h3>
          <p>
            Asking learners what proof will show an action stuck—and whether repeat impact actually fell—keeps attention on real outcomes rather than just turning in work.
          </p>
        </article>
      </div>
    </section>

    <!-- ===================================================================
         SECTION 5: PRINTABLE / SHAREABLE SUMMARY BLOCK
         =================================================================== -->
    <section id="printable-summary" class="doc-section" aria-labelledby="summary-heading">
      <div class="section-header">
        <div class="section-kicker">Section 05 &bull; Export &amp; Sharing</div>
        <h2 id="summary-heading" class="section-title">Printable / Shareable Summary Block</h2>
        <p class="section-lead">
          A concise executive and learner takeaway sheet synchronized with your interactive assessment above. Use the print button to save as PDF or print cleanly.
        </p>
      </div>

      <div class="summary-block" id="summary-card">
        <div class="summary-header">
          <div>
            <h3 id="summary-rca-title">RCA Quality &amp; Outcome Evaluation Summary</h3>
            <div class="summary-meta">
              Author: Erich Harris, IT Service Delivery Specialist &bull; Perspective: ITIL Incident &amp; Problem Management
            </div>
          </div>
          <button type="button" id="btn-print" class="btn btn-primary no-print">Print / Save as PDF</button>
        </div>

        <div class="summary-grid">
          <div class="summary-box">
            <h4>Core Framework Takeaways</h4>
            <ul>
              <li>Closed Problem tickets, KEDB counts, and on-time filings measure activity, not resilience.</li>
              <li>Strong RCAs trace verified causal links and separate triggers and contributing factors from systemic causes.</li>
              <li>Actions stick when verified in production, hard to bypass, and tied to lower repeat impact or toil.</li>
              <li>Interactive self-checks and learner reflection help people own both analysis quality and outcomes.</li>
            </ul>
          </div>

          <div class="summary-box">
            <h4>Current Assessment Snapshot</h4>
            <p style="margin-bottom: 0.45rem; color: var(--text-primary); font-weight: 600;">
              Composite Score: <span id="summary-score">2.25 / 4.00</span> (<span id="summary-tier">Developing Rigor</span>)
            </p>
            <ul id="summary-dimension-list">
              <li>Causal Graph Completeness: 2/4</li>
              <li>Root Cause vs. Trigger Distinction: 2/4</li>
              <li>Preventive Action Durability: 3/4</li>
              <li>Business-Impact Reduction: 2/4</li>
            </ul>
            <div style="margin-top: 0.65rem;">
              <strong style="font-size: 0.82rem; color: var(--text-primary);">Learner / Reviewer Reflection:</strong>
              <p id="summary-reflection" style="margin: 0.25rem 0 0; color: var(--text-secondary); font-style: italic; white-space: pre-wrap;">No reflection entered yet.</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <div>
        <strong>Erich Harris</strong> — IT Service Delivery Specialist &bull; ITIL Incident &amp; Problem Management
      </div>
      <div>
        Reflects lessons from ACE on authentic interactive learning &amp; learner ownership of outcomes.
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       LIGHTWEIGHT VANILLA JAVASCRIPT
       - Interactive RCA Quality Self-Assessment & Live Diagnostics
       - Syncs results with Printable / Shareable Summary Block
       - Sample scenario & reset controls
       - Print trigger & active TOC highlight
       ===================================================================== -->
  <script>
    (function () {
      "use strict";

      // Equal weights across the four core RCA quality & outcome dimensions
      const DIMENSIONS = [
        {
          key: "causalGraph",
          label: "Causal Graph Completeness",
          weight: 0.25,
          lowTip: "Expand the causal graph beyond a single node or human error: verify upstream/downstream dependencies, system states, and time-aligned telemetry."
        },
        {
          key: "distinction",
          label: "Root Cause vs. Trigger Distinction",
          weight: 0.25,
          lowTip: "Separate the initiating trigger (what kicked off the event) and contributing factors from the underlying structural/systemic root cause."
        },
        {
          key: "durability",
          label: "Preventive Action Durability",
          weight: 0.25,
          lowTip: "Strengthen action durability by moving beyond manual reminders toward automated guardrails, production verification, and anti-bypass checks."
        },
        {
          key: "impactReduction",
          label: "Business-Impact Reduction",
          weight: 0.25,
          lowTip: "Define a baseline and follow-up window (e.g., 30/60/90 days) to verify actual drops in repeat incidents, downtime, or manual support toil."
        }
      ];

      const form = document.getElementById("rca-assessment-form");
      const titleInput = document.getElementById("rca-title");
      const reflectionInput = document.getElementById("learner-reflection");
      const btnSample = document.getElementById("btn-sample");
      const btnReset = document.getElementById("btn-reset");
      const btnPrint = document.getElementById("btn-print");

      const compositeScoreEl = document.getElementById("composite-score");
      const compositePctEl = document.getElementById("composite-pct");
      const maturityTierEl = document.getElementById("maturity-tier");
      const diagnosticListEl = document.getElementById("diagnostic-list");
      const reflectionLiveEl = document.getElementById("reflection-live-display");

      const summaryTitleEl = document.getElementById("summary-rca-title");
      const summaryScoreEl = document.getElementById("summary-score");
      const summaryTierEl = document.getElementById("summary-tier");
      const summaryDimListEl = document.getElementById("summary-dimension-list");
      const summaryReflectionEl = document.getElementById("summary-reflection");

      /**
       * Reads current radio selections (1..4) for each dimension.
       */
      function getScores() {
        const scores = {};
        DIMENSIONS.forEach((dim) => {
          const checked = form.querySelector(`input[name="${dim.key}"]:checked`);
          scores[dim.key] = checked ? parseInt(checked.value, 10) : 2;
        });
        return scores;
      }

      /**
       * Maps a composite score (1.00 to 4.00) to a maturity tier label and CSS class.
       */
      function getTier(composite) {
        if (composite < 1.75) {
          return { label: "Emerging / Compliance-Bound", className: "tier-badge tier-emerging" };
        }
        if (composite < 2.65) {
          return { label: "Developing Rigor", className: "tier-badge tier-developing" };
        }
        if (composite < 3.45) {
          return { label: "Proficient & Outcome-Aligned", className: "tier-badge tier-proficient" };
        }
        return { label: "Exemplary Systemic Resilience", className: "tier-badge tier-exemplary" };
      }

      /**
       * Recomputes composite score, updates dimension bars, generates diagnostic
       * feedback for lowest-scoring dimensions, and updates the printable summary.
       */
      function updateAssessment() {
        const scores = getScores();
        let weightedSum = 0;

        DIMENSIONS.forEach((dim) => {
          const val = scores[dim.key];
          weightedSum += val * dim.weight;

          const valEl = document.getElementById(`val-${dim.key}`);
          const barEl = document.getElementById(`bar-${dim.key}`);
          if (valEl) valEl.textContent = `${val} / 4`;
          if (barEl) barEl.style.width = `${(val / 4) * 100}%`;
        });

        const composite = Number(weightedSum.toFixed(2));
        const pct = Math.round(((composite - 1) / 3) * 100);
        const tier = getTier(composite);

        compositeScoreEl.textContent = `${composite.toFixed(2)} / 4.00`;
        compositePctEl.textContent = `${pct}% Maturity Progression (Equal 25% Weights)`;
        maturityTierEl.textContent = tier.label;
        maturityTierEl.className = tier.className;

        // Build targeted diagnostic recommendations
        const sortedDims = [...DIMENSIONS].sort((a, b) => scores[a.key] - scores[b.key]);
        const lowestScore = scores[sortedDims[0].key];
        const focusDims = sortedDims.filter((d) => scores[d.key] <= Math.max(2, lowestScore));

        diagnosticListEl.innerHTML = "";
        if (composite >= 3.5) {
          const li = document.createElement("li");
          li.textContent = "Strong balance across causal mapping, structural distinction, action durability, and impact tracking. Focus next on sharing patterns across peer services.";
          diagnosticListEl.appendChild(li);
        } else {
          focusDims.slice(0, 3).forEach((dim) => {
            const li = document.createElement("li");
            li.innerHTML = `<strong>${dim.label} (${scores[dim.key]}/4):</strong> ${dim.lowTip}`;
            diagnosticListEl.appendChild(li);
          });
        }

        // Sync reflection text
        const rcaTitle = titleInput.value.trim();
        const reflectionText = reflectionInput.value.trim();

        if (reflectionText) {
          reflectionLiveEl.textContent = reflectionText;
          reflectionLiveEl.style.fontStyle = "normal";
          summaryReflectionEl.textContent = reflectionText;
          summaryReflectionEl.style.fontStyle = "normal";
        } else {
          reflectionLiveEl.textContent = "No reflection entered yet. Add notes on the left to capture your gap analysis and next steps.";
          reflectionLiveEl.style.fontStyle = "italic";
          summaryReflectionEl.textContent = "No reflection entered yet.";
          summaryReflectionEl.style.fontStyle = "italic";
        }

        // Sync printable summary block
        summaryTitleEl.textContent = rcaTitle
          ? `RCA Summary — ${rcaTitle}`
          : "RCA Quality & Outcome Evaluation Summary";
        summaryScoreEl.textContent = `${composite.toFixed(2)} / 4.00`;
        summaryTierEl.textContent = tier.label;

        summaryDimListEl.innerHTML = "";
        DIMENSIONS.forEach((dim) => {
          const li = document.createElement("li");
          li.textContent = `${dim.label}: ${scores[dim.key]}/4`;
          summaryDimListEl.appendChild(li);
        });
      }

      /**
       * Populates a realistic sample RCA scenario for immediate testing.
       */
      function populateSample() {
        titleInput.value = "PRB005912 — Order Queue Backlog After Auth Cert Rotation";
        const sampleValues = {
          causalGraph: "3",
          distinction: "3",
          durability: "2",
          impactReduction: "2"
        };

        Object.keys(sampleValues).forEach((key) => {
          const radio = form.querySelector(`input[name="${key}"][value="${sampleValues[key]}"]`);
          if (radio) radio.checked = true;
        });

        reflectionInput.value =
          "Gap: Our causal graph captured the expired secondary auth token and queue retry storm well, but preventive actions still rely on a manual pre-rotation checklist rather than an automated expiry alert and canary check. Next step: add automated 14-day cert expiry telemetry and track repeat queue-backlog incidents over the next 60 days.";

        updateAssessment();
      }

      /**
       * Resets the assessment back to neutral default values.
       */
      function resetAssessment() {
        titleInput.value = "";
        reflectionInput.value = "";
        const defaults = {
          causalGraph: "2",
          distinction: "2",
          durability: "3",
          impactReduction: "2"
        };
        Object.keys(defaults).forEach((key) => {
          const radio = form.querySelector(`input[name="${key}"][value="${defaults[key]}"]`);
          if (radio) radio.checked = true;
        });
        updateAssessment();
      }

      // Event listeners
      form.addEventListener("change", updateAssessment);
      titleInput.addEventListener("input", updateAssessment);
      reflectionInput.addEventListener("input", updateAssessment);
      btnSample.addEventListener("click", populateSample);
      btnReset.addEventListener("click", resetAssessment);
      btnPrint.addEventListener("click", function () {
        window.print();
      });

      // Highlight active TOC link on scroll
      const sections = document.querySelectorAll("main section.doc-section");
      const navLinks = document.querySelectorAll(".toc-link");

      if ("IntersectionObserver" in window && sections.length && navLinks.length) {
        const observer = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                const id = entry.target.getAttribute("id");
                navLinks.forEach((link) => {
                  link.classList.toggle("is-active", link.getAttribute("href") === `#${id}`);
                });
              }
            });
          },
          { rootMargin: "-20% 0px -65% 0px", threshold: 0.05 }
        );
        sections.forEach((sec) => observer.observe(sec));
      }

      // Initialize default state on load
      updateAssessment();
    })();
  </script>
</body>
</html>
