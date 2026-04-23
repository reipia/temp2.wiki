'use strict';

// =============================================
// CONSTANTS
// =============================================
const STATUS_LABELS = {
  open:        '未対応',
  in_progress: '進行中',
  resolved:    '解決済',
  closed:      '完了',
};

const PRIORITY_LABELS = {
  immediate: '今すぐ',
  urgent:    '急いで',
  high:      '高め',
  normal:    '通常',
  low:       '低め',
};

const TRACKER_LABELS = {
  bug:     'バグ',
  feature: '機能',
  task:    'タスク',
  support: 'サポート',
};

const PRIORITY_COLORS = {
  immediate: '#8e44ad',
  urgent:    '#e74c3c',
  high:      '#e67e22',
  normal:    '#3498db',
  low:       '#95a5a6',
};

const STORAGE_KEY = 'redmine-clone-v1';

// =============================================
// STATE
// =============================================
let state = {
  issues:           [],
  nextId:           1,
  currentView:      'list',
  currentIssueId:   null,
  isFormMode:       false,
  draggedIssueId:   null,
  theme:            'light',
  filters: {
    status:   '',
    priority: '',
    category: '',
    search:   '',
  },
};

// =============================================
// PERSISTENCE
// =============================================
function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const data = JSON.parse(raw);
      state.issues = Array.isArray(data.issues) ? data.issues : [];
      state.nextId = (typeof data.nextId === 'number') ? data.nextId : 1;
    } else {
      seedSampleData();
    }
  } catch (e) {
    console.error('データ読み込みエラー:', e);
    state.issues = [];
    state.nextId  = 1;
    seedSampleData();
  }
}

function saveState() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({
      issues: state.issues,
      nextId: state.nextId,
    }));
  } catch (e) {
    console.error('データ保存エラー:', e);
  }
}

function seedSampleData() {
  const now = new Date().toISOString();
  const samples = [
    {
      title:       'ログイン画面のバグを修正',
      description: 'メールアドレスに特殊文字が含まれる場合にログインが失敗する問題があります。\n再現手順：メールアドレスに + を含めてログインを試みる。',
      tracker:     'bug',
      status:      'open',
      priority:    'urgent',
      category:    'フロントエンド',
      assignee:    '田中 太郎',
      dueDate:     offsetDate(-2),
    },
    {
      title:       'ダッシュボードにグラフを追加',
      description: '月別のタスク完了数をグラフで表示する機能を追加したい。\nChart.js を使用して実装予定。',
      tracker:     'feature',
      status:      'in_progress',
      priority:    'normal',
      category:    'UI/UX',
      assignee:    '佐藤 花子',
      dueDate:     offsetDate(7),
      comments: [
        {
          id:        1,
          author:    '山田 次郎',
          body:      'Chart.js を使う予定です。デザインの確認をお願いします。',
          createdAt: now,
        },
      ],
    },
    {
      title:       'ユーザー権限管理の設計',
      description: '管理者・一般ユーザー・閲覧者の3種類の権限を設計する。',
      tracker:     'task',
      status:      'open',
      priority:    'high',
      category:    'バックエンド',
      assignee:    '山田 次郎',
      dueDate:     offsetDate(14),
    },
    {
      title:       'APIドキュメントの更新',
      description: 'v2 API の変更点をドキュメントに反映する。',
      tracker:     'task',
      status:      'resolved',
      priority:    'low',
      category:    'ドキュメント',
      assignee:    '田中 太郎',
      dueDate:     offsetDate(-5),
    },
    {
      title:       'パフォーマンス改善',
      description: 'ページ読み込み時間が3秒を超えているため改善が必要。\n特に画像の最適化と遅延ロードを実施する。',
      tracker:     'task',
      status:      'in_progress',
      priority:    'high',
      category:    'パフォーマンス',
      assignee:    '佐藤 花子',
      dueDate:     offsetDate(3),
    },
    {
      title:       '本番環境デプロイ完了',
      description: 'v1.2.0 のリリースが完了しました。',
      tracker:     'task',
      status:      'closed',
      priority:    'normal',
      category:    'インフラ',
      assignee:    '山田 次郎',
      dueDate:     offsetDate(-10),
    },
  ];

  samples.forEach(s => {
    state.issues.push({
      id:          state.nextId++,
      comments:    [],
      createdAt:   now,
      updatedAt:   now,
      ...s,
    });
  });
  saveState();
}

