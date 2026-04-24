<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Redmine Clone - プロジェクト管理</title>
  <link rel="icon" type="image/svg+xml" href="favicon.svg">
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#24292f">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-title" content="Redmine Clone">
  <link rel="apple-touch-icon" href="favicon.svg">
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- ===== HEADER ===== -->
  <header id="header">
    <div class="header-inner">
      <button id="btn-sidebar-toggle" class="btn-theme" title="サイドバーを開閉" aria-label="サイドバーを開閉" style="font-size:18px;padding:4px 9px;flex-shrink:0">☰</button>
      <div class="header-logo">
        <span class="logo-icon">◆</span>
        <span>Redmine Clone</span>
      </div>
      <nav class="header-nav">
        <a href="#" class="nav-link active" data-view="list">チケット一覧</a>
        <a href="#" class="nav-link" data-view="kanban">カンバン</a>
        <a href="#" class="nav-link" data-view="summary">サマリー</a>
        <a href="#" class="nav-link" data-view="activity">活動ログ</a>
      </nav>
      <div class="header-actions">
        <button id="btn-theme-toggle" class="btn btn-theme" aria-label="テーマ切り替え" title="ダーク/ライト切り替え">
          <span id="theme-icon">🌙</span>
        </button>
        <button id="btn-new-issue" class="btn btn-white">+ 新しいチケット</button>
      </div>
    </div>
  </header>

  <!-- ===== LAYOUT ===== -->
  <div class="layout">

    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="project-info">
        <div class="project-name">マイプロジェクト</div>
        <div class="project-id">project-001</div>
      </div>
      <nav class="sidebar-nav">
        <ul>
          <li>
            <a href="#" class="sidebar-link active" data-view="list">
              <span>📋</span> チケット一覧
            </a>
          </li>
          <li>
            <a href="#" class="sidebar-link" data-view="kanban">
              <span>🗂</span> カンバン
            </a>
          </li>
          <li>
            <a href="#" class="sidebar-link" data-view="summary">
              <span>📊</span> サマリー
            </a>
          </li>
          <li>
            <a href="#" class="sidebar-link" data-view="activity">
              <span>📜</span> 活動ログ
            </a>
          </li>
        </ul>
      </nav>
      <div class="sidebar-section">
        <div class="sidebar-section-title">フィルター</div>
        <div class="filter-group">
          <div class="filter-label">ステータス</div>
          <div class="filter-checks" id="filter-status">
            <label class="filter-check"><input type="checkbox" value="open"> 未対応</label>
            <label class="filter-check"><input type="checkbox" value="in_progress"> 進行中</label>
            <label class="filter-check"><input type="checkbox" value="on_hold"> 保留</label>
            <label class="filter-check"><input type="checkbox" value="resolved"> 解決済</label>
            <label class="filter-check"><input type="checkbox" value="closed"> 完了</label>
          </div>
        </div>
        <div class="filter-group">
          <div class="filter-label">優先度</div>
          <div class="filter-checks" id="filter-priority">
            <label class="filter-check"><input type="checkbox" value="immediate"> 今すぐ</label>
            <label class="filter-check"><input type="checkbox" value="urgent"> 急いで</label>
            <label class="filter-check"><input type="checkbox" value="high"> 高め</label>
            <label class="filter-check"><input type="checkbox" value="normal"> 通常</label>
            <label class="filter-check"><input type="checkbox" value="low"> 低め</label>
          </div>
        </div>
        <div class="filter-group">
          <div class="filter-label">カテゴリ</div>
          <div class="filter-checks" id="filter-category"></div>
        </div>
        <div class="filter-buttons">
          <button id="btn-filter-apply" class="btn btn-sm btn-primary">適用</button>
          <button id="btn-filter-reset" class="btn btn-sm btn-ghost">リセット</button>
        </div>
      </div>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="main-content">
      <div class="toolbar">
        <div class="search-box">
          <input type="text" id="search-input" placeholder="チケットを検索..." autocomplete="off" />
          <button id="btn-search" aria-label="検索">🔍</button>
        </div>
        <div class="view-toggle">
          <button class="view-btn active" data-view="list">一覧</button>
          <button class="view-btn" data-view="kanban">カンバン</button>
          <button class="view-btn" data-view="summary">サマリー</button>
          <button class="view-btn" data-view="activity">活動ログ</button>
        </div>
      </div>

      <!-- LIST VIEW -->
      <div id="view-list" class="view active">
        <div class="view-header">
          <h2>チケット一覧</h2>
          <span id="issue-count" class="count-badge">0件</span>
        </div>
        <div class="table-wrapper">
          <table class="issue-table">
            <thead>
              <tr>
                <th class="col-id sortable" data-sort="id"># <span class="sort-icon"></span></th>
                <th class="col-status sortable" data-sort="status">ステータス <span class="sort-icon"></span></th>
                <th class="col-priority sortable" data-sort="priority">優先度 <span class="sort-icon"></span></th>
                <th class="sortable" data-sort="title">題名 <span class="sort-icon"></span></th>
                <th class="col-category">カテゴリ</th>
                <th class="col-assignee sortable" data-sort="assignee">担当者 <span class="sort-icon"></span></th>
                <th class="col-due sortable" data-sort="dueDate">期日 <span class="sort-icon"></span></th>
                <th class="col-updated sortable" data-sort="updatedAt">更新日 <span class="sort-icon"></span></th>
              </tr>
            </thead>
            <tbody id="issue-list-body"></tbody>
          </table>
        </div>
        <div id="empty-state" class="empty-state hidden">
          <div class="empty-icon">📋</div>
          <p>チケットがありません</p>
          <button class="btn btn-primary" id="btn-empty-new">+ チケットを作成</button>
        </div>
      </div>

      <!-- KANBAN VIEW -->
      <div id="view-kanban" class="view">
        <div class="view-header">
          <h2>カンバンボード</h2>
        </div>
        <div class="kanban-board">
          <div class="kanban-column" data-status="open">
            <div class="kanban-column-header">
              <span class="column-title">未対応</span>
              <span class="column-count" id="count-open">0</span>
            </div>
            <div class="kanban-cards" id="kanban-open" data-status="open"></div>
            <button class="btn-add-card" data-status="open">+ 追加</button>
          </div>
          <div class="kanban-column" data-status="on_hold">
            <div class="kanban-column-header">
              <span class="column-title">保留</span>
              <span class="column-count" id="count-on_hold">0</span>
            </div>
            <div class="kanban-cards" id="kanban-on_hold" data-status="on_hold"></div>
            <button class="btn-add-card" data-status="on_hold">+ 追加</button>
          </div>
          <div class="kanban-column" data-status="in_progress">
            <div class="kanban-column-header">
              <span class="column-title">進行中</span>
              <span class="column-count" id="count-in_progress">0</span>
            </div>
            <div class="kanban-cards" id="kanban-in_progress" data-status="in_progress"></div>
            <button class="btn-add-card" data-status="in_progress">+ 追加</button>
          </div>
          <div class="kanban-column" data-status="resolved">
            <div class="kanban-column-header">
              <span class="column-title">解決済</span>
              <span class="column-count" id="count-resolved">0</span>
              <button class="btn-close-all" id="btn-close-all" title="解決済を全て完了にする">一括完了</button>
            </div>
            <div class="kanban-cards" id="kanban-resolved" data-status="resolved"></div>
            <button class="btn-add-card" data-status="resolved">+ 追加</button>
          </div>
        </div>
      </div>

      <!-- SUMMARY VIEW -->
      <div id="view-summary" class="view">
        <div class="view-header">
          <h2>サマリー</h2>
        </div>
        <div class="summary-grid">
          <div class="summary-card summary-open">
            <div class="summary-number" id="summary-open">0</div>
            <div class="summary-label">未対応</div>
          </div>
          <div class="summary-card summary-inprogress">
            <div class="summary-number" id="summary-in_progress">0</div>
            <div class="summary-label">進行中</div>
          </div>
          <div class="summary-card summary-on_hold">
            <div class="summary-number" id="summary-on_hold">0</div>
            <div class="summary-label">保留</div>
          </div>
          <div class="summary-card summary-resolved">
            <div class="summary-number" id="summary-resolved">0</div>
            <div class="summary-label">解決済</div>
          </div>
          <div class="summary-card summary-closed">
            <div class="summary-number" id="summary-closed">0</div>
            <div class="summary-label">完了</div>
          </div>
        </div>
        <div class="summary-sections">
          <div class="summary-section">
            <h3>優先度別チケット数</h3>
            <div id="priority-chart" class="priority-bars"></div>
          </div>
          <div class="summary-section">
            <h3>期限切れチケット</h3>
            <div id="overdue-list"></div>
          </div>
        </div>
      </div>

      <!-- ACTIVITY VIEW -->
      <div id="view-activity" class="view">
        <div class="view-header">
          <h2>活動ログ</h2>
          <span id="activity-count" class="count-badge">0件</span>
          <div class="activity-toolbar">
            <select id="activity-filter-type" class="activity-select">
              <option value="">すべての種類</option>
              <option value="created">作成</option>
              <option value="updated">更新</option>
              <option value="status_changed">ステータス変更</option>
              <option value="commented">コメント</option>
              <option value="deleted">削除</option>
            </select>
            <button id="btn-clear-activity" class="btn btn-sm btn-ghost">ログを消去</button>
          </div>
        </div>
        <div id="activity-timeline" class="activity-timeline"></div>
        <div id="activity-empty" class="empty-state hidden">
          <div class="empty-icon">📜</div>
          <p>活動ログがありません</p>
        </div>
      </div>
    </main>
  </div>

  <!-- ===== MODAL ===== -->
  <div id="modal-overlay" class="modal-overlay hidden" role="dialog" aria-modal="true">
    <div class="modal" id="issue-modal">
      <div class="modal-header">
        <h2 id="modal-title">新しいチケット</h2>
        <button class="modal-close" id="modal-close" aria-label="閉じる">×</button>
      </div>
      <div class="modal-body">

        <!-- CREATE / EDIT FORM -->
        <div id="issue-form-section">
          <form id="issue-form" novalidate>
            <div class="form-row">
              <div class="form-group form-full">
                <label for="form-title">題名 <span class="required">*</span></label>
                <input type="text" id="form-title" placeholder="チケットの題名を入力してください" required />
              </div>
            </div>
            <div class="form-row">
              <div class="form-group">
                <label for="form-tracker">トラッカー</label>
                <select id="form-tracker">
                  <option value="bug">バグ</option>
                  <option value="feature">機能</option>
                  <option value="task" selected>タスク</option>
                  <option value="support">サポート</option>
                </select>
              </div>
              <div class="form-group">
                <label for="form-status">ステータス</label>
                <select id="form-status">
                  <option value="open">未対応</option>
                  <option value="in_progress">進行中</option>
                  <option value="on_hold">保留</option>
                  <option value="resolved">解決済</option>
                  <option value="closed">完了</option>
                </select>
              </div>
              <div class="form-group">
                <label for="form-priority">優先度</label>
                <select id="form-priority">
                  <option value="immediate">今すぐ</option>
                  <option value="urgent">急いで</option>
                  <option value="high">高め</option>
                  <option value="normal" selected>通常</option>
                  <option value="low">低め</option>
                </select>
              </div>
            </div>
            <div class="form-row">
              <div class="form-group">
                <label for="form-category">カテゴリ</label>
                <input type="text" id="form-category" placeholder="カテゴリ名" list="category-datalist" />
                <datalist id="category-datalist"></datalist>
              </div>
              <div class="form-group">
                <label for="form-assignee">担当者</label>
                <input type="text" id="form-assignee" placeholder="担当者名" list="assignee-datalist" />
                <datalist id="assignee-datalist"></datalist>
              </div>
              <div class="form-group">
                <label for="form-due-date">期日</label>
                <input type="date" id="form-due-date" />
              </div>
            </div>
            <div class="form-row">
              <div class="form-group form-full">
                <label for="form-description">説明</label>
                <textarea id="form-description" rows="5" placeholder="チケットの詳細を記入してください"></textarea>
              </div>
            </div>
            <div class="form-actions">
              <button type="submit" class="btn btn-primary">保存</button>
              <button type="button" class="btn btn-ghost" id="btn-cancel-form">キャンセル</button>
            </div>
          </form>
        </div>

        <!-- ISSUE DETAIL -->
        <div id="issue-detail-section" class="hidden">
          <div class="detail-header">
            <div class="detail-meta">
              <span class="detail-id" id="detail-id">#1</span>
              <span id="detail-tracker" class="badge"></span>
            </div>
            <div class="detail-actions">
              <button class="btn btn-secondary btn-sm" id="btn-edit-issue">編集</button>
              <button class="btn btn-danger btn-sm" id="btn-delete-issue">削除</button>
            </div>
          </div>
          <h3 id="detail-title" class="detail-title"></h3>
          <div class="detail-properties">
            <div class="property-row">
              <div class="property">
                <span class="property-label">ステータス</span>
                <span id="detail-status" class="property-value"></span>
              </div>
              <div class="property">
                <span class="property-label">優先度</span>
                <span id="detail-priority" class="property-value"></span>
              </div>
              <div class="property">
                <span class="property-label">カテゴリ</span>
                <span id="detail-category" class="property-value">-</span>
              </div>
            </div>
            <div class="property-row">
              <div class="property">
                <span class="property-label">担当者</span>
                <span id="detail-assignee" class="property-value">-</span>
              </div>
              <div class="property">
                <span class="property-label">期日</span>
                <span id="detail-due-date" class="property-value">-</span>
              </div>
              <div class="property">
                <span class="property-label">作成日時</span>
                <span id="detail-created-at" class="property-value">-</span>
              </div>
            </div>
          </div>
          <div class="detail-description-section">
            <h4>説明</h4>
            <div id="detail-description" class="detail-description"></div>
          </div>
          <div class="detail-comments-section">
            <h4>コメント (<span id="comments-count">0</span>)</h4>
            <div id="comments-list"></div>
            <div class="add-comment">
              <textarea id="new-comment" rows="3" placeholder="コメントを追加..."></textarea>
              <button class="btn btn-ghost btn-sm" id="btn-add-comment">コメントを追加</button>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- TOAST NOTIFICATIONS -->
  <div id="toast-container" aria-live="polite"></div>

  <!-- CONTEXT MENU -->
  <div id="context-menu" class="context-menu hidden" role="menu">
    <div class="context-item" data-action="detail">📄 詳細を開く</div>
    <div class="context-item" data-action="edit">✏️ 編集</div>
    <div class="context-sep"></div>
    <div class="context-label">ステータスを変更</div>
    <div class="context-item context-status" data-action="status" data-status="open"><span class="badge badge-open">未対応</span></div>
    <div class="context-item context-status" data-action="status" data-status="in_progress"><span class="badge badge-in_progress">進行中</span></div>
    <div class="context-item context-status" data-action="status" data-status="on_hold"><span class="badge badge-on_hold">保留</span></div>
    <div class="context-item context-status" data-action="status" data-status="resolved"><span class="badge badge-resolved">解決済</span></div>
    <div class="context-item context-status" data-action="status" data-status="closed"><span class="badge badge-closed">完了</span></div>
    <div class="context-sep"></div>
    <div class="context-item context-danger" data-action="delete">🗑 削除</div>
  </div>

  <script src="app.js"></script>
</body>
</html>
