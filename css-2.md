/* =============================================
   Redmine Clone - スタイルシート
   ============================================= */

:root {
  --primary:        #0969da;
  --primary-dark:   #0550ae;
  --primary-light:  #218bff;
  --header-bg:      #24292f;
  --sidebar-bg:     #24292f;
  --sidebar-text:   #e6edf3;
  --body-bg:        #f6f8fa;
  --surface:        #ffffff;
  --surface-alt:    #f6f8fa;
  --border:         #d0d7de;
  --text-primary:   #1f2328;
  --text-secondary: #656d76;
  --text-muted:     #9198a1;
  --shadow:         0 1px 0 rgba(27,31,36,0.04), 0 1px 3px rgba(27,31,36,0.08);
  --shadow-lg:      0 8px 24px rgba(140,149,159,0.2);
  --radius:         6px;
  --radius-lg:      6px;

  --status-open:        #1a7f37;
  --status-in_progress: #0969da;
  --status-on_hold:     #9a6700;
  --status-resolved:    #8250df;
  --status-closed:      #656d76;

  --priority-immediate: #d1242f;
  --priority-urgent:    #e36209;
  --priority-high:      #bc4c00;
  --priority-normal:    #0969da;
  --priority-low:       #6e7781;
}

/* ===== DARK MODE ===== */
[data-theme="dark"] {
  --primary:        #58a6ff;
  --primary-dark:   #388bfd;
  --primary-light:  #79c0ff;
  --header-bg:      #161b22;
  --sidebar-bg:     #161b22;
  --sidebar-text:   #e6edf3;
  --body-bg:        #0d1117;
  --surface:        #161b22;
  --surface-alt:    #21262d;
  --border:         #30363d;
  --text-primary:   #e6edf3;
  --text-secondary: #8b949e;
  --text-muted:     #6e7781;
  --shadow:         0 1px 0 rgba(27,31,36,0.8), 0 1px 3px rgba(0,0,0,0.4);
  --shadow-lg:      0 8px 24px rgba(0,0,0,0.55);

  --status-open:        #3fb950;
  --status-in_progress: #58a6ff;
  --status-on_hold:     #d29922;
  --status-resolved:    #a371f7;
  --status-closed:      #8b949e;

  --priority-immediate: #f85149;
  --priority-urgent:    #ffa657;
  --priority-high:      #e3b341;
  --priority-normal:    #58a6ff;
  --priority-low:       #8b949e;
}

*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", "Noto Sans JP", Helvetica, Arial, sans-serif;
  font-size: 14px;
  color: var(--text-primary);
  background: var(--body-bg);
  line-height: 1.5;
  transition: background 0.25s, color 0.25s;
}

/* ===== HEADER ===== */
#header {
  background: var(--header-bg);
  color: #fff;
  height: 48px;
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  box-shadow: 0 2px 6px rgba(0,0,0,0.25);
}

.header-inner {
  display: flex;
  align-items: center;
  height: 100%;
  padding: 0 16px;
  gap: 24px;
}

.header-logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  font-size: 16px;
  white-space: nowrap;
}

.logo-icon { font-size: 18px; }

.header-nav {
  display: flex;
  gap: 2px;
  flex: 1;
}

.nav-link {
  color: rgba(255,255,255,0.85);
  text-decoration: none;
  padding: 6px 12px;
  border-radius: var(--radius);
  font-size: 13px;
  transition: background 0.15s;
}
.nav-link:hover,
.nav-link.active {
  background: rgba(255,255,255,0.2);
  color: #fff;
}

.header-actions { margin-left: auto; }

.btn-white {
  background: #fff;
  color: var(--primary);
  font-weight: 600;
  border: none;
}
.btn-white:hover { background: rgba(255,255,255,0.9); }

.btn-theme {
  background: rgba(255,255,255,0.15);
  border: 1px solid rgba(255,255,255,0.3);
  color: #fff;
  font-size: 16px;
  padding: 5px 10px;
  line-height: 1;
  border-radius: var(--radius);
  transition: background 0.15s;
}
.btn-theme:hover { background: rgba(255,255,255,0.25); }