function offsetDate(days) {
  const d = new Date();
  d.setDate(d.getDate() + days);
  return d.toISOString().split('T')[0];
}

// =============================================
// UTILITY
// =============================================
function escapeHtml(str) {
  if (str == null) return '';
  return String(str)
    .replace(/&/g,  '&amp;')
    .replace(/</g,  '&lt;')
    .replace(/>/g,  '&gt;')
    .replace(/"/g,  '&quot;')
    .replace(/'/g,  '&#39;');
}

function formatDate(iso) {
  if (!iso) return '-';
  const d = new Date(iso);
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${y}/${m}/${day}`;
}

function formatDateTime(iso) {
  if (!iso) return '-';
  const d = new Date(iso);
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  const h = String(d.getHours()).padStart(2, '0');
  const min = String(d.getMinutes()).padStart(2, '0');
  return `${y}/${m}/${day} ${h}:${min}`;
}

function isOverdue(dueDateStr, status) {
  if (!dueDateStr || status === 'closed') return false;
  const today = new Date();
  today.setHours(0, 0, 0, 0);
  return new Date(dueDateStr) < today;
}

function getCategories() {
  return [...new Set(state.issues.map(i => i.category).filter(Boolean))].sort();
}

function getAssignees() {
  return [...new Set(state.issues.map(i => i.assignee).filter(Boolean))].sort();
}

// =============================================
// FILTER
// =============================================
function getFilteredIssues() {
  return state.issues.filter(issue => {
    if (state.filters.status   && issue.status   !== state.filters.status)   return false;
    if (state.filters.priority && issue.priority !== state.filters.priority) return false;
    if (state.filters.category && issue.category !== state.filters.category) return false;
    if (state.filters.search) {
      const q = state.filters.search.toLowerCase();
      const inTitle    = (issue.title       || '').toLowerCase().includes(q);
      const inDesc     = (issue.description || '').toLowerCase().includes(q);
      const inAssignee = (issue.assignee    || '').toLowerCase().includes(q);
      if (!inTitle && !inDesc && !inAssignee) return false;
    }
    return true;
  });
}

// =============================================
// BADGE HELPERS
// =============================================
function statusBadge(status) {
  return `<span class="badge badge-${escapeHtml(status)}">${escapeHtml(STATUS_LABELS[status] || status)}</span>`;
}
function priorityBadge(priority) {
  return `<span class="badge badge-${escapeHtml(priority)}">${escapeHtml(PRIORITY_LABELS[priority] || priority)}</span>`;
}
function trackerBadge(tracker) {
  return `<span class="badge badge-${escapeHtml(tracker)}">${escapeHtml(TRACKER_LABELS[tracker] || tracker)}</span>`;
}

// =============================================
// VIEW SWITCHING
// =============================================
function switchView(viewName) {
  state.currentView = viewName;

  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  const viewEl = document.getElementById(`view-${viewName}`);
  if (viewEl) viewEl.classList.add('active');

  document.querySelectorAll('[data-view]').forEach(el => {
    el.classList.toggle('active', el.dataset.view === viewName);
  });

  if      (viewName === 'list')    renderListView();
  else if (viewName === 'kanban')  renderKanbanView();
  else if (viewName === 'summary') renderSummaryView();
}

// =============================================
// LIST VIEW
// =============================================
function renderListView() {
  const issues  = getFilteredIssues();
  const tbody   = document.getElementById('issue-list-body');
  const countEl = document.getElementById('issue-count');
  const emptyEl = document.getElementById('empty-state');

  countEl.textContent = `${issues.length}件`;

  if (issues.length === 0) {
    tbody.innerHTML = '';
    emptyEl.classList.remove('hidden');
    return;
  }
  emptyEl.classList.add('hidden');

  tbody.innerHTML = issues.map(issue => {
    const overdue = isOverdue(issue.dueDate, issue.status);
    const dueStyle = overdue ? ' style="color:#e74c3c;font-weight:600"' : '';
    return `
      <tr data-id="${issue.id}" class="issue-row">
        <td class="issue-id-cell">#${issue.id}</td>
        <td>${statusBadge(issue.status)}</td>
        <td>${priorityBadge(issue.priority)}</td>
        <td>
          ${trackerBadge(issue.tracker)}
          <a class="issue-title-link" href="#" data-id="${issue.id}">${escapeHtml(issue.title)}</a>
        </td>
        <td>${escapeHtml(issue.category || '-')}</td>
        <td>${escapeHtml(issue.assignee || '-')}</td>
        <td${dueStyle}>${formatDate(issue.dueDate)}</td>
        <td>${formatDate(issue.updatedAt)}</td>
      </tr>
    `;
  }).join('');

  tbody.querySelectorAll('.issue-row').forEach(row => {
    row.addEventListener('click', e => {
      if (e.target.closest('a')) return;
      showIssueDetail(parseInt(row.dataset.id));
    });
  });
  tbody.querySelectorAll('.issue-title-link').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      showIssueDetail(parseInt(a.dataset.id));
    });
  });
}

// =============================================
// KANBAN VIEW
// =============================================
function renderKanbanView() {
  const issues   = getFilteredIssues();
  const statuses = ['open', 'in_progress', 'resolved', 'closed'];

  statuses.forEach(status => {
    const container = document.getElementById(`kanban-${status}`);
    const countEl   = document.getElementById(`count-${status}`);
    const filtered  = issues.filter(i => i.status === status);

    countEl.textContent = filtered.length;

    container.innerHTML = filtered.map(issue => {
      const overdue = isOverdue(issue.dueDate, issue.status);
      return `
        <div class="kanban-card" data-id="${issue.id}" data-priority="${escapeHtml(issue.priority)}" draggable="true">
          <div class="card-id">
            #${issue.id} ${trackerBadge(issue.tracker)}
          </div>
          <div class="card-title">${escapeHtml(issue.title)}</div>
          <div class="card-meta">
            ${issue.assignee ? `<span class="card-assignee">${escapeHtml(issue.assignee)}</span>` : ''}
            ${issue.dueDate  ? `<span class="card-due${overdue ? ' overdue' : ''}">${overdue ? '⚠ ' : ''}${formatDate(issue.dueDate)}</span>` : ''}
            ${priorityBadge(issue.priority)}
          </div>
        </div>
      `;
    }).join('');

    container.querySelectorAll('.kanban-card').forEach(card => {
      card.addEventListener('click', () => showIssueDetail(parseInt(card.dataset.id)));
    });
  });

  initCardDrag();
}

// =============================================
// SUMMARY VIEW
// =============================================
function renderSummaryView() {
  const issues = state.issues;

  ['open', 'in_progress', 'resolved', 'closed'].forEach(s => {
    const el = document.getElementById(`summary-${s}`);
    if (el) el.textContent = issues.filter(i => i.status === s).length;
  });

  // Priority bar chart
  const priorities = ['immediate', 'urgent', 'high', 'normal', 'low'];
  const counts     = priorities.map(p => issues.filter(i => i.priority === p).length);
  const maxCount   = Math.max(...counts, 1);
  const chart      = document.getElementById('priority-chart');

  chart.innerHTML = priorities.map((p, idx) => {
    const pct = Math.round((counts[idx] / maxCount) * 100);
    return `
      <div class="priority-bar-row">
        <span class="priority-bar-label">${escapeHtml(PRIORITY_LABELS[p])}</span>
        <div class="priority-bar-track">
          <div class="priority-bar-fill" style="width:${pct}%;background:${PRIORITY_COLORS[p]}"></div>
        </div>
        <span class="priority-bar-count">${counts[idx]}</span>
      </div>
    `;
  }).join('');

  // Overdue list
  const overdueList   = document.getElementById('overdue-list');
  const overdueIssues = issues.filter(i => isOverdue(i.dueDate, i.status));

  if (overdueIssues.length === 0) {
    overdueList.innerHTML = '<p class="overdue-empty">期限切れのチケットはありません ✓</p>';
  } else {
    overdueList.innerHTML = overdueIssues.map(i => `
      <div class="overdue-item">
        <span class="issue-id-cell">#${i.id}</span>
        ${statusBadge(i.status)}
        <a href="#" class="issue-title-link" data-id="${i.id}">${escapeHtml(i.title)}</a>
        <span class="overdue-date">${formatDate(i.dueDate)}</span>
      </div>
    `).join('');

    overdueList.querySelectorAll('.issue-title-link').forEach(a => {
      a.addEventListener('click', e => {
        e.preventDefault();
        showIssueDetail(parseInt(a.dataset.id));
      });
    });
  }
}

// =============================================
// DRAG AND DROP
// =============================================
function initDropZones() {
  document.querySelectorAll('.kanban-cards').forEach(zone => {
    zone.addEventListener('dragover', e => {
      e.preventDefault();
      e.dataTransfer.dropEffect = 'move';
      zone.classList.add('drag-over');
    });
    zone.addEventListener('dragleave', e => {
      if (!zone.contains(e.relatedTarget)) {
        zone.classList.remove('drag-over');
      }
    });
    zone.addEventListener('drop', e => {
      e.preventDefault();
      zone.classList.remove('drag-over');

      const newStatus = zone.dataset.status;
      if (!state.draggedIssueId || !newStatus) return;

      const issue = state.issues.find(i => i.id === state.draggedIssueId);
      if (issue && issue.status !== newStatus) {
        issue.status    = newStatus;
        issue.updatedAt = new Date().toISOString();
        saveState();
        renderKanbanView();
        showToast(`ステータスを「${STATUS_LABELS[newStatus]}」に変更しました`, 'success');
      }
      state.draggedIssueId = null;
    });
  });
}

function initCardDrag() {
  document.querySelectorAll('.kanban-card[draggable="true"]').forEach(card => {
    card.addEventListener('dragstart', e => {
      state.draggedIssueId = parseInt(card.dataset.id);
      card.classList.add('dragging');
      e.dataTransfer.effectAllowed = 'move';
    });
    card.addEventListener('dragend', () => {
      card.classList.remove('dragging');
      document.querySelectorAll('.kanban-cards').forEach(z => z.classList.remove('drag-over'));
    });
  });
}

// =============================================
// MODAL
// =============================================
function openModal(title) {
  document.getElementById('modal-title').textContent = title;
  document.getElementById('modal-overlay').classList.remove('hidden');
  document.getElementById('form-title').focus();
}

function closeModal() {
  document.getElementById('modal-overlay').classList.add('hidden');
  state.currentIssueId = null;
  state.isFormMode     = false;
}

// =============================================
// ISSUE DETAIL
// =============================================
function showIssueDetail(id) {
  const issue = state.issues.find(i => i.id === id);
  if (!issue) return;

  state.currentIssueId = id;
  state.isFormMode     = false;

  document.getElementById('issue-form-section').classList.add('hidden');
  document.getElementById('issue-detail-section').classList.remove('hidden');

  document.getElementById('detail-id').textContent = `#${issue.id}`;

  const trackerEl = document.getElementById('detail-tracker');
  trackerEl.className   = `badge badge-${issue.tracker}`;
  trackerEl.textContent = TRACKER_LABELS[issue.tracker] || issue.tracker;

  document.getElementById('detail-title').textContent = issue.title;
  document.getElementById('detail-status').innerHTML  = statusBadge(issue.status);
  document.getElementById('detail-priority').innerHTML = priorityBadge(issue.priority);
  document.getElementById('detail-category').textContent = issue.category   || '-';
  document.getElementById('detail-assignee').textContent = issue.assignee   || '-';
  document.getElementById('detail-due-date').textContent = issue.dueDate ? formatDate(issue.dueDate) : '-';
  document.getElementById('detail-created-at').textContent = formatDateTime(issue.createdAt);

  const descEl = document.getElementById('detail-description');
  if (issue.description) {
    descEl.textContent = issue.description;
    descEl.style.color = '';
  } else {
    descEl.innerHTML   = '<em style="color:var(--text-muted)">説明なし</em>';
  }

  renderComments(issue);
  document.getElementById('new-comment').value = '';
  openModal(`チケット #${issue.id}`);
}

function renderComments(issue) {
  const list     = document.getElementById('comments-list');
  const countEl  = document.getElementById('comments-count');
  const comments = issue.comments || [];

  countEl.textContent = comments.length;

  if (comments.length === 0) {
    list.innerHTML = '<p style="color:var(--text-muted);font-size:13px;padding:6px 0">コメントはありません</p>';
    return;
  }

  list.innerHTML = comments.map(c => `
    <div class="comment">
      <div class="comment-header">
        <span class="comment-author">${escapeHtml(c.author)}</span>
        <span class="comment-date">${formatDateTime(c.createdAt)}</span>
      </div>
      <div class="comment-body">${escapeHtml(c.body)}</div>
    </div>
  `).join('');
}

// =============================================
// ISSUE FORM
// =============================================
function showNewIssueForm(defaultStatus = 'open') {
  state.currentIssueId = null;
  state.isFormMode     = true;

  document.getElementById('issue-form-section').classList.remove('hidden');
  document.getElementById('issue-detail-section').classList.add('hidden');

  document.getElementById('issue-form').reset();
  document.getElementById('form-status').value = defaultStatus;
  updateDatalistOptions();
  openModal('新しいチケット');
}

function showEditIssueForm(id) {
  const issue = state.issues.find(i => i.id === id);
  if (!issue) return;

  state.currentIssueId = id;
  state.isFormMode     = true;

  document.getElementById('issue-form-section').classList.remove('hidden');
  document.getElementById('issue-detail-section').classList.add('hidden');

  document.getElementById('form-title').value       = issue.title;
  document.getElementById('form-tracker').value     = issue.tracker;
  document.getElementById('form-status').value      = issue.status;
  document.getElementById('form-priority').value    = issue.priority;
  document.getElementById('form-category').value    = issue.category  || '';
  document.getElementById('form-assignee').value    = issue.assignee  || '';
  document.getElementById('form-due-date').value    = issue.dueDate   || '';
  document.getElementById('form-description').value = issue.description || '';

  updateDatalistOptions();
  openModal(`チケット #${issue.id} を編集`);
}

function updateDatalistOptions() {
  document.getElementById('category-datalist').innerHTML =
    getCategories().map(c => `<option value="${escapeHtml(c)}">`).join('');
  document.getElementById('assignee-datalist').innerHTML =
    getAssignees().map(a => `<option value="${escapeHtml(a)}">`).join('');
}

function handleFormSubmit(e) {
  e.preventDefault();

  const title = document.getElementById('form-title').value.trim();
  if (!title) {
    showToast('題名を入力してください', 'error');
    document.getElementById('form-title').focus();
    return;
  }

  const formData = {
    title,
    tracker:     document.getElementById('form-tracker').value,
    status:      document.getElementById('form-status').value,
    priority:    document.getElementById('form-priority').value,
    category:    document.getElementById('form-category').value.trim(),
    assignee:    document.getElementById('form-assignee').value.trim(),
    dueDate:     document.getElementById('form-due-date').value || null,
    description: document.getElementById('form-description').value.trim(),
  };

  const now = new Date().toISOString();

  if (state.currentIssueId) {
    const issue = state.issues.find(i => i.id === state.currentIssueId);
    if (issue) {
      Object.assign(issue, formData, { updatedAt: now });
      saveState();
      showToast('チケットを更新しました', 'success');
      closeModal();
      refreshCurrentView();
      updateFilterDropdown();
    }
  } else {
    const newIssue = {
      id:        state.nextId++,
      comments:  [],
      createdAt: now,
      updatedAt: now,
      ...formData,
    };
    state.issues.push(newIssue);
    saveState();
    showToast('チケットを作成しました', 'success');
    closeModal();
    refreshCurrentView();
    updateFilterDropdown();
  }
}

function deleteIssue(id) {
  if (!confirm('このチケットを削除しますか？この操作は取り消せません。')) return;

  state.issues = state.issues.filter(i => i.id !== id);
  saveState();
  showToast('チケットを削除しました', 'info');
  closeModal();
  refreshCurrentView();
  updateFilterDropdown();
}

function addComment() {
  const textarea = document.getElementById('new-comment');
  const body     = textarea.value.trim();
  if (!body) return;

  const issue = state.issues.find(i => i.id === state.currentIssueId);
  if (!issue) return;

  if (!Array.isArray(issue.comments)) issue.comments = [];

  issue.comments.push({
    id:        Date.now(),
    author:    '現在のユーザー',
    body,
    createdAt: new Date().toISOString(),
  });
  issue.updatedAt = new Date().toISOString();
  saveState();

  textarea.value = '';
  renderComments(issue);
  showToast('コメントを追加しました', 'success');
}

// =============================================
// FILTER
// =============================================
function applyFilters() {
  state.filters.status   = document.getElementById('filter-status').value;
  state.filters.priority = document.getElementById('filter-priority').value;
  state.filters.category = document.getElementById('filter-category').value;
  refreshCurrentView();
}

function resetFilters() {
  state.filters = { status: '', priority: '', category: '', search: '' };
  document.getElementById('filter-status').value   = '';
  document.getElementById('filter-priority').value = '';
  document.getElementById('filter-category').value = '';
  document.getElementById('search-input').value    = '';
  refreshCurrentView();
}

function updateFilterDropdown() {
  const select   = document.getElementById('filter-category');
  const current  = select.value;
  select.innerHTML = '<option value="">すべて</option>' +
    getCategories().map(c =>
      `<option value="${escapeHtml(c)}"${c === current ? ' selected' : ''}>${escapeHtml(c)}</option>`
    ).join('');
}

function refreshCurrentView() {
  if      (state.currentView === 'list')    renderListView();
  else if (state.currentView === 'kanban')  renderKanbanView();
  else if (state.currentView === 'summary') renderSummaryView();
}

// =============================================
// TOAST
// =============================================
function showToast(message, type = 'info') {
  const container = document.getElementById('toast-container');
  const toast     = document.createElement('div');
  toast.className = `toast toast-${type}`;
  toast.textContent = message;
  container.appendChild(toast);

  setTimeout(() => {
    toast.style.animation = 'toast-out 0.3s ease forwards';
    setTimeout(() => toast.remove(), 300);
  }, 2800);
}

// =============================================
// EVENT SETUP
// =============================================
function initEvents() {
  // Navigation
  document.querySelectorAll('[data-view]').forEach(el => {
    if (el.classList.contains('view')) return;
    el.addEventListener('click', e => {
      e.preventDefault();
      switchView(el.dataset.view);
    });
  });

  // New issue buttons
  document.getElementById('btn-new-issue').addEventListener('click', () => showNewIssueForm());
  document.getElementById('btn-empty-new').addEventListener('click', () => showNewIssueForm());

  // Kanban column add buttons
  document.querySelectorAll('.btn-add-card').forEach(btn => {
    btn.addEventListener('click', () => showNewIssueForm(btn.dataset.status));
  });

  // Modal
  document.getElementById('modal-close').addEventListener('click', closeModal);
  document.getElementById('modal-overlay').addEventListener('click', e => {
    if (e.target === document.getElementById('modal-overlay')) closeModal();
  });

  // Form
  document.getElementById('issue-form').addEventListener('submit', handleFormSubmit);
  document.getElementById('btn-cancel-form').addEventListener('click', closeModal);

  // Detail actions
  document.getElementById('btn-edit-issue').addEventListener('click', () => {
    if (state.currentIssueId) showEditIssueForm(state.currentIssueId);
  });
  document.getElementById('btn-delete-issue').addEventListener('click', () => {
    if (state.currentIssueId) deleteIssue(state.currentIssueId);
  });

  // Comments
  document.getElementById('btn-add-comment').addEventListener('click', addComment);
  document.getElementById('new-comment').addEventListener('keydown', e => {
    if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) addComment();
  });

  // Search
  document.getElementById('search-input').addEventListener('input', e => {
    state.filters.search = e.target.value;
    refreshCurrentView();
  });

  // Filters
  document.getElementById('btn-filter-apply').addEventListener('click', applyFilters);
  document.getElementById('btn-filter-reset').addEventListener('click', resetFilters);

  // Theme toggle
  document.getElementById('btn-theme-toggle').addEventListener('click', toggleTheme);

  // Keyboard shortcuts
  document.addEventListener('keydown', e => {
    if (e.key === 'Escape') closeModal();
    if (e.key === 'n' && !e.ctrlKey && !e.metaKey && !e.altKey) {
      const active = document.activeElement;
      const isInput = active && (active.tagName === 'INPUT' || active.tagName === 'TEXTAREA' || active.tagName === 'SELECT');
      if (!isInput && document.getElementById('modal-overlay').classList.contains('hidden')) {
        showNewIssueForm();
      }
    }
  });
}

// =============================================
// THEME
// =============================================
const THEME_KEY = 'redmine-clone-theme';

function loadTheme() {
  const saved = localStorage.getItem(THEME_KEY);
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  state.theme = saved || (prefersDark ? 'dark' : 'light');
  applyTheme();
}

function applyTheme() {
  document.documentElement.setAttribute('data-theme', state.theme);
  const icon = document.getElementById('theme-icon');
  icon.textContent = state.theme === 'dark' ? '☀️' : '🌙';
  const btn = document.getElementById('btn-theme-toggle');
  btn.title = state.theme === 'dark' ? 'ライトモードに切り替え' : 'ダークモードに切り替え';
}

function toggleTheme() {
  state.theme = state.theme === 'dark' ? 'light' : 'dark';
  localStorage.setItem(THEME_KEY, state.theme);
  applyTheme();
  showToast(
    state.theme === 'dark' ? 'ダークモードに切り替えました' : 'ライトモードに切り替えました',
    'info'
  );
}

// =============================================
// INIT
// =============================================
function init() {
  loadTheme();
  loadState();
  initEvents();
  initDropZones();
  updateFilterDropdown();
  switchView('list');
}

document.addEventListener('DOMContentLoaded', init);
