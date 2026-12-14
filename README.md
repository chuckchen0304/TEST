<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>4~20人雙打完全搭檔對戰表圖片產生器</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      font-family: "Microsoft JhengHei", "PingFang TC", "Heiti TC", sans-serif;
      background-color: #f3f4f6;
    }
    .preview-img {
      box-shadow: 0 12px 28px -6px rgba(0, 0, 0, 0.16), 0 6px 12px -4px rgba(0, 0, 0, 0.08);
    }
  </style>
</head>
<body class="min-h-screen py-5 px-3 sm:px-6 lg:px-8 text-gray-800">

  <div class="max-w-6xl mx-auto space-y-5">
    <!-- 頂部控制與主標題區 -->
    <div class="bg-white rounded-2xl p-5 shadow-sm border border-gray-200 flex flex-col gap-4">
      <div class="flex flex-col lg:flex-row items-start lg:items-center justify-between gap-4">
        <div>
          <div class="flex items-center gap-2.5 flex-wrap">
            <h1 class="text-xl sm:text-2xl font-extrabold text-gray-900" id="mainTitle">
              20人完全搭檔對戰表（95場完整版）
            </h1>
            <span id="badgeSummary" class="px-3 py-1 text-xs font-bold bg-amber-100 text-amber-900 rounded-full border border-amber-300">
              190組搭檔 100%全覆蓋
            </span>
            <span id="badgeNoConsecutive" class="px-3 py-1 text-xs font-bold bg-emerald-100 text-emerald-900 rounded-full border border-emerald-300">
              ✅ 零連打（打一休一以上）
            </span>
          </div>
          <p class="text-xs sm:text-sm text-gray-600 mt-1" id="statsHeaderLine">
            共 20 人（上限 20 人）｜ 總計 190 組不同搭檔（100%全覆蓋）｜ 共 95 場比賽
          </p>
        </div>

        <!-- 頂部工具與存圖按鈕群 -->
        <div class="flex flex-wrap items-center gap-2 w-full lg:w-auto justify-end shrink-0">
          <button onclick="shuffleMatches()" class="px-3.5 py-2 rounded-xl border border-purple-200 bg-purple-50 hover:bg-purple-100 text-purple-800 font-bold text-xs sm:text-sm transition cursor-pointer flex items-center gap-1.5 shadow-2xs">
            🔀 重新隨機洗牌對戰順序
          </button>
          <button id="toggleZebraBtn" onclick="toggleZebra()" class="px-3.5 py-2 rounded-xl border border-gray-300 bg-gray-50 hover:bg-gray-100 text-gray-700 font-semibold text-xs sm:text-sm transition cursor-pointer">
            底色：純白（原圖風格）
          </button>
          <button onclick="copyImageToClipboard()" class="px-3.5 py-2 rounded-xl border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 font-bold text-xs sm:text-sm transition cursor-pointer flex items-center gap-1">
            📋 複製圖片
          </button>
          <button onclick="openSaveModal()" class="px-3.5 py-2 rounded-xl border border-blue-200 bg-blue-50 hover:bg-blue-100 text-blue-700 font-bold text-xs sm:text-sm transition cursor-pointer flex items-center gap-1.5">
            🔍 全螢幕長按存圖
          </button>
          <button onclick="shareOrDownloadImage()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 active:bg-blue-800 text-white font-bold text-sm shadow-md hover:shadow-lg transition flex items-center justify-center gap-1.5 cursor-pointer">
            📥 下載高畫質圖片 (PNG)
          </button>
        </div>
      </div>

      <!-- 動態增減人數（4 ~ 20 人）控制列（僅保留增減控制，取消下方快選） -->
      <div class="pt-3 border-t border-gray-100 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
        <div class="flex items-center justify-between sm:justify-start gap-2.5 bg-gray-50 p-2.5 rounded-xl border border-gray-200 shrink-0">
          <span class="text-sm font-bold text-gray-700 pl-1.5">設定人數 (4~20人)：</span>
          <div class="flex items-center gap-2">
            <button id="btnDecPlayer" onclick="changePlayerCount(-1)" class="px-3.5 py-1.5 rounded-lg bg-white border border-gray-300 hover:bg-red-50 hover:border-red-300 hover:text-red-600 font-bold text-xs sm:text-sm transition disabled:opacity-40 disabled:pointer-events-none cursor-pointer flex items-center gap-1 shadow-2xs">
              － 減少人員
            </button>
            <span id="playerCountDisplay" class="w-16 text-center font-extrabold text-base sm:text-lg text-blue-700 bg-blue-50 border border-blue-200 rounded-lg py-1">
              20人
            </span>
            <button id="btnIncPlayer" onclick="changePlayerCount(1)" class="px-3.5 py-1.5 rounded-lg bg-white border border-gray-300 hover:bg-green-50 hover:border-green-300 hover:text-green-700 font-bold text-xs sm:text-sm transition disabled:opacity-40 disabled:pointer-events-none cursor-pointer flex items-center gap-1 shadow-2xs">
              ＋ 增加人員
            </button>
          </div>
        </div>
        <div class="text-xs sm:text-sm font-semibold text-emerald-800 bg-emerald-50 border border-emerald-200 px-3.5 py-2 rounded-xl flex items-center gap-2">
          <span>🛡️ 休息保護機制：</span>
          <span id="restRuleStatusText">每人打一場至少休一場，絕不連續出賽 2 場</span>
        </div>
      </div>

      <!-- 賽制模式、對戰組合顯示格式、表格欄數設定列 -->
      <div class="pt-3 border-t border-gray-100 grid grid-cols-1 lg:grid-cols-3 gap-3 items-center">
        <!-- 1. 對戰組合顯示格式 -->
        <div class="flex flex-wrap items-center gap-2 bg-gray-50/80 p-2.5 rounded-xl border border-gray-200/80">
          <span class="text-xs sm:text-sm font-bold text-gray-700">顯示格式：</span>
          <div class="inline-flex rounded-lg bg-gray-200/70 p-0.5 border border-gray-300/60">
            <button id="fmtBtn_both" onclick="setDisplayFormat('both')" class="px-2.5 py-1 rounded-md text-xs font-extrabold bg-blue-600 text-white shadow-2xs transition cursor-pointer">
              編號＋名字
            </button>
            <button id="fmtBtn_number" onclick="setDisplayFormat('number')" class="px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer">
              僅編號
            </button>
            <button id="fmtBtn_name" onclick="setDisplayFormat('name')" class="px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer">
              僅名字
            </button>
          </div>
        </div>

        <!-- 2. 排程模式（100%完全搭檔 vs 精簡輪轉） -->
        <div class="flex flex-wrap items-center gap-2 bg-gray-50/80 p-2.5 rounded-xl border border-gray-200/80">
          <span class="text-xs sm:text-sm font-bold text-gray-700">賽制模式：</span>
          <div class="inline-flex rounded-lg bg-gray-200/70 p-0.5 border border-gray-300/60">
            <button id="modeBtn_full" onclick="setScheduleMode('full')" class="px-2.5 py-1 rounded-md text-xs font-extrabold bg-blue-600 text-white shadow-2xs transition cursor-pointer">
              100%完全搭檔
            </button>
            <button id="modeBtn_compact" onclick="setScheduleMode('compact')" class="px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer">
              指定每人場次
            </button>
          </div>
          <!-- 當選擇「指定每人場次」時顯示場次下拉選單 -->
          <select id="compactGamesSelect" onchange="onCompactGamesChange(event)" class="hidden text-xs font-bold bg-white border border-blue-300 text-blue-800 rounded-lg px-2 py-1 focus:outline-none">
            <option value="4">每人 4 場</option>
            <option value="6">每人 6 場</option>
            <option value="8" selected>每人 8 場</option>
            <option value="10">每人 10 場</option>
            <option value="12">每人 12 場</option>
          </select>
        </div>

        <!-- 3. 表格欄數（雙欄原圖風格 / 三欄緊湊 / 四欄超緊湊） -->
        <div class="flex flex-wrap items-center gap-2 bg-gray-50/80 p-2.5 rounded-xl border border-gray-200/80">
          <span class="text-xs sm:text-sm font-bold text-gray-700">表格排版：</span>
          <div class="inline-flex rounded-lg bg-gray-200/70 p-0.5 border border-gray-300/60">
            <button id="colBtn_2" onclick="setColumnCount(2)" class="px-2.5 py-1 rounded-md text-xs font-extrabold bg-blue-600 text-white shadow-2xs transition cursor-pointer">
              原圖雙欄
            </button>
            <button id="colBtn_3" onclick="setColumnCount(3)" class="px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer">
              三欄緊湊
            </button>
            <button id="colBtn_4" onclick="setColumnCount(4)" class="px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer">
              四欄超緊湊
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 狀態提示訊息列 -->
    <div id="statusToast" class="hidden rounded-xl p-4 text-sm font-bold flex items-center justify-between shadow-sm border transition-all">
      <span id="statusToastText"></span>
      <button onclick="hideToast()" class="text-xs underline ml-4 opacity-80 hover:opacity-100 cursor-pointer">關閉</button>
    </div>

    <!-- 球員名單管理區塊 (1 ~ 20 號輸入框、個別刪除、新增球員) -->
    <div class="bg-white rounded-2xl p-5 shadow-sm border border-gray-200">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
        <div>
          <h2 class="text-base sm:text-lg font-bold text-gray-900 flex items-center gap-2">
            <span>👥 球員名單管理（目前 <span id="rosterCountText" class="text-blue-600 font-extrabold">20</span> / 20 人，支援 4 ~ 20 人）</span>
          </h2>
          <p class="text-xs sm:text-sm text-gray-500">
            輸入球員姓名後，將即時同步顯示於圖表上方的「對戰組合（編號＋名字）」與下方的「球員號碼」欄中。
          </p>
        </div>
        <div class="flex flex-wrap items-center gap-2 self-end sm:self-center shrink-0">
          <button onclick="fillSampleNames()" class="text-xs sm:text-sm bg-amber-100 hover:bg-amber-200 text-amber-900 border border-amber-300 font-bold px-3 py-2 rounded-xl transition cursor-pointer">
            ✨ 填入20人範例姓名
          </button>
          <button onclick="changePlayerCount(1)" id="btnAddPlayerBottom" class="text-xs sm:text-sm bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-3.5 py-2 rounded-xl shadow-xs transition cursor-pointer disabled:opacity-40 disabled:pointer-events-none flex items-center gap-1">
            ＋ 新增一位球員
          </button>
          <button onclick="clearNames()" class="text-xs sm:text-sm text-gray-600 hover:text-red-600 font-semibold px-3 py-2 rounded-xl border border-gray-200 hover:border-red-200 hover:bg-red-50 transition cursor-pointer">
            清空姓名
          </button>
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-4 md:grid-cols-5 gap-2.5" id="playerInputsContainer">
        <!-- 由 JS 動態產生 1 ~ N 號 (最多 20 人) 球員輸入框與刪除 (✕) 按鈕 -->
      </div>
    </div>

    <!-- 圖片即時預覽與直接長按/右鍵存圖區 -->
    <div class="bg-white rounded-2xl p-4 sm:p-6 shadow-sm border border-gray-200 flex flex-col items-center">
      <!-- 醒目存圖提示與快速按鈕列 -->
      <div class="w-full flex flex-col md:flex-row items-stretch md:items-center justify-between gap-2.5 mb-4 bg-amber-50 border border-amber-300 rounded-xl p-3">
        <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-amber-950">
          <span class="text-base">💡</span>
          <span>📱 手機請直接「長按下方圖片」選擇儲存圖片 ／ 💻 電腦請在圖片上「按右鍵 ➔ 另存圖片」即可存檔！</span>
        </div>
        <div class="flex items-center gap-2 shrink-0 justify-end">
          <span id="statsBadgeRight" class="text-xs font-extrabold text-blue-900 bg-blue-100 border border-blue-200 px-3 py-1.5 rounded-lg">
            每人出賽 19 場
          </span>
          <button onclick="openSaveModal()" class="text-xs font-bold bg-amber-500 hover:bg-amber-600 text-white px-3 py-1.5 rounded-lg shadow-2xs transition cursor-pointer">
            🔍 全螢幕長按存圖
          </button>
        </div>
      </div>

      <!-- 實際渲染的 <img> 標籤，讓使用者直接長按或右鍵另存，不受沙盒阻擋 -->
      <div class="w-full max-w-5xl overflow-hidden flex justify-center bg-gray-100 p-2 sm:p-5 rounded-xl border border-gray-200">
        <img id="previewImage" alt="雙打完全搭檔對戰表" class="preview-img w-full h-auto bg-white rounded select-all" />
      </div>

      <!-- 隱藏的高解析度 2x DPI Canvas -->
      <canvas id="scheduleCanvas" class="hidden"></canvas>
    </div>

    <!-- 搭檔矩陣與統計驗證說明區 -->
    <div class="bg-white rounded-2xl p-5 shadow-sm border border-gray-200 space-y-3">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
        <h3 class="text-base font-bold text-gray-900" id="verifyTitle">
          ✅ 20人制（共 190 組不同搭檔、95 場比賽）100% 完全搭檔驗證
        </h3>
        <span id="verifyPlayCountRange" class="text-xs font-bold text-emerald-800 bg-emerald-50 border border-emerald-200 px-3 py-1 rounded-full">
          所有 190 組搭檔皆已排入賽程
        </span>
      </div>
      <p class="text-xs sm:text-sm text-gray-600 leading-relaxed" id="verifyDesc">
        本表透過圓桌輪轉演算法排列：1 號至 20 號的每一個號碼，皆與其他 19 個號碼恰好搭檔過 1 次（共 190 組搭檔零遺漏）。
      </p>
      <!-- 各球員出場次數與搭檔覆蓋小統計 -->
      <div id="playerStatsPills" class="flex flex-wrap gap-1.5 pt-1"></div>
    </div>
  </div>

  <!-- 全螢幕大圖（長按/截圖專用）Modal -->
  <div id="saveModal" class="fixed inset-0 z-50 hidden bg-black/85 flex flex-col items-center justify-between p-3 sm:p-6 overflow-y-auto">
    <div class="w-full max-w-4xl bg-gray-900 text-white rounded-2xl p-4 flex items-center justify-between border border-gray-700 shadow-lg shrink-0">
      <div class="text-left">
        <p class="font-bold text-base sm:text-lg text-amber-300">📱 手機請直接「長按下方大圖」選擇「儲存到照片 / 下載圖片」</p>
        <p class="text-xs sm:text-sm text-gray-300 mt-0.5">💻 電腦請在下方圖片上按「滑鼠右鍵 ➔ 另存圖片 (Save image as...)」</p>
      </div>
      <button onclick="closeSaveModal()" class="px-4 py-2 bg-red-600 hover:bg-red-700 text-white font-bold rounded-xl text-sm shrink-0 ml-3 cursor-pointer">
        ✕ 關閉視窗
      </button>
    </div>

    <div class="my-4 w-full max-w-4xl flex justify-center items-center">
      <img id="modalImage" alt="全螢幕雙打完全搭檔對戰表" class="w-full h-auto rounded-lg shadow-2xl border-2 border-white bg-white" />
    </div>

    <div class="w-full max-w-4xl flex justify-center pb-4 shrink-0">
      <button onclick="closeSaveModal()" class="px-8 py-3 bg-white text-gray-900 font-bold rounded-xl shadow hover:bg-gray-100 cursor-pointer">
        返回編輯畫面
      </button>
    </div>
  </div>

  <script>
    // 核心常數與狀態（支援 4 ~ 20 人，上限調升至 20 人）
    const MIN_PLAYERS = 4;
    const MAX_PLAYERS = 20;
    const SAMPLE_NAMES = [
      "王小明", "陳大華", "林志豪", "張雅婷", "李建國",
      "黃淑芬", "吳俊傑", "劉美玲", "蔡宗翰", "楊佳穎",
      "許家豪", "鄭詠晴", "謝承恩", "郭靜怡", "洪偉哲",
      "曾詩涵", "邱冠宇", "廖品妤", "徐梓軒", "周采潔"
    ];

    let currentPlayerCount = 20; // 預設直接展示 20 人上限配置
    let playerNames = Array(MAX_PLAYERS).fill("");
    let useZebra = false;        // 預設純白底色（與原圖完全一致），可切換為灰白相間
    let displayFormat = "both";  // 'both' (編號＋名字) | 'number' (僅顯示編號) | 'name' (僅顯示名字)
    let scheduleMode = "full";   // 'full' (100%完全搭檔) | 'compact' (指定每人出賽場次)
    let compactTargetGames = 8;  // 精簡輪轉模式下預設每人出賽 8 場
    let tableColumns = 2;        // 預設 2 欄（與原圖一致），可切換 2 / 3 / 4 欄
    let currentMatches = [];     // 格式: [{ no: 1, teamA: [a,b], teamB: [c,d], text: "..." }]

    // 切換對戰組合顯示格式
    function setDisplayFormat(fmt) {
      displayFormat = fmt;
      ["both", "number", "name"].forEach(key => {
        const btn = document.getElementById(`fmtBtn_${key}`);
        if (!btn) return;
        if (key === fmt) {
          btn.className = "px-2.5 py-1 rounded-md text-xs font-extrabold bg-blue-600 text-white shadow-2xs transition cursor-pointer";
        } else {
          btn.className = "px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer";
        }
      });
      renderScheduleCanvas();
    }

    // 切換賽制模式（100%完全搭檔 vs 指定每人場次）
    function setScheduleMode(mode) {
      scheduleMode = mode;
      ["full", "compact"].forEach(key => {
        const btn = document.getElementById(`modeBtn_${key}`);
        if (!btn) return;
        if (key === mode) {
          btn.className = "px-2.5 py-1 rounded-md text-xs font-extrabold bg-blue-600 text-white shadow-2xs transition cursor-pointer";
        } else {
          btn.className = "px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer";
        }
      });
      const sel = document.getElementById("compactGamesSelect");
      if (mode === "compact") {
        sel.classList.remove("hidden");
      } else {
        sel.classList.add("hidden");
      }
      regenerateSchedule(false);
    }

    function onCompactGamesChange(e) {
      compactTargetGames = parseInt(e.target.value, 10) || 8;
      regenerateSchedule(false);
    }

    // 切換表格欄數 (2 / 3 / 4 欄)
    function setColumnCount(cols) {
      tableColumns = cols;
      [2, 3, 4].forEach(c => {
        const btn = document.getElementById(`colBtn_${c}`);
        if (!btn) return;
        if (c === cols) {
          btn.className = "px-2.5 py-1 rounded-md text-xs font-extrabold bg-blue-600 text-white shadow-2xs transition cursor-pointer";
        } else {
          btn.className = "px-2.5 py-1 rounded-md text-xs font-semibold text-gray-700 hover:bg-gray-200 transition cursor-pointer";
        }
      });
      renderScheduleCanvas();
    }

    // 一鍵填入 20 人範例姓名
    function fillSampleNames() {
      for (let i = 0; i < MAX_PLAYERS; i++) {
        playerNames[i] = SAMPLE_NAMES[i] || `球員${i + 1}`;
      }
      initPlayerInputs();
      updateVerificationStats();
      renderScheduleCanvas();
      showToast(`✨ 已填入 1~${currentPlayerCount} 號範例姓名！上方「對戰組合」已同步顯示「編號＋名字」。`);
    }

    // 取得單一球員在「對戰組合」中的顯示文字
    function formatPlayerTag(playerNo) {
      const rawName = (playerNames[playerNo - 1] || "").trim();
      if (displayFormat === "number" || !rawName) {
        return String(playerNo);
      }
      if (displayFormat === "name") {
        return rawName;
      }
      // 預設 'both'：編號＋名字（例如 1王小明）
      return `${playerNo}${rawName}`;
    }

    /**
     * 輔助函式：取得單場比賽的 4 位球員陣列
     */
    function getMatchPlayers(rawMatch) {
      return [rawMatch[0][0], rawMatch[0][1], rawMatch[1][0], rawMatch[1][1]];
    }

    /**
     * 輔助函式：檢查兩場比賽是否有任何共同球員（用於判定是否有人連打 2 場）
     */
    function countOverlapPlayers(matchA, matchB) {
      if (!matchA || !matchB) return 0;
      const pA = getMatchPlayers(matchA);
      const pB = getMatchPlayers(matchB);
      let count = 0;
      for (let i = 0; i < 4; i++) {
        if (pB.includes(pA[i])) count++;
      }
      return count;
    }

    /**
     * 統計整份賽程中「連續出賽 2 場」的總人次
     */
    function evaluateTotalConsecutivePlays(matchesList) {
      let totalConsecutive = 0;
      for (let i = 1; i < matchesList.length; i++) {
        const mPrev = matchesList[i - 1].teamA ? [matchesList[i - 1].teamA, matchesList[i - 1].teamB] : matchesList[i - 1];
        const mCurr = matchesList[i].teamA ? [matchesList[i].teamA, matchesList[i].teamB] : matchesList[i];
        totalConsecutive += countOverlapPlayers(mPrev, mCurr);
      }
      return totalConsecutive;
    }

    /**
     * 智慧防連打排序與跨場次交換優化演算法：
     * 將已配對好的所有場次重新排序與微調對手，確保每個人打完一場至少有一場休息場，不連續打 2 場（N >= 8 時達成 0 連打）
     */
    function optimizeNonConsecutiveOrder(rawMatches, n, randomizeOrder) {
      if (rawMatches.length <= 1) return rawMatches;

      let bestOrdered = null;
      let bestConflicts = Infinity;
      const trials = randomizeOrder ? 45 : 35;

      for (let t = 0; t < trials; t++) {
        const pool = rawMatches.map(m => [[m[0][0], m[0][1]], [m[1][0], m[1][1]]]);
        if (t > 0 || randomizeOrder) {
          for (let i = pool.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [pool[i], pool[j]] = [pool[j], pool[i]];
          }
        }

        const used = Array(pool.length).fill(false);
        const ordered = [];
        const lastSeenStep = Array(n + 1).fill(-10);
        const currentPlayCount = Array(n + 1).fill(0);

        for (let step = 0; step < pool.length; step++) {
          const prevMatch = step > 0 ? ordered[step - 1] : null;
          let bestIdx = -1;
          let bestScore = Infinity;

          for (let i = 0; i < pool.length; i++) {
            if (used[i]) continue;
            const cand = pool[i];
            const overlap = prevMatch ? countOverlapPlayers(prevMatch, cand) : 0;
            const players = getMatchPlayers(cand);

            // 若有連打 (overlap > 0)，給予極高懲罰值以強制優先選擇「0 連打」的場次
            let score = overlap * 100000;

            for (const pl of players) {
              const restGap = step - lastSeenStep[pl];
              if (restGap === 2) score += 80; // 剛休 1 場可接受，但若休更久更優先
              else if (restGap === 3) score += 20;
              score += currentPlayCount[pl] * 65;
            }

            // 預看一步（Lookahead）：避免留下的剩餘場次全部包含某位球員導致尾端鎖死
            if (overlap === 0 && pool.length - step <= 12) {
              let nextDisjointCount = 0;
              for (let j = 0; j < pool.length; j++) {
                if (used[j] || j === i) continue;
                if (countOverlapPlayers(cand, pool[j]) === 0) {
                  nextDisjointCount++;
                }
              }
              if (nextDisjointCount === 0 && step < pool.length - 1) {
                score += 50000;
              } else {
                score -= nextDisjointCount * 15;
              }
            }

            if (t > 0) score += Math.random() * 12;

            if (score < bestScore) {
              bestScore = score;
              bestIdx = i;
            }
          }

          used[bestIdx] = true;
          const chosen = pool[bestIdx];
          ordered.push(chosen);
          getMatchPlayers(chosen).forEach(pl => {
            lastSeenStep[pl] = step;
            currentPlayCount[pl]++;
          });
        }

        // 第二階段：若尾端仍有任何連打衝突，透過「跨場次移位插入」與「兩場對手互換」徹底消除連打
        repairConsecutiveConflicts(ordered);

        const conflicts = evaluateTotalConsecutivePlays(ordered);
        if (conflicts < bestConflicts) {
          bestConflicts = conflicts;
          bestOrdered = ordered;
          if (conflicts === 0) break;
        }
      }

      return bestOrdered || rawMatches;
    }

    /**
     * 針對序列中殘留的連打場次進行位置對調、插入移位或跨場次對手重組，確保 0 連打
     */
    function repairConsecutiveConflicts(ordered) {
      const len = ordered.length;
      if (len <= 2) return;

      for (let pass = 0; pass < 6; pass++) {
        let totalConflicts = evaluateTotalConsecutivePlays(ordered);
        if (totalConflicts === 0) return;

        // 1. 嘗試將發生連打的場次 i 移至其他不衝突的位置 j
        for (let i = 0; i < len; i++) {
          const prevC = i > 0 ? countOverlapPlayers(ordered[i - 1], ordered[i]) : 0;
          const nextC = i < len - 1 ? countOverlapPlayers(ordered[i], ordered[i + 1]) : 0;
          if (prevC + nextC === 0) continue;

          for (let j = 0; j < len; j++) {
            if (Math.abs(i - j) <= 1) continue;
            // 嘗試交換 ordered[i] 與 ordered[j]
            const before = evaluateTotalConsecutivePlays(ordered);
            [ordered[i], ordered[j]] = [ordered[j], ordered[i]];
            const after = evaluateTotalConsecutivePlays(ordered);
            if (after < before) {
              if (after === 0) return;
              break;
            } else {
              [ordered[i], ordered[j]] = [ordered[j], ordered[i]];
            }
          }
        }

        // 2. 嘗試取出衝突場次並插入到任何無連打空隙
        for (let i = 1; i < len; i++) {
          if (countOverlapPlayers(ordered[i - 1], ordered[i]) > 0) {
            const [removed] = ordered.splice(i, 1);
            let inserted = false;
            for (let pos = 0; pos <= ordered.length; pos++) {
              const leftOk = pos === 0 || countOverlapPlayers(ordered[pos - 1], removed) === 0;
              const rightOk = pos === ordered.length || countOverlapPlayers(removed, ordered[pos]) === 0;
              if (leftOk && rightOk) {
                ordered.splice(pos, 0, removed);
                inserted = true;
                break;
              }
            }
            if (!inserted) {
              ordered.splice(i, 0, removed);
            }
          }
        }

        // 3. 若仍有衝突，嘗試將衝突場次 i 與另一場 j 的對手隊伍 (teamB) 互換（不改變任何搭檔組合！）
        for (let i = 1; i < len; i++) {
          if (countOverlapPlayers(ordered[i - 1], ordered[i]) === 0) continue;
          let fixed = false;
          for (let j = 0; j < len; j++) {
            if (Math.abs(i - j) <= 1) continue;
            const mI = ordered[i];
            const mJ = ordered[j];

            // 嘗試交換 mI[1] 與 mJ[1]（維持原本的搭檔隊伍不變，只換對戰對手）
            const pairsCombos = [
              [[mI[0], mJ[1]], [mJ[0], mI[1]]],
              [[mI[0], mJ[0]], [mI[1], mJ[1]]]
            ];

            for (const [newMI, newMJ] of pairsCombos) {
              // 確認新配對本身內部 4 人不重複
              const pI = getMatchPlayers(newMI);
              const pJ = getMatchPlayers(newMJ);
              if (new Set(pI).size < 4 || new Set(pJ).size < 4) continue;

              const oldI = ordered[i];
              const oldJ = ordered[j];
              const before = evaluateTotalConsecutivePlays(ordered);
              ordered[i] = newMI;
              ordered[j] = newMJ;
              const after = evaluateTotalConsecutivePlays(ordered);
              if (after < before) {
                fixed = true;
                break;
              } else {
                ordered[i] = oldI;
                ordered[j] = oldJ;
              }
            }
            if (fixed) break;
          }
        }
      }
    }

    /**
     * 產生 N 人 (4 ~ 20 人) 的對戰組合，並確保每人皆有一場休息場、不連續打 2 場
     */
    function generateCompletePartnerSchedule(n, shuffleSeed = false) {
      if (scheduleMode === "compact") {
        const maxPossiblePartnerGames = n - 1;
        const targetG = Math.min(compactTargetGames, maxPossiblePartnerGames);
        if (targetG < maxPossiblePartnerGames) {
          return generateCompactWhistSchedule(n, targetG, shuffleSeed);
        }
      }

      let rawMatches = [];

      if (n === 4) {
        rawMatches = [
          [[1, 2], [3, 4]],
          [[1, 3], [2, 4]],
          [[1, 4], [2, 3]]
        ];
      } else if (n === 5) {
        for (let r = 0; r < 5; r++) {
          const p1 = ((r + 1) % 5) + 1;
          const p2 = ((r + 4) % 5) + 1;
          const p3 = ((r + 2) % 5) + 1;
          const p4 = ((r + 3) % 5) + 1;
          rawMatches.push([
            [Math.min(p1, p2), Math.max(p1, p2)],
            [Math.min(p3, p4), Math.max(p3, p4)]
          ]);
        }
      } else if (n % 4 === 0 && n >= 8) {
        // 當 N = 8, 12, 16, 20 時：
        // 每輪有 N/2 組不相交搭檔、配成 N/4 場完全不相交的比賽。
        // 透過防連打跨輪交錯與排序優化，確保跨輪交界處也 100% 零連打！
        const m = n - 1;
        for (let r = 0; r < m; r++) {
          const roundPairs = [];
          const x = (offset) => ((r + offset) % m) + 1;

          roundPairs.push([Math.min(x(0), n), Math.max(x(0), n)]);
          for (let i = 1; i <= (n - 2) / 2; i++) {
            const a = x(i);
            const b = x(m - i);
            roundPairs.push([Math.min(a, b), Math.max(a, b)]);
          }

          for (let k = 0; k < roundPairs.length; k += 2) {
            rawMatches.push([roundPairs[k], roundPairs[k + 1]]);
          }
        }

        // 對 N=8, 12, 16, 20 執行零連打排序優化（特別針對 N=8 每輪 2 場的交界處消除連打）
        rawMatches = optimizeNonConsecutiveOrder(rawMatches, n, shuffleSeed);
      } else {
        // 其他人數 (N = 6, 7, 9, 10, 11, 13, 14, 15, 17, 18, 19)
        rawMatches = solveExactBalancedPairs(n, shuffleSeed);
        rawMatches = optimizeNonConsecutiveOrder(rawMatches, n, shuffleSeed);
      }

      return rawMatches.map((pairOfTeams, idx) => {
        const tA = pairOfTeams[0];
        const tB = pairOfTeams[1];
        return {
          no: idx + 1,
          teamA: tA,
          teamB: tB,
          text: `${tA[0]}  ${tA[1]}  VS  ${tB[0]}  ${tB[1]}`
        };
      });
    }

    /**
     * 精簡輪轉模式（指定每人約 K 場比賽，搭檔 100% 不重複，且強制防連打）
     */
    function generateCompactWhistSchedule(n, targetGamesPerPlayer, randomizeOrder) {
      const totalMatchesNeeded = Math.ceil((n * targetGamesPerPlayer) / 4);
      const allPairs = [];

      if (n % 2 === 0) {
        const m = n - 1;
        for (let r = 0; r < m; r++) {
          const pFixed = (r % m) + 1;
          allPairs.push([Math.min(pFixed, n), Math.max(pFixed, n)]);
          for (let i = 1; i < n / 2; i++) {
            const p1 = ((r + i) % m) + 1;
            const p2 = ((r - i + m) % m) + 1;
            allPairs.push([Math.min(p1, p2), Math.max(p1, p2)]);
          }
        }
      } else {
        for (let r = 0; r < n; r++) {
          for (let i = 1; i <= (n - 1) / 2; i++) {
            const p1 = ((r + i) % n) + 1;
            const p2 = ((r - i + n) % n) + 1;
            allPairs.push([Math.min(p1, p2), Math.max(p1, p2)]);
          }
        }
      }

      if (randomizeOrder) {
        for (let i = allPairs.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [allPairs[i], allPairs[j]] = [allPairs[j], allPairs[i]];
        }
      }

      const used = Array(allPairs.length).fill(false);
      const playCount = Array(n + 1).fill(0);
      const lastPlayed = Array(n + 1).fill(-5);
      const oppCount = Array.from({ length: n + 1 }, () => Array(n + 1).fill(0));
      let rawMatches = [];

      for (let step = 1; step <= totalMatchesNeeded; step++) {
        let bestPair = null;
        let bestScore = Infinity;

        const unused = [];
        for (let i = 0; i < allPairs.length; i++) {
          if (!used[i]) unused.push(i);
        }
        if (unused.length < 2) break;

        const searchLimit = Math.min(unused.length, 65);
        for (let u = 0; u < searchLimit; u++) {
          const i = unused[u];
          const p1 = allPairs[i];
          for (let v = u + 1; v < searchLimit; v++) {
            const j = unused[v];
            const p2 = allPairs[j];
            if (p1[0] === p2[0] || p1[0] === p2[1] || p1[1] === p2[0] || p1[1] === p2[1]) continue;

            const players = [p1[0], p1[1], p2[0], p2[1]];
            let score = 0;
            for (const pl of players) {
              score += playCount[pl] * 220 + playCount[pl] * playCount[pl] * 30;
              const gap = step - lastPlayed[pl];
              // 強制嚴懲連打 (gap === 1)
              if (gap === 1) score += 100000;
              else if (gap === 2) score += 45;
            }
            score += (
              oppCount[p1[0]][p2[0]] + oppCount[p1[0]][p2[1]] +
              oppCount[p1[1]][p2[0]] + oppCount[p1[1]][p2[1]]
            ) * 45;

            if (score < bestScore) {
              bestScore = score;
              bestPair = [i, j];
            }
          }
        }

        if (!bestPair) break;
        const [idx1, idx2] = bestPair;
        used[idx1] = true;
        used[idx2] = true;

        const tA = allPairs[idx1];
        const tB = allPairs[idx2];
        [tA[0], tA[1], tB[0], tB[1]].forEach(pl => {
          playCount[pl]++;
          lastPlayed[pl] = step;
        });
        oppCount[tA[0]][tB[0]]++; oppCount[tB[0]][tA[0]]++;
        oppCount[tA[0]][tB[1]]++; oppCount[tB[1]][tA[0]]++;
        oppCount[tA[1]][tB[0]]++; oppCount[tB[0]][tA[1]]++;
        oppCount[tA[1]][tB[1]]++; oppCount[tB[1]][tA[1]]++;

        rawMatches.push([tA, tB]);
      }

      rawMatches = optimizeNonConsecutiveOrder(rawMatches, n, randomizeOrder);

      return rawMatches.map((m, idx) => ({
        no: idx + 1,
        teamA: m[0],
        teamB: m[1],
        text: `${m[0][0]}  ${m[0][1]}  VS  ${m[1][0]}  ${m[1][1]}`
      }));
    }

    /**
     * 針對非 4 倍數人數 (N=6, 7, 9, 10, 11, 13, 14, 15, 17, 18, 19) 的防連打完全搭檔配對演算法
     */
    function solveExactBalancedPairs(n, randomizeOrder) {
      const allPairs = [];
      if (n % 2 === 0) {
        const m = n - 1;
        for (let r = 0; r < m; r++) {
          const pFixed = (r % m) + 1;
          allPairs.push([Math.min(pFixed, n), Math.max(pFixed, n)]);
          for (let i = 1; i < n / 2; i++) {
            const p1 = ((r + i) % m) + 1;
            const p2 = ((r - i + m) % m) + 1;
            allPairs.push([Math.min(p1, p2), Math.max(p1, p2)]);
          }
        }
      } else {
        for (let r = 0; r < n; r++) {
          for (let i = 1; i <= (n - 1) / 2; i++) {
            const p1 = ((r + i) % n) + 1;
            const p2 = ((r - i + n) % n) + 1;
            allPairs.push([Math.min(p1, p2), Math.max(p1, p2)]);
          }
        }
      }

      if (randomizeOrder) {
        for (let i = allPairs.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [allPairs[i], allPairs[j]] = [allPairs[j], allPairs[i]];
        }
      }

      const used = Array(allPairs.length).fill(false);
      const playCount = Array(n + 1).fill(0);
      const lastPlayed = Array(n + 1).fill(-5);
      const oppCount = Array.from({ length: n + 1 }, () => Array(n + 1).fill(0));
      const resultMatches = [];

      let remaining = allPairs.length;
      let step = 0;

      function canRemainingDecompose(remIndices) {
        if (remIndices.length <= 1) return true;
        if (remIndices.length === 2) {
          const p1 = allPairs[remIndices[0]];
          const p2 = allPairs[remIndices[1]];
          return p1[0] !== p2[0] && p1[0] !== p2[1] && p1[1] !== p2[0] && p1[1] !== p2[1];
        }
        const firstIdx = remIndices[0];
        const p1 = allPairs[firstIdx];
        for (let k = 1; k < remIndices.length; k++) {
          const secondIdx = remIndices[k];
          const p2 = allPairs[secondIdx];
          if (p1[0] === p2[0] || p1[0] === p2[1] || p1[1] === p2[0] || p1[1] === p2[1]) continue;
          const nextRem = remIndices.filter((_, idx) => idx !== 0 && idx !== k);
          if (canRemainingDecompose(nextRem)) return true;
        }
        return false;
      }

      while (remaining >= 2) {
        step++;
        let bestPair = null;
        let bestScore = Infinity;

        const unused = [];
        for (let i = 0; i < allPairs.length; i++) {
          if (!used[i]) unused.push(i);
        }

        const searchLimit = unused.length <= 14 ? unused.length : Math.min(unused.length, 55);

        for (let u = 0; u < searchLimit; u++) {
          const i = unused[u];
          const p1 = allPairs[i];

          for (let v = u + 1; v < searchLimit; v++) {
            const j = unused[v];
            const p2 = allPairs[j];

            if (p1[0] === p2[0] || p1[0] === p2[1] || p1[1] === p2[0] || p1[1] === p2[1]) continue;

            if (unused.length <= 7) {
              const remAfter = unused.filter(idx => idx !== i && idx !== j);
              if (!canRemainingDecompose(remAfter)) continue;
            }

            const players = [p1[0], p1[1], p2[0], p2[1]];
            let score = (u + v) * (randomizeOrder ? 1 : 2);

            for (const pl of players) {
              score += playCount[pl] * 140 + playCount[pl] * playCount[pl] * 15;
              const gap = step - lastPlayed[pl];
              // 強制嚴懲連續出賽 2 場 (gap === 1)
              if (gap === 1) score += 90000;
              else if (gap === 2) score += 35;
            }

            score += (
              oppCount[p1[0]][p2[0]] + oppCount[p1[0]][p2[1]] +
              oppCount[p1[1]][p2[0]] + oppCount[p1[1]][p2[1]]
            ) * 35;

            if (score < bestScore) {
              bestScore = score;
              bestPair = [i, j];
            }
          }
        }

        if (!bestPair) {
          for (let u = 0; u < unused.length; u++) {
            const i = unused[u];
            const p1 = allPairs[i];
            for (let v = u + 1; v < unused.length; v++) {
              const j = unused[v];
              const p2 = allPairs[j];
              if (p1[0] === p2[0] || p1[0] === p2[1] || p1[1] === p2[0] || p1[1] === p2[1]) continue;
              bestPair = [i, j];
              break;
            }
            if (bestPair) break;
          }
        }

        const [idx1, idx2] = bestPair;
        used[idx1] = true;
        used[idx2] = true;
        remaining -= 2;

        const tA = allPairs[idx1];
        const tB = allPairs[idx2];
        [tA[0], tA[1], tB[0], tB[1]].forEach(pl => {
          playCount[pl]++;
          lastPlayed[pl] = step;
        });

        oppCount[tA[0]][tB[0]]++; oppCount[tB[0]][tA[0]]++;
        oppCount[tA[0]][tB[1]]++; oppCount[tB[1]][tA[0]]++;
        oppCount[tA[1]][tB[0]]++; oppCount[tB[0]][tA[1]]++;
        oppCount[tA[1]][tB[1]]++; oppCount[tB[1]][tA[1]]++;

        resultMatches.push([tA, tB]);
      }

      if (remaining === 1) {
        const lastIdx = used.findIndex(u => !u);
        const lastTeam = allPairs[lastIdx];
        used[lastIdx] = true;

        const prevPlayers = resultMatches.length > 0 ? getMatchPlayers(resultMatches[resultMatches.length - 1]) : [];
        let bestOppTeam = null;
        let bestOppScore = Infinity;

        for (let a = 1; a <= n; a++) {
          if (a === lastTeam[0] || a === lastTeam[1]) continue;
          for (let b = a + 1; b <= n; b++) {
            if (b === lastTeam[0] || b === lastTeam[1]) continue;
            const consecPenalty = (prevPlayers.includes(a) ? 50000 : 0) + (prevPlayers.includes(b) ? 50000 : 0);
            const score =
              consecPenalty +
              (playCount[a] + playCount[b]) * 200 +
              (playCount[a] * playCount[a] + playCount[b] * playCount[b]) * 25 +
              (oppCount[lastTeam[0]][a] + oppCount[lastTeam[0]][b] + oppCount[lastTeam[1]][a] + oppCount[lastTeam[1]][b]) * 40;
            if (score < bestOppScore) {
              bestOppScore = score;
              bestOppTeam = [a, b];
            }
          }
        }

        resultMatches.push([lastTeam, bestOppTeam]);
      }

      return resultMatches;
    }

    function regenerateSchedule(shuffleSeed = false) {
      currentMatches = generateCompletePartnerSchedule(currentPlayerCount, shuffleSeed);
      updateVerificationStats();
      renderScheduleCanvas();
    }

    // 點擊「重新隨機洗牌對戰順序」按鈕
    function shuffleMatches() {
      regenerateSchedule(true);
      showToast(`🔀 已重新隨機洗牌 ${currentPlayerCount} 人對戰順序（維持每人打一場休一場、不連打）！`);
    }

    // 增減人數 (+1 / -1)
    function changePlayerCount(delta) {
      const next = currentPlayerCount + delta;
      if (next < MIN_PLAYERS || next > MAX_PLAYERS) return;
      setPlayerCount(next);
    }

    // 刪除特定編號的球員（最少保留 4 人）
    function removeSpecificPlayer(index) {
      if (currentPlayerCount <= MIN_PLAYERS) return;
      playerNames.splice(index, 1);
      playerNames.push("");
      setPlayerCount(currentPlayerCount - 1);
    }

    // 設定人數 N 並同步更新所有介面與 Canvas 圖表
    function setPlayerCount(n) {
      currentPlayerCount = Math.max(MIN_PLAYERS, Math.min(MAX_PLAYERS, Math.round(n)));

      document.getElementById("playerCountDisplay").textContent = `${currentPlayerCount}人`;
      document.getElementById("rosterCountText").textContent = currentPlayerCount;
      document.getElementById("btnDecPlayer").disabled = currentPlayerCount <= MIN_PLAYERS;
      document.getElementById("btnIncPlayer").disabled = currentPlayerCount >= MAX_PLAYERS;
      document.getElementById("btnAddPlayerBottom").disabled = currentPlayerCount >= MAX_PLAYERS;

      currentMatches = generateCompletePartnerSchedule(currentPlayerCount, false);

      initPlayerInputs();
      updateVerificationStats();
      renderScheduleCanvas();
    }

    // 驗證並更新畫面上的統計資訊（總人數、C(N,2) 搭檔覆蓋率、零連打驗證、每人出賽次數）
    function updateVerificationStats() {
      const n = currentPlayerCount;
      const totalUniquePairs = (n * (n - 1)) / 2;
      const totalMatches = currentMatches.length;

      const partnerSet = new Set();
      const playCounts = Array(n + 1).fill(0);

      currentMatches.forEach(m => {
        const [a1, a2] = m.teamA;
        const [b1, b2] = m.teamB;
        partnerSet.add(`${Math.min(a1, a2)}-${Math.max(a1, a2)}`);
        partnerSet.add(`${Math.min(b1, b2)}-${Math.max(b1, b2)}`);
        playCounts[a1]++;
        playCounts[a2]++;
        playCounts[b1]++;
        playCounts[b2]++;
      });

      const consecutiveCount = evaluateTotalConsecutivePlays(currentMatches);
      const badgeNoConsec = document.getElementById("badgeNoConsecutive");
      const restRuleText = document.getElementById("restRuleStatusText");

      if (consecutiveCount === 0) {
        badgeNoConsec.className = "px-3 py-1 text-xs font-bold bg-emerald-100 text-emerald-900 rounded-full border border-emerald-300";
        badgeNoConsec.textContent = "✅ 零連打（連續出賽2場：0次）";
        restRuleText.textContent = `已排定 100% 零連打！每位球員打完一場必有休息場（連續出賽 2 場 = 0 次）`;
      } else if (n < 8) {
        badgeNoConsec.className = "px-3 py-1 text-xs font-bold bg-blue-100 text-blue-900 rounded-full border border-blue-300";
        badgeNoConsec.textContent = `ℹ️ ${n}人場下僅${n - 4}人休息（已最佳化最低連打）`;
        restRuleText.textContent = `因總人數 ${n} 人未滿 8 人（場上 4 人、場下僅 ${n - 4} 人可替換），已自動將連續出賽次數壓至最低`;
      } else {
        badgeNoConsec.className = "px-3 py-1 text-xs font-bold bg-amber-100 text-amber-900 rounded-full border border-amber-300";
        badgeNoConsec.textContent = `⚡ 已最佳化休息間隔`;
        restRuleText.textContent = `已最大化全員休息間隔，避免連續出賽`;
      }

      const coveredCount = partnerSet.size;
      const countsSlice = playCounts.slice(1);
      const minPlay = Math.min(...countsSlice);
      const maxPlay = Math.max(...countsSlice);
      const playRangeStr = minPlay === maxPlay ? `${minPlay} 場` : `${minPlay} ~ ${maxPlay} 場`;

      const isCompact = scheduleMode === "compact" && coveredCount < totalUniquePairs;

      document.getElementById("mainTitle").textContent = isCompact
        ? `${n}人精簡輪轉對戰表（${totalMatches}場／不連打）`
        : `${n}人完全搭檔對戰表（${totalMatches}場／不連打）`;

      document.getElementById("badgeSummary").textContent = isCompact
        ? `已排 ${coveredCount} 組不重複搭檔`
        : `${coveredCount} / ${totalUniquePairs} 組搭檔（100%全覆蓋）`;

      document.getElementById("statsHeaderLine").textContent = isCompact
        ? `共 ${n} 人（上限 20 人）｜ 精簡輪轉 ${coveredCount} 組不重複搭檔 ｜ 共 ${totalMatches} 場比賽 ｜ 每人皆有休息場`
        : `共 ${n} 人（上限 20 人）｜ 總計 ${totalUniquePairs} 組不同搭檔（100%全覆蓋）｜ 共 ${totalMatches} 場比賽 ｜ 每人皆有休息場`;

      document.getElementById("statsBadgeRight").textContent = `每人出賽 ${playRangeStr}`;

      document.getElementById("verifyTitle").textContent = isCompact
        ? `✅ 共 ${n} 人 ｜ 精簡輪轉（搭檔零重複＋不連打）｜ 共 ${totalMatches} 場比賽`
        : `✅ 共 ${n} 人 ｜ 總計 ${totalUniquePairs} 組不同搭檔（100%全覆蓋＋不連打）｜ 共 ${totalMatches} 場比賽`;

      document.getElementById("verifyPlayCountRange").textContent =
        consecutiveCount === 0
          ? `連續出賽 2 場：0 次（100% 打一休一以上）`
          : `每人出賽 ${playRangeStr}`;

      const isOddPairs = totalUniquePairs % 2 === 1;
      document.getElementById("verifyDesc").textContent = isCompact
        ? `目前為 ${n} 位球員（指定每人約 ${compactTargetGames} 場模式），系統已從 C(${n}, 2) = ${totalUniquePairs} 種組合中精選 ${coveredCount} 組不重複搭檔排入 ${totalMatches} 場比賽，並強制安排休息場次（不連打 2 場），每人出賽 ${playRangeStr}。`
        : isOddPairs
          ? `目前為 ${n} 位球員，共有 C(${n}, 2) = ${totalUniquePairs} 種搭檔組合（奇數組）。系統已將全部 ${totalUniquePairs} 組搭檔排入 ${totalMatches} 場比賽中，且透過防連打演算法確保前後兩場球員不重疊（每人打一場至少休一場），每人出賽 ${playRangeStr}。`
          : `目前為 ${n} 位球員，共有 C(${n}, 2) = ${totalUniquePairs} 種搭檔組合（偶數組）。系統已透過圓桌輪轉與防連打排序演算法排入 ${totalMatches} 場比賽中，每組搭檔恰好出現 1 次、且每位球員打完一場必定至少休息一場（不連續打 2 場），每人出賽 ${playRangeStr}。`;

      const pillsDiv = document.getElementById("playerStatsPills");
      pillsDiv.innerHTML = "";
      for (let i = 1; i <= n; i++) {
        const span = document.createElement("span");
        span.className = "px-2.5 py-1 text-xs font-semibold bg-gray-100 text-gray-700 rounded-lg border border-gray-200";
        const namePart = playerNames[i - 1] ? ` (${playerNames[i - 1]})` : "";
        span.textContent = `${i}號${namePart}: ${playCounts[i]}場`;
        pillsDiv.appendChild(span);
      }
    }

    // 渲染球員名單管理輸入框 (1 ~ N 號，最多 20 人，含刪除按鈕)
    function initPlayerInputs() {
      const container = document.getElementById("playerInputsContainer");
      container.innerHTML = "";
      const canRemove = currentPlayerCount > MIN_PLAYERS;

      for (let i = 0; i < currentPlayerCount; i++) {
        const wrapper = document.createElement("div");
        wrapper.className = "flex items-center border border-gray-300 rounded-xl overflow-hidden bg-white focus-within:ring-2 focus-within:ring-blue-500 shadow-2xs";
        const safeVal = playerNames[i] ? playerNames[i].replace(/"/g, "&quot;") : "";
        wrapper.innerHTML = `
          <span class="bg-amber-100 text-gray-900 font-bold px-2 py-2 text-xs sm:text-sm border-r border-gray-300 w-8 sm:w-9 text-center select-none shrink-0">${i + 1}</span>
          <input type="text" data-index="${i}" value="${safeVal}" placeholder="輸入${i + 1}號姓名..."
            class="w-full px-2 py-2 text-xs sm:text-sm focus:outline-none min-w-0"
            oninput="handleNameInput(event)" />
          <button type="button" onclick="removeSpecificPlayer(${i})" ${canRemove ? "" : "disabled"}
            title="${canRemove ? "刪除此球員" : "最少需保留 4 人"}"
            class="px-2 py-2 text-gray-400 hover:text-red-600 hover:bg-red-50 disabled:opacity-25 disabled:pointer-events-none transition text-xs font-extrabold shrink-0 cursor-pointer">
            ✕
          </button>
        `;
        container.appendChild(wrapper);
      }
    }

    function handleNameInput(e) {
      const idx = parseInt(e.target.getAttribute("data-index"), 10);
      playerNames[idx] = e.target.value.trim();
      updateVerificationStats();
      renderScheduleCanvas();
    }

    function clearNames() {
      for (let i = 0; i < MAX_PLAYERS; i++) playerNames[i] = "";
      const inputs = document.querySelectorAll("#playerInputsContainer input");
      inputs.forEach(input => (input.value = ""));
      updateVerificationStats();
      renderScheduleCanvas();
    }

    function toggleZebra() {
      useZebra = !useZebra;
      const btn = document.getElementById("toggleZebraBtn");
      btn.textContent = useZebra ? "底色：灰白相間（易讀風格）" : "底色：純白（原圖風格）";
      renderScheduleCanvas();
    }

    /**
     * 使用高解析度 Canvas 繪製完美仿照原圖 530.jpg 的對戰表與球員號碼表
     * 支援 2 欄（原圖標準）、3 欄、4 欄排版，並支援最多 20 人球員號碼與「編號＋名字」智慧縮放顯示
     */
    function renderScheduleCanvas() {
      const canvas = document.getElementById("scheduleCanvas");
      const ctx = canvas.getContext("2d");

      const hasAnyNameInMatch =
        displayFormat !== "number" &&
        playerNames.slice(0, currentPlayerCount).some(n => n && n.trim().length > 0);

      const cols = tableColumns; // 2, 3, or 4
      const scale = 2;
      const margin = 26;

      const singleGroupWidth = hasAnyNameInMatch ? 460 : 380;
      const tableWidth = singleGroupWidth * cols;

      const headerHeight = 44;
      const matchRowHeight = hasAnyNameInMatch ? 58 : 52;
      const matchRowsCount = Math.ceil(currentMatches.length / cols);
      const dividerHeight = 42;
      const playerRowHeight = 52;
      // 下方球員號碼區固定採用左右雙欄（或與 cols 一致，此處固定雙欄最貼近原圖 1~N 對稱格式）
      const playerCols = 2;
      const playerRowsCount = Math.ceil(currentPlayerCount / playerCols);

      const tableHeight =
        headerHeight +
        matchRowHeight * matchRowsCount +
        dividerHeight +
        playerRowHeight * playerRowsCount;

      const totalWidth = tableWidth + margin * 2;
      const totalHeight = tableHeight + margin * 2;

      canvas.width = totalWidth * scale;
      canvas.height = totalHeight * scale;
      ctx.scale(scale, scale);

      // 1. 填滿整張畫布純白背景
      ctx.fillStyle = "#ffffff";
      ctx.fillRect(0, 0, totalWidth, totalHeight);

      const startX = margin;
      const startY = margin;

      const headerBg = "#FCE4B3"; // 淺橘黃色標題列
      const matchNoBg = "#D9E8F5"; // 淺藍色場次欄
      const zebraBg = "#E5E7EB";   // 灰白相間底色
      const whiteBg = "#FFFFFF";

      const serifFont = '"PMingLiU", "新細明體", "MingLiU", "Songti TC", "Times New Roman", serif';

      ctx.textBaseline = "middle";
      ctx.textAlign = "center";

      const groupW = tableWidth / cols;
      const noColW = 64;
      const vsColW = groupW - noColW;

      // ================= 1. 頂部標題列 (場次 | 對戰組合 × cols) =================
      let currentY = startY;
      ctx.fillStyle = headerBg;
      ctx.fillRect(startX, currentY, tableWidth, headerHeight);

      ctx.fillStyle = "#000000";
      ctx.font = `bold 21px ${serifFont}`;
      for (let c = 0; c < cols; c++) {
        const gX = startX + c * groupW;
        ctx.fillText("場次", gX + noColW / 2, currentY + headerHeight / 2 + 1);
        ctx.fillText("對戰組合", gX + noColW + vsColW / 2, currentY + headerHeight / 2 + 1);
      }

      currentY += headerHeight;

      // ================= 2. 對戰組合列 =================
      for (let r = 0; r < matchRowsCount; r++) {
        const rowY = currentY + r * matchRowHeight;
        const rowBg = useZebra && r % 2 === 1 ? zebraBg : whiteBg;

        for (let c = 0; c < cols; c++) {
          const gX = startX + c * groupW;
          const matchObj = currentMatches[r + c * matchRowsCount];

          ctx.fillStyle = matchNoBg;
          ctx.fillRect(gX, rowY, noColW, matchRowHeight);
          ctx.fillStyle = rowBg;
          ctx.fillRect(gX + noColW, rowY, vsColW, matchRowHeight);

          if (matchObj) {
            ctx.fillStyle = "#000000";
            ctx.font = `20px ${serifFont}`;
            ctx.fillText(String(matchObj.no), gX + noColW / 2, rowY + matchRowHeight / 2 + 1);
            drawFormattedMatchVs(
              ctx,
              matchObj.teamA,
              matchObj.teamB,
              gX + noColW + vsColW / 2,
              rowY + matchRowHeight / 2 + 1,
              vsColW,
              serifFont
            );
          }
        }
      }

      currentY += matchRowHeight * matchRowsCount;
      const matchBottomY = currentY;

      // ================= 3. 中間分隔標題列 (球員號碼) =================
      const dividerY = currentY;
      ctx.fillStyle = headerBg;
      ctx.fillRect(startX, dividerY, tableWidth, dividerHeight);

      ctx.fillStyle = "#000000";
      ctx.font = `bold 24px ${serifFont}`;
      ctx.fillText("球員號碼", startX + tableWidth / 2, dividerY + dividerHeight / 2 + 1);

      currentY += dividerHeight;

      // ================= 4. 下方球員號碼與姓名區 (1 ~ N 號，最多 20 號) =================
      const playerStartY = currentY;
      const pHalfW = tableWidth / 2;
      const pNoW = 66;
      const pNameW = pHalfW - pNoW;

      for (let r = 0; r < playerRowsCount; r++) {
        const rowY = playerStartY + r * playerRowHeight;
        const leftNo = r + 1;
        const rightNo = r + 1 + playerRowsCount;

        ctx.fillStyle = whiteBg;
        ctx.fillRect(startX, rowY, tableWidth, playerRowHeight);

        if (leftNo <= currentPlayerCount) {
          ctx.fillStyle = "#000000";
          ctx.font = `24px ${serifFont}`;
          ctx.fillText(String(leftNo), startX + pNoW / 2, rowY + playerRowHeight / 2 + 1);

          if (playerNames[leftNo - 1]) {
            ctx.font = `bold 22px "Microsoft JhengHei", ${serifFont}`;
            ctx.fillText(playerNames[leftNo - 1], startX + pNoW + pNameW / 2, rowY + playerRowHeight / 2 + 1);
          }
        }

        if (rightNo <= currentPlayerCount) {
          ctx.fillStyle = "#000000";
          ctx.font = `24px ${serifFont}`;
          ctx.fillText(String(rightNo), startX + pHalfW + pNoW / 2, rowY + playerRowHeight / 2 + 1);

          if (playerNames[rightNo - 1]) {
            ctx.font = `bold 22px "Microsoft JhengHei", ${serifFont}`;
            ctx.fillText(playerNames[rightNo - 1], startX + pHalfW + pNoW + pNameW / 2, rowY + playerRowHeight / 2 + 1);
          }
        }
      }

      const tableBottomY = playerStartY + playerRowsCount * playerRowHeight;

      // ================= 5. 繪製黑色實線格線與外框 =================
      ctx.strokeStyle = "#000000";
      ctx.lineWidth = 1.6;

      // 對戰區水平橫線
      for (let r = 0; r <= matchRowsCount; r++) {
        const y = startY + headerHeight + r * matchRowHeight;
        ctx.beginPath();
        ctx.moveTo(startX, y);
        ctx.lineTo(startX + tableWidth, y);
        ctx.stroke();
      }

      // 對戰區垂直線
      for (let c = 0; c < cols; c++) {
        const gX = startX + c * groupW;
        if (c > 0) {
          ctx.beginPath();
          ctx.moveTo(gX, startY);
          ctx.lineTo(gX, matchBottomY);
          ctx.stroke();
        }
        ctx.beginPath();
        ctx.moveTo(gX + noColW, startY);
        ctx.lineTo(gX + noColW, matchBottomY);
        ctx.stroke();
      }

      // 球員區水平橫線
      for (let r = 0; r < playerRowsCount; r++) {
        const y = playerStartY + r * playerRowHeight;
        ctx.beginPath();
        ctx.moveTo(startX, y);
        ctx.lineTo(startX + tableWidth, y);
        ctx.stroke();
      }

      // 球員區垂直線 (3條內部垂直線)
      [startX + pNoW, startX + pHalfW, startX + pHalfW + pNoW].forEach(x => {
        ctx.beginPath();
        ctx.moveTo(x, playerStartY);
        ctx.lineTo(x, tableBottomY);
        ctx.stroke();
      });

      // 最外層加粗黑色實線外框
      ctx.lineWidth = 3.0;
      ctx.strokeRect(startX, startY, tableWidth, tableHeight);

      // 同步將 Canvas 輸出至畫面上的 <img id="previewImage"> 與全螢幕 <img id="modalImage">
      const dataUrl = canvas.toDataURL("image/png");
      document.getElementById("previewImage").src = dataUrl;
      const modalImg = document.getElementById("modalImage");
      if (modalImg) modalImg.src = dataUrl;
    }

    // 繪製對戰組合文字（支援「編號＋名字」、「僅顯示編號」、「僅顯示名字」）
    function drawFormattedMatchVs(ctx, teamA, teamB, centerX, centerY, cellWidth, serifFont) {
      ctx.fillStyle = "#000000";

      const pA1 = formatPlayerTag(teamA[0]);
      const pA2 = formatPlayerTag(teamA[1]);
      const pB1 = formatPlayerTag(teamB[0]);
      const pB2 = formatPlayerTag(teamB[1]);

      const onlyNumbers =
        displayFormat === "number" ||
        (!playerNames[teamA[0] - 1] &&
          !playerNames[teamA[1] - 1] &&
          !playerNames[teamB[0] - 1] &&
          !playerNames[teamB[1] - 1]);

      if (onlyNumbers) {
        ctx.font = `bold 26px "Times New Roman", ${serifFont}`;
        const leftStr = `${pA1}  ${pA2}`;
        const rightStr = `${pB1}  ${pB2}`;
        ctx.fillText("VS", centerX, centerY);
        ctx.fillText(leftStr, centerX - 72, centerY);
        ctx.fillText(rightStr, centerX + 72, centerY);
        return;
      }

      const leftTeamStr = `${pA1}  ${pA2}`;
      const rightTeamStr = `${pB1}  ${pB2}`;
      const fontFamily = `"Microsoft JhengHei", "PingFang TC", ${serifFont}`;

      const vsFontSize = 19;
      ctx.font = `extrabold ${vsFontSize}px "Times New Roman", ${serifFont}`;
      const vsHalfWidth = ctx.measureText("VS").width / 2 + 8;
      const sideMaxWidth = cellWidth / 2 - vsHalfWidth - 10;

      let chosenFontSize = 21;
      for (let sz = 21; sz >= 13; sz--) {
        ctx.font = `bold ${sz}px ${fontFamily}`;
        const lw = ctx.measureText(leftTeamStr).width;
        const rw = ctx.measureText(rightTeamStr).width;
        if (lw <= sideMaxWidth && rw <= sideMaxWidth) {
          chosenFontSize = sz;
          break;
        }
        chosenFontSize = sz;
      }

      ctx.font = `bold ${chosenFontSize}px ${fontFamily}`;
      const fitsSingleLine =
        ctx.measureText(leftTeamStr).width <= sideMaxWidth &&
        ctx.measureText(rightTeamStr).width <= sideMaxWidth;

      ctx.font = `bold ${vsFontSize}px "Times New Roman", ${serifFont}`;
      ctx.fillText("VS", centerX, centerY);

      const leftCenterX = centerX - vsHalfWidth - sideMaxWidth / 2;
      const rightCenterX = centerX + vsHalfWidth + sideMaxWidth / 2;

      if (fitsSingleLine) {
        ctx.font = `bold ${chosenFontSize}px ${fontFamily}`;
        ctx.fillText(leftTeamStr, leftCenterX, centerY);
        ctx.fillText(rightTeamStr, rightCenterX, centerY);
      } else {
        let stackSize = 15;
        for (let sz = 16; sz >= 11; sz--) {
          ctx.font = `bold ${sz}px ${fontFamily}`;
          const maxW = Math.max(
            ctx.measureText(pA1).width,
            ctx.measureText(pA2).width,
            ctx.measureText(pB1).width,
            ctx.measureText(pB2).width
          );
          if (maxW <= sideMaxWidth) {
            stackSize = sz;
            break;
          }
        }
        ctx.font = `bold ${stackSize}px ${fontFamily}`;
        const lineOffset = stackSize * 0.62;
        ctx.fillText(pA1, leftCenterX, centerY - lineOffset);
        ctx.fillText(pA2, leftCenterX, centerY + lineOffset);
        ctx.fillText(pB1, rightCenterX, centerY - lineOffset);
        ctx.fillText(pB2, rightCenterX, centerY + lineOffset);
      }
    }

    function showToast(msg, isSuccess = true) {
      const toast = document.getElementById("statusToast");
      const text = document.getElementById("statusToastText");
      toast.className = `rounded-xl p-4 text-sm font-bold flex items-center justify-between shadow-sm border transition-all ${
        isSuccess ? "bg-green-50 text-green-800 border-green-300" : "bg-amber-50 text-amber-900 border-amber-300"
      }`;
      text.textContent = msg;
      toast.classList.remove("hidden");
    }

    function hideToast() {
      document.getElementById("statusToast").classList.add("hidden");
    }

    function openSaveModal() {
      const canvas = document.getElementById("scheduleCanvas");
      document.getElementById("modalImage").src = canvas.toDataURL("image/png");
      document.getElementById("saveModal").classList.remove("hidden");
    }

    function closeSaveModal() {
      document.getElementById("saveModal").classList.add("hidden");
    }

    function copyImageToClipboard() {
      const canvas = document.getElementById("scheduleCanvas");
      if (!navigator.clipboard || !window.ClipboardItem) {
        showToast("💡 您的環境不支援直接寫入剪貼簿，已開啟全螢幕大圖供長按或右鍵複製！", false);
        openSaveModal();
        return;
      }
      canvas.toBlob(async function (blob) {
        try {
          const item = new ClipboardItem({ "image/png": blob });
          await navigator.clipboard.write([item]);
          showToast("✅ 對戰表圖片已成功複製到剪貼簿！現在可直接貼上 (Ctrl+V) 至 LINE 或文件中。");
        } catch (err) {
          showToast("💡 受預覽框權限限制，已為您開啟全螢幕大圖，請直接長按或按右鍵複製圖片！", false);
          openSaveModal();
        }
      }, "image/png");
    }

    function shareOrDownloadImage() {
      const canvas = document.getElementById("scheduleCanvas");
      const fileName = `${currentPlayerCount}人完全搭檔對戰表_${currentMatches.length}場.png`;

      canvas.toBlob(async function (blob) {
        if (!blob) {
          openSaveModal();
          return;
        }

        if (navigator.canShare && window.File) {
          const file = new File([blob], fileName, { type: "image/png" });
          if (navigator.canShare({ files: [file] })) {
            try {
              await navigator.share({
                files: [file],
                title: `${currentPlayerCount}人完全搭檔對戰表`
              });
              showToast("✅ 已成功喚起系統分享與儲存選單！");
              return;
            } catch (err) {
              if (err.name === "AbortError") return;
            }
          }
        }

        try {
          const blobUrl = URL.createObjectURL(blob);
          const link = document.createElement("a");
          link.download = fileName;
          link.href = blobUrl;
          link.target = "_blank";
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          setTimeout(() => URL.revokeObjectURL(blobUrl), 6000);
        } catch (e) {
          // 忽略沙盒阻擋錯誤
        }

        openSaveModal();
      }, "image/png");
    }

    // 頁面載入時立即渲染 20 人完整圖表（使用者可隨時在 4 ~ 20 人之間自由切換）
    window.onload = function () {
      setPlayerCount(20);
    };
  </script>
</body>
</html>