/* ===== LAYOUT ===== */
.layout {
  display: flex;
  min-height: 100vh;
  padding-top: 48px;
}

/* ===== SIDEBAR ===== */
.sidebar {
  width: 220px;
  min-width: 220px;
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  position: fixed;
  top: 48px; bottom: 0; left: 0;
  z-index: 50;
  overflow-y: auto;
  transition: background 0.25s;
}

.project-info {
  padding: 14px 16px;
  background: rgba(0,0,0,0.25);
  border-bottom: 1px solid rgba(255,255,255,0.08);
}
.project-name {
  font-size: 14px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 2px;
}
.project-id {
  font-size: 11px;
  color: rgba(255,255,255,0.45);
}

.sidebar-nav {
  padding: 8px 0;
  border-bottom: 1px solid rgba(255,255,255,0.08);
}
.sidebar-nav ul { list-style: none; }

.sidebar-link {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  color: var(--sidebar-text);
  text-decoration: none;
  font-size: 13px;
  transition: background 0.15s;
}
.sidebar-link:hover,
.sidebar-link.active {
  background: rgba(255,255,255,0.12);
  color: #fff;
}

.sidebar-section { padding: 14px 16px; }

.sidebar-section-title {
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: rgba(255,255,255,0.45);
  margin-bottom: 10px;
}

