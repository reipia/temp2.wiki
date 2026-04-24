'use strict';

// =============================================
// CONSTANTS
// =============================================
const STATUS_LABELS = {
  open:        '未対応',
  in_progress: '進行中',
  on_hold:     '保留',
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

const ACTIVITY_ICONS = {
  created:        '✨',
  updated:        '✏️',
  status_changed: '🔄',
  commented:      '💬',
  deleted:        '🗑',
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
  activityLog:      [],
  nextActivityId:   1,
  sort: {
    key: 'id',
    dir: 'desc',
  },
  filters: {
    status:   [],
    priority: [],
    category: [],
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
      state.issues          = Array.isArray(data.issues)      ? data.issues      : [];
      state.nextId          = (typeof data.nextId === 'number')          ? data.nextId          : 1;
      state.activityLog     = Array.isArray(data.activityLog) ? data.activityLog : [];
      state.nextActivityId  = (typeof data.nextActivityId === 'number')  ? data.nextActivityId  : 1;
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
      issues:         state.issues,
      nextId:         state.nextId,
      activityLog:    state.activityLog,
      nextActivityId: state.nextActivityId,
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
    if (state.filters.status.length   && !state.filters.status.includes(issue.status))     return false;
    if (state.filters.priority.length && !state.filters.priority.includes(issue.priority)) return false;
    if (state.filters.category.length && !state.filters.category.includes(issue.category)) return false;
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
// SORT
// =============================================
const PRIORITY_ORDER = { immediate: 0, urgent: 1, high: 2, normal: 3, low: 4 };
const STATUS_ORDER   = { open: 0, in_progress: 1, on_hold: 2, resolved: 3, closed: 4 };

function getSortedIssues() {
  const issues = getFilteredIssues();
  const { key, dir } = state.sort;
  const mul = dir === 'asc' ? 1 : -1;

  return [...issues].sort((a, b) => {
    let av, bv;
    if (key === 'priority') {
      av = PRIORITY_ORDER[a.priority] ?? 99;
      bv = PRIORITY_ORDER[b.priority] ?? 99;
    } else if (key === 'status') {
      av = STATUS_ORDER[a.status] ?? 99;
      bv = STATUS_ORDER[b.status] ?? 99;
    } else if (key === 'dueDate' || key === 'updatedAt' || key === 'createdAt') {
      av = a[key] ? new Date(a[key]).getTime() : (dir === 'asc' ? Infinity : -Infinity);
      bv = b[key] ? new Date(b[key]).getTime() : (dir === 'asc' ? Infinity : -Infinity);
    } else if (key === 'id') {
      av = a.id;
      bv = b.id;
    } else {
      av = (a[key] || '').toLowerCase();
      bv = (b[key] || '').toLowerCase();
    }
    if (av < bv) return -1 * mul;
    if (av > bv) return  1 * mul;
    return 0;
  });
}

function setSort(key) {
  if (state.sort.key === key) {
    state.sort.dir = state.sort.dir === 'asc' ? 'desc' : 'asc';
  } else {
    state.sort.key = key;
    state.sort.dir = (key === 'id' || key === 'updatedAt') ? 'desc' : 'asc';
  }
  renderListView();
}

function updateSortHeaders() {
  document.querySelectorAll('.issue-table th.sortable').forEach(th => {
    th.classList.remove('sort-asc', 'sort-desc');
    if (th.dataset.sort === state.sort.key) {
      th.classList.add(state.sort.dir === 'asc' ? 'sort-asc' : 'sort-desc');
    }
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

  if      (viewName === 'list')     renderListView();
  else if (viewName === 'kanban')   renderKanbanView();
  else if (viewName === 'summary')  renderSummaryView();
  else if (viewName === 'activity') renderActivityView();
}

// =============================================
// LIST VIEW
// =============================================
function renderListView() {
  const issues  = getSortedIssues();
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

  // ソートヘッダー
  updateSortHeaders();
  document.querySelectorAll('.issue-table th.sortable').forEach(th => {
    th.onclick = () => setSort(th.dataset.sort);
  });
}

// =============================================
// KANBAN VIEW
// =============================================
function renderKanbanView() {
  const issues   = getFilteredIssues();
  const statuses = ['open', 'on_hold', 'in_progress', 'resolved'];

  statuses.forEach(status => {
    const container = document.getElementById(`kanban-${status}`);
    const countEl   = document.getElementById(`count-${status}`);
    const filtered  = issues.filter(i => i.status === status);

    countEl.textContent = filtered.length;

    container.innerHTML = filtered.map(issue => {
      const overdue = isOverdue(issue.dueDate, issue.status);
      return `
        <div class="kanban-card" data-id="${issue.id}" data-priority="${escapeHtml(issue.priority)}" data-status="${escapeHtml(issue.status)}" draggable="true">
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

  ['open', 'in_progress', 'on_hold', 'resolved', 'closed'].forEach(s => {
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
function closeAllResolved() {
  const targets = state.issues.filter(i => i.status === 'resolved');
  if (targets.length === 0) {
    showToast('解決済のチケットはありません', 'info');
    return;
  }
  targets.forEach(issue => {
    issue.status    = 'closed';
    issue.updatedAt = new Date().toISOString();
    recordActivity('status_changed', issue.id, issue.title, '解決済 → 完了');
  });
  saveState();
  renderKanbanView();
  showToast(`${targets.length}件を完了にしました`, 'success');
}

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
        const prevStatus = issue.status;
        issue.status    = newStatus;
        issue.updatedAt = new Date().toISOString();
        recordActivity('status_changed', issue.id, issue.title,
          `${STATUS_LABELS[prevStatus]} → ${STATUS_LABELS[newStatus]}`);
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
      const prevStatus = issue.status;
      Object.assign(issue, formData, { updatedAt: now });
      if (prevStatus !== issue.status) {
        recordActivity('status_changed', issue.id, issue.title,
          `${STATUS_LABELS[prevStatus]} → ${STATUS_LABELS[issue.status]}`);
      } else {
        recordActivity('updated', issue.id, issue.title);
      }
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
    recordActivity('created', newIssue.id, newIssue.title);
    saveState();
    showToast('チケットを作成しました', 'success');
    closeModal();
    refreshCurrentView();
    updateFilterDropdown();
  }
}

function deleteIssue(id) {
  if (!confirm('このチケットを削除しますか？この操作は取り消せません。')) return;

  const issue = state.issues.find(i => i.id === id);
  if (issue) recordActivity('deleted', issue.id, issue.title);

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
  recordActivity('commented', issue.id, issue.title,
    body.length > 50 ? body.slice(0, 50) + '…' : body);
  saveState();

  textarea.value = '';
  renderComments(issue);
  showToast('コメントを追加しました', 'success');
}

// =============================================
// FILTER
// =============================================
function getCheckedValues(containerId) {
  return [...document.querySelectorAll(`#${containerId} input[type="checkbox"]:checked`)]
    .map(el => el.value);
}

function setCheckedValues(containerId, values) {
  document.querySelectorAll(`#${containerId} input[type="checkbox"]`).forEach(el => {
    el.checked = values.includes(el.value);
  });
}

function applyFilters() {
  state.filters.status   = getCheckedValues('filter-status');
  state.filters.priority = getCheckedValues('filter-priority');
  state.filters.category = getCheckedValues('filter-category');
  refreshCurrentView();
}

function resetFilters() {
  state.filters = { status: [], priority: [], category: [], search: '' };
  document.querySelectorAll('.filter-checks input[type="checkbox"]').forEach(el => el.checked = false);
  document.getElementById('search-input').value = '';
  refreshCurrentView();
}

function updateFilterDropdown() {
  const container = document.getElementById('filter-category');
  const current   = state.filters.category;
  container.innerHTML = getCategories().map(c =>
    `<label class="filter-check"><input type="checkbox" value="${escapeHtml(c)}"${current.includes(c) ? ' checked' : ''}> ${escapeHtml(c)}</label>`
  ).join('');
}

function refreshCurrentView() {
  if      (state.currentView === 'list')     renderListView();
  else if (state.currentView === 'kanban')   renderKanbanView();
  else if (state.currentView === 'summary')  renderSummaryView();
  else if (state.currentView === 'activity') renderActivityView();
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

  // Sidebar toggle
  document.getElementById('btn-sidebar-toggle').addEventListener('click', toggleSidebar);

  // Theme toggle
  document.getElementById('btn-theme-toggle').addEventListener('click', toggleTheme);

  // Activity log
  document.getElementById('activity-filter-type').addEventListener('change', renderActivityView);
  document.getElementById('btn-clear-activity').addEventListener('click', () => {
    if (!confirm('活動ログをすべて消去しますか？')) return;
    state.activityLog    = [];
    state.nextActivityId = 1;
    saveState();
    renderActivityView();
    showToast('活動ログを消去しました', 'info');
  });

  // Kanban: bulk close resolved
  document.getElementById('btn-close-all').addEventListener('click', () => {
    const count = state.issues.filter(i => i.status === 'resolved').length;
    if (count === 0) { showToast('解決済のチケットはありません', 'info'); return; }
    if (!confirm(`解決済の ${count} 件を完了にしますか？`)) return;
    closeAllResolved();
  });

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
// ACTIVITY LOG
// =============================================
function recordActivity(type, issueId, issueTitle, detail = '') {
  state.activityLog.unshift({
    id:         state.nextActivityId++,
    type,
    issueId,
    issueTitle,
    detail,
    timestamp:  new Date().toISOString(),
  });
  if (state.activityLog.length > 500) state.activityLog.length = 500;
}

function buildActivityText(a) {
  const exists = state.issues.find(i => i.id === a.issueId);
  const link = exists
    ? `<a href="#" class="activity-issue-link" data-id="${a.issueId}">#${a.issueId} ${escapeHtml(a.issueTitle)}</a>`
    : `<em>#${a.issueId} ${escapeHtml(a.issueTitle)}</em>`;

  const map = {
    created:        `チケット ${link} を作成しました`,
    updated:        `チケット ${link} を更新しました`,
    status_changed: `チケット ${link} のステータスを変更しました`,
    commented:      `チケット ${link} にコメントしました`,
    deleted:        `チケット #${a.issueId} <em>${escapeHtml(a.issueTitle)}</em> を削除しました`,
  };
  return map[a.type] || `チケット ${link} を操作しました`;
}

function renderActivityView() {
  const filterType = document.getElementById('activity-filter-type').value;
  const logs = state.activityLog.filter(a => !filterType || a.type === filterType);

  document.getElementById('activity-count').textContent = `${logs.length}件`;

  const timeline = document.getElementById('activity-timeline');
  const emptyEl  = document.getElementById('activity-empty');

  if (logs.length === 0) {
    timeline.innerHTML = '';
    emptyEl.classList.remove('hidden');
    return;
  }
  emptyEl.classList.add('hidden');

  // 日付でグループ化
  const groups = {};
  logs.forEach(a => {
    const day = a.timestamp.split('T')[0];
    if (!groups[day]) groups[day] = [];
    groups[day].push(a);
  });

  timeline.innerHTML = Object.entries(groups).map(([day, items]) => `
    <div class="activity-day-group">
      <div class="activity-day-label">${formatDate(day + 'T00:00:00')}</div>
      ${items.map(a => `
        <div class="activity-item">
          <div class="activity-icon activity-icon-${escapeHtml(a.type)}">
            ${ACTIVITY_ICONS[a.type] || '•'}
          </div>
          <div class="activity-body">
            <div class="activity-text">${buildActivityText(a)}</div>
            ${a.detail ? `<div class="activity-detail">${escapeHtml(a.detail)}</div>` : ''}
          </div>
          <div class="activity-time">${formatDateTime(a.timestamp).split(' ')[1]}</div>
        </div>
      `).join('')}
    </div>
  `).join('');

  timeline.querySelectorAll('.activity-issue-link').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      const id = parseInt(a.dataset.id);
      if (state.issues.find(i => i.id === id)) showIssueDetail(id);
    });
  });
}

// =============================================
// CONTEXT MENU
// =============================================
let contextMenuIssueId = null;

function initContextMenu() {
  const menu = document.getElementById('context-menu');

  // 右クリックで表示（リスト行・カンバンカード共通）
  document.addEventListener('contextmenu', e => {
    const target = e.target.closest('[data-id].issue-row, [data-id].kanban-card');
    if (!target) { hideContextMenu(); return; }

    e.preventDefault();
    contextMenuIssueId = parseInt(target.dataset.id);

    // 現在のステータスの項目を無効化
    const issue = state.issues.find(i => i.id === contextMenuIssueId);
    menu.querySelectorAll('.context-status').forEach(el => {
      const isCurrent = issue && el.dataset.status === issue.status;
      el.style.opacity      = isCurrent ? '0.4' : '';
      el.style.pointerEvents = isCurrent ? 'none' : '';
    });

    // 画面端にはみ出さないよう位置調整
    menu.classList.remove('hidden');
    const mw = menu.offsetWidth;
    const mh = menu.offsetHeight;
    const x  = (e.clientX + mw > window.innerWidth)  ? e.clientX - mw : e.clientX;
    const y  = (e.clientY + mh > window.innerHeight) ? e.clientY - mh : e.clientY;
    menu.style.left = `${x}px`;
    menu.style.top  = `${y}px`;
  });

  // メニュー項目クリック
  menu.addEventListener('click', e => {
    const item = e.target.closest('.context-item');
    if (!item || !contextMenuIssueId) return;

    const action = item.dataset.action;
    const id     = contextMenuIssueId;
    hideContextMenu();

    if (action === 'detail') {
      showIssueDetail(id);
    } else if (action === 'edit') {
      showEditIssueForm(id);
    } else if (action === 'status') {
      const newStatus = item.dataset.status;
      const issue     = state.issues.find(i => i.id === id);
      if (issue && issue.status !== newStatus) {
        const prev      = issue.status;
        issue.status    = newStatus;
        issue.updatedAt = new Date().toISOString();
        recordActivity('status_changed', issue.id, issue.title,
          `${STATUS_LABELS[prev]} → ${STATUS_LABELS[newStatus]}`);
        saveState();
        refreshCurrentView();
        showToast(`ステータスを「${STATUS_LABELS[newStatus]}」に変更しました`, 'success');
      }
    } else if (action === 'delete') {
      deleteIssue(id);
    }
  });

  // 閉じる
  document.addEventListener('click',   hideContextMenu);
  document.addEventListener('keydown',  e => { if (e.key === 'Escape') hideContextMenu(); });
  document.addEventListener('scroll',   hideContextMenu, true);
}

function hideContextMenu() {
  document.getElementById('context-menu').classList.add('hidden');
  contextMenuIssueId = null;
}

// =============================================
// SIDEBAR TOGGLE
// =============================================
const SIDEBAR_KEY = 'redmine-clone-sidebar';

function loadSidebar() {
  if (localStorage.getItem(SIDEBAR_KEY) === 'collapsed') {
    document.querySelector('.sidebar').classList.add('collapsed');
    document.querySelector('.main-content').classList.add('sidebar-collapsed');
  }
}

function toggleSidebar() {
  const sidebar     = document.querySelector('.sidebar');
  const main        = document.querySelector('.main-content');
  const isCollapsed = sidebar.classList.toggle('collapsed');
  main.classList.toggle('sidebar-collapsed', isCollapsed);
  localStorage.setItem(SIDEBAR_KEY, isCollapsed ? 'collapsed' : 'open');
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
  loadSidebar();
  loadState();
  initEvents();
  initContextMenu();
  initDropZones();
  updateFilterDropdown();
  switchView('list');
}

document.addEventListener('DOMContentLoaded', init);