.filter-group {
  margin-bottom: 10px;
}
.filter-group label {
  display: block;
  font-size: 11px;
  color: rgba(255,255,255,0.6);
  margin-bottom: 4px;
}
.filter-label {
  font-size: 11px;
  color: rgba(255,255,255,0.6);
  margin-bottom: 5px;
}
.filter-checks {
  display: flex;
  flex-direction: column;
  gap: 3px;
}
.filter-check {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: rgba(255,255,255,0.85);
  cursor: pointer;
  padding: 2px 4px;
  border-radius: 4px;
  transition: background 0.1s;
}
.filter-check:hover {
  background: rgba(255,255,255,0.08);
}
.filter-check input[type="checkbox"] {
  width: 13px;
  height: 13px;
  accent-color: var(--primary);
  cursor: pointer;
  flex-shrink: 0;
}
.filter-group select {
  width: 100%;
  padding: 5px 8px;
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: var(--radius);
  color: #fff;
  font-size: 12px;
  cursor: pointer;
}
[data-theme="dark"] .filter-group select {
  background: rgba(255,255,255,0.07);
}
.filter-group select option { background: #444; color: #fff; }
[data-theme="dark"] .filter-group select option { background: #1e1e30; }

.filter-buttons {
  display: flex;
  gap: 6px;
  margin-top: 10px;
}

/* ===== MAIN CONTENT ===== */
.main-content {
  flex: 1;
  margin-left: 220px;
  padding: 20px;
  min-width: 0;
}

/* ===== TOOLBAR ===== */
.toolbar {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.search-box {
  display: flex;
  align-items: center;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  flex: 1;
  max-width: 400px;
}
.search-box input {
  flex: 1;
  border: none;
  padding: 8px 12px;
  font-size: 13px;
  outline: none;
}
.search-box button {
  border: none;
  background: none;
  padding: 8px 12px;
  cursor: pointer;
  color: var(--text-secondary);
  font-size: 14px;
}

.view-toggle {
  display: flex;
  gap: 4px;
  margin-left: auto;
}
.view-btn {
  padding: 6px 14px;
  border: 1px solid var(--border);
  background: var(--surface);
  border-radius: var(--radius);
  cursor: pointer;
  font-size: 13px;
  color: var(--text-secondary);
  transition: all 0.15s;
}
.view-btn.active {
  background: var(--primary);
  border-color: var(--primary);
  color: #fff;
}

/* ===== VIEWS ===== */
.view { display: none; }
.view.active { display: block; }

.view-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 16px;
}
.view-header h2 {
  font-size: 18px;
  font-weight: 600;
}

.count-badge {
  background: #e8e8e8;
  color: var(--text-secondary);
  padding: 2px 10px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
}

/* ===== ISSUE TABLE ===== */
.table-wrapper {
  background: var(--surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  overflow-x: auto;
  transition: background 0.25s;
}

.issue-table {
  width: 100%;
  border-collapse: collapse;
}
.issue-table th {
  background: var(--surface-alt);
  padding: 10px 12px;
  text-align: left;
  font-weight: 600;
  font-size: 11px;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 2px solid var(--border);
  white-space: nowrap;
}
.issue-table th.sortable {
  cursor: pointer;
  user-select: none;
  transition: background 0.1s, color 0.1s;
}
.issue-table th.sortable:hover {
  background: var(--border);
  color: var(--text-primary);
}
.issue-table th.sort-asc,
.issue-table th.sort-desc {
  color: var(--primary);
  background: var(--surface-alt);
}
.sort-icon {
  display: inline-block;
  width: 12px;
  font-style: normal;
  font-size: 10px;
  margin-left: 2px;
  opacity: 0.4;
}
.sort-icon::after { content: '⇅'; }
th.sort-asc  .sort-icon::after { content: '↑'; opacity: 1; }
th.sort-desc .sort-icon::after { content: '↓'; opacity: 1; }
.issue-table td {
  padding: 10px 12px;
  border-bottom: 1px solid var(--border);
  vertical-align: middle;
}
.issue-table tr:last-child td { border-bottom: none; }
.issue-table tbody tr {
  cursor: pointer;
  transition: background 0.1s;
}
.issue-table tbody tr:hover { background: var(--surface-alt); }

.col-id       { width: 48px; }
.col-status   { width: 90px; }
.col-priority { width: 80px; }
.col-category { width: 110px; }
.col-assignee { width: 100px; }
.col-due      { width: 90px; }
.col-updated  { width: 90px; }

.issue-id-cell {
  color: var(--text-muted);
  font-size: 12px;
}

.issue-title-link {
  color: var(--primary);
  font-weight: 500;
  text-decoration: none;
  margin-left: 4px;
}
.issue-title-link:hover { text-decoration: underline; }

/* ===== BADGES ===== */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 7px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 600;
  white-space: nowrap;
}

/* Status */
.badge-open        { background: #dafbe1; color: #116329; }
.badge-in_progress { background: #ddf4ff; color: #0550ae; }
.badge-on_hold     { background: #fff8c5; color: #9a6700; }
.badge-resolved    { background: #fbefff; color: #6e40c9; }
.badge-closed      { background: #eaeef2; color: #57606a; }

/* Priority */
.badge-immediate { background: #ffebe9; color: #d1242f; }
.badge-urgent    { background: #fff1e5; color: #bc4c00; }
.badge-high      { background: #fff8e1; color: #9a6700; }
.badge-normal    { background: #ddf4ff; color: #0550ae; }
.badge-low       { background: #eaeef2; color: #57606a; }

/* Tracker */
.badge-bug     { background: #ffebe9; color: #d1242f; }
.badge-feature { background: #ddf4ff; color: #0550ae; }
.badge-task    { background: #dafbe1; color: #116329; }
.badge-support { background: #fff8c5; color: #9a6700; }

/* ===== DARK MODE BADGES ===== */
[data-theme="dark"] .badge-open        { background: #033a16; color: #3fb950; }
[data-theme="dark"] .badge-in_progress { background: #0c2d6b; color: #79c0ff; }
[data-theme="dark"] .badge-on_hold     { background: #341a00; color: #d29922; }
[data-theme="dark"] .badge-resolved    { background: #2e1750; color: #d2a8ff; }
[data-theme="dark"] .badge-closed      { background: #21262d; color: #8b949e; }

[data-theme="dark"] .badge-immediate { background: #3d0606; color: #f85149; }
[data-theme="dark"] .badge-urgent    { background: #3d1a00; color: #ffa657; }
[data-theme="dark"] .badge-high      { background: #341a00; color: #e3b341; }
[data-theme="dark"] .badge-normal    { background: #0c2d6b; color: #79c0ff; }
[data-theme="dark"] .badge-low       { background: #21262d; color: #8b949e; }

[data-theme="dark"] .badge-bug     { background: #3d0606; color: #f85149; }
[data-theme="dark"] .badge-feature { background: #0c2d6b; color: #79c0ff; }
[data-theme="dark"] .badge-task    { background: #033a16; color: #3fb950; }
[data-theme="dark"] .badge-support { background: #341a00; color: #d29922; }

/* ===== EMPTY STATE ===== */
.empty-state {
  text-align: center;
  padding: 60px 20px;
  background: var(--surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  color: var(--text-muted);
}
.empty-icon { font-size: 48px; margin-bottom: 12px; }
.empty-state p { font-size: 15px; margin-bottom: 16px; }

/* ===== KANBAN ===== */
.kanban-board {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  align-items: start;
}

.kanban-column {
  background: var(--surface-alt);
  border-radius: var(--radius-lg);
  padding: 12px;
  transition: background 0.25s;
}

.kanban-column-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 2px solid var(--border);
}
.kanban-column[data-status="open"]        .kanban-column-header { border-bottom-color: var(--status-open); }
.kanban-column[data-status="in_progress"] .kanban-column-header { border-bottom-color: var(--status-in_progress); }
.kanban-column[data-status="on_hold"]     .kanban-column-header { border-bottom-color: var(--status-on_hold); }
.kanban-column[data-status="resolved"]    .kanban-column-header { border-bottom-color: var(--status-resolved); }
.kanban-column[data-status="closed"]      .kanban-column-header { border-bottom-color: var(--status-closed); }

.btn-close-all {
  font-size: 11px;
  padding: 2px 8px;
  border: 1px solid var(--status-resolved);
  border-radius: 20px;
  background: transparent;
  color: var(--status-resolved);
  cursor: pointer;
  font-weight: 600;
  transition: all 0.15s;
  white-space: nowrap;
}
.btn-close-all:hover {
  background: var(--status-resolved);
  color: #fff;
}
[data-theme="dark"] .btn-close-all:hover {
  color: #000;
}

.column-title {
  font-weight: 600;
  font-size: 13px;
}
.column-count {
  background: #aaa;
  color: #fff;
  font-size: 11px;
  font-weight: 700;
  padding: 1px 7px;
  border-radius: 20px;
}

.kanban-cards {
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-height: 48px;
  border-radius: var(--radius);
  transition: background 0.15s;
}
.kanban-cards.drag-over {
  background: rgba(9,105,218,0.06);
  outline: 2px dashed var(--primary);
}

.kanban-card {
  background: var(--surface);
  border-radius: var(--radius);
  padding: 10px 12px;
  box-shadow: var(--shadow);
  cursor: pointer;
  transition: transform 0.1s, box-shadow 0.1s, background 0.25s;
  border-left: 3px solid transparent;
  user-select: none;
}
.kanban-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(0,0,0,0.13);
}
.kanban-card.dragging {
  opacity: 0.4;
  transform: rotate(1.5deg);
}

.kanban-card[data-priority="immediate"] { border-left-color: var(--priority-immediate); }
.kanban-card[data-priority="urgent"]    { border-left-color: var(--priority-urgent); }
.kanban-card[data-priority="high"]      { border-left-color: var(--priority-high); }
.kanban-card[data-priority="normal"]    { border-left-color: var(--priority-normal); }
.kanban-card[data-priority="low"]       { border-left-color: var(--priority-low); }

.card-id {
  font-size: 11px;
  color: var(--text-muted);
  margin-bottom: 4px;
  display: flex;
  align-items: center;
  gap: 5px;
}
.card-title {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: 8px;
  line-height: 1.4;
}
.card-meta {
  display: flex;
  align-items: center;
  gap: 5px;
  flex-wrap: wrap;
}
.card-assignee {
  font-size: 11px;
  color: var(--text-secondary);
  background: var(--surface-alt);
  padding: 1px 6px;
  border-radius: 20px;
}
.card-due {
  font-size: 11px;
  color: var(--text-muted);
}
.card-due.overdue {
  color: var(--priority-urgent);
  font-weight: 600;
}

.btn-add-card {
  width: 100%;
  margin-top: 8px;
  padding: 6px;
  border: 1px dashed #ccc;
  background: transparent;
  border-radius: var(--radius);
  color: var(--text-muted);
  cursor: pointer;
  font-size: 12px;
  transition: all 0.15s;
}
.btn-add-card:hover {
  border-color: var(--primary);
  color: var(--primary);
  background: rgba(9,105,218,0.05);
}

/* ===== SUMMARY ===== */
.summary-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  margin-bottom: 20px;
}

.summary-card {
  background: var(--surface);
  border-radius: var(--radius-lg);
  padding: 20px;
  text-align: center;
  box-shadow: var(--shadow);
  border-top: 4px solid var(--border);
}
.summary-open        { border-top-color: var(--status-open); }
.summary-inprogress  { border-top-color: var(--status-in_progress); }
.summary-on_hold     { border-top-color: var(--status-on_hold); }
.summary-resolved    { border-top-color: var(--status-resolved); }
.summary-closed      { border-top-color: var(--status-closed); }

.summary-number {
  font-size: 36px;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 4px;
}
.summary-label {
  font-size: 13px;
  color: var(--text-secondary);
}

.summary-sections {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.summary-section {
  background: var(--surface);
  border-radius: var(--radius-lg);
  padding: 16px;
  box-shadow: var(--shadow);
  transition: background 0.25s;
}
.summary-section h3 {
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-secondary);
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--border);
}

.priority-bars { display: flex; flex-direction: column; gap: 8px; }
.priority-bar-row {
  display: flex;
  align-items: center;
  gap: 10px;
}
.priority-bar-label {
  width: 50px;
  font-size: 12px;
  color: var(--text-secondary);
  text-align: right;
}
.priority-bar-track {
  flex: 1;
  height: 8px;
  background: var(--surface-alt);
  border-radius: 4px;
  overflow: hidden;
}
.priority-bar-fill {
  height: 100%;
  border-radius: 4px;
  transition: width 0.4s ease;
}
.priority-bar-count {
  width: 28px;
  font-size: 12px;
  color: var(--text-secondary);
}

.overdue-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 7px 0;
  border-bottom: 1px solid var(--border);
  font-size: 13px;
}
.overdue-item:last-child { border-bottom: none; }
.overdue-date {
  margin-left: auto;
  font-size: 12px;
  color: var(--priority-urgent);
  font-weight: 600;
  white-space: nowrap;
}
.overdue-empty {
  color: var(--text-muted);
  font-size: 13px;
  padding: 8px 0;
}

/* ===== BUTTONS ===== */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  padding: 8px 16px;
  border-radius: var(--radius);
  border: none;
  cursor: pointer;
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
  transition: all 0.15s;
  text-decoration: none;
}
.btn-primary { background: var(--primary); color: #fff; }
.btn-primary:hover { background: var(--primary-dark); }

.btn-secondary { background: #6b7280; color: #fff; }
.btn-secondary:hover { background: #4b5563; }

.btn-danger { background: #ef4444; color: #fff; }
.btn-danger:hover { background: #dc2626; }

.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
  border: 1px solid var(--border);
}
.btn-ghost:hover { background: var(--surface-alt); }

.btn-sm { padding: 5px 10px; font-size: 12px; }

/* ===== MODAL ===== */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  z-index: 200;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 48px 16px 32px;
  overflow-y: auto;
}
.modal-overlay.hidden { display: none; }

.modal {
  background: var(--surface);
  border-radius: var(--radius-lg);
  width: 100%;
  max-width: 740px;
  box-shadow: var(--shadow-lg);
  transition: background 0.25s;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 20px;
  background: var(--primary);
  color: #fff;
  border-radius: var(--radius-lg) var(--radius-lg) 0 0;
}
.modal-header h2 { font-size: 15px; font-weight: 600; }

.modal-close {
  background: none;
  border: none;
  color: #fff;
  font-size: 20px;
  cursor: pointer;
  padding: 2px 8px;
  border-radius: var(--radius);
  line-height: 1;
  transition: background 0.15s;
}
.modal-close:hover { background: rgba(255,255,255,0.2); }

.modal-body {
  padding: 20px;
  max-height: calc(100vh - 160px);
  overflow-y: auto;
}

/* ===== FORM ===== */
.form-row {
  display: flex;
  gap: 14px;
  margin-bottom: 14px;
}
.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 5px;
  min-width: 0;
}
.form-full { flex: 0 0 100%; }

.form-group label {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
.required { color: var(--primary); }

.form-group input,
.form-group select,
.form-group textarea {
  padding: 8px 10px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  font-size: 13px;
  font-family: inherit;
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s, background 0.25s, color 0.25s;
  background: var(--surface);
  color: var(--text-primary);
}
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(9,105,218,0.1);
}
.form-group textarea {
  resize: vertical;
  min-height: 90px;
}

.form-actions {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  padding-top: 10px;
  border-top: 1px solid var(--border);
  margin-top: 4px;
}

/* ===== ISSUE DETAIL ===== */
.detail-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}
.detail-meta {
  display: flex;
  align-items: center;
  gap: 8px;
}
.detail-id {
  font-size: 13px;
  color: var(--text-muted);
  font-weight: 500;
}
.detail-actions { display: flex; gap: 8px; }

.detail-title {
  font-size: 19px;
  font-weight: 600;
  margin-bottom: 14px;
  color: var(--text-primary);
  line-height: 1.4;
}

.detail-properties {
  background: var(--surface-alt);
  border-radius: var(--radius);
  padding: 10px 14px;
  margin-bottom: 16px;
}
.property-row {
  display: flex;
  gap: 24px;
  padding: 7px 0;
}
.property-row + .property-row { border-top: 1px solid var(--border); }
.property { flex: 1; }
.property-label {
  display: block;
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  color: var(--text-muted);
  margin-bottom: 3px;
}
.property-value { font-size: 13px; }

.detail-description-section,
.detail-comments-section { margin-bottom: 16px; }

.detail-description-section h4,
.detail-comments-section h4 {
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  color: var(--text-secondary);
  margin-bottom: 8px;
  padding-bottom: 6px;
  border-bottom: 1px solid var(--border);
}

.detail-description {
  padding: 12px;
  background: var(--surface-alt);
  border-radius: var(--radius);
  font-size: 13px;
  line-height: 1.7;
  min-height: 40px;
  white-space: pre-wrap;
  color: var(--text-primary);
}

/* ===== COMMENTS ===== */
.comment {
  padding: 10px 12px;
  background: var(--surface-alt);
  border-radius: var(--radius);
  margin-bottom: 8px;
  border-left: 3px solid var(--border);
}
.comment-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 5px;
}
.comment-author { font-weight: 600; font-size: 13px; }
.comment-date { font-size: 11px; color: var(--text-muted); }
.comment-body {
  font-size: 13px;
  line-height: 1.6;
  white-space: pre-wrap;
}

.add-comment {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.add-comment textarea {
  padding: 8px 10px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  font-size: 13px;
  font-family: inherit;
  resize: vertical;
  outline: none;
}
.add-comment textarea:focus { border-color: var(--primary); }
.add-comment .btn { align-self: flex-end; }

/* ===== TOAST ===== */
#toast-container {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 1000;
  display: flex;
  flex-direction: column;
  gap: 8px;
  pointer-events: none;
}
.toast {
  background: var(--toast-bg, #2d2d2d);
  color: #fff;
  padding: 10px 16px;
  border-radius: var(--radius);
  font-size: 13px;
  box-shadow: var(--shadow-lg);
  display: flex;
  align-items: center;
  gap: 8px;
  max-width: 300px;
  animation: toast-in 0.25s ease;
}
.toast-success { border-left: 4px solid #27ae60; }
.toast-error   { border-left: 4px solid #e74c3c; }
.toast-info    { border-left: 4px solid #3498db; }

[data-theme="dark"] { --toast-bg: #1e1e30; }

@keyframes toast-in {
  from { transform: translateX(110%); opacity: 0; }
  to   { transform: translateX(0);    opacity: 1; }
}
@keyframes toast-out {
  from { transform: translateX(0);    opacity: 1; }
  to   { transform: translateX(110%); opacity: 0; }
}

/* ===== UTILITIES ===== */
.hidden { display: none !important; }

/* ===== ACTIVITY LOG ===== */
.activity-toolbar {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: auto;
}
.activity-select {
  padding: 5px 10px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: var(--surface);
  color: var(--text-primary);
  font-size: 12px;
  outline: none;
  cursor: pointer;
}

.activity-timeline { display: flex; flex-direction: column; gap: 0; }

.activity-day-group { margin-bottom: 20px; }
.activity-day-label {
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  padding: 6px 0;
  margin-bottom: 4px;
  border-bottom: 1px solid var(--border);
}

.activity-item {
  display: flex;
  gap: 12px;
  padding: 10px 4px;
  border-bottom: 1px solid var(--border);
  align-items: flex-start;
}
.activity-item:last-child { border-bottom: none; }

.activity-icon {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  flex-shrink: 0;
  margin-top: 1px;
}
.activity-icon-created        { background: #d1fae5; }
.activity-icon-updated        { background: #dbeafe; }
.activity-icon-status_changed { background: #fef3c7; }
.activity-icon-commented      { background: #ede9fe; }
.activity-icon-deleted        { background: #fee2e2; }

[data-theme="dark"] .activity-icon-created        { background: #064e3b; }
[data-theme="dark"] .activity-icon-updated        { background: #1e3a5f; }
[data-theme="dark"] .activity-icon-status_changed { background: #78350f; }
[data-theme="dark"] .activity-icon-commented      { background: #3b1f6e; }
[data-theme="dark"] .activity-icon-deleted        { background: #7f1d1d; }

.activity-body { flex: 1; min-width: 0; }
.activity-text {
  font-size: 13px;
  color: var(--text-primary);
  line-height: 1.5;
}
.activity-text a {
  color: var(--primary);
  text-decoration: none;
  font-weight: 500;
}
.activity-text a:hover { text-decoration: underline; }
.activity-text em { color: var(--text-secondary); font-style: normal; }

.activity-detail {
  font-size: 12px;
  color: var(--text-muted);
  margin-top: 3px;
  padding: 3px 8px;
  background: var(--surface-alt);
  border-radius: var(--radius);
  border-left: 2px solid var(--border);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 400px;
}
.activity-time {
  font-size: 11px;
  color: var(--text-muted);
  white-space: nowrap;
  padding-top: 3px;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 960px) {
  .kanban-board { grid-template-columns: repeat(2, 1fr); }
  .summary-grid { grid-template-columns: repeat(2, 1fr); }
  .summary-sections { grid-template-columns: 1fr; }
}
@media (max-width: 700px) {
  .sidebar { width: 180px; min-width: 180px; }
  .main-content { margin-left: 180px; }
  .kanban-board { grid-template-columns: 1fr 1fr; }
}
@media (max-width: 540px) {
  .sidebar { display: none; }
  .main-content { margin-left: 0; }
  .kanban-board { grid-template-columns: 1fr; }
  .form-row { flex-direction: column; }
  .summary-grid { grid-template-columns: repeat(2, 1fr); }
}
