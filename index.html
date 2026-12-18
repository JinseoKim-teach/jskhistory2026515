<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>방과 후 미스터리: 사라진 역사 타임캡슐</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Three.js CDN (1인칭 3D 탐험 모드 엔진) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <!-- Google Fonts: 부드러운 둥근 서체 (Jua, Gowun Dodum, Poor Story) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Gowun+Dodum&family=Jua&family=Poor+Story&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            title: ['"Jua"', 'sans-serif'],
            body: ['"Gowun Dodum"', 'sans-serif'],
            note: ['"Poor Story"', '"Gowun Dodum"', 'cursive'],
          },
          colors: {
            night: { 950: '#090d1f', 900: '#121833', 800: '#1c254a', 700: '#2a3561' },
            parchment: '#fdf8ee',
            ink: '#282436',
          }
        }
      }
    };
  </script>
  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body {
      margin: 0; padding: 0; width: 100%; height: 100%;
      overflow: hidden;
      background: #090d1f;
      font-family: 'Gowun Dodum', sans-serif;
      color: #282436;
      user-select: none;
    }
    input, textarea { user-select: text; }

    #fpContainer {
      touch-action: none;
      cursor: grab;
    }
    #fpContainer:active {
      cursor: grabbing;
    }

    @keyframes capsuleFloat {
      0%, 100% { transform: translateY(0) scale(1); }
      50% { transform: translateY(-10px) scale(1.04); }
    }
    .capsule-float { animation: capsuleFloat 2.2s ease-in-out infinite; }

    @keyframes raySpin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    .ray-spin { animation: raySpin 14s linear infinite; }

    @keyframes capsuleBurst {
      0% { transform: scale(1); filter: brightness(1); opacity: 1; }
      55% { transform: scale(1.22); filter: brightness(2.2); opacity: 1; }
      100% { transform: scale(1.45); filter: brightness(3); opacity: 0; }
    }
    .capsule-burst { animation: capsuleBurst 0.85s ease-out forwards; }

    .glass-hud {
      background: rgba(14, 20, 44, 0.88);
      backdrop-filter: blur(10px);
      border: 1.5px solid rgba(251, 191, 36, 0.45);
      box-shadow: 0 8px 24px rgba(0,0,0,0.5);
    }

    .note-modal {
      background: #fdf8ee;
      color: #282436;
      border: 3px solid #e2c590;
      box-shadow: 0 22px 56px rgba(4, 7, 20, 0.72);
    }

    .rpg-dialog {
      background: rgba(16, 22, 48, 0.96);
      border: 3px solid #fbbf24;
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.7);
    }

    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.93) translateY(8px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .animate-pop { animation: popIn 0.25s cubic-bezier(0.22, 1, 0.36, 1) forwards; }

    @keyframes pulseGold {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.12); }
    }
    .badge-pulse { animation: pulseGold 1.3s infinite; }

    /* 가상 D-Pad 버튼 */
    .dpad-btn {
      background: rgba(16, 22, 48, 0.74);
      border: 2px solid rgba(251, 191, 36, 0.55);
      color: #fef3c7;
      backdrop-filter: blur(6px);
      touch-action: none;
    }
    .dpad-btn:active, .dpad-btn.pressed {
      background: rgba(251, 191, 36, 0.9);
      color: #090d1f;
      transform: scale(0.94);
    }

    @media print {
      body { overflow: visible !important; background: #fdf8ee !important; }
      .no-print { display: none !important; }
      #endingModal { position: static !important; background: transparent !important; padding: 0 !important; }
      #endingCard { box-shadow: none !important; border: 4px solid #d97706 !important; max-height: none !important; }
    }
  </style>
</head>
<body>
  <!-- 메인 3D 1인칭 탐험 컨테이너 -->
  <div id="fpContainer" class="fixed inset-0 w-screen h-screen bg-[#090d1f]"></div>

  <!-- 1인칭 전용 중앙 조준점 & 상호작용 안내 -->
  <div id="fpCrosshair" class="hidden no-print fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-10 pointer-events-none flex flex-col items-center gap-2">
    <div id="fpDot" class="w-3 h-3 rounded-full border-2 border-amber-300/90 bg-amber-200/35 shadow-[0_0_10px_rgba(251,191,36,0.9)] transition-transform"></div>
    <div id="fpPrompt" class="hidden glass-hud rounded-xl px-3 py-1 text-xs font-title text-amber-200 whitespace-nowrap"></div>
  </div>

  <!-- 1인칭 조작 힌트 배지 -->
  <div id="fpDragHint" class="hidden no-print fixed bottom-3 left-1/2 -translate-x-1/2 z-10 glass-hud rounded-full px-3.5 py-1 text-[11px] font-title text-amber-200/90 pointer-events-none whitespace-nowrap">
    🧭 ↑↓ 이동 · ←→ 또는 화면 드래그로 시선 회전 · Space 조사 · F 손전등 밝기
  </div>

  <!-- 상단 HUD -->
  <div id="hudBar" class="hidden no-print fixed top-2 left-2 right-2 z-20 flex flex-wrap items-start justify-between gap-2 pointer-events-none">
    <!-- 좌상단: 탐정 이름 + 현재 미션 + 단계 배지 + 용의자 탐문 현황 -->
    <div class="glass-hud rounded-2xl px-3.5 py-2.5 text-amber-50 pointer-events-auto max-w-[calc(100vw-175px)] sm:max-w-xl">
      <div class="flex items-center gap-1.5 mb-1 flex-wrap">
        <span id="hudDetectiveName" class="font-title text-xs bg-indigo-500/90 text-white px-2 py-0.5 rounded-full">🕵️ 꼬마 명탐정</span>
        <span class="font-title text-xs bg-amber-400 text-night-950 px-2 py-0.5 rounded-full">현재 목표</span>
        <div id="stageBadges" class="flex items-center gap-1"></div>
        <span id="suspectProgressBadge" class="font-title text-[11px] bg-indigo-900/90 border border-indigo-400/50 text-indigo-100 px-2 py-0.5 rounded-full">
          🕵️ 용의자 탐문 0/4
        </span>
      </div>
      <div id="missionText" class="font-body text-xs sm:text-sm text-amber-100 leading-snug"></div>
    </div>

    <!-- 우상단: 손전등 밝기 · 타이머 · 음소거 · 수사 수첩 + 미니맵 -->
    <div class="flex flex-col items-end gap-2 pointer-events-auto">
      <div class="flex items-center gap-1.5 flex-wrap justify-end">
        <div id="penaltyHudBadge" class="hidden bg-rose-600/95 border border-rose-300 text-white rounded-xl px-2.5 py-1.5 font-title text-xs sm:text-sm flex items-center gap-1 shadow-lg animate-bounce">
          <span>⚠️</span><span id="penaltyHudText">-30초!</span>
        </div>
        <button id="flashBrightBtn" onclick="cycleFlashlightBrightness()" class="glass-hud hover:bg-night-700 text-amber-200 font-title rounded-xl px-2.5 py-1.5 text-xs sm:text-sm cursor-pointer flex items-center gap-1" title="손전등 밝기 조절 (F키)">
          <span>🔦</span><span id="flashBrightText">밝기: 보통</span>
        </button>
        <div id="timerBox" class="glass-hud rounded-xl px-2.5 py-1.5 text-amber-200 font-title text-xs sm:text-sm flex items-center gap-1 transition-colors">
          <span>⏱</span><span id="timerText">40:00</span>
        </div>
        <button id="soundBtn" onclick="toggleSound()" class="glass-hud hover:bg-night-700 rounded-xl px-2.5 py-1.5 text-sm cursor-pointer" title="효과음 켜기/끄기">🔊</button>
        <button onclick="openNotebook()" class="relative bg-amber-400 hover:bg-amber-300 text-night-950 font-title rounded-xl px-3 py-1.5 text-xs sm:text-sm shadow-lg cursor-pointer flex items-center gap-1">
          <span>📓</span><span>수사 수첩</span><span class="hidden sm:inline text-[11px] opacity-75">(N)</span>
          <span id="newClueDot" class="hidden badge-pulse absolute -top-2 -right-2 bg-rose-500 text-white text-[10px] px-1.5 py-0.5 rounded-full">NEW</span>
        </button>
      </div>
      <!-- 미니맵 캔버스 (용의자 위치는 숨김! 직접 손전등으로 찾아야 함) -->
      <div class="glass-hud rounded-xl p-1.5 hidden sm:block">
        <canvas id="minimapCanvas" width="154" height="106" class="rounded-lg block"></canvas>
      </div>
    </div>
  </div>

  <!-- 좌하단: 가상 방향키 (D-Pad) -->
  <div id="touchControlsLeft" class="hidden no-print fixed bottom-4 left-4 z-20 select-none">
    <div class="grid grid-cols-3 gap-1.5 w-32 h-32 sm:w-36 sm:h-36">
      <div></div>
      <button id="dpadUp" data-dir="up" class="dpad-btn rounded-xl font-title text-lg flex items-center justify-center cursor-pointer">▲</button>
      <div></div>
      <button id="dpadLeft" data-dir="left" class="dpad-btn rounded-xl font-title text-lg flex items-center justify-center cursor-pointer">↺</button>
      <div id="dpadCenter" class="rounded-xl bg-night-900/50 border border-amber-300/20 flex items-center justify-center text-[10px] text-amber-200/80 font-title">1인칭</div>
      <button id="dpadRight" data-dir="right" class="dpad-btn rounded-xl font-title text-lg flex items-center justify-center cursor-pointer">↻</button>
      <div></div>
      <button id="dpadDown" data-dir="down" class="dpad-btn rounded-xl font-title text-lg flex items-center justify-center cursor-pointer">▼</button>
      <div></div>
    </div>
  </div>

  <!-- 우하단: 조사하기 버튼 및 근처 대상 안내 라벨 -->
  <div id="touchControlsRight" class="hidden no-print fixed bottom-4 right-4 z-20 flex flex-col items-end gap-2 select-none">
    <div id="nearbyLabel" class="hidden glass-hud rounded-xl px-3 py-1.5 text-xs sm:text-sm font-title text-amber-200 max-w-[60vw] truncate"></div>
    <button onclick="handleInteract()" class="bg-gradient-to-br from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 active:scale-95 text-night-950 font-title rounded-2xl px-5 py-3.5 sm:px-6 sm:py-4 text-base sm:text-lg shadow-xl border-2 border-amber-200 cursor-pointer flex items-center gap-1.5 transition">
      <span>🔍</span><span>조사하기</span><span class="hidden sm:inline text-xs opacity-75">(Space)</span>
    </button>
  </div>

  <!-- 하단 RPG 대화창 -->
  <div id="dialogBox" class="hidden no-print fixed bottom-3 left-1/2 -translate-x-1/2 z-30 w-[94vw] max-w-2xl rpg-dialog rounded-3xl p-4 sm:p-5 text-amber-50 animate-pop">
    <div class="flex items-start gap-3.5">
      <div id="dialogPortrait" class="w-16 h-16 sm:w-20 sm:h-20 shrink-0 rounded-2xl bg-amber-100 border-2 border-amber-400 overflow-hidden flex items-center justify-center text-3xl sm:text-4xl shadow-inner"></div>
      <div class="flex-1 min-w-0">
        <div id="dialogSpeaker" class="font-title text-base sm:text-lg text-amber-300 mb-1"></div>
        <div id="dialogText" class="font-body text-xs sm:text-sm text-amber-50/95 leading-relaxed"></div>
      </div>
    </div>
    <div class="mt-3 flex justify-end">
      <button onclick="closeDialog()" class="bg-amber-400 hover:bg-amber-300 text-night-950 font-title text-xs sm:text-sm px-4 py-1.5 rounded-xl cursor-pointer transition active:scale-95">
        확인 (Space / Enter) ▶
      </button>
    </div>
  </div>

  <!-- 단계별 역사 퍼즐 & 최종 추리 모달 -->
  <div id="puzzleModal" class="hidden no-print fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-5 bg-night-950/85 backdrop-blur-sm">
    <div class="note-modal rounded-3xl max-w-2xl w-full max-h-[90vh] flex flex-col overflow-hidden animate-pop">
      <div class="flex items-center justify-between gap-2 px-5 py-3.5 bg-amber-100/90 border-b-2 border-amber-300">
        <div class="min-w-0">
          <div id="puzzleBadge" class="font-title text-xs text-amber-800"></div>
          <h2 id="puzzleTitle" class="font-title text-lg sm:text-2xl text-night-900 truncate"></h2>
        </div>
        <button onclick="closePuzzleModal()" class="shrink-0 bg-white hover:bg-amber-200 border-2 border-amber-300 text-night-900 font-title text-sm px-3 py-1.5 rounded-xl cursor-pointer">
          닫기 ✕
        </button>
      </div>
      <div id="puzzleBody" class="p-4 sm:p-5 overflow-y-auto space-y-3.5"></div>
    </div>
  </div>

  <!-- 수사 수첩 모달 (용의자 탐문 현황 & 단서 기록) -->
  <div id="notebookModal" class="hidden no-print fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-5 bg-night-950/85 backdrop-blur-sm">
    <div class="note-modal rounded-3xl max-w-2xl w-full max-h-[90vh] flex flex-col overflow-hidden animate-pop">
      <div class="flex items-center justify-between gap-2 px-5 py-3.5 bg-night-800 text-amber-100 border-b-2 border-amber-400">
        <div>
          <div class="font-title text-xs text-amber-300">🕵️ 현장 수사 기록</div>
          <h2 class="font-title text-lg sm:text-2xl">명탐정 수사 수첩</h2>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="openResetConfirm()" class="bg-rose-600/90 hover:bg-rose-500 text-white font-title text-xs px-3 py-1.5 rounded-xl cursor-pointer">
            🔄 초기화
          </button>
          <button onclick="closeNotebook()" class="bg-amber-400 hover:bg-amber-300 text-night-950 font-title text-sm px-3.5 py-1.5 rounded-xl cursor-pointer">
            닫기 ✕
          </button>
        </div>
      </div>
      <div class="p-4 sm:p-5 overflow-y-auto space-y-5">
        <div>
          <div class="flex items-center justify-between mb-2">
            <h3 class="font-title text-base sm:text-lg text-night-900">👥 용의자 4명 탐문 파일</h3>
            <span class="text-xs text-amber-800 font-bold">카드의 [제외] 버튼으로 용의자를 좁혀보세요!</span>
          </div>
          <div id="notebookSuspects" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
        </div>
        <div>
          <h3 class="font-title text-base sm:text-lg text-night-900 mb-2">🔎 확보한 현장 단서</h3>
          <div id="notebookClues" class="space-y-2"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- 시작 화면 오버레이 (탐정 캐릭터 커스터마이징 · 1인칭 3D 전용) -->
  <div id="startOverlay" class="no-print fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-4 bg-night-950/88 backdrop-blur-sm">
    <div class="note-modal rounded-3xl max-w-2xl w-full p-5 sm:p-7 text-center animate-pop max-h-[94vh] overflow-y-auto">
      <div class="inline-block bg-night-800 text-amber-300 font-title text-xs sm:text-sm px-3.5 py-1 rounded-full mb-2">
        🌙 야간 1인칭 3D 손전등 탐색 · 한국사 추리 방탈출
      </div>
      <h1 class="font-title text-2xl sm:text-4xl text-night-900 leading-tight mb-1.5">
        방과 후 미스터리: 사라진 역사 타임캡슐
      </h1>
      <p class="font-note text-base sm:text-lg text-amber-900 mb-4 leading-snug">
        사라진 <b id="introTreasureName">황금 타임캡슐</b>을 찾아라! <b>40분 제한(오답 시 -30초)</b> 안에<br/>
        직접 손전등을 비추며 용의자 4명을 탐문하고 한국사 암호를 풀어 빛나는 타임캡슐을 열어보자!
      </p>

      <!-- 탐정 캐릭터 커스터마이징 (이름 · 복장 · 색상) -->
      <div class="bg-amber-50/90 border-2 border-amber-200 rounded-2xl p-3.5 sm:p-4 mb-4 text-left">
        <div class="font-title text-sm text-night-900 mb-2.5">🕵️ 나만의 탐정 캐릭터 꾸미기</div>
        <div class="flex flex-col sm:flex-row gap-4 items-center sm:items-start">
          <!-- 실시간 캐릭터 미리보기 -->
          <div class="shrink-0 flex flex-col items-center bg-white border-2 border-amber-300 rounded-2xl p-3 w-36 shadow-sm">
            <div id="customPreviewSvg" class="w-24 h-24 rounded-xl overflow-hidden mb-1.5"></div>
            <div id="customPreviewName" class="font-title text-sm text-night-900 truncate max-w-full">꼬마 명탐정</div>
            <div id="customPreviewTag" class="text-[11px] text-amber-800 font-bold">트렌치코트</div>
          </div>

          <!-- 이름 / 복장 / 색상 선택 UI -->
          <div class="flex-1 w-full space-y-2.5">
            <div>
              <label for="startNameInput" class="block text-xs font-title text-amber-950 mb-1">탐정 이름 (결과 임명장에 기록돼요!)</label>
              <input id="startNameInput" type="text" maxlength="12" placeholder="예: 김탐정, 역사왕" oninput="updateStartName(this.value)"
                     class="w-full rounded-xl border-2 border-amber-300 bg-white px-3 py-1.5 font-title text-sm text-night-900 focus:outline-none focus:border-amber-500" />
            </div>

            <div>
              <div class="text-xs font-title text-amber-950 mb-1">복장 선택</div>
              <div id="outfitPicker" class="grid grid-cols-2 gap-1.5"></div>
            </div>

            <div>
              <div class="text-xs font-title text-amber-950 mb-1">복장 색상</div>
              <div id="colorPicker" class="flex flex-wrap gap-2"></div>
            </div>
          </div>
        </div>
      </div>

      <div class="bg-white/75 border border-amber-200 rounded-xl px-3 py-2 mb-4 text-left text-[11px] sm:text-xs text-amber-950 flex flex-wrap gap-x-4 gap-y-1 justify-center">
        <span>🎮 <b>이동/회전:</b> ↑↓ 이동 · ←→ 또는 화면 드래그 회전</span>
        <span>🔍 <b>조사:</b> Space / Enter</span>
        <span>🔦 <b>밝기:</b> F 키</span>
        <span>📓 <b>수첩:</b> N 키</span>
      </div>

      <div class="flex flex-col gap-2.5 justify-center">
        <button onclick="startNewGame()" class="w-full bg-gradient-to-r from-indigo-600 via-night-800 to-indigo-700 hover:from-indigo-500 hover:to-indigo-600 text-amber-200 font-title text-lg sm:text-xl py-3.5 px-6 rounded-2xl shadow-lg cursor-pointer transition active:scale-95">
          🔦 야간 3D 수사 시작하기
        </button>
      </div>
      <button id="continueBtn" onclick="continueGame()" class="hidden mt-2.5 w-full bg-emerald-600 hover:bg-emerald-500 text-white font-title text-base py-2.5 px-6 rounded-2xl shadow cursor-pointer transition active:scale-95">
        ▶ 저장된 수사 이어서 탐험하기
      </button>
    </div>
  </div>
  <!-- 빛나는 타임캡슐 개봉 모달 (정답 후 빛나는 캡슐을 열 때 표시) -->
  <div id="capsuleOpenModal" class="hidden no-print fixed inset-0 z-50 flex items-center justify-center p-4 bg-night-950/92 backdrop-blur-md">
    <div class="note-modal rounded-3xl max-w-lg w-full p-6 sm:p-8 text-center border-4 border-amber-400 animate-pop relative overflow-hidden">
      <div class="inline-block bg-amber-100 text-amber-800 font-title text-xs sm:text-sm px-3.5 py-1 rounded-full mb-3">
        ✨ 범인 검거 완료! 타임캡슐 봉인 해제!
      </div>
      <h2 class="font-title text-2xl sm:text-3xl text-night-900 mb-2">
        황금 타임캡슐이 찬란하게 빛나고 있어요!
      </h2>
      <p class="font-note text-base sm:text-lg text-amber-900 mb-4">
        모든 역사 암호와 범인의 정체를 밝혀냈어요.<br/>
        빛나는 타임캡슐을 눌러 최종 수사 결과를 확인해 볼까요?
      </p>

      <!-- 빛나는 SVG 타임캡슐 + 회전 광선 -->
      <div id="capsuleAnimWrap" class="relative w-52 h-52 mx-auto my-3 flex items-center justify-center">
        <svg viewBox="0 0 200 200" class="absolute inset-0 w-full h-full ray-spin opacity-75">
          <g fill="#fbbf24" opacity="0.35">
            <polygon points="100,100 90,0 110,0"/>
            <polygon points="100,100 90,200 110,200"/>
            <polygon points="100,100 0,90 0,110"/>
            <polygon points="100,100 200,90 200,110"/>
            <polygon points="100,100 22,10 38,26"/>
            <polygon points="100,100 178,190 162,174"/>
            <polygon points="100,100 190,22 174,38"/>
            <polygon points="100,100 10,178 26,162"/>
          </g>
        </svg>
        <div class="absolute w-36 h-36 rounded-full bg-amber-300/45 blur-xl animate-pulse"></div>
        <svg viewBox="0 0 140 140" class="relative w-36 h-36 capsule-float drop-shadow-[0_0_24px_rgba(251,191,36,0.95)]">
          <defs>
            <linearGradient id="capGold" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#fef08a"/>
              <stop offset="45%" stop-color="#fbbf24"/>
              <stop offset="100%" stop-color="#b45309"/>
            </linearGradient>
          </defs>
          <rect x="28" y="34" width="84" height="72" rx="34" fill="url(#capGold)" stroke="#78350f" stroke-width="4"/>
          <rect x="24" y="64" width="92" height="14" rx="5" fill="#fef9c3" stroke="#92400e" stroke-width="3"/>
          <circle cx="70" cy="71" r="11" fill="#f59e0b" stroke="#78350f" stroke-width="3"/>
          <circle cx="70" cy="71" r="4.5" fill="#fffbeb"/>
          <path d="M44 46 Q56 40 68 44" stroke="#ffffff" stroke-width="4" stroke-linecap="round" fill="none" opacity="0.8"/>
          <text x="20" y="32" font-size="18">✨</text>
          <text x="104" y="36" font-size="16">⭐</text>
          <text x="108" y="114" font-size="18">✨</text>
        </svg>
      </div>

      <button id="openCapsuleBtn" onclick="triggerCapsuleOpen()" class="w-full bg-gradient-to-r from-amber-400 via-yellow-300 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-night-950 font-title text-xl py-4 px-6 rounded-2xl shadow-xl border-2 border-amber-200 cursor-pointer transition active:scale-95">
        ✨ 빛나는 타임캡슐 열기! 🔓
      </button>
    </div>
  </div>

  <!-- 엔딩: 명탐정 임명장 및 최종 결과 모달 -->
  <div id="endingModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-5 bg-night-950/90 backdrop-blur-sm">
    <div id="endingCard" class="note-modal rounded-3xl max-w-xl w-full max-h-[92vh] overflow-y-auto p-6 sm:p-7 text-center border-4 border-amber-400 animate-pop">
      <div class="inline-block bg-amber-100 border border-amber-300 text-amber-900 font-title text-xs sm:text-sm px-3.5 py-1 rounded-full mb-2">
        🏆 황금 타임캡슐 개봉 완료 · 공식 수사 결과
      </div>
      <h2 class="font-title text-3xl sm:text-4xl text-night-900 mb-1">명탐정 임명장</h2>
      <p class="font-note text-base sm:text-lg text-amber-900 mb-4">
        어둠 속 학교의 비밀을 파헤치고 한국사 암호를 완벽히 해독했습니다!
      </p>

      <!-- 커스텀 탐정 캐릭터 & 이름 카드 -->
      <div class="bg-gradient-to-r from-amber-50 via-yellow-50 to-amber-50 border-2 border-amber-300 rounded-2xl p-4 mb-4 flex flex-col sm:flex-row items-center gap-4 text-left">
        <div id="endingAvatarWrap" class="w-24 h-24 shrink-0 rounded-2xl overflow-hidden border-2 border-amber-400 shadow-md bg-white"></div>
        <div class="flex-1 text-center sm:text-left">
          <div class="text-xs font-title text-amber-700 mb-0.5">임명 대상 명탐정</div>
          <div id="endingNameDisplay" class="font-title text-2xl sm:text-3xl text-night-900 leading-tight mb-1">꼬마 명탐정</div>
          <div id="endingOutfitMeta" class="inline-block text-xs font-bold bg-amber-200/80 text-amber-950 px-2.5 py-0.5 rounded-full mb-2"></div>
          <div class="no-print">
            <input id="endingNameInput" type="text" maxlength="12" placeholder="이름 수정하기" oninput="updateEndingName(this.value)"
                   class="w-full sm:w-44 rounded-lg border border-amber-300 bg-white px-2.5 py-1 text-xs font-title text-night-900" />
          </div>
        </div>
      </div>

      <!-- 핵심 결과 지표 하이라이트 (걸린 시간 · 틀린 횟수) -->
      <div id="endingHighlights" class="grid grid-cols-3 gap-2 mb-4"></div>

      <!-- 상세 수사 결과 -->
      <div id="endingStats" class="bg-white border-2 border-amber-200 rounded-2xl p-4 mb-5 text-left text-xs sm:text-sm space-y-1.5"></div>

      <div class="no-print flex flex-col sm:flex-row gap-2.5">
        <button onclick="window.print()" class="flex-1 bg-night-800 hover:bg-night-700 text-amber-200 font-title py-3 px-4 rounded-2xl shadow cursor-pointer">
          🖨️ 임명장 인쇄 / PDF 저장
        </button>
        <button onclick="openResetConfirm()" class="flex-1 bg-amber-400 hover:bg-amber-300 text-night-950 font-title py-3 px-4 rounded-2xl shadow cursor-pointer">
          🔄 새로운 탐정으로 다시 도전
        </button>
      </div>
    </div>
  </div>

  <!-- 시간 초과 모달 -->
  <div id="timeOverModal" class="hidden no-print fixed inset-0 z-50 flex items-center justify-center p-4 bg-night-950/90 backdrop-blur-sm">
    <div class="note-modal rounded-3xl max-w-md w-full p-6 sm:p-7 text-center border-4 border-rose-400 animate-pop">
      <div class="text-5xl mb-2">⏰</div>
      <div class="inline-block bg-rose-100 text-rose-700 font-title text-xs px-3.5 py-1 rounded-full mb-2">
        40분 제한 시간 종료
      </div>
      <h2 class="font-title text-3xl text-night-900 mb-2">시간이 초과되었어요!</h2>
      <p class="font-note text-lg text-slate-700 mb-4 leading-relaxed">
        학교 경비 시간이 되어 야간 수사가 종료되었어요.<br/>
        지금까지 모은 단서를 되짚어 보고 다시 도전해 볼까요?
      </p>
      <div id="timeOverStats" class="bg-amber-50 border-2 border-amber-200 rounded-2xl p-3.5 mb-5 text-left text-sm space-y-1"></div>
      <div class="flex flex-col sm:flex-row gap-2.5">
        <button onclick="extendTime(300)" class="flex-1 bg-night-800 hover:bg-night-700 text-amber-200 font-title py-3 px-4 rounded-2xl cursor-pointer">
          ⏱️ +5분 연장하기
        </button>
        <button onclick="confirmFullReset()" class="flex-1 bg-amber-400 hover:bg-amber-300 text-night-950 font-title py-3 px-4 rounded-2xl cursor-pointer">
          🔄 처음부터 다시 도전
        </button>
      </div>
    </div>
  </div>

  <!-- 초기화 확인 모달 (confirm 대체) -->
  <div id="resetConfirmModal" class="hidden no-print fixed inset-0 z-50 flex items-center justify-center p-4 bg-night-950/84 backdrop-blur-sm">
    <div class="note-modal rounded-3xl max-w-sm w-full p-6 text-center animate-pop">
      <div class="text-4xl mb-2">🔄</div>
      <h3 class="font-title text-2xl text-ink mb-2">처음부터 다시 할까요?</h3>
      <p class="text-sm text-slate-600 mb-5">모은 단서, 용의자 탐문 기록, 퍼즐 진행이 모두 초기화돼요.</p>
      <div class="flex gap-3">
        <button onclick="closeResetConfirm()" class="flex-1 bg-slate-200 hover:bg-slate-300 font-title py-2.5 rounded-xl cursor-pointer">취소</button>
        <button onclick="confirmFullReset()" class="flex-1 bg-rose-500 hover:bg-rose-400 text-white font-title py-2.5 rounded-xl cursor-pointer">초기화</button>
      </div>
    </div>
  </div>

  <!-- 토스트 알림 (alert 대체) -->
  <div id="toastBox" class="hidden no-print fixed top-20 left-1/2 -translate-x-1/2 z-[60] rounded-2xl px-5 py-2.5 shadow-2xl font-title text-sm sm:text-base text-center max-w-[90vw] animate-pop"></div>

  <script>
    /* =========================================================================
     * 1. 교사용 커스터마이징 설정 (GAME_CONFIG)
     * - 보물 이름, 숨긴 장소, 용의자 4명의 이름/특징을 여기서 한 번에 수정 가능!
     * ========================================================================= */
    const GAME_CONFIG = {
      treasureName: "황금 타임캡슐",
      hiddenLocation: "도서관",
      storageKey: "rpg_history_escape_v3",
      timeLimitSeconds: 40 * 60,       // 전체 제한 시간(초): 기본 40분 (2400초)
      wrongTimeDeductionSeconds: 30,   // 오답 시 차감 시간(초): 기본 30초
      suspects: [
        {
          id: "seongbin",
          name: "정성빈",
          gender: "남자",
          hasGlasses: true,
          bagColorName: "파란색",
          bagHex: "#2563eb",
          hairHex: "#1f1a17",
          hairStyle: "spiky",
          shirtHex: "#3b82f6",
          accentHex: "#1e3a8a",
          outfitType: "sporty",
          statement: "종 치자마자 운동장에서 축구했어요.",
          isCulprit: false,
          extraLine: "어두운 복도에서 뭐 하냐고? 아까 축구 끝나고 물 마시러 잠깐 들어온 거야! 내 파란색 가방에 축구공도 들어 있어."
        },
        {
          id: "hanna",
          name: "장한나",
          gender: "여자",
          hasGlasses: true,
          bagColorName: "검은색",
          bagHex: "#1f2937",
          hairHex: "#4a2511",
          hairStyle: "long",
          shirtHex: "#fb7185",
          accentHex: "#be123c",
          outfitType: "skirt",
          statement: "음악실에서 리코더 연습을 했어요.",
          isCulprit: false,
          extraLine: "역사 전시실에 팔만대장경 모형 보러 잠깐 들렀는데, 타임캡슐이 사라졌다니 정말 깜짝 놀랐어!"
        },
        {
          id: "jaehoon",
          name: "주재훈",
          gender: "남자",
          hasGlasses: false,
          bagColorName: "검은색",
          bagHex: "#1f2937",
          hairHex: "#18181b",
          hairStyle: "parted",
          shirtHex: "#10b981",
          accentHex: "#065f46",
          outfitType: "hoodie",
          statement: "교실 정리만 하고 바로 집에 갔어요.",
          isCulprit: true,
          extraLine: "어, 깜짝이야! 손전등 눈부셔... 난 교실 정리만 하고 가방 챙겨서 바로 집에 가려던 참이었어. 도서관은 안 갔어!"
        },
        {
          id: "taehyun",
          name: "진태현",
          gender: "남자",
          hasGlasses: true,
          bagColorName: "검은색",
          bagHex: "#1f2937",
          hairHex: "#2c221e",
          hairStyle: "dandy",
          shirtHex: "#d97706",
          accentHex: "#78350f",
          outfitType: "vest",
          statement: "도서관에서 책 읽다가 방금 왔어요.",
          isCulprit: false,
          extraLine: "김진서 선생님 바로 앞자리에서 6.25 전쟁 역사책을 계속 읽고 있었어. 선생님께 여쭤봐도 돼!"
        }
      ],
      locations: [
        { id: "운동장", name: "운동장", icon: "⚽" },
        { id: "음악실", name: "음악실", icon: "🎵" },
        { id: "도서관", name: "도서관", icon: "📚" },
        { id: "교실", name: "5학년 교실", icon: "🏫" }
      ]
    };

    function getCulprit() {
      return GAME_CONFIG.suspects.find(s => s.isCulprit) || GAME_CONFIG.suspects[2];
    }

    function josa(word, withBatchim, withoutBatchim) {
      if (!word) return withBatchim;
      const code = word.charCodeAt(word.length - 1);
      if (code < 0xAC00 || code > 0xD7A3) return withBatchim;
      return ((code - 0xAC00) % 28 !== 0) ? withBatchim : withoutBatchim;
    }

    /* =========================================================================
     * 1-B. 탐정 캐릭터 커스터마이징 옵션 (복장 4종 × 색상 6종)
     * ========================================================================= */
    const DETECTIVE_OUTFITS = [
      { id: "trench", name: "트렌치코트", hat: "헌팅캡", desc: "정통 명탐정 스타일" },
      { id: "cape",   name: "탐정 망토",   hat: "베레모", desc: "비밀 동아리 스타일" },
      { id: "hoodie", name: "후드 점퍼",   hat: "야구모자", desc: "활동적인 탐험 스타일" },
      { id: "blazer", name: "학교 블레이저", hat: "리본/타이", desc: "모범생 탐정 스타일" }
    ];

    const DETECTIVE_COLORS = [
      { id: "amber",   name: "클래식 브라운", main: "#d97706", dark: "#78350f", light: "#fef3c7" },
      { id: "navy",    name: "미드나잇 네이비", main: "#2563eb", dark: "#1e3a8a", light: "#dbeafe" },
      { id: "emerald", name: "포레스트 그린", main: "#059669", dark: "#064e3b", light: "#d1fae5" },
      { id: "crimson", name: "버건디 레드",   main: "#dc2626", dark: "#7f1d1d", light: "#fee2e2" },
      { id: "purple",  name: "로열 퍼플",     main: "#7c3aed", dark: "#4c1d95", light: "#ede9fe" },
      { id: "pink",    name: "코랄 핑크",     main: "#db2777", dark: "#831843", light: "#fce7f3" }
    ];

    function getOutfitObj(id) {
      return DETECTIVE_OUTFITS.find(o => o.id === id) || DETECTIVE_OUTFITS[0];
    }
    function getColorObj(id) {
      return DETECTIVE_COLORS.find(c => c.id === id) || DETECTIVE_COLORS[0];
    }
    function getDetectiveDisplayName() {
      return (state.playerName || "").trim() || "꼬마 명탐정";
    }

    /* =========================================================================
     * 2. 단서 데이터 (GAME_CONFIG와 동적 연동 · 성별 → 가방색 → 안경 유무 순서)
     * ========================================================================= */
    function getClueData(num) {
      const culprit = getCulprit();
      const alibiPeer = GAME_CONFIG.suspects[3];
      const map = {
        1: {
          title: "단서 ① · 교실 CCTV 조각 (성별)",
          icon: "📹",
          text: `흐릿한 CCTV 속 범인은 <b>${culprit.gender}</b> 학생이었다.`
        },
        2: {
          title: "단서 ② · 진열장 현장 증거물 (가방색)",
          icon: "🧵",
          text: `자물쇠 틈에 <b>${culprit.bagColorName} 가방</b>에서 떨어진 실오라기가 걸려 있었다.`
        },
        3: {
          title: "단서 ③ · 범인의 암호 메모 (숨긴 장소)",
          icon: "📝",
          text: `${GAME_CONFIG.treasureName}은 아무도 모르게 학교 <b>'${GAME_CONFIG.hiddenLocation}'</b> 구석 책장 뒤에 숨겨두었다.`
        },
        4: {
          title: "단서 ④ · 복도 CCTV 확대 기록 (안경 유무)",
          icon: "🕰️",
          text: `${alibiPeer.name}${josa(alibiPeer.name, '이', '가')} ${GAME_CONFIG.hiddenLocation}에 들어간 직후, <b>${culprit.hasGlasses ? "안경을 쓰고" : "안경을 쓰지 않고"} ${culprit.bagColorName} 가방을 멘 ${culprit.gender} 학생</b>이 큰 상자를 들고 ${GAME_CONFIG.hiddenLocation}으로 향했다!`
        },
        5: {
          title: "단서 ⑤ · 김진서 선생님의 결정적 증언",
          icon: "🗣️",
          text: `"${alibiPeer.name}${josa(alibiPeer.name, '이는', '는')} 내내 내 앞자리에서 책만 읽고 있었어. 그런데 집에 갔다던 <b>${culprit.name}</b>${josa(culprit.name, '이', '가')} 큰 상자를 들고 들어왔다가 빈손으로 나갔어!"`
        }
      };
      return map[num];
    }

    /* =========================================================================
     * 3. 게임 상태 & localStorage 저장
     * ========================================================================= */
    const defaultState = () => ({
      started: false,
      culpritCaught: false, // 범인 검거 완료 -> 타임캡슐이 찬란하게 빛남!
      capsuleOpened: false, // 빛나는 타임캡슐을 열어 최종 결과 확인 완료
      ended: false,
      timeOver: false,
      flashlightLevel: "normal", // "low" | "normal" | "high"
      playerName: "",
      detectiveOutfit: "trench",
      detectiveColor: "amber",
      px: 9.5 * 48,
      py: 7.5 * 48,
      fpYaw: Math.PI / 2,
      fpPitch: 0,
      elapsedSeconds: 0,
      remainingSeconds: GAME_CONFIG.timeLimitSeconds,
      hintCount: 0,
      wrongCount: 0,
      totalDeductedSeconds: 0,
      soundOn: true,
      clues: [],
      metSuspects: [], // 직접 손전등으로 찾아 대화한 용의자 ID 목록
      hasNewClue: false,
      eliminated: [],
      openHints: {},
      solved: {
        s1: false,
        s2: false,
        s3: false,
        s4a: false,
        s4b: false,
        s4c: false,
        s5: false,
        librarianTalked: false
      }
    });

    let state = loadState();
    function loadState() {
      try {
        const raw = localStorage.getItem(GAME_CONFIG.storageKey);
        if (!raw) return defaultState();
        const p = JSON.parse(raw);
        const b = defaultState();
        const remaining = typeof p.remainingSeconds === 'number'
          ? Math.max(0, p.remainingSeconds)
          : Math.max(0, GAME_CONFIG.timeLimitSeconds - (p.elapsedSeconds || 0));
        return {
          ...b,
          ...p,
          remainingSeconds: remaining,
          timeOver: remaining <= 0 && !p.ended && !p.culpritCaught,
          metSuspects: Array.isArray(p.metSuspects) ? p.metSuspects : [],
          solved: { ...b.solved, ...(p.solved || {}) },
          openHints: { ...(p.openHints || {}) }
        };
      } catch (e) { return defaultState(); }
    }
    function saveState() {
      try { localStorage.setItem(GAME_CONFIG.storageKey, JSON.stringify(state)); } catch (e) {}
    }

    /* =========================================================================
     * 4. Web Audio API 효과음
     * ========================================================================= */
    let audioCtx = null;
    function getAudioCtx() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (AC) audioCtx = new AC();
      }
      if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
      return audioCtx;
    }
    function playTone(freq, dur = 0.1, type = 'sine', vol = 0.07, delay = 0) {
      if (!state.soundOn) return;
      try {
        const ctx = getAudioCtx();
        if (!ctx) return;
        const osc = ctx.createOscillator();
        const g = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, ctx.currentTime + delay);
        g.gain.setValueAtTime(vol, ctx.currentTime + delay);
        g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + delay + dur);
        osc.connect(g); g.connect(ctx.destination);
        osc.start(ctx.currentTime + delay);
        osc.stop(ctx.currentTime + delay + dur);
      } catch (e) {}
    }
    const sfx = {
      talk: () => playTone(460, 0.06, 'triangle', 0.05),
      click: () => playTone(560, 0.05, 'sine', 0.05),
      discover: () => { playTone(440, 0.08, 'triangle', 0.08, 0); playTone(660, 0.12, 'triangle', 0.08, 0.07); playTone(880, 0.18, 'sine', 0.09, 0.15); },
      correct: () => { playTone(587.33, 0.08, 'sine', 0.08, 0); playTone(880, 0.16, 'sine', 0.08, 0.07); },
      wrong: () => { playTone(230, 0.12, 'sawtooth', 0.05, 0); playTone(185, 0.18, 'sawtooth', 0.05, 0.1); },
      clue: () => { playTone(523, 0.1, 'sine', 0.08, 0); playTone(659, 0.1, 'sine', 0.08, 0.08); playTone(784, 0.22, 'sine', 0.09, 0.16); },
      unlock: () => { [440, 554, 659, 880].forEach((f, i) => playTone(f, i === 3 ? 0.28 : 0.1, 'triangle', 0.09, i * 0.08)); },
      fanfare: () => { [523, 659, 784, 1046, 784, 1046].forEach((f, i) => playTone(f, i === 5 ? 0.5 : 0.13, 'triangle', 0.1, i * 0.11)); }
    };
    function toggleSound() {
      state.soundOn = !state.soundOn;
      saveState();
      updateHud();
      if (state.soundOn) sfx.click();
    }

    /* =========================================================================
     * 5. 고퀄리티 학교 맵 설계 (44 x 30 타일, TILE = 48px)
     *  - 5학년 교실 (좌상단), 역사 전시실 (우상단), 중앙 복도, 비밀 문서고 (좌하단), 학교 도서관 (우하단)
     * ========================================================================= */
    const TILE = 48;
    const MAP_W = 44;
    const MAP_H = 30;
    // 1: 교실 원목바닥, 2: 복도 타일, 3: 전시실 대리석, 4: 문서고 석재, 5: 도서관 원목, 8: 밤하늘 창문, 9: 벽
    const tileMap = Array.from({ length: MAP_H }, () => Array(MAP_W).fill(9));

    function buildMap() {
      for (let y = 2; y <= 11; y++) for (let x = 2; x <= 19; x++) tileMap[y][x] = 1;
      for (let y = 2; y <= 11; y++) for (let x = 24; x <= 41; x++) tileMap[y][x] = 3;
      for (let y = 13; y <= 16; y++) for (let x = 2; x <= 41; x++) tileMap[y][x] = 2;
      for (let y = 18; y <= 27; y++) for (let x = 2; x <= 19; x++) tileMap[y][x] = 4;
      for (let y = 18; y <= 27; y++) for (let x = 24; x <= 41; x++) tileMap[y][x] = 5;

      // 출입문 개방
      [9, 10, 11].forEach(x => { tileMap[12][x] = 2; tileMap[17][x] = 2; });
      [32, 33, 34].forEach(x => { tileMap[12][x] = 2; tileMap[17][x] = 2; });

      // 밤하늘 창문 벽
      for (let x = 4; x <= 17; x += 4) { tileMap[1][x] = 8; tileMap[1][x + 1] = 8; }
      for (let x = 26; x <= 39; x += 4) { tileMap[1][x] = 8; tileMap[1][x + 1] = 8; }
      tileMap[14][1] = 8; tileMap[15][1] = 8;
      tileMap[14][42] = 8; tileMap[15][42] = 8;
    }
    buildMap();

    // 카펫/러그 장식 영역 (바닥 위 장식)
    const RUGS = [
      { x: 26, y: 3, w: 14, h: 7, fill: "#7f1d1d", border: "#f59e0b" }, // 전시실 레드 카펫
      { x: 25, y: 22, w: 15, h: 5, fill: "#1e3a5f", border: "#93c5fd" }, // 도서관 열람실 러그
      { x: 7, y: 19, w: 8, h: 6, fill: "#334155", border: "#94a3b8" }   // 문서고 러그
    ];

    // 오브젝트 및 보조 역사 사료(탐험 요소)
    const OBJECTS = [
      // === 5학년 교실 ===
      { id: "chalkboard", x: 7, y: 2, w: 6, h: 1, type: "chalkboard", label: "교실 칠판 (한국사 요약)", solid: true,
        onInteract: () => showDialog("교실 칠판", "📝", "분필로 적힌 수업 판서가 남아 있다:<br/>• <b>고조선</b>: 단군왕검, 홍익인간, 8조법(생명·노동력·사유재산 중시)<br/>• <b>발해</b>: 고구려 계승, 대조영 건국, 전성기 때 <b>'해동성국'</b>이라 불림!") },
      { id: "teacher_desk", x: 9, y: 4, w: 2, h: 1, type: "desk", label: "교탁 (학습지)", solid: true,
        onInteract: () => showDialog("교탁 위 역사 학습지", "📄", "선생님의 학습지 메모가 놓여 있다:<br/>'구석기(주먹도끼) → 신석기(빗살무늬 토기) → 청동기(비파형 동검·고인돌) → 철기(철제 농기구·연맹 왕국) 순서를 헷갈리지 말자!'") },
      { id: "broken_case", x: 16, y: 3, w: 2, h: 1, type: "broken_case", label: "깨진 타임캡슐 진열장", solid: true,
        onInteract: () => showDialog("빈 진열장", "💎", `유리문이 열려 있고 <b>${GAME_CONFIG.treasureName}</b>이 사라졌다! 바닥의 도전장: "어둠 속에서 용의자 4명을 직접 찾아보고, 교실 사물함부터 역사 암호를 풀어라!"`) },
      { id: "locker_s1", x: 3, y: 2, w: 2, h: 1, type: "locker", label: "1단계 잠긴 사물함", solid: true, stageKey: "s1",
        onInteract: () => openPuzzle("s1") },
      { id: "plant1", x: 2, y: 10, w: 1, h: 1, type: "plant", solid: true },
      { id: "plant2", x: 19, y: 2, w: 1, h: 1, type: "plant", solid: true },
      { id: "d1", x: 4, y: 6, w: 2, h: 1, type: "sdesk", solid: true },
      { id: "d2", x: 4, y: 9, w: 2, h: 1, type: "sdesk", solid: true },
      { id: "d3", x: 13, y: 6, w: 2, h: 1, type: "sdesk", solid: true },
      { id: "d4", x: 13, y: 9, w: 2, h: 1, type: "sdesk", solid: true },

      // === 중앙 복도 ===
      { id: "hall_board", x: 19, y: 13, w: 4, h: 1, type: "noticeboard", label: "복도 한국사 연표 게시판", solid: true,
        onInteract: () => showDialog("복도 한국사 게시판", "🗺️", "게시판에 외침 대비 정리표가 붙어 있다:<br/>• <b>고려 외침</b>: 거란(서희·양규·강감찬) / 여진(윤관·별무반·동북 9성) / 몽골(강화도 천도·김윤후·삼별초)<br/>• <b>고려 왕 업적</b>: 태조 왕건(후삼국 통일·훈요 10조), 광종(노비안검법·과거제 최초 실시)") },
      { id: "plant3", x: 15, y: 13, w: 1, h: 1, type: "plant", solid: true },
      { id: "plant4", x: 27, y: 13, w: 1, h: 1, type: "plant", solid: true },

      // === 역사 전시실 ===
      { id: "goryeo_pedestal", x: 27, y: 4, w: 2, h: 2, type: "pedestal", label: "2단계 고려 유물 전시대", solid: true, stageKey: "s2",
        onInteract: () => openPuzzle("s2") },
      { id: "joseon_screen", x: 36, y: 4, w: 3, h: 2, type: "screen", label: "3단계 조선 비밀 서가", solid: true, stageKey: "s3",
        onInteract: () => openPuzzle("s3") },
      { id: "museum_sign", x: 31, y: 2, w: 3, h: 1, type: "plaque", label: "조선 실학자 전시 안내판", solid: true,
        onInteract: () => showDialog("전시실 안내판", "🏺", "조선 후기 실학자들의 대표 저서가 소개되어 있다:<br/>• <b>정약용</b>: 거중기 설계, 《목민심서》<br/>• <b>박지원</b>: 《열하일기》, 수레와 선박 이용 강조<br/>• <b>박제가</b>: 《북학의》, 상공업과 적당한 소비 권장") },
      { id: "display_vase", x: 25, y: 9, w: 1, h: 1, type: "vase_case", label: "고려청자 진열장", solid: true,
        onInteract: () => showDialog("고려청자 진열장", "🫖", "은은한 비취색의 상감 청자가 놓여 있다. 아래에 '강동 6주, 동북 9성, 팔만대장경, 삼별초'라고 적힌 낡은 태그가 보인다.") },

      // === 비밀 문서고 (4단계 파일함 3개) ===
      { id: "file_4a", x: 4, y: 20, w: 2, h: 2, type: "cabinet", label: "파일함 4-A (개항기·을미·아관)", solid: true, stageKey: "s4a",
        onInteract: () => openPuzzle("s4a") },
      { id: "file_4b", x: 10, y: 20, w: 2, h: 2, type: "cabinet", label: "파일함 4-B (일제 통치·3.1·임시정부)", solid: true, stageKey: "s4b",
        onInteract: () => openPuzzle("s4b") },
      { id: "file_4c", x: 16, y: 20, w: 2, h: 2, type: "cabinet", label: "파일함 4-C (독립운동·저항 시인)", solid: true, stageKey: "s4c",
        onInteract: () => openPuzzle("s4c") },
      { id: "archive_table", x: 8, y: 25, w: 5, h: 1, type: "desk", label: "문서고 사료 분석대", solid: true,
        onInteract: () => showDialog("문서고 사료 메모", "🗂️", "근현대사 조사 메모가 놓여 있다:<br/>• <b>개항 전후</b>: 프랑스(병인) → 미국(신미) → 일본(강화도 조약) → 일본(을미사변) → 러시아(아관파천)<br/>• <b>독립운동</b>: 김구의 <b>한인애국단</b> 소속으로 도쿄에서 <b>이봉창</b> 의사, 상하이 훙커우 공원에서 <b>윤봉길</b> 의사가 의거를 일으켰고, 김원봉의 <b>의열단</b>은 일제 기관을 공격했으며 <b>신채호</b>는 민족의 역사를 연구했다!") },

      // === 학교 도서관 ===
      { id: "peace_shelf", x: 26, y: 20, w: 3, h: 1, type: "bookshelf", label: "5단계 광복·6.25 평화 서가", solid: true, stageKey: "s5",
        onInteract: () => openPuzzle("s5") },
      { id: "lib_shelf2", x: 34, y: 20, w: 4, h: 1, type: "bookshelf", label: "현대사 참고 서가", solid: true,
        onInteract: () => showDialog("현대사 참고 서가", "📖", "6.25 전쟁 연표 책갈피가 꽂혀 있다:<br/>광복 후 대한민국 정부 수립 → 북한군 남침 → 낙동강 방어선에서 버팀 → 인천 상륙 작전으로 서울 수복 → 정전 협정(전쟁을 잠시 멈춘 휴전)!") },
      { id: "lib_desk", x: 29, y: 24, w: 3, h: 1, type: "desk", label: "김진서 선생님 데스크", solid: true },
      { id: "lib_table", x: 35, y: 24, w: 2, h: 1, type: "sdesk", solid: true },
      { id: "hidden_capsule", x: 39, y: 26, w: 2, h: 1, type: "capsule_box", label: "숨겨진 타임캡슐 상자", solid: true, stageKey: "final",
        onInteract: () => handleCapsuleBox() }
    ];

    // NPC 5명 (용의자 4명을 학교 구석구석 배치해 손전등으로 직접 찾아야 함!)
    const NPCS = [
      { id: "seongbin", suspectIdx: 0, x: 4.5 * TILE, y: 15 * TILE, label: () => GAME_CONFIG.suspects[0].name }, // 복도 서쪽 창가
      { id: "jaehoon", suspectIdx: 2, x: 18 * TILE, y: 9.5 * TILE, label: () => GAME_CONFIG.suspects[2].name },  // 5학년 교실 뒤편 구석
      { id: "hanna", suspectIdx: 1, x: 39.5 * TILE, y: 9.5 * TILE, label: () => GAME_CONFIG.suspects[1].name },  // 역사 전시실 오른쪽 구석
      { id: "taehyun", suspectIdx: 3, x: 26 * TILE, y: 25.5 * TILE, label: () => GAME_CONFIG.suspects[3].name }, // 도서관 안쪽 열람 구석
      { id: "librarian", isLibrarian: true, x: 30.5 * TILE, y: 23 * TILE, label: () => "김진서 선생님" }
    ];

    /* =========================================================================
     * 6. 다음 목표 추적
     * ========================================================================= */
    function getNextGoal() {
      const s = state.solved;
      if (state.culpritCaught && !state.capsuleOpened) {
        return { objId: "hidden_capsule", text: `✨ 범인 검거 완료! 찬란하게 빛나는 [${GAME_CONFIG.treasureName}]에 다가가 열어보자!` };
      }
      if (!s.s1) return { objId: "locker_s1", text: "5학년 교실의 [1단계 잠긴 사물함]을 조사하고, 손전등으로 용의자도 찾아보자!" };
      if (!s.s2) return { objId: "goryeo_pedestal", text: "복도를 지나 [역사 전시실]의 [고려 유물 전시대]를 조사하자!" };
      if (!s.s3) return { objId: "joseon_screen", text: "[역사 전시실]의 [조선 비밀 서가]를 조사해 3단계 암호를 풀자!" };
      if (!s.s4a) return { objId: "file_4a", text: "[비밀 문서고]로 이동해 [파일함 4-A]를 열어보자!" };
      if (!s.s4b) return { objId: "file_4b", text: "[비밀 문서고]의 [파일함 4-B]를 열어 일제 통치 기록을 확인하자!" };
      if (!s.s4c) return { objId: "file_4c", text: "[비밀 문서고]의 [파일함 4-C]를 열어 독립운동가 파일을 복구하자!" };
      if (!s.s5) return { objId: "peace_shelf", text: "[학교 도서관]의 [광복·6.25 평화 서가]를 조사해 5단계 암호를 풀자!" };
      if (!s.librarianTalked) return { npcId: "librarian", text: "도서관 [김진서 선생님]에게 말을 걸어 결정적인 증언을 듣자!" };
      if (state.metSuspects.length < GAME_CONFIG.suspects.length) {
        return { objId: null, text: `아직 만나지 못한 용의자가 있어! (${state.metSuspects.length}/4) 어두운 교실·복도·전시실·도서관을 탐색해 모두 찾자!` };
      }
      return { objId: "hidden_capsule", text: "도서관 구석 책장 뒤 [숨겨진 타임캡슐 상자]를 조사해 진짜 범인을 검거하자!" };
    }

    function getGoalWorldPos() {
      const g = getNextGoal();
      if (g.objId) {
        const o = OBJECTS.find(x => x.id === g.objId);
        if (o) return { x: (o.x + o.w / 2) * TILE, y: (o.y + o.h / 2) * TILE };
      }
      if (g.npcId) {
        const n = NPCS.find(x => x.id === g.npcId);
        if (n) return { x: n.x, y: n.y };
      }
      return null;
    }

    /* =========================================================================
     * 7. 입력 처리 (키보드 + 가상 D-Pad)
     * ========================================================================= */
    const keys = { up: false, down: false, left: false, right: false };

    function isModalOpen() {
      return !document.getElementById('startOverlay').classList.contains('hidden') ||
             !document.getElementById('puzzleModal').classList.contains('hidden') ||
             !document.getElementById('notebookModal').classList.contains('hidden') ||
             !document.getElementById('capsuleOpenModal').classList.contains('hidden') ||
             !document.getElementById('endingModal').classList.contains('hidden') ||
             !document.getElementById('timeOverModal').classList.contains('hidden') ||
             !document.getElementById('resetConfirmModal').classList.contains('hidden');
    }
    function isCountdownPaused() {
      return !document.getElementById('startOverlay').classList.contains('hidden') ||
             !document.getElementById('capsuleOpenModal').classList.contains('hidden') ||
             !document.getElementById('endingModal').classList.contains('hidden') ||
             !document.getElementById('timeOverModal').classList.contains('hidden') ||
             !document.getElementById('resetConfirmModal').classList.contains('hidden');
    }
    function isDialogOpen() {
      return !document.getElementById('dialogBox').classList.contains('hidden');
    }

    window.addEventListener('keydown', (e) => {
      if (isModalOpen()) return;
      if (isDialogOpen()) {
        if (e.code === 'Space' || e.code === 'Enter' || e.code === 'Escape') {
          e.preventDefault();
          closeDialog();
        }
        return;
      }
      if (e.code === 'ArrowUp' || e.code === 'KeyW') { keys.up = true; e.preventDefault(); }
      if (e.code === 'ArrowDown' || e.code === 'KeyS') { keys.down = true; e.preventDefault(); }
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') { keys.left = true; e.preventDefault(); }
      if (e.code === 'ArrowRight' || e.code === 'KeyD') { keys.right = true; e.preventDefault(); }
      if (e.code === 'Space' || e.code === 'Enter') { e.preventDefault(); handleInteract(); }
      if (e.code === 'KeyN') { e.preventDefault(); openNotebook(); }
      if (e.code === 'KeyF') { e.preventDefault(); cycleFlashlightBrightness(); }
    });

    window.addEventListener('keyup', (e) => {
      if (e.code === 'ArrowUp' || e.code === 'KeyW') keys.up = false;
      if (e.code === 'ArrowDown' || e.code === 'KeyS') keys.down = false;
      if (e.code === 'ArrowLeft' || e.code === 'KeyA') keys.left = false;
      if (e.code === 'ArrowRight' || e.code === 'KeyD') keys.right = false;
    });

    function clearKeys() { keys.up = keys.down = keys.left = keys.right = false; }

    document.querySelectorAll('.dpad-btn').forEach(btn => {
      const dir = btn.dataset.dir;
      const start = (e) => { e.preventDefault(); if (!isModalOpen() && !isDialogOpen()) { keys[dir] = true; btn.classList.add('pressed'); } };
      const end = (e) => { e.preventDefault(); keys[dir] = false; btn.classList.remove('pressed'); };
      btn.addEventListener('touchstart', start, { passive: false });
      btn.addEventListener('touchend', end, { passive: false });
      btn.addEventListener('touchcancel', end, { passive: false });
      btn.addEventListener('mousedown', start);
      btn.addEventListener('mouseup', end);
      btn.addEventListener('mouseleave', end);
    });

    /* =========================================================================
     * 8. 충돌 판정 & 상호작용 & 용의자 직접 발굴 시스템
     * ========================================================================= */
    function isSolidAt(wx, wy) {
      const tx = Math.floor(wx / TILE);
      const ty = Math.floor(wy / TILE);
      if (tx < 0 || ty < 0 || tx >= MAP_W || ty >= MAP_H) return true;
      const t = tileMap[ty][tx];
      if (t === 9 || t === 8 || t === 0) return true;

      for (const o of OBJECTS) {
        if (!o.solid) continue;
        if (wx >= o.x * TILE + 4 && wx <= (o.x + o.w) * TILE - 4 &&
            wy >= o.y * TILE + 6 && wy <= (o.y + o.h) * TILE - 4) {
          return true;
        }
      }
      for (const n of NPCS) {
        if (Math.hypot(wx - n.x, wy - n.y) < 22) return true;
      }
      return false;
    }

    function canMoveTo(nx, ny) {
      const r = 13;
      return !isSolidAt(nx - r, ny - r) && !isSolidAt(nx + r, ny - r) &&
             !isSolidAt(nx - r, ny + r) && !isSolidAt(nx + r, ny + r);
    }

    function findNearbyTarget() {
      let best = null;
      let bestScore = Infinity;

      for (const n of NPCS) {
        const d = Math.hypot(state.px - n.x, state.py - n.y);
        if (d < 105) {
          const ang = Math.atan2(n.y - state.py, n.x - state.px);
          const diff = Math.abs(normalizeAngle(ang - state.fpYaw));
          if (diff > 1.25 && d > 58) continue;
          const score = d + diff * 35;
          if (score < bestScore) {
            bestScore = score;
            best = { kind: 'npc', data: n, label: n.label() };
          }
        }
      }
      for (const o of OBJECTS) {
        if (!o.onInteract) continue;
        const cx = (o.x + o.w / 2) * TILE;
        const cy = (o.y + o.h / 2) * TILE;
        const dx = Math.max(o.x * TILE - state.px, 0, state.px - (o.x + o.w) * TILE);
        const dy = Math.max(o.y * TILE - state.py, 0, state.py - (o.y + o.h) * TILE);
        const d = Math.hypot(dx, dy);
        if (d < 72) {
          const ang = Math.atan2(cy - state.py, cx - state.px);
          const diff = Math.abs(normalizeAngle(ang - state.fpYaw));
          if (diff > 1.35 && d > 42) continue;
          const score = d + diff * 32;
          if (score < bestScore) {
            bestScore = score;
            const customLbl = (o.id === 'hidden_capsule' && state.culpritCaught)
              ? `✨ 빛나는 ${GAME_CONFIG.treasureName} 열기!`
              : o.label;
            best = { kind: 'obj', data: o, label: customLbl };
          }
        }
      }
      return best;
    }

    function normalizeAngle(a) {
      while (a > Math.PI) a -= Math.PI * 2;
      while (a < -Math.PI) a += Math.PI * 2;
      return a;
    }

    function handleInteract() {
      if (isModalOpen()) return;
      if (isDialogOpen()) { closeDialog(); return; }
      const target = findNearbyTarget();
      if (!target) {
        showToast("가까이 있는 사물이나 인물 앞에서 눌러보세요!");
        return;
      }
      clearKeys();
      if (target.kind === 'obj') {
        sfx.click();
        target.data.onInteract();
      } else {
        talkToNpc(target.data);
      }
    }

    function talkToNpc(npc) {
      if (npc.isLibrarian) {
        sfx.talk();
        if (!state.solved.s5) {
          showDialog("김진서 선생님 (도서관 담당)", librarianPortraitSvg(), "어두운 도서관까지 잘 찾아왔구나! 왼쪽의 <b>[광복·6.25 평화 서가]</b>가 잠겨 있어서 나도 궁금하더라. 먼저 그 서가의 암호를 풀어볼래?");
        } else {
          if (!state.solved.librarianTalked) {
            state.solved.librarianTalked = true;
            grantClue(5);
          }
          showDialog("김진서 선생님 (도서관 담당)", librarianPortraitSvg(), getClueData(5).text + "<br/><span class='text-amber-300 text-xs sm:text-sm'>모든 용의자를 직접 탐문했다면 저기 구석 책장 뒤 상자를 조사해 봐!</span>");
        }
        return;
      }

      const sp = GAME_CONFIG.suspects[npc.suspectIdx];
      let firstMeetBanner = "";
      if (!state.metSuspects.includes(sp.id)) {
        state.metSuspects.push(sp.id);
        state.hasNewClue = true;
        saveState();
        updateHud();
        sfx.discover();
        showToast(`🕵️ 용의자 [${sp.name}] 발견! 특징과 진술이 수사 수첩에 기록됐어요!`);
        firstMeetBanner = `<div class="inline-block bg-amber-400/20 border border-amber-400 text-amber-200 text-xs font-title px-2.5 py-0.5 rounded-full mb-1.5">✨ 새로운 용의자 특징 기록 완료!</div><br/>`;
      } else {
        sfx.talk();
      }

      showDialog(
        `${sp.name} (${sp.gender === '남자' ? '👦 남자' : '👧 여자'} · 🎒 ${sp.bagColorName} 가방 · ${sp.hasGlasses ? '👓 안경 착용' : '👓 안경 없음'})`,
        suspectPortraitSvg(sp, true),
        `${firstMeetBanner}"${sp.statement}"<br/><span class="text-amber-200/90 text-xs sm:text-sm">${sp.extraLine}</span>`
      );
    }

    function handleCapsuleBox() {
      if (state.ended) {
        showEnding();
        return;
      }
      if (state.culpritCaught && !state.capsuleOpened) {
        openGlowingCapsuleModal();
        return;
      }
      if (!state.solved.librarianTalked) {
        showDialog("책장 뒤 수상한 상자", "📦", "책장 뒤에 커다란 상자가 숨겨져 있다! 하지만 아직 결정적인 증거가 부족해. 먼저 5단계 암호를 풀고 <b>김진서 선생님</b>의 증언을 들어보자!");
        return;
      }
      if (state.metSuspects.length < GAME_CONFIG.suspects.length) {
        showDialog("책장 뒤 수상한 상자", "🔦", `상자를 발견했지만 아직 만나지 못한 용의자가 있어! (현재 <b>${state.metSuspects.length}/4명</b> 탐문 완료)<br/>어두운 학교(교실·복도·역사 전시실·도서관)를 돌아다니며 <b>용의자 4명의 성별·가방·안경을 모두 직접 확인</b>하고 돌아오자!`);
        return;
      }
      openFinalDeduction();
    }

    /* =========================================================================
     * 9. RPG 대화창 & 고퀄리티 SVG 초상화(탐정 커스텀 포함) & 토스트 & 단서 지급
     * ========================================================================= */
    function detectivePortraitSvg(outfitId, colorId, cls = "w-full h-full") {
      const col = getColorObj(colorId);
      let bodySvg = "";
      let hatSvg = "";

      if (outfitId === "trench") {
        bodySvg = `
          <path d="M18 98 C18 68, 82 68, 82 98 Z" fill="${col.main}" stroke="#18181b" stroke-width="2.5"/>
          <path d="M36 70 L50 88 L64 70" fill="${col.light}" stroke="${col.dark}" stroke-width="2.2"/>
          <path d="M34 72 L45 86 L31 85 Z" fill="${col.dark}"/>
          <path d="M66 72 L55 86 L69 85 Z" fill="${col.dark}"/>
          <circle cx="44" cy="91" r="2.2" fill="${col.dark}"/><circle cx="56" cy="91" r="2.2" fill="${col.dark}"/>
        `;
        hatSvg = `
          <ellipse cx="50" cy="27" rx="26" ry="7" fill="${col.dark}" stroke="#18181b" stroke-width="2.2"/>
          <path d="M29 27 C31 10, 69 10, 71 27 Z" fill="${col.main}" stroke="#18181b" stroke-width="2.2"/>
          <rect x="30" y="23" width="40" height="4" rx="2" fill="${col.light}"/>
        `;
      } else if (outfitId === "cape") {
        bodySvg = `
          <path d="M12 98 C16 64, 84 64, 88 98 Z" fill="${col.main}" stroke="#18181b" stroke-width="2.5"/>
          <path d="M26 70 C36 82, 64 82, 74 70 L70 98 L30 98 Z" fill="${col.dark}"/>
          <circle cx="50" cy="75" r="5" fill="#fbbf24" stroke="#78350f" stroke-width="2"/>
        `;
        hatSvg = `
          <ellipse cx="52" cy="22" rx="25" ry="11" transform="rotate(-10 52 22)" fill="${col.main}" stroke="#18181b" stroke-width="2.2"/>
          <circle cx="54" cy="11" r="3" fill="${col.dark}"/>
        `;
      } else if (outfitId === "hoodie") {
        bodySvg = `
          <path d="M18 98 C18 68, 82 68, 82 98 Z" fill="${col.main}" stroke="#18181b" stroke-width="2.5"/>
          <ellipse cx="50" cy="71" rx="18" ry="8" fill="${col.dark}" stroke="#18181b" stroke-width="2"/>
          <line x1="43" y1="75" x2="43" y2="90" stroke="${col.light}" stroke-width="2.5" stroke-linecap="round"/>
          <line x1="57" y1="75" x2="57" y2="90" stroke="${col.light}" stroke-width="2.5" stroke-linecap="round"/>
        `;
        hatSvg = `
          <path d="M28 29 C30 11, 70 11, 72 29 Z" fill="${col.main}" stroke="#18181b" stroke-width="2.2"/>
          <path d="M27 27 Q56 22 80 30 Q62 34 27 29 Z" fill="${col.dark}" stroke="#18181b" stroke-width="2"/>
          <circle cx="50" cy="20" r="4" fill="${col.light}"/>
        `;
      } else {
        bodySvg = `
          <path d="M18 98 C18 68, 82 68, 82 98 Z" fill="${col.main}" stroke="#18181b" stroke-width="2.5"/>
          <polygon points="38,70 50,90 62,70" fill="#ffffff" stroke="#18181b" stroke-width="1.8"/>
          <polygon points="46,72 54,72 52,88 50,92 48,88" fill="${col.dark}"/>
          <rect x="60" y="79" width="10" height="4" rx="2" fill="#fbbf24"/>
        `;
        hatSvg = `
          <path d="M28 43 C27 17, 73 17, 72 43 C63 32, 37 32, 28 43 Z" fill="#1e1b4b" stroke="#18181b" stroke-width="2"/>
          <path d="M40 21 Q50 15 60 21" stroke="${col.main}" stroke-width="3.5" fill="none" stroke-linecap="round"/>
        `;
      }

      return `
        <svg viewBox="0 0 100 100" class="${cls}">
          <defs>
            <linearGradient id="detBg_${outfitId}_${colorId}" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="${col.light}"/><stop offset="100%" stop-color="#fef3c7"/>
            </linearGradient>
          </defs>
          <rect width="100" height="100" fill="url(#detBg_${outfitId}_${colorId})"/>
          ${bodySvg}
          <rect x="44" y="60" width="12" height="13" rx="4" fill="#fbd3b0" stroke="#18181b" stroke-width="2"/>
          <circle cx="50" cy="45" r="20" fill="#ffe4cc" stroke="#18181b" stroke-width="2.5"/>
          <circle cx="38" cy="51" r="3.2" fill="rgba(244,114,182,0.35)"/>
          <circle cx="62" cy="51" r="3.2" fill="rgba(244,114,182,0.35)"/>
          <path d="M29 44 C29 22, 71 22, 71 44 C62 34, 38 34, 29 44 Z" fill="#1e1b4b"/>
          ${hatSvg}
          <circle cx="42.5" cy="46" r="2.8" fill="#18181b"/>
          <circle cx="57.5" cy="46" r="2.8" fill="#18181b"/>
          <circle cx="41.5" cy="44.8" r="1" fill="#ffffff"/>
          <circle cx="56.5" cy="44.8" r="1" fill="#ffffff"/>
          <path d="M44 55 Q50 60 56 55" fill="none" stroke="#9a3412" stroke-width="2.2" stroke-linecap="round"/>
          <!-- 미니 돋보기 포인트 -->
          <circle cx="80" cy="82" r="8" fill="#e0f2fe" stroke="#b45309" stroke-width="2.5"/>
          <line x1="86" y1="88" x2="93" y2="95" stroke="#78350f" stroke-width="3.5" stroke-linecap="round"/>
        </svg>
      `;
    }

    function suspectPortraitSvg(sp, compact = false) {
      const cls = compact ? "w-full h-full" : "w-16 h-16 shrink-0 rounded-xl bg-amber-100 border-2 border-amber-300";
      let hairPath = "";
      if (sp.hairStyle === "spiky") {
        hairPath = `<path d="M26 42 L30 22 L39 29 L50 18 L61 29 L70 22 L74 42 C66 32, 34 32, 26 42 Z" fill="${sp.hairHex}" stroke="#18181b" stroke-width="2"/>`;
      } else if (sp.hairStyle === "dandy") {
        hairPath = `<path d="M26 46 C26 18, 74 18, 74 46 C66 37, 57 39, 50 38 C43 39, 34 37, 26 46 Z" fill="${sp.hairHex}" stroke="#18181b" stroke-width="2"/>`;
      } else if (sp.hairStyle === "bob") {
        hairPath = `<path d="M24 58 C22 24, 34 18, 50 18 C66 18, 78 24, 76 58 L69 54 C69 36, 63 32, 50 32 C37 32, 31 36, 31 54 Z" fill="${sp.hairHex}" stroke="#18181b" stroke-width="2"/>`;
      } else if (sp.hairStyle === "long") {
        hairPath = `<path d="M23 72 C22 24, 34 16, 50 16 C66 16, 78 24, 77 72 L68 68 C68 38, 63 31, 50 31 C37 31, 32 38, 32 68 Z" fill="${sp.hairHex}" stroke="#18181b" stroke-width="2"/>`;
      } else {
        hairPath = `<path d="M28 44 C26 20, 74 20, 72 44 C64 34, 55 34, 48 39 C41 34, 33 34, 28 44 Z" fill="${sp.hairHex}" stroke="#18181b" stroke-width="2"/>`;
      }

      return `
        <svg viewBox="0 0 100 100" class="${cls}">
          <defs>
            <linearGradient id="bg_${sp.id}" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#fef3c7"/><stop offset="100%" stop-color="#fde68a"/>
            </linearGradient>
          </defs>
          <rect width="100" height="100" fill="url(#bg_${sp.id})"/>
          <!-- 가방 본체 + 어깨끈 -->
          <rect x="13" y="54" width="74" height="38" rx="12" fill="${sp.bagHex}" stroke="#18181b" stroke-width="2.5"/>
          <rect x="18" y="61" width="64" height="8" rx="4" fill="rgba(255,255,255,0.22)"/>
          <!-- 옷 (칼라 디테일) -->
          <path d="M22 98 C22 70, 78 70, 78 98 Z" fill="${sp.shirtHex}" stroke="#18181b" stroke-width="2.5"/>
          <path d="M40 73 L50 84 L60 73" fill="#ffffff" stroke="${sp.accentHex}" stroke-width="2"/>
          <!-- 가방 어깨끈 -->
          <rect x="27" y="72" width="7" height="26" rx="3" fill="${sp.bagHex}" stroke="#18181b" stroke-width="1.8"/>
          <rect x="66" y="72" width="7" height="26" rx="3" fill="${sp.bagHex}" stroke="#18181b" stroke-width="1.8"/>
          <!-- 목 & 얼굴 -->
          <rect x="44" y="61" width="12" height="13" rx="4" fill="#fbd3b0" stroke="#18181b" stroke-width="2"/>
          <circle cx="50" cy="45" r="20" fill="#ffe4cc" stroke="#18181b" stroke-width="2.5"/>
          <circle cx="38" cy="51" r="3.2" fill="rgba(244,114,182,0.35)"/>
          <circle cx="62" cy="51" r="3.2" fill="rgba(244,114,182,0.35)"/>
          ${hairPath}
          <!-- 눈 -->
          <circle cx="42.5" cy="46" r="2.7" fill="#18181b"/>
          <circle cx="57.5" cy="46" r="2.7" fill="#18181b"/>
          <circle cx="41.5" cy="45" r="0.9" fill="#ffffff"/>
          <circle cx="56.5" cy="45" r="0.9" fill="#ffffff"/>
          ${sp.hasGlasses ? `
            <circle cx="42.5" cy="46" r="6.8" fill="rgba(224,242,254,0.42)" stroke="#18181b" stroke-width="2.2"/>
            <circle cx="57.5" cy="46" r="6.8" fill="rgba(224,242,254,0.42)" stroke="#18181b" stroke-width="2.2"/>
            <line x1="49.3" y1="46" x2="50.7" y2="46" stroke="#18181b" stroke-width="2.2"/>
            <line x1="39" y1="43" x2="41.5" y2="41" stroke="#ffffff" stroke-width="1.3" stroke-linecap="round"/>
            <line x1="54" y1="43" x2="56.5" y2="41" stroke="#ffffff" stroke-width="1.3" stroke-linecap="round"/>
          ` : ''}
          <!-- 입 -->
          <path d="M45 55 Q50 59.5 55 55" fill="none" stroke="#9a3412" stroke-width="2.2" stroke-linecap="round"/>
        </svg>
      `;
    }

    function unknownSuspectSvg() {
      return `
        <svg viewBox="0 0 100 100" class="w-16 h-16 shrink-0 rounded-xl bg-slate-800 border-2 border-slate-500">
          <circle cx="50" cy="42" r="18" fill="#475569"/>
          <path d="M22 96 C22 68, 78 68, 78 96 Z" fill="#334155"/>
          <text x="50" y="55" text-anchor="middle" font-family="Jua" font-size="30" fill="#fbbf24">?</text>
        </svg>
      `;
    }

    function librarianPortraitSvg() {
      // 김진서 선생님 (잠만보 스타일 초상화)
      return `
        <svg viewBox="0 0 100 100" class="w-full h-full">
          <defs>
            <linearGradient id="jinseoBg" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#dbeafe"/><stop offset="100%" stop-color="#fef3c7"/>
            </linearGradient>
          </defs>
          <rect width="100" height="100" fill="url(#jinseoBg)"/>
          <!-- 푸짐한 청록색 몸통 & 양팔 -->
          <path d="M8 94 C10 64, 24 54, 50 54 C76 54, 90 64, 92 94 L92 100 L8 100 Z" fill="#176d8c" stroke="#0f3d52" stroke-width="2.2"/>
          <!-- 양팔 끝 작은 흰 발톱 -->
          <polygon points="9,85 5,89 11,88" fill="#ffffff" stroke="#0f3d52" stroke-width="1"/>
          <polygon points="13,88 10,93 16,91" fill="#ffffff" stroke="#0f3d52" stroke-width="1"/>
          <polygon points="91,85 95,89 89,88" fill="#ffffff" stroke="#0f3d52" stroke-width="1"/>
          <polygon points="87,88 90,93 84,91" fill="#ffffff" stroke="#0f3d52" stroke-width="1"/>
          <!-- 둥글고 넉넉한 크림색 배 -->
          <ellipse cx="50" cy="84" rx="28" ry="24" fill="#f4ecd8" stroke="#d6c8a8" stroke-width="1.5"/>
          <!-- 뾰족 귀 + 청록색 머리 -->
          <path d="M27 33 L29 10 L44 21 C48 20, 52 20, 56 21 L71 10 L73 33 C76 47, 67 59, 50 59 C33 59, 24 47, 27 33 Z" fill="#176d8c" stroke="#0f3d52" stroke-width="2.2" stroke-linejoin="round"/>
          <!-- 잠만보 특유의 V자 이마 크림색 얼굴 패치 -->
          <path d="M50 30 C44 22, 31 24, 30 39 C29 52, 38 58, 50 58 C62 58, 71 52, 70 39 C69 24, 56 22, 50 30 Z" fill="#f4ecd8"/>
          <!-- 평온하게 감은 실눈 -->
          <path d="M35 37 Q40 35.5 45 36.8" fill="none" stroke="#18181b" stroke-width="2.3" stroke-linecap="round"/>
          <path d="M55 36.8 Q60 35.5 65 37" fill="none" stroke="#18181b" stroke-width="2.3" stroke-linecap="round"/>
          <!-- 입과 양쪽 앙증맞은 송곳니 2개 -->
          <line x1="42" y1="47.5" x2="58" y2="47.5" stroke="#18181b" stroke-width="2" stroke-linecap="round"/>
          <polygon points="42.5,47.5 44.5,42.5 46.5,47.5" fill="#ffffff" stroke="#18181b" stroke-width="1.4" stroke-linejoin="round"/>
          <polygon points="53.5,47.5 55.5,42.5 57.5,47.5" fill="#ffffff" stroke="#18181b" stroke-width="1.4" stroke-linejoin="round"/>
        </svg>
      `;
    }

    function showDialog(speaker, iconOrSvg, html) {
      document.getElementById('dialogSpeaker').textContent = speaker;
      const pEl = document.getElementById('dialogPortrait');
      if (typeof iconOrSvg === 'string' && iconOrSvg.trim().startsWith('<svg')) {
        pEl.innerHTML = iconOrSvg;
      } else {
        pEl.textContent = iconOrSvg;
      }
      document.getElementById('dialogText').innerHTML = html;
      document.getElementById('dialogBox').classList.remove('hidden');
    }
    function closeDialog() {
      sfx.click();
      document.getElementById('dialogBox').classList.add('hidden');
      updateHud();
    }

    let toastTimer = null;
    function showToast(msg, isErr = false) {
      const el = document.getElementById('toastBox');
      el.innerHTML = msg;
      el.className = `no-print fixed top-20 left-1/2 -translate-x-1/2 z-[60] rounded-2xl px-5 py-2.5 shadow-2xl font-title text-sm sm:text-base text-center max-w-[90vw] animate-pop ${
        isErr ? 'bg-rose-900/95 text-rose-100 border-2 border-rose-400' : 'bg-night-800/95 text-amber-100 border-2 border-amber-400'
      }`;
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('hidden'), 2800);
    }

    function grantClue(num) {
      if (!state.clues.includes(num)) {
        state.clues.push(num);
        state.hasNewClue = true;
        sfx.clue();
        saveState();
        updateHud();
        const c = getClueData(num);
        showToast(`🎁 ${c.title} 획득! 수사 수첩에 기록되었어요!`);
      }
    }

    /* =========================================================================
     * 10. 40분 수업용 심화 5단계 한국사 퍼즐 UI & 채점 로직
     * - 4-A 및 5-1 연도 완전 숨김!
     * - 4-B 임시 정부 입력칸 안내 문구: 대한민국OOOO
     * ========================================================================= */
    let currentPuzzle = null;
    let pTemp = {};

    function norm(s) { return (s || '').toString().replace(/\s+/g, '').trim().toLowerCase(); }

    // 오답 시 30초 차감 및 타이머 업데이트 함수
    let penaltyFlashTimer = null;
    function updateTimerDisplay() {
      const rem = Math.max(0, state.remainingSeconds);
      const timerEl = document.getElementById('timerText');
      const boxEl = document.getElementById('timerBox');
      if (timerEl) timerEl.textContent = formatTime(rem);
      if (boxEl) {
        if (rem <= 300) {
          boxEl.className = "bg-rose-900/90 border-2 border-rose-400 rounded-xl px-2.5 py-1.5 text-rose-100 font-title text-xs sm:text-sm flex items-center gap-1 animate-pulse shadow-lg";
        } else if (rem <= 600) {
          boxEl.className = "glass-hud rounded-xl px-2.5 py-1.5 text-orange-300 font-title text-xs sm:text-sm flex items-center gap-1 border-orange-400/70";
        } else {
          boxEl.className = "glass-hud rounded-xl px-2.5 py-1.5 text-amber-200 font-title text-xs sm:text-sm flex items-center gap-1";
        }
      }
    }

    function triggerWrongPenalty(msg) {
      sfx.wrong();
      const deduct = GAME_CONFIG.wrongTimeDeductionSeconds || 30;
      state.wrongCount = (state.wrongCount || 0) + 1;
      state.totalDeductedSeconds = (state.totalDeductedSeconds || 0) + deduct;
      state.remainingSeconds = Math.max(0, state.remainingSeconds - deduct);
      saveState();
      updateTimerDisplay();

      showToast(`${msg} (⏱️ -${deduct}초 차감!)`, true);

      const hudBadge = document.getElementById('penaltyHudBadge');
      const hudText = document.getElementById('penaltyHudText');
      if (hudBadge && hudText) {
        hudText.textContent = `-${deduct}초!`;
        hudBadge.classList.remove('hidden');
        clearTimeout(penaltyFlashTimer);
        penaltyFlashTimer = setTimeout(() => hudBadge.classList.add('hidden'), 2200);
      }

      if (state.remainingSeconds <= 0) {
        handleTimeOver();
      }
    }

    function handleTimeOver() {
      if (state.ended || state.timeOver) return;
      state.remainingSeconds = 0;
      state.timeOver = true;
      saveState();
      clearKeys();
      document.getElementById('puzzleModal').classList.add('hidden');
      document.getElementById('notebookModal').classList.add('hidden');
      document.getElementById('dialogBox').classList.add('hidden');
      currentPuzzle = null;
      sfx.wrong();
      showTimeOverModal();
    }

    function showTimeOverModal() {
      document.getElementById('timeOverStats').innerHTML = `
        <div class="flex justify-between"><span>모은 단서</span><b class="font-title">${state.clues.length} / 5개</b></div>
        <div class="flex justify-between"><span>용의자 탐문</span><b class="font-title">${state.metSuspects.length} / ${GAME_CONFIG.suspects.length}명</b></div>
        <div class="flex justify-between"><span>오답 횟수 / 차감 시간</span><b class="font-title text-rose-600">${state.wrongCount || 0}회 (-${state.totalDeductedSeconds || 0}초)</b></div>
      `;
      document.getElementById('timeOverModal').classList.remove('hidden');
    }

    function extendTime(extraSec) {
      sfx.click();
      state.remainingSeconds = extraSec;
      state.timeOver = false;
      saveState();
      document.getElementById('timeOverModal').classList.add('hidden');
      updateTimerDisplay();
      updateHud();
      showToast(`⏱️ ${Math.floor(extraSec / 60)}분이 연장되었어요! 끝까지 사건을 해결해 보세요!`);
    }

    function openHint(key) {
      sfx.click();
      if (!state.openHints[key]) {
        state.openHints[key] = true;
        state.hintCount++;
        saveState();
      }
      renderPuzzleBody();
    }

    function hintHtml(id, h1, h2) {
      const k1 = id + '_1', k2 = id + '_2';
      const o1 = !!state.openHints[k1], o2 = !!state.openHints[k2];
      return `
        <div class="mt-3 pt-2.5 border-t border-amber-200 flex flex-col gap-1.5">
          <div class="flex gap-2 flex-wrap">
            <button onclick="openHint('${k1}')" class="text-xs font-title px-2.5 py-1 rounded-lg border cursor-pointer ${o1?'bg-amber-200 border-amber-400':'bg-amber-50 border-amber-300'}">💡 힌트 1단계</button>
            ${o1 ? `<button onclick="openHint('${k2}')" class="text-xs font-title px-2.5 py-1 rounded-lg border cursor-pointer ${o2?'bg-orange-200 border-orange-400':'bg-orange-50 border-orange-300'}">✨ 힌트 2단계</button>` : ''}
          </div>
          ${o1 ? `<div class="bg-amber-50 border-l-4 border-amber-400 px-3 py-1.5 text-xs rounded-r-lg"><b>[1단계]</b> ${h1}</div>` : ''}
          ${o2 ? `<div class="bg-orange-50 border-l-4 border-orange-400 px-3 py-1.5 text-xs rounded-r-lg"><b>[2단계]</b> ${h2}</div>` : ''}
        </div>
      `;
    }

    function openPuzzle(key) {
      clearKeys();
      currentPuzzle = key;
      pTemp = {
        selL: null, matched: {}, selCard: null, buckets: {}, order: [],
        inputs: {}, ox: {}, picked: [],
        m1a: false, m1b: false, m1c: false, m1d: false,
        m2a: false, m2b: false, m2c: false,
        m3a: false, m3b: false, m3c: false, m3d: false,
        m4a1: false, m4a2: false,
        m4b1: false, m4b2: false, m4b3: false,
        m4c1: false, m4c2: false,
        m5a: false, m5b: false
      };
      if (key === 's2') pTemp.buckets = { khitan: [], jurchen: [], mongol: [] };
      if (key === 's3') pTemp.buckets = { imjin: [], byeongja: [] };
      if (key === 's4b') pTemp.buckets = { d1910: [], d1920: [], d1930: [] };
      document.getElementById('puzzleModal').classList.remove('hidden');
      renderPuzzleBody();
    }

    function closePuzzleModal() {
      sfx.click();
      document.getElementById('puzzleModal').classList.add('hidden');
      currentPuzzle = null;
      updateHud();
    }

    function renderPuzzleBody() {
      const badge = document.getElementById('puzzleBadge');
      const title = document.getElementById('puzzleTitle');
      const body = document.getElementById('puzzleBody');

      /* -------------------- 1단계: 선사 ~ 남북국 (심화 4미션) -------------------- */
      if (currentPuzzle === 's1') {
        badge.textContent = "1단계 · 선사 시대 ~ 남북국 시대 (총 4개 잠금)";
        title.textContent = "🔒 교실 잠긴 사물함";
        if (state.solved.s1) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800 text-lg">✔ 이미 해결한 사물함이에요!<br/><span class="text-sm font-body">${getClueData(1).text}</span></div>`;
          return;
        }
        const s1Pairs = [
          { l: "구석기 시대", r: "주먹도끼 · 동굴 이동 생활" },
          { l: "신석기 시대", r: "빗살무늬 토기 · 농경과 목축 시작" },
          { l: "청동기 시대", r: "비파형 동검 · 고인돌과 계급 발생" },
          { l: "철기 시대", r: "철제 농기구 · 부여·고구려 등 성장" }
        ];
        const s1Kings = [
          { l: "백제 (4세기 마한 정복)", r: "근초고왕" },
          { l: "고구려 (만주 영토 확장)", r: "광개토 대왕" },
          { l: "고구려 (평양 천도·남진)", r: "장수왕" },
          { l: "신라 (한강 유역 차지)", r: "진흥왕" },
          { l: "금관가야 (철기·해상 교역)", r: "김수로왕" }
        ];
        body.innerHTML = `
          <!-- 1-1 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m1a?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">1-1. 선사 시대 유물과 생활 모습 연결 (4쌍) ${pTemp.m1a?'✔':''}</h3>
            ${pTemp.m1a ? '<div class="text-xs font-bold text-emerald-700">구석기·신석기·청동기·철기 모두 연결 완료!</div>' : `
              <div class="grid grid-cols-2 gap-2">
                <div class="space-y-1.5">
                  ${s1Pairs.map((p,i)=>`<button onclick="pTemp.selL='a'+${i};sfx.click();renderPuzzleBody()" class="w-full p-2 rounded-xl border-2 text-xs font-title cursor-pointer ${pTemp.matched['a'+i]?'bg-emerald-100 border-emerald-400':pTemp.selL==='a'+i?'bg-amber-200 border-amber-500':'bg-amber-50 border-amber-200'}">${pTemp.matched['a'+i]?'✔ ':''}${p.l}</button>`).join('')}
                </div>
                <div class="space-y-1.5">
                  ${[2,0,3,1].map(ri=>`<button onclick="matchPair('a',${ri},4,'m1a')" class="w-full p-2 rounded-xl border-2 text-xs cursor-pointer ${pTemp.matched['a'+ri]?'bg-emerald-100 border-emerald-400 font-bold':'bg-white border-amber-300'}">${s1Pairs[ri].r}</button>`).join('')}
                </div>
              </div>
              ${hintHtml('1a', '교탁 위 학습지를 확인해 보세요! 뗀석기는 구석기, 토기는 신석기예요.', '구석기-주먹도끼 / 신석기-빗살무늬 토기 / 청동기-비파형 동검 / 철기-철제 농기구')}
            `}
          </div>

          <!-- 1-2 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m1b?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">1-2. 고조선 건국 이념 & 8조법 추리 ${pTemp.m1b?'✔':''}</h3>
            ${pTemp.m1b ? '<div class="text-xs font-bold text-emerald-700">홍익인간 · 8조법(계급과 사유재산 존재) 분석 완료!</div>' : `
              <div class="space-y-2.5 text-xs">
                <div class="bg-amber-50 rounded-xl p-2.5 border border-amber-200">
                  <b>[사료]</b> "사람을 죽인 자는 즉시 죽이고, 남에게 상처를 입힌 자는 곡식으로 갚는다. 도둑질한 자는 노비로 삼되, 용서받으려면 50만 전을 내야 한다."
                </div>
                <div class="flex flex-wrap items-center gap-2">
                  <span>① '널리 인간을 이롭게 한다'는 고조선 건국 이념:</span>
                  <input value="${pTemp.inputs.hong||''}" oninput="pTemp.inputs.hong=this.value" placeholder="네 글자" class="w-28 rounded-lg border-2 border-amber-300 px-2 py-1"/>
                </div>
                <div class="flex flex-wrap items-center gap-2">
                  <span>② 위 사료에 해당하는 고조선의 대표 법:</span>
                  <input value="${pTemp.inputs.law8||''}" oninput="pTemp.inputs.law8=this.value" placeholder="예: O조법" class="w-28 rounded-lg border-2 border-amber-300 px-2 py-1"/>
                </div>
                <div>
                  <div class="font-bold mb-1">③ 위 사료로 알 수 있는 고조선 사회 모습으로 <u>틀린 것</u>을 고르세요:</div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5">
                    ${[
                      { k:'1', t:'생명과 노동력을 중요하게 여겼다.' },
                      { k:'2', t:'개인 재산(사유 재산)과 화폐가 있었다.' },
                      { k:'3', t:'노비가 존재하는 계급 사회였다.' },
                      { k:'4', t:'모든 백성이 신분 차별 없이 평등했다.' }
                    ].map(opt=>`<button onclick="pTemp.inputs.g1q='${opt.k}';sfx.click();renderPuzzleBody()" class="p-2 rounded-xl border-2 text-left cursor-pointer ${pTemp.inputs.g1q===opt.k?'bg-amber-200 border-amber-500 font-bold':'bg-white border-amber-200'}">${opt.t}</button>`).join('')}
                  </div>
                </div>
                <button onclick="checkS1B()" class="bg-amber-400 hover:bg-amber-300 font-title px-4 py-1.5 rounded-xl cursor-pointer">1-2 확인</button>
              </div>
              ${hintHtml('1b', '사료에 "노비로 삼는다"는 말이 있어요. 평등했을까요?', '① 홍익인간 ② 8조법 ③ 4번(모든 백성이 평등했다가 틀린 설명)')}
            `}
          </div>

          <!-- 1-3 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m1c?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">1-3. 삼국·가야 전성기 왕 매칭 (5인) ${pTemp.m1c?'✔':''}</h3>
            ${pTemp.m1c ? '<div class="text-xs font-bold text-emerald-700">삼국과 가야의 전성기 왕 5명 모두 연결 완료!</div>' : `
              <div class="grid grid-cols-2 gap-2">
                <div class="space-y-1.5">
                  ${s1Kings.map((p,i)=>`<button onclick="pTemp.selL='k'+${i};sfx.click();renderPuzzleBody()" class="w-full p-2 rounded-xl border-2 text-xs cursor-pointer text-left ${pTemp.matched['k'+i]?'bg-emerald-100 border-emerald-400':pTemp.selL==='k'+i?'bg-amber-200 border-amber-500 font-bold':'bg-amber-50 border-amber-200'}">${pTemp.matched['k'+i]?'✔ ':''}${p.l}</button>`).join('')}
                </div>
                <div class="space-y-1.5">
                  ${[3,0,4,1,2].map(ri=>`<button onclick="matchPair('k',${ri},5,'m1c')" class="w-full p-2 rounded-xl border-2 text-xs font-title cursor-pointer ${pTemp.matched['k'+ri]?'bg-emerald-100 border-emerald-400':'bg-white border-amber-300'}">${s1Kings[ri].r}</button>`).join('')}
                </div>
              </div>
              ${hintHtml('1c', '고구려의 두 왕 중 만주로 넓힌 왕은 광개토 대왕, 평양으로 천도해 남쪽으로 내려온 왕은 장수왕이에요.', '백제-근초고왕 / 신라-진흥왕 / 금관가야-김수로왕')}
            `}
          </div>

          <!-- 1-4 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m1d?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">1-4. 발해 건국 암호 ${pTemp.m1d?'✔':''}</h3>
            ${pTemp.m1d ? '<div class="text-xs font-bold text-emerald-700">대조영 · 해동성국 해제 완료!</div>' : `
              <div class="space-y-2 text-xs">
                <div>① 고구려 유민과 말갈족을 이끌고 발해를 세운 인물: <input value="${pTemp.inputs.dae||''}" oninput="pTemp.inputs.dae=this.value" placeholder="세 글자" class="w-28 rounded-lg border-2 border-amber-300 px-2 py-1"/></div>
                <div>② 발해가 전성기 때 '바다 동쪽의 번성한 나라'라는 뜻으로 불린 이름: <input value="${pTemp.inputs.haedong||''}" oninput="pTemp.inputs.haedong=this.value" placeholder="네 글자" class="w-28 rounded-lg border-2 border-amber-300 px-2 py-1"/></div>
                <button onclick="checkS1D()" class="bg-amber-400 hover:bg-amber-300 font-title px-4 py-1.5 rounded-xl cursor-pointer">1-4 확인</button>
              </div>
              ${hintHtml('1d', '교실 칠판에 선생님이 적어둔 메모를 읽어보세요! 초성: ㄷㅈㅇ / ㅎㄷㅅㄱ', '정답: 대조영 / 해동성국')}
            `}
          </div>

          ${pTemp.m1a && pTemp.m1b && pTemp.m1c && pTemp.m1d ? `<button onclick="completeStage('s1',1)" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 사물함 열고 단서 ① 획득!</button>` : ''}
        `;
      }

      /* -------------------- 2단계: 고려 시대 (심화 3미션) -------------------- */
      else if (currentPuzzle === 's2') {
        badge.textContent = "2단계 · 고려 시대 (총 3개 잠금)";
        title.textContent = "🏺 고려 유물 전시대";
        if (state.solved.s2) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800 text-lg">✔ 이미 해결한 전시대예요!<br/><span class="text-sm font-body">${getClueData(2).text}</span></div>`;
          return;
        }
        const wItems = [
          { id: 'w1', t: '후삼국 통일 및 민족 재통합', fake: false },
          { id: 'w2', t: '호족 세력 포섭을 위한 혼인 정책', fake: false },
          { id: 'w3', t: '과거제 최초 실시 및 노비안검법', fake: true },
          { id: 'w4', t: '발해 유민을 포용해 북진 정책 추진', fake: false },
          { id: 'w5', t: '후대 왕들에게 남긴 훈요 10조', fake: false },
          { id: 'w6', t: '백성을 위한 훈민정음 창제', fake: true }
        ];
        const cards = [
          { id: 'g1', text: '서희의 외교 담판(강동 6주)', cat: 'khitan' },
          { id: 'g2', text: '양규의 흥화진 항전', cat: 'khitan' },
          { id: 'g3', text: '강감찬의 귀주 대첩', cat: 'khitan' },
          { id: 'g4', text: '윤관의 별무반 편성', cat: 'jurchen' },
          { id: 'g5', text: '동북 9성 축조', cat: 'jurchen' },
          { id: 'g6', text: '기병 중심 여진족 격퇴', cat: 'jurchen' },
          { id: 'g7', text: '강화도 천도·팔만대장경 조판', cat: 'mongol' },
          { id: 'g8', text: '김윤후의 처인성 전투 승리', cat: 'mongol' },
          { id: 'g9', text: '삼별초의 끝까지 이어진 항쟁', cat: 'mongol' }
        ];
        pTemp.activeCards = cards;
        const placed = [...pTemp.buckets.khitan, ...pTemp.buckets.jurchen, ...pTemp.buckets.mongol];
        const rem = cards.filter(c => !placed.includes(c.id));

        body.innerHTML = `
          <!-- 2-1 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m2a?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">2-1. 태조 왕건의 정책 중 <u>가짜 2장</u> 골라내기 ${pTemp.m2a?'✔':''}</h3>
            ${pTemp.m2a ? '<div class="text-xs font-bold text-emerald-700">과거제·노비안검법은 고려 광종, 훈민정음은 조선 세종의 업적이에요!</div>' : `
              <p class="text-xs text-slate-600 mb-2">태조 왕건의 업적이 아닌 카드 <b>2장</b>을 선택한 뒤 확인을 누르세요.</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5 mb-2.5">
                ${wItems.map(x=>{
                  const sel = pTemp.picked.includes(x.id);
                  return `<button onclick="togglePick('${x.id}',2)" class="p-2 rounded-xl border-2 text-xs text-left cursor-pointer ${sel?'bg-rose-100 border-rose-500 font-bold':'bg-amber-50/40 border-amber-200'}">${sel?'❌ ':''}${x.t}</button>`;
                }).join('')}
              </div>
              <button onclick="checkS2A()" class="bg-amber-400 hover:bg-amber-300 font-title text-xs px-4 py-1.5 rounded-xl cursor-pointer">가짜 2장 확인</button>
              ${hintHtml('2a', '복도 한국사 게시판을 확인해 보세요! 과거제를 처음 실시한 왕은 광종이에요.', '가짜 2장: 과거제 최초 실시 및 노비안검법 / 훈민정음 창제')}
            `}
          </div>

          <!-- 2-2 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m2b?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">2-2. 거란 · 여진 · 몽골 외침 심화 분류 (각 3장씩) ${pTemp.m2b?'✔':''}</h3>
            ${pTemp.m2b ? '<div class="text-xs font-bold text-emerald-700">9장 모두 정확히 분류 완료!</div>' : `
              <div class="flex flex-wrap gap-1.5 mb-3">
                ${rem.map(c=>`<button onclick="pTemp.selCard='${c.id}';sfx.click();renderPuzzleBody()" class="px-2.5 py-1.5 rounded-xl border-2 text-xs cursor-pointer ${pTemp.selCard===c.id?'bg-amber-300 border-amber-600 font-bold':'bg-amber-50 border-amber-300'}">${c.text}</button>`).join('')}
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 mb-3">
                ${[{k:'khitan',l:'거란 (3)'},{k:'jurchen',l:'여진 (3)'},{k:'mongol',l:'몽골 (3)'}].map(b=>`
                  <div onclick="placeBucket('${b.k}')" class="rounded-xl border-2 border-dashed border-amber-400 bg-amber-50/50 p-2 min-h-[96px] cursor-pointer">
                    <div class="font-title text-xs text-amber-900 mb-1">🛡️ ${b.l}</div>
                    ${pTemp.buckets[b.k].map(cid=>{
                      const cd = cards.find(x=>x.id===cid);
                      return `<div onclick="event.stopPropagation();removeBucket('${b.k}','${cid}')" class="bg-white border border-amber-300 rounded px-1.5 py-0.5 text-[11px] mb-1 flex justify-between">${cd.text} <span class="text-rose-500 ml-1">✕</span></div>`;
                    }).join('')}
                  </div>
                `).join('')}
              </div>
              <button onclick="checkBuckets(['khitan','jurchen','mongol'], 3, 'm2b')" class="bg-amber-400 font-title text-xs px-4 py-2 rounded-xl cursor-pointer">분류 확인</button>
              ${hintHtml('2b', '서희·양규·강감찬=거란 / 윤관·별무반·동북 9성=여진 / 강화도·김윤후·삼별초=몽골', '각 칸에 정확히 3장씩 들어가야 해요!')}
            `}
          </div>

          <!-- 2-3 -->
          <div class="rounded-2xl border-2 p-4 ${pTemp.m2c?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-base mb-2">2-3. 전시대 4자리 숫자 자물쇠 해제 ${pTemp.m2c?'✔':''}</h3>
            ${pTemp.m2c ? '<div class="text-xs font-bold text-emerald-700">자물쇠 비밀번호 [6983] 해제 완료!</div>' : `
              <div class="text-xs bg-amber-50 border border-amber-200 rounded-xl p-2.5 mb-2 space-y-1">
                <div>① 서희가 거란과의 외교 담판으로 얻어낸 강동 <b>[ ? ]</b>주</div>
                <div>② 윤관이 여진을 물리치고 쌓은 동북 <b>[ ? ]</b>성</div>
                <div>③ 몽골의 침입을 부처의 힘으로 막으려 새긴 <b>[ ? ]</b>만대장경</div>
                <div>④ 개경 환도에 반대해 진도·제주도에서 끝까지 항쟁한 <b>[ ? ]</b>별초</div>
              </div>
              <div class="flex items-center gap-2">
                <input value="${pTemp.inputs.code2||''}" oninput="pTemp.inputs.code2=this.value" maxlength="4" placeholder="숫자 4자리" class="w-32 text-center font-title text-lg tracking-widest rounded-xl border-2 border-amber-400 px-2 py-1"/>
                <button onclick="checkS2C()" class="bg-amber-400 hover:bg-amber-300 font-title text-xs px-4 py-2 rounded-xl cursor-pointer">자물쇠 확인</button>
              </div>
              ${hintHtml('2c', '위 문장의 빈칸 숫자 4개를 순서대로 이어 적으세요!', '6, 9, 8, 3 → 6983')}
            `}
          </div>

          ${pTemp.m2a && pTemp.m2b && pTemp.m2c ? `<button onclick="completeStage('s2',2)" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 전시대 열고 단서 ② 획득!</button>` : ''}
        `;
      }

      /* -------------------- 3단계: 조선 시대 (심화 4미션) -------------------- */
      else if (currentPuzzle === 's3') {
        badge.textContent = "3단계 · 조선 시대 (총 4개 잠금)";
        title.textContent = "📜 조선 비밀 서가";
        if (state.solved.s3) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800 text-lg">✔ 이미 해결한 서가예요!<br/><span class="text-sm font-body">${getClueData(3).text}</span></div>`;
          return;
        }
        const fEvs = [
          { id: 'f3', l: '조선 건국' },
          { id: 'f1', l: '위화도 회군' },
          { id: 'f2', l: '선죽교 사건' }
        ];
        const oxQs = [
          { id: 'q1', q: '양반·중인·상민·천민의 신분 질서가 자리 잡았다.', ans: 'O' },
          { id: 'q2', q: '삼강오륜과 조상에 대한 제사, 효와 충을 중시하였다.', ans: 'O' },
          { id: 'q3', q: '노비도 신분과 상관없이 누구나 자유롭게 과거 시험을 봐서 관리가 되었다.', ans: 'X' },
          { id: 'q4', q: '상민은 주로 농사·수공업·상업에 종사하며 나라에 세금을 냈다.', ans: 'O' }
        ];
        const wCards = [
          { id: 'w1', text: '이순신의 한산도 대첩·거북선', cat: 'imjin' },
          { id: 'w2', text: '의병 활약·권율의 행주 대첩', cat: 'imjin' },
          { id: 'w3', text: '조총을 앞세운 일본의 대규모 침략', cat: 'imjin' },
          { id: 'w4', text: '인조의 남한산성 47일 항전', cat: 'byeongja' },
          { id: 'w5', text: '삼전도의 굴욕', cat: 'byeongja' },
          { id: 'w6', text: '청나라 침략과 주화파·척화파 대립', cat: 'byeongja' }
        ];
        pTemp.activeOX = oxQs;
        pTemp.activeCards = wCards;
        const placed = [...pTemp.buckets.imjin, ...pTemp.buckets.byeongja];
        const rem = wCards.filter(c => !placed.includes(c.id));
        const silhak = [
          { l: "거중기 설계 · 《목민심서》 저술", r: "정약용" },
          { l: "《열하일기》 · 수레와 선박 이용 주장", r: "박지원" },
          { l: "《북학의》 · 상공업과 적당한 소비 강조", r: "박제가" }
        ];

        body.innerHTML = `
          <!-- 3-1 -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m3a?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-2">3-1. 조선 건국 순서 배열 & 건국 인물 입력 ${pTemp.m3a?'✔':''}</h3>
            ${pTemp.m3a ? '<div class="text-xs font-bold text-emerald-700">위화도 회군 → 선죽교 사건 → 조선 건국 완료! (이성계)</div>' : `
              <p class="text-xs text-slate-600 mb-1.5">① 조선 건국 과정을 <b>시간 순서대로(1→3)</b> 클릭하세요.</p>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-1.5 mb-2.5">
                ${fEvs.map(e => {
                  const idx = pTemp.order.indexOf(e.id);
                  return `<button onclick="toggleOrder('${e.id}')" class="p-2.5 rounded-xl border-2 text-left text-xs flex justify-between items-center cursor-pointer ${idx>=0?'bg-amber-100 border-amber-500 font-bold':'bg-amber-50/40 border-amber-200'}">
                    <span>${e.l}</span>${idx>=0?`<span class="w-5 h-5 rounded-full bg-amber-500 text-white font-title flex items-center justify-center shrink-0">${idx+1}</span>`:''}
                  </button>`;
                }).join('')}
              </div>
              <div class="flex flex-wrap items-center gap-2 text-xs">
                <span>② 위화도 회군을 이끌고 조선을 건국한 인물은:</span>
                <input value="${pTemp.inputs.founder||''}" oninput="pTemp.inputs.founder=this.value" placeholder="세 글자 (○○○)" class="w-28 rounded-lg border-2 border-amber-300 px-2 py-1"/>
                <button onclick="checkS3A()" class="bg-amber-400 font-title px-3 py-1.5 rounded-lg cursor-pointer">확인</button>
                <button onclick="pTemp.order=[];renderPuzzleBody()" class="bg-slate-200 font-title px-2.5 py-1.5 rounded-lg cursor-pointer">순서 초기화</button>
              </div>
              ${hintHtml('3a', '군사를 돌린 뒤(위화도 회군), 고려를 지키려던 정몽주가 선죽교에서 피살되고, 마침내 새 나라가 세워졌어요.', '순서: 위화도 회군 → 선죽교 사건 → 조선 건국 / 건국 인물: 이성계')}
            `}
          </div>

          <!-- 3-2 -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m3b?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-2">3-2. 유교 질서에 따른 조선 사회 OX 퀴즈 (4문항) ${pTemp.m3b?'✔':''}</h3>
            ${pTemp.m3b ? '<div class="text-xs font-bold text-emerald-700">유교 질서 OX 4문항 모두 정답!</div>' : `
              <div class="space-y-1.5 mb-2.5">
                ${oxQs.map(item=>`
                  <div class="flex items-center justify-between gap-2 bg-amber-50/50 border border-amber-200 rounded-xl px-2.5 py-1.5 text-xs">
                    <span class="flex-1">${item.q}</span>
                    <div class="flex gap-1 shrink-0">
                      <button onclick="pTemp.ox['${item.id}']='O';sfx.click();renderPuzzleBody()" class="w-8 h-7 rounded-lg font-title border cursor-pointer ${pTemp.ox[item.id]==='O'?'bg-emerald-500 text-white border-emerald-600':'bg-white border-amber-300'}">O</button>
                      <button onclick="pTemp.ox['${item.id}']='X';sfx.click();renderPuzzleBody()" class="w-8 h-7 rounded-lg font-title border cursor-pointer ${pTemp.ox[item.id]==='X'?'bg-rose-500 text-white border-rose-600':'bg-white border-amber-300'}">X</button>
                    </div>
                  </div>
                `).join('')}
              </div>
              <button onclick="checkOX('m3b')" class="bg-amber-400 font-title text-xs px-4 py-1.5 rounded-lg cursor-pointer">OX 정답 확인</button>
            `}
          </div>

          <!-- 3-3 -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m3c?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-2">3-3. 임진왜란 vs 병자호란 심화 분류 (각 3장) ${pTemp.m3c?'✔':''}</h3>
            ${pTemp.m3c ? '<div class="text-xs font-bold text-emerald-700">왜란·호란 6장 분류 완료!</div>' : `
              <div class="flex flex-wrap gap-1.5 mb-2">
                ${rem.map(c=>`<button onclick="pTemp.selCard='${c.id}';sfx.click();renderPuzzleBody()" class="px-2 py-1 rounded-lg border-2 text-xs cursor-pointer ${pTemp.selCard===c.id?'bg-amber-300 border-amber-600 font-bold':'bg-amber-50 border-amber-300'}">${c.text}</button>`).join('')}
              </div>
              <div class="grid grid-cols-2 gap-2 mb-2">
                ${[{k:'imjin',l:'⚔️ 임진왜란 (3)'},{k:'byeongja',l:'❄️ 병자호란 (3)'}].map(b=>`
                  <div onclick="placeBucket('${b.k}')" class="rounded-xl border-2 border-dashed border-amber-400 bg-amber-50/50 p-2 min-h-[84px] cursor-pointer">
                    <div class="font-title text-xs mb-1">${b.l}</div>
                    ${pTemp.buckets[b.k].map(cid=>{
                      const cd = wCards.find(x=>x.id===cid);
                      return `<div onclick="event.stopPropagation();removeBucket('${b.k}','${cid}')" class="bg-white border rounded px-1.5 py-0.5 text-[11px] mb-1 flex justify-between">${cd.text} <span class="text-rose-500">✕</span></div>`;
                    }).join('')}
                  </div>
                `).join('')}
              </div>
              <button onclick="checkBuckets(['imjin','byeongja'], 3, 'm3c')" class="bg-amber-400 font-title text-xs px-3 py-1.5 rounded-lg cursor-pointer">분류 확인</button>
            `}
          </div>

          <!-- 3-4 -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m3d?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-2">3-4. 영조·정조 & 조선 후기 실학자 3인 ${pTemp.m3d?'✔':''}</h3>
            ${pTemp.m3d ? '<div class="text-xs font-bold text-emerald-700">실학자 3인 매칭 + 탕평책 · 수원 화성 완료!</div>' : `
              <div class="grid grid-cols-2 gap-2 mb-3">
                <div class="space-y-1.5">
                  ${silhak.map((p,i)=>`<button onclick="pTemp.selL='s'+${i};sfx.click();renderPuzzleBody()" class="w-full p-2 rounded-xl border-2 text-xs text-left cursor-pointer ${pTemp.matched['s'+i]?'bg-emerald-100 border-emerald-400':pTemp.selL==='s'+i?'bg-amber-200 border-amber-500 font-bold':'bg-amber-50 border-amber-200'}">${pTemp.matched['s'+i]?'✔ ':''}${p.l}</button>`).join('')}
                </div>
                <div class="space-y-1.5">
                  ${[2,0,1].map(ri=>`<button onclick="matchPair('s',${ri},3,null)" class="w-full p-2 rounded-xl border-2 text-xs font-title cursor-pointer ${pTemp.matched['s'+ri]?'bg-emerald-100 border-emerald-400':'bg-white border-amber-300'}">${silhak[ri].r}</button>`).join('')}
                </div>
              </div>
              <div class="space-y-2 text-xs">
                <div>① 영조·정조가 붕당 대립을 줄이려 인재를 고루 등용한 정책: <input value="${pTemp.inputs.tang||''}" oninput="pTemp.inputs.tang=this.value" placeholder="세 글자" class="w-24 rounded border-2 border-amber-300 px-2 py-0.5"/></div>
                <div>② 정조가 정약용의 거중기를 이용해 계획적으로 쌓은 성: <input value="${pTemp.inputs.hwas||''}" oninput="pTemp.inputs.hwas=this.value" placeholder="네 글자" class="w-24 rounded border-2 border-amber-300 px-2 py-0.5"/></div>
                <button onclick="checkS3D()" class="bg-amber-400 font-title text-xs px-3 py-1.5 rounded-lg cursor-pointer">3-4 확인</button>
              </div>
              ${hintHtml('3d', '전시실의 [조선 실학자 안내판]을 조사해 보세요! 초성: ㅌㅍㅊ / ㅅㅇㅎㅅ', '정약용(거중기)·박지원(열하일기)·박제가(북학의) / 탕평책 / 수원 화성')}
            `}
          </div>
          ${pTemp.m3a && pTemp.m3b && pTemp.m3c && pTemp.m3d ? `<button onclick="completeStage('s3',3)" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 서가 열고 단서 ③ 획득!</button>` : ''}
        `;
      }

      /* -------------------- 4단계-A: 개항기·을미사변·아관파천 (연도 숨김!) -------------------- */
      else if (currentPuzzle === 's4a') {
        badge.textContent = "4단계 · 파일함 A (비밀 문서고 · 연도 비공개)";
        title.textContent = "🗂️ 개항기 · 을미사변 · 아관파천";
        if (state.solved.s4a) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800">✔ 파일함 4-A 해제 완료!</div>`;
          return;
        }
        // 요청 반영: 연도를 완전히 숨김!
        const evs = [
          { id: 'e3', l: '강화도 조약', d: '운요호 사건을 계기로 맺은 최초의 근대적·불평등 조약' },
          { id: 'e1', l: '병인양요', d: '천주교 박해를 구실로 한 침략과 외규장각 의궤 약탈' },
          { id: 'e5', l: '아관파천', d: '신변 위협을 느낀 고종이 외국 공사관으로 거처를 옮긴 사건' },
          { id: 'e2', l: '신미양요', d: '제너럴 셔먼호 사건을 구실로 한 침략과 광성보 항전' },
          { id: 'e4', l: '을미사변', d: '경복궁에 침입해 명성황후를 시해한 충격적 사건' }
        ];
        const nationPairs = [
          { l: "병인양요 (양헌수·정족산성)", r: "프랑스" },
          { l: "신미양요 (어재연·광성보)", r: "미국" },
          { l: "강화도 조약 (불평등 개항)", r: "일본 (조약)" },
          { l: "을미사변 (명성황후 시해)", r: "일본 (시해)" },
          { l: "아관파천 (고종의 피신처)", r: "러시아" }
        ];
        body.innerHTML = `
          <div class="rounded-2xl border-2 p-4 ${pTemp.m4a1?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm sm:text-base mb-2">1. 개항 전후 5개 사건 시간순 배열 (연도 숨김!) ${pTemp.m4a1?'✔':''}</h3>
            ${pTemp.m4a1 ? '<div class="text-xs font-bold text-emerald-700">병인양요 → 신미양요 → 강화도 조약 → 을미사변 → 아관파천 완료!</div>' : `
              <p class="text-xs text-slate-600 mb-2">연도 표시가 지워져 있어요! 역사적 흐름을 떠올리며 <b>1→5 순서대로</b> 클릭하세요.</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-2.5">
                ${evs.map(e => {
                  const idx = pTemp.order.indexOf(e.id);
                  return `<button onclick="toggleOrder('${e.id}')" class="p-2.5 rounded-xl border-2 text-left text-xs cursor-pointer ${idx>=0?'bg-amber-100 border-amber-500':'bg-amber-50/40 border-amber-200'}">
                    <div class="flex justify-between items-center"><b>${e.l}</b>${idx>=0?`<span class="w-5 h-5 rounded-full bg-amber-500 text-white font-title flex items-center justify-center">${idx+1}</span>`:''}</div>
                    <div class="text-slate-600 mt-0.5">${e.d}</div>
                  </button>`;
                }).join('')}
              </div>
              <div class="flex gap-2">
                <button onclick="checkOrder4A()" class="bg-amber-400 hover:bg-amber-300 font-title text-xs px-4 py-2 rounded-xl cursor-pointer">순서 확인</button>
                <button onclick="pTemp.order=[];renderPuzzleBody()" class="bg-slate-200 font-title text-xs px-3 py-2 rounded-xl cursor-pointer">초기화</button>
              </div>
              ${hintHtml('4a1', '흥선 대원군 시절의 두 양요(프랑스→미국)가 먼저 일어나고, 이후 개항(강화도 조약)이 이어져요. 을미사변 때문에 위협을 느낀 고종이 아관파천을 단행했어요!', '병인양요 → 신미양요 → 강화도 조약 → 을미사변 → 아관파천')}
            `}
          </div>

          <div class="rounded-2xl border-2 p-4 ${pTemp.m4a2?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm sm:text-base mb-2">2. 각 사건의 상대국 연결하기 (5쌍) ${pTemp.m4a2?'✔':''}</h3>
            ${pTemp.m4a2 ? '<div class="text-xs font-bold text-emerald-700">상대국 5쌍 모두 연결 완료!</div>' : `
              <div class="grid grid-cols-2 gap-2">
                <div class="space-y-1.5">
                  ${nationPairs.map((p,i)=>`<button onclick="pTemp.selL='n'+${i};sfx.click();renderPuzzleBody()" class="w-full p-2 rounded-xl border-2 text-xs text-left cursor-pointer ${pTemp.matched['n'+i]?'bg-emerald-100 border-emerald-400':pTemp.selL==='n'+i?'bg-amber-200 border-amber-500 font-bold':'bg-amber-50 border-amber-200'}">${pTemp.matched['n'+i]?'✔ ':''}${p.l}</button>`).join('')}
                </div>
                <div class="space-y-1.5">
                  ${[4,1,0,3,2].map(ri=>`<button onclick="matchPair('n',${ri},5,'m4a2')" class="w-full p-2 rounded-xl border-2 text-xs font-title cursor-pointer ${pTemp.matched['n'+ri]?'bg-emerald-100 border-emerald-400':'bg-white border-amber-300'}">${nationPairs[ri].r}</button>`).join('')}
                </div>
              </div>
              ${hintHtml('4a2', '아관(俄館)은 러시아 공사관을 뜻해요! 병인=프랑스, 신미=미국이에요.', '병인-프랑스 / 신미-미국 / 강화도·을미-일본 / 아관파천-러시아')}
            `}
          </div>
          ${pTemp.m4a1 && pTemp.m4a2 ? `<button onclick="completeStage4Part('s4a')" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 파일함 4-A 해제!</button>` : ''}
        `;
      }

      /* -------------------- 4단계-B: 일제 10년별 통치 · 3.1 운동 · 임시 정부 -------------------- */
      else if (currentPuzzle === 's4b') {
        badge.textContent = "4단계 · 파일함 B (비밀 문서고)";
        title.textContent = "🗂️ 일제 10년별 통치 · 3.1 운동 · 임시 정부";
        if (state.solved.s4b) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800">✔ 파일함 4-B 해제 완료!</div>`;
          return;
        }
        const cards = [
          { id: 'p1', text: '헌병 경찰제·조선 태형령', cat: 'd1910' },
          { id: 'p2', text: '제복 입고 칼을 찬 교사', cat: 'd1910' },
          { id: 'p3', text: '토지 조사 사업 실시', cat: 'd1910' },
          { id: 'p4', text: '보통 경찰제(경찰 수·예산 급증)', cat: 'd1920' },
          { id: 'p5', text: '산미 증식 계획(쌀 수탈)', cat: 'd1920' },
          { id: 'p6', text: '한글 신문 허용(심한 검열·삭제)', cat: 'd1920' },
          { id: 'p7', text: '창씨개명·신사 참배 강요', cat: 'd1930' },
          { id: 'p8', text: '황국 신민 서사 암송', cat: 'd1930' },
          { id: 'p9', text: '한글 교육 금지·징병·징용', cat: 'd1930' }
        ];
        pTemp.activeCards = cards;
        const placed = [...pTemp.buckets.d1910, ...pTemp.buckets.d1920, ...pTemp.buckets.d1930];
        const rem = cards.filter(c => !placed.includes(c.id));
        body.innerHTML = `
          <!-- 4-B-1 -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m4b1?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-2">1. 일제 10년별 통치 정책 심화 분류 (각 3장씩) ${pTemp.m4b1?'✔':''}</h3>
            ${pTemp.m4b1 ? '<div class="text-xs font-bold text-emerald-700">1910 무단 / 1920 문화 / 1930~40 민족 말살 9장 분류 완료!</div>' : `
              <div class="flex flex-wrap gap-1.5 mb-2">
                ${rem.map(c=>`<button onclick="pTemp.selCard='${c.id}';sfx.click();renderPuzzleBody()" class="px-2 py-1 rounded-lg border-2 text-xs cursor-pointer ${pTemp.selCard===c.id?'bg-amber-300 border-amber-600 font-bold':'bg-amber-50 border-amber-300'}">${c.text}</button>`).join('')}
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-1.5 mb-2">
                ${[{k:'d1910',l:'1910 무단 통치 (3)'},{k:'d1920',l:'1920 문화 통치 (3)'},{k:'d1930',l:'1930~40 민족 말살 (3)'}].map(b=>`
                  <div onclick="placeBucket('${b.k}')" class="rounded-xl border-2 border-dashed border-amber-400 bg-amber-50/50 p-2 min-h-[88px] cursor-pointer">
                    <div class="font-title text-[11px] mb-1">${b.l}</div>
                    ${pTemp.buckets[b.k].map(cid=>{
                      const cd = cards.find(x=>x.id===cid);
                      return `<div onclick="event.stopPropagation();removeBucket('${b.k}','${cid}')" class="bg-white border rounded px-1.5 py-0.5 text-[10px] mb-1 flex justify-between">${cd.text} <span class="text-rose-500 ml-1">✕</span></div>`;
                    }).join('')}
                  </div>
                `).join('')}
              </div>
              <button onclick="checkBuckets(['d1910','d1920','d1930'], 3, 'm4b1')" class="bg-amber-400 font-title text-xs px-3 py-1.5 rounded-lg cursor-pointer">분류 확인</button>
              ${hintHtml('4b1', '경제 수탈: 1910년대는 토지 조사 사업, 1920년대는 산미 증식 계획, 1930~40년대는 전쟁 물자·인력 강제 동원(징병·징용)이에요!', '각 서랍에 3장씩 들어가요!')}
            `}
          </div>

          <!-- 4-B-2 -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m4b2?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-2">2. 3.1 운동의 의의와 영향 — <u>틀린 설명</u> 1개 찾기 ${pTemp.m4b2?'✔':''}</h3>
            ${pTemp.m4b2 ? '<div class="text-xs font-bold text-emerald-700">3.1 운동 직후 바로 광복한 것이 아니라, 독립운동의 새 출발점이 되었어요!</div>' : `
              <div class="grid grid-cols-1 gap-1.5 text-xs">
                <button onclick="triggerWrongPenalty('맞는 설명이에요! 3.1 운동의 의의를 다시 생각해 보세요.')" class="p-2 rounded-xl border border-amber-200 text-left cursor-pointer hover:bg-amber-50">① 학생·농민·상인 등 온 겨레가 참여해 국내외로 퍼진 평화적 만세 운동이었다.</button>
                <button onclick="triggerWrongPenalty('맞는 설명이에요! 3.1 운동의 의의를 다시 생각해 보세요.')" class="p-2 rounded-xl border border-amber-200 text-left cursor-pointer hover:bg-amber-50">② 일제가 무단 통치에서 기만적인 문화 통치로 통치 방식을 바꾸는 계기가 되었다.</button>
                <button onclick="triggerWrongPenalty('맞는 설명이에요! 3.1 운동의 의의를 다시 생각해 보세요.')" class="p-2 rounded-xl border border-amber-200 text-left cursor-pointer hover:bg-amber-50">③ 독립운동을 체계적으로 이끌기 위한 임시 정부 수립의 직접적 계기가 되었다.</button>
                <button onclick="sfx.correct();pTemp.m4b2=true;renderPuzzleBody()" class="p-2 rounded-xl border border-amber-200 text-left cursor-pointer hover:bg-amber-50">④ 일제가 즉시 항복을 선언하여 곧바로 8.15 광복을 맞이하게 되었다.</button>
              </div>
            `}
          </div>

          <!-- 4-B-3 (요청 반영: placeholder = 대한민국OOOO, 표현 완화) -->
          <div class="rounded-2xl border-2 p-3.5 ${pTemp.m4b3?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm mb-1.5">3. 3.1 운동 직후 독립운동을 이끌기 위해 상하이에 세워진 기관은? ${pTemp.m4b3?'✔':''}</h3>
            ${pTemp.m4b3 ? '<div class="text-xs font-bold text-emerald-700">대한민국 임시 정부</div>' : `
              <div class="flex flex-wrap gap-2">
                <input value="${pTemp.inputs.imsi||''}" oninput="pTemp.inputs.imsi=this.value" placeholder="대한민국OOOO" class="rounded-lg border-2 border-amber-300 px-2.5 py-1 text-xs w-44"/>
                <button onclick="checkImsi()" class="bg-amber-400 font-title text-xs px-3 py-1 rounded-lg cursor-pointer">확인</button>
              </div>
              ${hintHtml('4b3', '상하이에 세워진 우리나라의 임시 정부예요. (초성: ㄷㅎㅁㄱ ㅇㅅㅈㅂ)', '정답: 대한민국 임시 정부')}
            `}
          </div>
          ${pTemp.m4b1 && pTemp.m4b2 && pTemp.m4b3 ? `<button onclick="completeStage4Part('s4b')" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 파일함 4-B 해제!</button>` : ''}
        `;
      }

      /* -------------------- 4단계-C: 독립운동 단체 · 인물 · 저항 시인 2인 -------------------- */
      else if (currentPuzzle === 's4c') {
        badge.textContent = "4단계 · 파일함 C (비밀 문서고)";
        title.textContent = "🗂️ 독립운동 단체 · 인물 · 저항 시인 2인";
        if (state.solved.s4c) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800">✔ 파일함 4-C 해제 완료!</div>`;
          return;
        }
        const pairs = [
          { l: "김구 조직 · 이봉창·윤봉길의 의거 전개", r: "한인애국단" },
          { l: "김원봉 조직 · 조선총독부·동양척식주식회사 등 의거", r: "의열단" },
          { l: "민족의 자긍심을 일깨운 역사 연구 (《조선상고사》 등)", r: "신채호" },
          { l: "한글날 제정 · 《우리말 큰사전》 편찬 추진", r: "조선어학회" },
          { l: "저항 시인: 〈서시〉 · 〈별 헤는 밤〉", r: "윤동주" },
          { l: "저항 시인: 〈광야〉 · 〈청포도〉 (의열단 · 수감 번호 264)", r: "이육사" }
        ];
        body.innerHTML = `
          <div class="rounded-2xl border-2 p-4 ${pTemp.m4c1?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm sm:text-base mb-2">1. 독립운동 단체 · 인물 · 시인 연결 (6쌍) ${pTemp.m4c1?'✔':''}</h3>
            ${pTemp.m4c1 ? '<div class="text-xs font-bold text-emerald-700">6쌍 모두 정확히 연결 완료!</div>' : `
              <div class="grid grid-cols-2 gap-2">
                <div class="space-y-1.5">
                  ${pairs.map((p,i)=>`<button onclick="pTemp.selL='c'+${i};sfx.click();renderPuzzleBody()" class="w-full p-2 rounded-xl border-2 text-left text-xs cursor-pointer ${pTemp.matched['c'+i]?'bg-emerald-100 border-emerald-400':pTemp.selL==='c'+i?'bg-amber-200 border-amber-500 font-bold':'bg-amber-50 border-amber-200'}">${pTemp.matched['c'+i]?'✔ ':''}${p.l}</button>`).join('')}
                </div>
                <div class="space-y-1.5">
                  ${[3,0,5,1,4,2].map(ri=>`<button onclick="matchPair('c',${ri},6,'m4c1')" class="w-full p-2 rounded-xl border-2 font-title text-xs sm:text-sm cursor-pointer ${pTemp.matched['c'+ri]?'bg-emerald-100 border-emerald-400':'bg-white border-amber-300'}">${pairs[ri].r}</button>`).join('')}
                </div>
              </div>
              ${hintHtml('4c1', '김구=한인애국단, 김원봉=의열단, 〈서시〉=윤동주, 〈광야〉=이육사', '《우리말 큰사전》=조선어학회, 민족 역사 연구(《조선상고사》)=신채호')}
            `}
          </div>

          <div class="rounded-2xl border-2 p-4 ${pTemp.m4c2?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm sm:text-base mb-2">2. 한인애국단 의거 인물 추리 ${pTemp.m4c2?'✔':''}</h3>
            ${pTemp.m4c2 ? '<div class="text-xs font-bold text-emerald-700">윤봉길 · 이봉창 의사 의거 확인 완료!</div>' : `
              <div class="space-y-2.5 text-xs">
                <div>① 상하이 훙커우 공원에서 일본군 수뇌부를 향해 의거를 일으킨 한인애국단 단원: <input value="${pTemp.inputs.yoon||''}" oninput="pTemp.inputs.yoon=this.value" placeholder="세 글자" class="w-24 rounded border-2 border-amber-300 px-2 py-0.5"/></div>
                <div>② 일본 도쿄에서 일왕(일본 국왕)이 탄 마차를 향해 폭탄을 던진 한인애국단 단원: <input value="${pTemp.inputs.bong||''}" oninput="pTemp.inputs.bong=this.value" placeholder="세 글자" class="w-24 rounded border-2 border-amber-300 px-2 py-0.5"/></div>
                <button onclick="checkS4C2()" class="bg-amber-400 hover:bg-amber-300 font-title px-4 py-1.5 rounded-xl cursor-pointer">인물 추리 확인</button>
              </div>
              ${hintHtml('4c2', '문서고 작업대의 사료 메모를 확인해 보세요! 한인애국단 두 의사의 초성은 ㅇㅂㄱ / ㅇㅂㅊ 이에요.', '① 윤봉길 ② 이봉창')}
            `}
          </div>
          ${pTemp.m4c1 && pTemp.m4c2 ? `<button onclick="completeStage4Part('s4c')" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 파일함 4-C 해제!</button>` : ''}
        `;
      }

      /* -------------------- 5단계: 광복 ~ 6.25 전쟁 (연도 숨김 + OX 심화) -------------------- */
      else if (currentPuzzle === 's5') {
        badge.textContent = "5단계 · 광복 ~ 6.25 전쟁 (연도 비공개)";
        title.textContent = "📚 도서관 광복·6.25 평화 서가";
        if (state.solved.s5) {
          body.innerHTML = `<div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-5 text-center font-title text-emerald-800">✔ 5단계 완료! 이제 도서관 [김진서 선생님]에게 말을 걸어보세요!</div>`;
          return;
        }
        // 연도 완전 숨김!
        const evs = [
          { id: 'k3', l: '6.25 전쟁 발발', d: '북한군의 기습 남침으로 동족상잔의 비극 시작' },
          { id: 'k1', l: '8.15 광복', d: '35년간의 일제 강점기에서 벗어나 주권을 되찾음' },
          { id: 'k6', l: '정전 협정 체결', d: '전쟁을 잠시 멈추기로 합의하며 휴전선 형성' },
          { id: 'k4', l: '낙동강 방어선 사수', d: '국군과 유엔군이 부산 인근까지 밀렸으나 끝까지 지켜냄' },
          { id: 'k2', l: '대한민국 정부 수립', d: '5.10 총선거와 제헌 헌법 제정 뒤 민주 공화국 출범' },
          { id: 'k5', l: '인천 상륙 작전·서울 수복', d: '허리를 찌르는 대반격 작전 성공으로 서울을 되찾음' }
        ];
        const ox5 = [
          { id: 'o1', q: '6.25 전쟁 발발 직후 유엔(UN)은 유엔군 파병을 결정해 대한민국을 도왔다.', ans: 'O' },
          { id: 'o2', q: '인천 상륙 작전의 성공으로 국군과 유엔군은 전세를 뒤집고 서울을 수복하였다.', ans: 'O' },
          { id: 'o3', q: '정전 협정은 남북이 완전히 통일하여 전쟁을 영구히 끝낸 평화 조약이다.', ans: 'X' }
        ];
        pTemp.activeOX = ox5;
        body.innerHTML = `
          <div class="rounded-2xl border-2 p-4 ${pTemp.m5a?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm sm:text-base mb-2">1. 광복 ~ 6.25 전쟁 6개 사건 시간순 배열 (연도 숨김!) ${pTemp.m5a?'✔':''}</h3>
            ${pTemp.m5a ? '<div class="text-xs font-bold text-emerald-700">광복 → 정부 수립 → 6.25 발발 → 낙동강 방어선 → 인천 상륙 작전 → 정전 협정 완료!</div>' : `
              <p class="text-xs text-slate-600 mb-2">도서관 [현대사 참고 서가]도 참고할 수 있어요! <b>1→6 순서대로</b> 클릭하세요.</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-2.5">
                ${evs.map(e => {
                  const idx = pTemp.order.indexOf(e.id);
                  return `<button onclick="toggleOrder('${e.id}')" class="p-2.5 rounded-xl border-2 text-left text-xs cursor-pointer ${idx>=0?'bg-amber-100 border-amber-500':'bg-amber-50/40 border-amber-200'}">
                    <div class="flex justify-between items-center"><b>${e.l}</b>${idx>=0?`<span class="w-5 h-5 rounded-full bg-amber-500 text-white font-title flex items-center justify-center">${idx+1}</span>`:''}</div>
                    <div class="text-slate-600 mt-0.5">${e.d}</div>
                  </button>`;
                }).join('')}
              </div>
              <div class="flex gap-2">
                <button onclick="checkOrder5A()" class="bg-amber-400 hover:bg-amber-300 font-title text-xs px-4 py-2 rounded-xl cursor-pointer">순서 확인</button>
                <button onclick="pTemp.order=[];renderPuzzleBody()" class="bg-slate-200 font-title text-xs px-3 py-2 rounded-xl cursor-pointer">초기화</button>
              </div>
              ${hintHtml('5a', '광복 후 정부가 세워지고, 전쟁이 일어나 낙동강까지 밀린 뒤 인천 상륙 작전으로 반격했어요.', '8.15 광복 → 정부 수립 → 6.25 발발 → 낙동강 방어선 → 인천 상륙 작전 → 정전 협정')}
            `}
          </div>

          <div class="rounded-2xl border-2 p-4 ${pTemp.m5b?'bg-emerald-50 border-emerald-300':'bg-white border-amber-200'}">
            <h3 class="font-title text-sm sm:text-base mb-2">2. 6.25 전쟁 핵심 OX 퀴즈 (3문항) ${pTemp.m5b?'✔':''}</h3>
            ${pTemp.m5b ? '<div class="text-xs font-bold text-emerald-700">3문항 모두 정답! 정전 협정은 전쟁을 잠시 멈춘 휴전 상태예요.</div>' : `
              <div class="space-y-1.5 mb-2.5">
                ${ox5.map(item=>`
                  <div class="flex items-center justify-between gap-2 bg-amber-50/50 border border-amber-200 rounded-xl px-2.5 py-1.5 text-xs">
                    <span class="flex-1">${item.q}</span>
                    <div class="flex gap-1 shrink-0">
                      <button onclick="pTemp.ox['${item.id}']='O';sfx.click();renderPuzzleBody()" class="w-8 h-7 rounded-lg font-title border cursor-pointer ${pTemp.ox[item.id]==='O'?'bg-emerald-500 text-white border-emerald-600':'bg-white border-amber-300'}">O</button>
                      <button onclick="pTemp.ox['${item.id}']='X';sfx.click();renderPuzzleBody()" class="w-8 h-7 rounded-lg font-title border cursor-pointer ${pTemp.ox[item.id]==='X'?'bg-rose-500 text-white border-rose-600':'bg-white border-amber-300'}">X</button>
                    </div>
                  </div>
                `).join('')}
              </div>
              <button onclick="checkOX('m5b')" class="bg-amber-400 font-title text-xs px-4 py-1.5 rounded-lg cursor-pointer">OX 정답 확인</button>
            `}
          </div>
          ${pTemp.m5a && pTemp.m5b ? `<button onclick="completeStage5()" class="w-full bg-amber-400 hover:bg-amber-300 font-title text-lg py-3 rounded-2xl shadow cursor-pointer">🔓 5단계 평화 서가 해제!</button>` : ''}
        `;
      }
    }

    // 퍼즐 공용 & 단계별 채점 함수들
    function matchPair(prefix, ri, total, doneFlag) {
      if (!pTemp.selL || !pTemp.selL.startsWith(prefix)) return showToast("먼저 왼쪽 항목을 눌러주세요!");
      const li = parseInt(pTemp.selL.slice(1), 10);
      if (li === ri) {
        sfx.correct();
        pTemp.matched[prefix + ri] = true;
        pTemp.selL = null;
        const cnt = Object.keys(pTemp.matched).filter(k => k.startsWith(prefix)).length;
        if (cnt === total && doneFlag) pTemp[doneFlag] = true;
        renderPuzzleBody();
      } else {
        triggerWrongPenalty("짝이 맞지 않아요! 다시 생각해 볼까요?");
      }
    }
    function togglePick(id, maxCount) {
      sfx.click();
      if (pTemp.picked.includes(id)) pTemp.picked = pTemp.picked.filter(x => x !== id);
      else if (pTemp.picked.length < maxCount) pTemp.picked.push(id);
      else showToast(`최대 ${maxCount}장까지만 선택할 수 있어요!`);
      renderPuzzleBody();
    }
    function checkOX(flag) {
      const qs = pTemp.activeOX || [];
      const allAnswered = qs.every(q => pTemp.ox[q.id]);
      if (!allAnswered) return showToast("모든 문항의 O 또는 X를 선택해 주세요!");
      const allRight = qs.every(q => pTemp.ox[q.id] === q.ans);
      if (allRight) { sfx.correct(); pTemp[flag] = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("틀린 문항이 있어요! 내용을 다시 꼼꼼히 읽어보세요."); }
    }
    function checkS1B() {
      const h = norm(pTemp.inputs.hong);
      const l = norm(pTemp.inputs.law8);
      if (h === '홍익인간' && ['8조법','팔조법','8조금법','팔조금법','8조'].includes(l) && pTemp.inputs.g1q === '4') {
        sfx.correct(); pTemp.m1b = true; renderPuzzleBody();
      } else {
        triggerWrongPenalty("건국 이념(홍익인간), 법(8조법), 틀린 설명 고르기를 다시 확인해 보세요!");
      }
    }
    function checkS1D() {
      const d = norm(pTemp.inputs.dae);
      const h = norm(pTemp.inputs.haedong);
      if (d === '대조영' && h === '해동성국') { sfx.correct(); pTemp.m1d = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("교실 칠판의 발해 메모를 다시 확인해 볼까요?"); }
    }
    function checkS2A() {
      const s = [...pTemp.picked].sort().join(',');
      if (s === 'w3,w6') { sfx.correct(); pTemp.m2a = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("왕건이 아닌 다른 왕(광종·세종)의 업적 2장을 찾아보세요!"); }
    }
    function checkS2C() {
      if (norm(pTemp.inputs.code2) === '6983') { sfx.correct(); pTemp.m2c = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("4개 빈칸 숫자(강동 ?주, 동북 ?성, ?만대장경, ?별초)를 순서대로 넣어보세요!"); }
    }
    function placeBucket(bk) {
      if (!pTemp.selCard) return showToast("먼저 위에서 카드를 선택해 주세요!");
      sfx.click(); pTemp.buckets[bk].push(pTemp.selCard); pTemp.selCard = null; renderPuzzleBody();
    }
    function removeBucket(bk, cid) {
      sfx.click(); pTemp.buckets[bk] = pTemp.buckets[bk].filter(x => x !== cid); renderPuzzleBody();
    }
    function checkBuckets(keysArr, perBucket, flag) {
      const cards = pTemp.activeCards || [];
      const ok = keysArr.every(k => pTemp.buckets[k].length === perBucket && pTemp.buckets[k].every(id => cards.find(c => c.id === id).cat === k));
      if (ok) { sfx.correct(); pTemp[flag] = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("분류가 조금 달라요! 각 칸에 알맞은 카드가 들어갔는지 확인해 볼까요?"); }
    }
    function checkS3A() {
      const f = norm(pTemp.inputs.founder);
      if (pTemp.order.join(',') === 'f1,f2,f3' && ['이성계','태조','태조이성계'].includes(f)) {
        sfx.correct(); pTemp.m3a = true; renderPuzzleBody();
      } else {
        triggerWrongPenalty("위화도 회군 → 선죽교 사건 → 조선 건국 순서와 건국 인물(ㅇㅅㄱ)을 다시 확인해 보세요!");
      }
    }
    function checkS3D() {
      const matchedCnt = Object.keys(pTemp.matched).filter(k => k.startsWith('s')).length;
      const v1 = norm(pTemp.inputs.tang);
      const v2 = norm(pTemp.inputs.hwas);
      if (matchedCnt === 3 && ['탕평책','탕평'].includes(v1) && ['수원화성','화성'].includes(v2)) {
        sfx.correct(); pTemp.m3d = true; renderPuzzleBody();
      } else {
        triggerWrongPenalty("실학자 3인 매칭과 탕평책·수원 화성을 모두 확인해 주세요!");
      }
    }
    function toggleOrder(id) {
      sfx.click();
      if (pTemp.order.includes(id)) pTemp.order = pTemp.order.filter(x => x !== id);
      else pTemp.order.push(id);
      renderPuzzleBody();
    }
    function checkOrder4A() {
      if (pTemp.order.join(',') === 'e1,e2,e3,e4,e5') { sfx.correct(); pTemp.m4a1 = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("사건의 앞뒤 인과관계를 다시 떠올려 보세요! (문서고 작업대 참고)"); }
    }
    function checkImsi() {
      const v = norm(pTemp.inputs.imsi);
      if (['대한민국임시정부','임시정부','상하이임시정부'].includes(v)) { sfx.correct(); pTemp.m4b3 = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("대한민국OOOO 자리에 알맞은 이름을 입력해 주세요!"); }
    }
    function checkS4C2() {
      const y = norm(pTemp.inputs.yoon);
      const b = norm(pTemp.inputs.bong);
      if (['윤봉길','윤봉길의사'].includes(y) && ['이봉창','이봉창의사'].includes(b)) {
        sfx.correct(); pTemp.m4c2 = true; renderPuzzleBody();
      } else {
        triggerWrongPenalty("훙커우 공원 의거(ㅇㅂㄱ)와 도쿄 의거(ㅇㅂㅊ) 인물을 다시 확인해 보세요!");
      }
    }
    function checkOrder5A() {
      if (pTemp.order.join(',') === 'k1,k2,k3,k4,k5,k6') { sfx.correct(); pTemp.m5a = true; renderPuzzleBody(); }
      else { triggerWrongPenalty("광복 → 정부 수립 → 전쟁 발발 → 방어 → 반격 → 정전 순서를 확인해 보세요!"); }
    }
    function completeStage5() {
      state.solved.s5 = true;
      saveState();
      sfx.unlock();
      closePuzzleModal();
      showDialog("평화 서가 해제!", "🔓", "광복~6.25 전쟁 심화 암호를 모두 풀었다! 이제 바로 옆 <b>김진서 선생님</b>에게 말을 걸어 결정적인 증언을 들어보자!");
    }

    function completeStage(sKey, clueNum) {
      state.solved[sKey] = true;
      sfx.unlock();
      grantClue(clueNum);
      closePuzzleModal();
      const c = getClueData(clueNum);
      showDialog(c.title, c.icon, c.text);
    }

    function completeStage4Part(partKey) {
      state.solved[partKey] = true;
      saveState();
      sfx.unlock();
      closePuzzleModal();
      if (state.solved.s4a && state.solved.s4b && state.solved.s4c) {
        grantClue(4);
        const c = getClueData(4);
        showDialog(c.title, c.icon, "비밀 문서고의 3개 파일함을 모두 열었다!<br/>" + c.text);
      } else {
        showToast("파일함 해제 완료! 비밀 문서고의 남은 파일함도 열어보세요!");
      }
    }

    /* =========================================================================
     * 11. 최종 추리 & 엔딩 임명장
     * ========================================================================= */
    let finalSel = { culprit: null, loc: null };
    function openFinalDeduction() {
      clearKeys();
      finalSel = { culprit: null, loc: null };
      document.getElementById('puzzleBadge').textContent = "🚨 최종 사건 해결";
      document.getElementById('puzzleTitle').textContent = `숨겨진 ${GAME_CONFIG.treasureName} 회수!`;
      document.getElementById('puzzleModal').classList.remove('hidden');
      renderFinalBody();
    }

    function renderFinalBody() {
      const body = document.getElementById('puzzleBody');
      body.innerHTML = `
        <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-3 text-xs space-y-1">
          <div class="font-title text-amber-800 mb-1">📌 지금까지 모은 단서 요약</div>
          ${state.clues.sort((a,b)=>a-b).map(n => `<div>• ${getClueData(n).text}</div>`).join('')}
        </div>
        <div>
          <div class="font-title text-sm mb-2">1. 직접 찾아낸 용의자 4명 중 진짜 범인은?</div>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
            ${GAME_CONFIG.suspects.map(sp => `
              <button onclick="finalSel.culprit='${sp.id}';sfx.click();renderFinalBody()" class="p-2.5 rounded-xl border-2 text-center cursor-pointer flex flex-col items-center gap-1 ${finalSel.culprit===sp.id?'bg-amber-300 border-amber-600':'bg-white border-amber-200'}">
                <div class="w-12 h-12 rounded-xl overflow-hidden border border-amber-300">${suspectPortraitSvg(sp, true)}</div>
                <div class="font-title text-base">${sp.name}</div>
                <div class="text-[11px] text-slate-600">${sp.gender} · 🎒${sp.bagColorName} · ${sp.hasGlasses?'👓O':'👓X'}</div>
              </button>
            `).join('')}
          </div>
        </div>
        <div>
          <div class="font-title text-sm mb-2">2. ${GAME_CONFIG.treasureName}을 숨긴 장소는?</div>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
            ${GAME_CONFIG.locations.map(loc => `
              <button onclick="finalSel.loc='${loc.id}';sfx.click();renderFinalBody()" class="p-2.5 rounded-xl border-2 font-title text-sm cursor-pointer ${finalSel.loc===loc.id?'bg-amber-300 border-amber-600':'bg-white border-amber-200'}">${loc.icon} ${loc.name}</button>
            `).join('')}
          </div>
        </div>
        <button onclick="submitFinal()" class="w-full bg-gradient-to-r from-amber-400 to-orange-400 hover:from-amber-300 hover:to-orange-300 text-night-950 font-title text-xl py-3.5 rounded-2xl shadow-lg cursor-pointer">검거하기! 🚓</button>
      `;
    }

    function submitFinal() {
      if (!finalSel.culprit || !finalSel.loc) return showToast("범인과 장소를 모두 선택해 주세요!");
      const culprit = getCulprit();
      if (finalSel.culprit === culprit.id && finalSel.loc === GAME_CONFIG.hiddenLocation) {
        state.culpritCaught = true;
        saveState();
        closePuzzleModal();
        sfx.unlock();
        updateHud();
        showToast(`✨ 정답! ${GAME_CONFIG.treasureName}이 찬란한 황금빛으로 빛나기 시작했어요!`);
        showDialog(
          "🎉 진짜 범인 검거 완료!",
          detectivePortraitSvg(state.detectiveOutfit, state.detectiveColor),
          `완벽한 추리야, <b>${getDetectiveDisplayName()}</b>! 진짜 범인 <b>${culprit.name}</b>${josa(culprit.name, '과', '와')} 숨긴 장소(<b>${GAME_CONFIG.hiddenLocation}</b>)를 모두 맞혔어!<br/>그 순간, 눈앞의 <b>${GAME_CONFIG.treasureName}</b>이 찬란한 황금빛으로 빛나기 시작했다! <b>빛나는 타임캡슐을 조사해 직접 열어보자!</b>`
        );
      } else {
        triggerWrongPenalty("단서와 어긋나요! 수사 수첩의 특징과 김진서 선생님 증언을 다시 대조해 보세요!");
      }
    }

    function openGlowingCapsuleModal() {
      clearKeys();
      sfx.clue();
      const wrap = document.getElementById('capsuleAnimWrap');
      wrap.classList.remove('capsule-burst');
      const btn = document.getElementById('openCapsuleBtn');
      btn.disabled = false;
      btn.textContent = "✨ 빛나는 타임캡슐 열기! 🔓";
      document.getElementById('capsuleOpenModal').classList.remove('hidden');
    }

    function triggerCapsuleOpen() {
      const btn = document.getElementById('openCapsuleBtn');
      if (btn.disabled) return;
      btn.disabled = true;
      btn.textContent = "🌟 타임캡슐 열리는 중...";
      sfx.fanfare();
      const wrap = document.getElementById('capsuleAnimWrap');
      wrap.classList.add('capsule-burst');

      setTimeout(() => {
        state.capsuleOpened = true;
        state.ended = true;
        saveState();
        document.getElementById('capsuleOpenModal').classList.add('hidden');
        wrap.classList.remove('capsule-burst');
        showEnding();
      }, 820);
    }

    function showEnding() {
      const culprit = getCulprit();
      const outfit = getOutfitObj(state.detectiveOutfit);
      const col = getColorObj(state.detectiveColor);
      const dispName = getDetectiveDisplayName();
      const stars = (state.hintCount === 0 && (state.wrongCount || 0) <= 2) ? 5 : state.hintCount <= 4 ? 4 : 3;
      const rank = stars === 5 ? "전설의 역사 명탐정" : stars === 4 ? "특급 역사 탐정" : "빛나는 역사 탐정";

      document.getElementById('endingAvatarWrap').innerHTML = detectivePortraitSvg(state.detectiveOutfit, state.detectiveColor);
      document.getElementById('endingNameInput').value = state.playerName || "";
      document.getElementById('endingNameDisplay').textContent = dispName;
      document.getElementById('endingOutfitMeta').textContent = `${col.name} · ${outfit.name}`;

      document.getElementById('endingHighlights').innerHTML = `
        <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-2.5">
          <div class="text-[11px] font-title text-amber-800">⏱️ 걸린 시간</div>
          <div class="font-title text-lg sm:text-xl text-night-900 mt-0.5">${formatTime(state.elapsedSeconds)}</div>
        </div>
        <div class="bg-rose-50 border-2 border-rose-200 rounded-2xl p-2.5">
          <div class="text-[11px] font-title text-rose-700">❌ 틀린 횟수</div>
          <div class="font-title text-lg sm:text-xl text-rose-600 mt-0.5">${state.wrongCount || 0}회</div>
        </div>
        <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-2.5">
          <div class="text-[11px] font-title text-emerald-700">⏳ 남은 시간</div>
          <div class="font-title text-lg sm:text-xl text-emerald-700 mt-0.5">${formatTime(state.remainingSeconds)}</div>
        </div>
      `;

      document.getElementById('endingStats').innerHTML = `
        <div class="flex justify-between"><span>해결 사건</span><b>${GAME_CONFIG.treasureName} 도난 사건</b></div>
        <div class="flex justify-between"><span>검거 결과</span><b class="text-amber-800">${culprit.name} / ${GAME_CONFIG.hiddenLocation}</b></div>
        <div class="flex justify-between"><span>용의자 현장 탐문</span><b class="font-title">${state.metSuspects.length} / 4명 완료</b></div>
        <div class="flex justify-between"><span>힌트 사용</span><b class="font-title">${state.hintCount}회</b></div>
        <div class="flex justify-between"><span>오답 차감 시간</span><b class="font-title text-rose-600">-${state.totalDeductedSeconds || 0}초</b></div>
        <div class="flex justify-between pt-1.5 border-t border-amber-200"><span>탐정 등급</span><b class="font-title text-amber-700">${'⭐'.repeat(stars)} ${rank}</b></div>
      `;
      document.getElementById('endingModal').classList.remove('hidden');
    }

    function updateEndingName(val) {
      state.playerName = val;
      saveState();
      document.getElementById('endingNameDisplay').textContent = getDetectiveDisplayName();
      updateHud();
    }

    /* =========================================================================
     * 12. 수사 수첩 (용의자 탐문 기록 · 제외 도장 · 단서 목록) & 초기화 확인
     * ========================================================================= */
    function openNotebook() {
      if (!state.started || isModalOpen()) return;
      clearKeys();
      sfx.click();
      state.hasNewClue = false;
      saveState();
      updateHud();
      renderNotebook();
      document.getElementById('notebookModal').classList.remove('hidden');
    }

    function closeNotebook() {
      sfx.click();
      document.getElementById('notebookModal').classList.add('hidden');
    }

    function toggleEliminate(spId) {
      sfx.click();
      if (state.eliminated.includes(spId)) {
        state.eliminated = state.eliminated.filter(id => id !== spId);
      } else {
        state.eliminated.push(spId);
      }
      saveState();
      renderNotebook();
    }

    function renderNotebook() {
      const spWrap = document.getElementById('notebookSuspects');
      spWrap.innerHTML = GAME_CONFIG.suspects.map(sp => {
        const met = state.metSuspects.includes(sp.id);
        const elim = state.eliminated.includes(sp.id);
        if (!met) {
          return `
            <div class="rounded-2xl border-2 border-dashed border-slate-300 bg-slate-100/80 p-3 flex items-center gap-3">
              ${unknownSuspectSvg()}
              <div class="text-xs text-slate-600">
                <div class="font-title text-sm text-slate-800 mb-0.5">미확인 용의자 (?)</div>
                <div>어두운 학교 곳곳을 손전등으로 비추며 직접 찾아 말을 걸어보세요!</div>
              </div>
            </div>
          `;
        }
        return `
          <div class="relative rounded-2xl border-2 p-3 flex items-start gap-3 transition ${
            elim ? 'bg-slate-100 border-slate-300 opacity-75' : 'bg-white border-amber-300 shadow-sm'
          }">
            ${suspectPortraitSvg(sp, false)}
            <div class="flex-1 min-w-0 text-xs">
              <div class="flex items-center justify-between gap-1 mb-1">
                <span class="font-title text-base text-night-900 ${elim ? 'line-through text-slate-500' : ''}">${sp.name}</span>
                <button onclick="toggleEliminate('${sp.id}')" class="px-2 py-0.5 rounded-lg font-title text-[11px] border cursor-pointer ${
                  elim ? 'bg-rose-500 text-white border-rose-600' : 'bg-amber-50 hover:bg-amber-100 text-amber-900 border-amber-300'
                }">${elim ? '제외 취소' : '용의자 제외'}</button>
              </div>
              <div class="flex flex-wrap gap-1 mb-1">
                <span class="px-1.5 py-0.5 rounded bg-sky-100 text-sky-900 font-bold">${sp.gender === '남자' ? '👦 남자' : '👧 여자'}</span>
                <span class="px-1.5 py-0.5 rounded bg-indigo-50 text-indigo-900 font-bold">🎒 ${sp.bagColorName} 가방</span>
                <span class="px-1.5 py-0.5 rounded bg-amber-100 text-amber-950 font-bold">${sp.hasGlasses ? '👓 안경 착용' : '👓 안경 없음'}</span>
              </div>
              <div class="text-slate-700 leading-snug">"${sp.statement}"</div>
            </div>
            ${elim ? '<div class="pointer-events-none absolute top-2 right-20 border-2 border-rose-500 text-rose-600 font-title text-xs px-1.5 py-0.5 rounded rotate-[-12deg] bg-white/85">제외됨</div>' : ''}
          </div>
        `;
      }).join('');

      const clWrap = document.getElementById('notebookClues');
      if (state.clues.length === 0) {
        clWrap.innerHTML = `<div class="rounded-2xl border-2 border-dashed border-amber-300 bg-amber-50/50 p-4 text-center text-xs sm:text-sm text-amber-900">아직 확보한 단서가 없어요. 교실의 [1단계 잠긴 사물함]부터 조사해 보세요!</div>`;
      } else {
        clWrap.innerHTML = [...state.clues].sort((a, b) => a - b).map(num => {
          const c = getClueData(num);
          return `
            <div class="rounded-2xl border-2 border-amber-300 bg-white p-3 flex items-start gap-2.5 text-xs sm:text-sm">
              <span class="text-xl shrink-0">${c.icon}</span>
              <div>
                <div class="font-title text-amber-900 mb-0.5">${c.title}</div>
                <div class="text-slate-700 leading-snug">${c.text}</div>
              </div>
            </div>
          `;
        }).join('');
      }
    }

    function openResetConfirm() {
      sfx.click();
      document.getElementById('resetConfirmModal').classList.remove('hidden');
    }

    function closeResetConfirm() {
      sfx.click();
      document.getElementById('resetConfirmModal').classList.add('hidden');
    }

    function confirmFullReset() {
      const keepName = state.playerName;
      const keepOutfit = state.detectiveOutfit;
      const keepColor = state.detectiveColor;
      const keepFlash = state.flashlightLevel;
      localStorage.removeItem(GAME_CONFIG.storageKey);
      state = defaultState();
      state.playerName = keepName;
      state.detectiveOutfit = keepOutfit;
      state.detectiveColor = keepColor;
      state.flashlightLevel = keepFlash;
      document.getElementById('resetConfirmModal').classList.add('hidden');
      document.getElementById('notebookModal').classList.add('hidden');
      document.getElementById('capsuleOpenModal').classList.add('hidden');
      document.getElementById('endingModal').classList.add('hidden');
      document.getElementById('timeOverModal').classList.add('hidden');
      document.getElementById('hudBar').classList.add('hidden');
      document.getElementById('touchControlsLeft').classList.add('hidden');
      document.getElementById('touchControlsRight').classList.add('hidden');
      document.getElementById('fpCrosshair').classList.add('hidden');
      document.getElementById('fpDragHint').classList.add('hidden');
      document.getElementById('continueBtn').classList.add('hidden');
      document.getElementById('startOverlay').classList.remove('hidden');
      renderStartCustomizer();
    }

    /* =========================================================================
     * 13. 시작 화면 커스터마이저 & HUD & 손전등 밝기 조절 & 타이머
     * ========================================================================= */
    const FLASHLIGHT_PRESETS = {
      low:    { label: "밝기: 약함", spot: 1.4, near: 0.42, hemi: 0.16, fog: 0.185, dist: 10.0, angle: 0.40 },
      normal: { label: "밝기: 보통", spot: 2.3, near: 0.72, hemi: 0.30, fog: 0.140, dist: 12.5, angle: 0.48 },
      high:   { label: "밝기: 최대", spot: 3.4, near: 1.05, hemi: 0.48, fog: 0.105, dist: 15.0, angle: 0.55 }
    };

    function cycleFlashlightBrightness() {
      sfx.click();
      const order = ["low", "normal", "high"];
      const idx = order.indexOf(state.flashlightLevel);
      state.flashlightLevel = order[(idx + 1) % order.length];
      saveState();
      applyFlashlightBrightness();
      const p = FLASHLIGHT_PRESETS[state.flashlightLevel];
      showToast(`🔦 손전등 ${p.label}으로 조절했어요!`);
    }

    function applyFlashlightBrightness() {
      const level = FLASHLIGHT_PRESETS[state.flashlightLevel] ? state.flashlightLevel : "normal";
      const p = FLASHLIGHT_PRESETS[level];
      const txt = document.getElementById('flashBrightText');
      if (txt) txt.textContent = p.label;
      fpEngine.applyBrightness(p);
    }

    function renderStartCustomizer() {
      // 이름 입력칸 동기화
      const nameInput = document.getElementById('startNameInput');
      if (nameInput && nameInput.value !== (state.playerName || "")) {
        nameInput.value = state.playerName || "";
      }

      // 복장 버튼
      document.getElementById('outfitPicker').innerHTML = DETECTIVE_OUTFITS.map(o => `
        <button onclick="selectOutfit('${o.id}')" class="px-2.5 py-1.5 rounded-xl border-2 text-left cursor-pointer transition ${
          state.detectiveOutfit === o.id ? 'bg-amber-300 border-amber-600 font-title shadow-sm' : 'bg-white border-amber-200 hover:bg-amber-50'
        }">
          <div class="font-title text-xs text-night-900">${o.name}</div>
          <div class="text-[10px] text-slate-600">${o.hat}</div>
        </button>
      `).join('');

      // 색상 버튼
      document.getElementById('colorPicker').innerHTML = DETECTIVE_COLORS.map(c => `
        <button onclick="selectColor('${c.id}')" title="${c.name}" class="w-8 h-8 rounded-full cursor-pointer transition flex items-center justify-center ${
          state.detectiveColor === c.id ? 'ring-4 ring-offset-2 ring-night-900 scale-110' : 'hover:scale-105 opacity-90'
        }" style="background:${c.main}; border: 2px solid ${c.dark};">
          ${state.detectiveColor === c.id ? '<span class="text-white text-xs font-bold">✓</span>' : ''}
        </button>
      `).join('');

      // 실시간 미리보기
      const outfit = getOutfitObj(state.detectiveOutfit);
      const col = getColorObj(state.detectiveColor);
      document.getElementById('customPreviewSvg').innerHTML = detectivePortraitSvg(state.detectiveOutfit, state.detectiveColor);
      document.getElementById('customPreviewName').textContent = getDetectiveDisplayName();
      document.getElementById('customPreviewTag').textContent = `${col.name.split(' ')[0]} · ${outfit.name}`;
    }

    function selectOutfit(id) {
      sfx.click();
      state.detectiveOutfit = id;
      renderStartCustomizer();
    }
    function selectColor(id) {
      sfx.click();
      state.detectiveColor = id;
      renderStartCustomizer();
    }
    function updateStartName(val) {
      state.playerName = val;
      document.getElementById('customPreviewName').textContent = getDetectiveDisplayName();
    }

    function formatTime(sec) {
      return `${String(Math.floor(sec / 60)).padStart(2, '0')}:${String(sec % 60).padStart(2, '0')}`;
    }

    function showHud() {
      document.getElementById('hudBar').classList.remove('hidden');
      document.getElementById('touchControlsLeft').classList.remove('hidden');
      document.getElementById('touchControlsRight').classList.remove('hidden');
      document.getElementById('fpCrosshair').classList.remove('hidden');
      document.getElementById('fpDragHint').classList.remove('hidden');
    }

    function updateHud() {
      const s = state.solved;
      const doneArr = [s.s1, s.s2, s.s3, (s.s4a && s.s4b && s.s4c), (s.s5 && s.librarianTalked)];
      document.getElementById('hudDetectiveName').textContent = `🕵️ ${getDetectiveDisplayName()}`;
      document.getElementById('stageBadges').innerHTML = doneArr.map((d, i) =>
        `<span class="w-5 h-5 rounded-full text-[11px] font-title flex items-center justify-center ${d?'bg-emerald-400 text-night-950':'bg-night-800 border border-amber-300/40 text-amber-200'}">${d?'✓':i+1}</span>`
      ).join('');
      const spBadge = document.getElementById('suspectProgressBadge');
      spBadge.textContent = `🕵️ 용의자 탐문 ${state.metSuspects.length}/${GAME_CONFIG.suspects.length}`;
      spBadge.className = `font-title text-[11px] px-2 py-0.5 rounded-full border ${
        state.metSuspects.length === GAME_CONFIG.suspects.length
          ? 'bg-emerald-500/25 border-emerald-400 text-emerald-200'
          : 'bg-indigo-900/90 border-indigo-400/50 text-indigo-100'
      }`;
      document.getElementById('missionText').textContent = getNextGoal().text;
      updateTimerDisplay();
      document.getElementById('soundBtn').textContent = state.soundOn ? '🔊' : '🔇';
      document.getElementById('newClueDot').classList.toggle('hidden', !state.hasNewClue);
      applyFlashlightBrightness();
    }

    function startNewGame() {
      sfx.click();
      const chosenName = (document.getElementById('startNameInput')?.value || state.playerName || "").trim();
      const chosenOutfit = state.detectiveOutfit;
      const chosenColor = state.detectiveColor;
      const chosenFlash = state.flashlightLevel || "normal";

      state = defaultState();
      state.started = true;
      state.playerName = chosenName;
      state.detectiveOutfit = chosenOutfit;
      state.detectiveColor = chosenColor;
      state.flashlightLevel = chosenFlash;
      saveState();

      document.getElementById('startOverlay').classList.add('hidden');
      if (!fpEngine.ready) fpEngine.init();
      fpEngine.updateDetectiveHand();
      fpEngine.resize();
      showHud();
      updateHud();
      showDialog(
        "방과 후 어두운 5학년 교실",
        detectivePortraitSvg(state.detectiveOutfit, state.detectiveColor),
        `<b>${getDetectiveDisplayName()}</b>, 출동할 시간이야! <b>40분 안에</b> 사라진 <b>${GAME_CONFIG.treasureName}</b>을 되찾아야 해! (오답 시 30초 차감)<br/><b>손전등</b>(우상단 또는 F키로 밝기 조절)으로 어두운 학교 구석구석을 비추며 <b>용의자 4명을 직접 찾아</b> 특징을 확인하고, 먼저 교실의 <b>[1단계 잠긴 사물함]</b>부터 조사해 보자!`
      );
    }

    function continueGame() {
      sfx.click();
      document.getElementById('startOverlay').classList.add('hidden');
      if (!fpEngine.ready) fpEngine.init();
      fpEngine.updateDetectiveHand();
      fpEngine.resize();
      showHud();
      updateHud();
      if (state.ended) showEnding();
      else if (state.timeOver) showTimeOverModal();
      else if (state.culpritCaught && !state.capsuleOpened) {
        showToast(`✨ 빛나는 ${GAME_CONFIG.treasureName}에 다가가 열어보세요!`);
      }
    }

    setInterval(() => {
      if (state.started && !state.ended && !state.culpritCaught && !state.timeOver && !isCountdownPaused()) {
        state.elapsedSeconds++;
        state.remainingSeconds = Math.max(0, state.remainingSeconds - 1);
        updateTimerDisplay();
        if (state.remainingSeconds <= 0) {
          handleTimeOver();
        } else if (state.elapsedSeconds % 5 === 0) {
          saveState();
        }
      }
    }, 1000);

    /* =========================================================================
     * 14. 미니맵 렌더링 & Three.js 1인칭 3D 야간 손전등 탐험 엔진 (fpEngine)
     * - 귀여운 치비(Chibi) 스타일 3D 캐릭터 + 헤어스타일·표정·안경·가방 디테일
     * - 3단계 손전등 밝기 조절 + 빛나는 3D 황금 타임캡슐
     * ========================================================================= */
    const miniCanvas = document.getElementById('minimapCanvas');
    const mctx = miniCanvas.getContext('2d');
    let animTick = 0, walkPhase = 0;

    function drawMinimap() {
      const mw = miniCanvas.width, mh = miniCanvas.height;
      const sx = mw / (MAP_W * TILE), sy = mh / (MAP_H * TILE);
      mctx.fillStyle = "#090d1f"; mctx.fillRect(0, 0, mw, mh);

      for (let y = 0; y < MAP_H; y++) {
        for (let x = 0; x < MAP_W; x++) {
          const t = tileMap[y][x];
          if (t >= 1 && t <= 5) {
            mctx.fillStyle = "#2b3759";
            mctx.fillRect(x * TILE * sx, y * TILE * sy, TILE * sx + 0.6, TILE * sy + 0.6);
          }
        }
      }
      // 현재 퍼즐 목표 (반짝이는 노란 점 — 용의자 위치는 비밀!)
      const gPos = getGoalWorldPos();
      if (gPos && !state.ended) {
        mctx.fillStyle = animTick % 30 < 18 ? "#fbbf24" : "#fef08a";
        mctx.beginPath(); mctx.arc(gPos.x * sx, gPos.y * sy, 4, 0, Math.PI * 2); mctx.fill();
      }
      // 플레이어 (파란 점 + 손전등 방향 표시)
      const px = state.px * sx, py = state.py * sy;
      mctx.fillStyle = "rgba(254,240,138,0.38)";
      mctx.beginPath();
      mctx.moveTo(px, py);
      mctx.arc(px, py, 13, state.fpYaw - 0.5, state.fpYaw + 0.5);
      mctx.closePath(); mctx.fill();

      mctx.fillStyle = "#38bdf8";
      mctx.beginPath(); mctx.arc(px, py, 3.5, 0, Math.PI * 2); mctx.fill();
    }

    const fpEngine = {
      ready: false,
      failed: false,
      scene: null,
      camera: null,
      renderer: null,
      hemiLight: null,
      spotLight: null,
      spotTarget: null,
      nearLight: null,
      handGroup: null,
      sleeveMesh: null,
      goalBeacon: null,
      capsuleGroup: null,
      capsuleMesh: null,
      capsuleRing1: null,
      capsuleRing2: null,
      capsuleLight: null,
      capsuleSparks: [],
      npcMeshes: {},
      npcLabels: {},
      cabinetLights: {},
      dragging: false,
      lastPointerX: 0,
      lastPointerY: 0,

      makeTex(w, h, drawFn) {
        const c = document.createElement('canvas');
        c.width = w; c.height = h;
        drawFn(c.getContext('2d'), w, h);
        const tex = new THREE.CanvasTexture(c);
        tex.wrapS = THREE.RepeatWrapping;
        tex.wrapT = THREE.RepeatWrapping;
        return tex;
      },

      makeNameSprite(text, highlight = false) {
        const c = document.createElement('canvas');
        c.width = 256; c.height = 64;
        const g = c.getContext('2d');
        g.fillStyle = highlight ? "rgba(180,83,9,0.92)" : "rgba(15,23,42,0.88)";
        g.beginPath();
        if (typeof g.roundRect === 'function') {
          g.roundRect(14, 10, 228, 44, 18);
        } else {
          g.rect(14, 10, 228, 44);
        }
        g.fill();
        g.strokeStyle = highlight ? "#fde68a" : "#fbbf24";
        g.lineWidth = 4; g.stroke();
        g.fillStyle = "#fef3c7";
        g.font = "bold 26px Jua, sans-serif";
        g.textAlign = "center"; g.textBaseline = "middle";
        g.fillText(text, 128, 34);
        const tex = new THREE.CanvasTexture(c);
        const sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, transparent: true }));
        sp.scale.set(1.05, 0.26, 1);
        return sp;
      },

      init() {
        if (this.ready || this.failed) return;
        try {
          if (typeof THREE === 'undefined') throw new Error("Three.js not loaded");
          const wrap = document.getElementById('fpContainer');
          this.scene = new THREE.Scene();
          this.scene.background = new THREE.Color(0x090e22);
          this.scene.fog = new THREE.FogExp2(0x090e22, 0.140);

          this.camera = new THREE.PerspectiveCamera(68, window.innerWidth / window.innerHeight, 0.08, 30);
          this.scene.add(this.camera);

          this.renderer = new THREE.WebGLRenderer({ antialias: true });
          this.renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
          this.renderer.setSize(window.innerWidth, window.innerHeight);
          wrap.innerHTML = "";
          wrap.appendChild(this.renderer.domElement);

          // 부드러운 밤하늘 반구 조명 (기존 '보통'을 최대치로 낮춘 야간 분위기)
          this.hemiLight = new THREE.HemisphereLight(0x7c93d6, 0x262140, 0.30);
          this.scene.add(this.hemiLight);

          this.spotTarget = new THREE.Object3D();
          this.scene.add(this.spotTarget);

          this.spotLight = new THREE.SpotLight(0xfff3cc, 2.3, 12.5, 0.48, 0.72, 1.3);
          this.spotLight.target = this.spotTarget;
          this.scene.add(this.spotLight);

          // 탐정 바로 주변의 따뜻한 근거리 빛
          this.nearLight = new THREE.PointLight(0xfde68a, 0.72, 4.6, 1.5);
          this.scene.add(this.nearLight);

          this.buildWorld3D();
          this.buildDetectiveHand();
          this.bindPointerLook(wrap);
          this.ready = true;
          applyFlashlightBrightness();
        } catch (err) {
          console.error("3D init error:", err);
          this.failed = true;
          showToast("3D 그래픽을 불러오는 중 문제가 발생했어요. 브라우저의 WebGL 설정을 확인해 주세요!", true);
        }
      },

      applyBrightness(preset) {
        if (!this.ready || !preset) return;
        this.spotLight.intensity = preset.spot;
        this.spotLight.distance = preset.dist;
        this.spotLight.angle = preset.angle;
        this.nearLight.intensity = preset.near;
        this.hemiLight.intensity = preset.hemi;
        this.scene.fog.density = preset.fog;
      },

      buildDetectiveHand() {
        this.handGroup = new THREE.Group();
        this.handGroup.position.set(0.24, -0.23, -0.42);

        // 커스텀 색상이 적용되는 탐정 소매
        const sleeveGeo = new THREE.CylinderGeometry(0.055, 0.068, 0.28, 12);
        const sleeveMat = new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.7 });
        this.sleeveMesh = new THREE.Mesh(sleeveGeo, sleeveMat);
        this.sleeveMesh.rotation.x = Math.PI / 2.2;
        this.sleeveMesh.position.set(0.02, -0.02, 0.14);
        this.handGroup.add(this.sleeveMesh);

        // 손
        const handMesh = new THREE.Mesh(
          new THREE.SphereGeometry(0.048, 12, 12),
          new THREE.MeshStandardMaterial({ color: 0xffe4cc, roughness: 0.8 })
        );
        handMesh.position.set(0, 0, 0.02);
        this.handGroup.add(handMesh);

        // 손전등 본체 & 빛나는 렌즈
        const flashBody = new THREE.Mesh(
          new THREE.CylinderGeometry(0.028, 0.024, 0.2, 12),
          new THREE.MeshStandardMaterial({ color: 0x334155, metalness: 0.5, roughness: 0.4 })
        );
        flashBody.rotation.x = Math.PI / 2;
        flashBody.position.set(-0.01, 0.02, -0.06);
        this.handGroup.add(flashBody);

        const flashHead = new THREE.Mesh(
          new THREE.CylinderGeometry(0.042, 0.03, 0.05, 12),
          new THREE.MeshStandardMaterial({ color: 0x1e293b, metalness: 0.6, roughness: 0.3 })
        );
        flashHead.rotation.x = Math.PI / 2;
        flashHead.position.set(-0.01, 0.02, -0.17);
        this.handGroup.add(flashHead);

        const lens = new THREE.Mesh(
          new THREE.CircleGeometry(0.036, 12),
          new THREE.MeshBasicMaterial({ color: 0xfef08a })
        );
        lens.rotation.y = Math.PI;
        lens.position.set(-0.01, 0.02, -0.197);
        this.handGroup.add(lens);

        this.camera.add(this.handGroup);
        this.updateDetectiveHand();
      },

      updateDetectiveHand() {
        if (!this.sleeveMesh) return;
        const col = getColorObj(state.detectiveColor);
        this.sleeveMesh.material.color.set(col.main);
      },

      buildWorld3D() {
        const wallH = 2.35;
        // 프로시저럴 텍스처 생성 (외부 이미지 URL 없음!)
        const woodTex = this.makeTex(128, 128, (c, w, h) => {
          c.fillStyle = "#b8966e"; c.fillRect(0, 0, w, h);
          c.strokeStyle = "rgba(62,39,35,0.28)"; c.lineWidth = 2;
          for (let y = 0; y < h; y += 32) { c.beginPath(); c.moveTo(0, y); c.lineTo(w, y); c.stroke(); }
        });
        const hallTex = this.makeTex(128, 128, (c, w, h) => {
          c.fillStyle = "#8a97ac"; c.fillRect(0, 0, w, h);
          c.fillStyle = "#77859b"; c.fillRect(0, 0, w/2, h/2); c.fillRect(w/2, h/2, w/2, h/2);
        });
        const marbleTex = this.makeTex(128, 128, (c, w, h) => {
          c.fillStyle = "#dcd2be"; c.fillRect(0, 0, w, h);
          c.fillStyle = "#cfc3ac"; c.fillRect(0, 0, w/2, h/2); c.fillRect(w/2, h/2, w/2, h/2);
        });
        const stoneTex = this.makeTex(128, 128, (c, w, h) => {
          c.fillStyle = "#6f7b8f"; c.fillRect(0, 0, w, h);
          c.strokeStyle = "rgba(15,23,42,0.25)"; c.lineWidth = 3; c.strokeRect(2, 2, w - 4, h - 4);
        });
        const wallTex = this.makeTex(128, 128, (c, w, h) => {
          c.fillStyle = "#263056"; c.fillRect(0, 0, w, h);
          c.fillStyle = "#19203d"; c.fillRect(0, h - 22, w, 22);
          c.fillStyle = "#334173"; c.fillRect(0, 0, w, 12);
        });
        const winTex = this.makeTex(128, 128, (c, w, h) => {
          const g = c.createLinearGradient(0, 0, 0, h);
          g.addColorStop(0, "#0b112e"); g.addColorStop(1, "#2a255e");
          c.fillStyle = g; c.fillRect(0, 0, w, h);
          c.strokeStyle = "#475569"; c.lineWidth = 8; c.strokeRect(4, 4, w - 8, h - 8);
          c.beginPath(); c.moveTo(w/2, 0); c.lineTo(w/2, h); c.moveTo(0, h/2); c.lineTo(w, h/2); c.stroke();
          c.fillStyle = "#fef08a";
          c.fillRect(26, 26, 5, 5); c.fillRect(92, 42, 4, 4); c.fillRect(76, 22, 4, 4);
        });

        const floorMats = {
          1: new THREE.MeshStandardMaterial({ map: woodTex, roughness: 0.85 }),
          2: new THREE.MeshStandardMaterial({ map: hallTex, roughness: 0.75 }),
          3: new THREE.MeshStandardMaterial({ map: marbleTex, roughness: 0.65 }),
          4: new THREE.MeshStandardMaterial({ map: stoneTex, roughness: 0.9 }),
          5: new THREE.MeshStandardMaterial({ map: woodTex, color: 0xdcb88e, roughness: 0.85 })
        };
        const wallMat = new THREE.MeshStandardMaterial({ map: wallTex, roughness: 0.88 });
        const winMat = new THREE.MeshStandardMaterial({ map: winTex, emissive: 0x1e1b4b, emissiveIntensity: 0.55, roughness: 0.4 });
        const ceilMat = new THREE.MeshStandardMaterial({ color: 0x131933, roughness: 0.95 });

        const tileGeo = new THREE.PlaneGeometry(1, 1);
        const wallGeo = new THREE.BoxGeometry(1, wallH, 1);

        // 바닥 & 벽 배치 (실내 타일 인접 벽만 생성해 경량화!)
        const isFloor = (x, y) => x >= 0 && y >= 0 && x < MAP_W && y < MAP_H && tileMap[y][x] >= 1 && tileMap[y][x] <= 5;
        for (let y = 0; y < MAP_H; y++) {
          for (let x = 0; x < MAP_W; x++) {
            const t = tileMap[y][x];
            const cx = x + 0.5, cz = y + 0.5;
            if (t >= 1 && t <= 5) {
              const fl = new THREE.Mesh(tileGeo, floorMats[t]);
              fl.rotation.x = -Math.PI / 2;
              fl.position.set(cx, 0, cz);
              this.scene.add(fl);
            } else if (t === 8 || t === 9) {
              if (isFloor(x+1,y) || isFloor(x-1,y) || isFloor(x,y+1) || isFloor(x,y-1)) {
                const wl = new THREE.Mesh(wallGeo, t === 8 ? winMat : wallMat);
                wl.position.set(cx, wallH / 2, cz);
                this.scene.add(wl);
              }
            }
          }
        }

        // 전체 천장 평면
        const ceil = new THREE.Mesh(new THREE.PlaneGeometry(MAP_W, MAP_H), ceilMat);
        ceil.rotation.x = Math.PI / 2;
        ceil.position.set(MAP_W / 2, wallH, MAP_H / 2);
        this.scene.add(ceil);

        // 러그 장식
        RUGS.forEach(r => {
          const rug = new THREE.Mesh(
            new THREE.PlaneGeometry(r.w, r.h),
            new THREE.MeshStandardMaterial({ color: r.fill, roughness: 0.95 })
          );
          rug.rotation.x = -Math.PI / 2;
          rug.position.set(r.x + r.w / 2, 0.012, r.y + r.h / 2);
          this.scene.add(rug);
        });

        // 방 문 위 표지판 (양면)
        const roomSigns = [
          { x: 10.5, z: 12.5, t: "5학년 교실" },
          { x: 33.5, z: 12.5, t: "역사 전시실" },
          { x: 10.5, z: 17.5, t: "비밀 문서고" },
          { x: 33.5, z: 17.5, t: "학교 도서관" }
        ];
        roomSigns.forEach(s => {
          const stex = this.makeTex(256, 64, (c, w, h) => {
            c.fillStyle = "#161e3f"; c.fillRect(0, 0, w, h);
            c.strokeStyle = "#fbbf24"; c.lineWidth = 6; c.strokeRect(4, 4, w - 8, h - 8);
            c.fillStyle = "#fde68a"; c.font = "bold 30px Jua, sans-serif";
            c.textAlign = "center"; c.textBaseline = "middle";
            c.fillText(s.t, w / 2, h / 2 + 2);
          });
          const smesh = new THREE.Mesh(
            new THREE.BoxGeometry(2.1, 0.45, 0.08),
            new THREE.MeshStandardMaterial({ map: stex, emissive: 0x451a03, emissiveIntensity: 0.35 })
          );
          smesh.position.set(s.x, 1.98, s.z);
          this.scene.add(smesh);
        });

        // 3D 오브젝트 생성
        OBJECTS.forEach(o => this.createObject3D(o));

        // 3D NPC 5명 생성 (안경 & 가방 색상이 선명히 보이게!)
        NPCS.forEach(n => this.createNpc3D(n));

        // 다음 목표 황금 '!' 부유 마커
        const bTex = this.makeTex(64, 64, (c, w, h) => {
          c.fillStyle = "#fbbf24";
          c.beginPath(); c.arc(32, 32, 26, 0, Math.PI * 2); c.fill();
          c.strokeStyle = "#090d1f"; c.lineWidth = 5; c.stroke();
          c.fillStyle = "#090d1f"; c.font = "bold 36px Jua, sans-serif";
          c.textAlign = "center"; c.textBaseline = "middle";
          c.fillText("!", 32, 34);
        });
        this.goalBeacon = new THREE.Sprite(new THREE.SpriteMaterial({ map: bTex, transparent: true }));
        this.goalBeacon.scale.set(0.45, 0.45, 1);
        this.scene.add(this.goalBeacon);
      },

      createObject3D(o) {
        const cx = o.x + o.w / 2, cz = o.y + o.h / 2;
        const g = new THREE.Group();
        g.position.set(cx, 0, cz);

        if (o.type === 'chalkboard') {
          const board = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.15, 1.15, 0.16),
            new THREE.MeshStandardMaterial({ color: 0x1b4332, roughness: 0.85 })
          );
          board.position.y = 1.2;
          const frame = new THREE.Mesh(
            new THREE.BoxGeometry(o.w, 1.25, 0.1),
            new THREE.MeshStandardMaterial({ color: 0x6d4c41 })
          );
          frame.position.set(0, 1.2, -0.04);
          g.add(frame, board);
        } else if (o.type === 'desk' || o.type === 'sdesk') {
          const top = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.12, 0.1, o.h - 0.18),
            new THREE.MeshStandardMaterial({ color: 0xa47148, roughness: 0.7 })
          );
          top.position.y = 0.68;
          const base = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.24, 0.65, o.h - 0.28),
            new THREE.MeshStandardMaterial({ color: 0x5d4037, roughness: 0.85 })
          );
          base.position.y = 0.33;
          g.add(top, base);
        } else if (o.type === 'locker') {
          const body = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.1, 1.65, o.h - 0.12),
            new THREE.MeshStandardMaterial({ color: 0x334e86, metalness: 0.3, roughness: 0.55 })
          );
          body.position.y = 0.825;
          const lock = new THREE.Mesh(
            new THREE.SphereGeometry(0.09, 10, 10),
            new THREE.MeshStandardMaterial({ color: 0xfbbf24, emissive: 0x78350f, emissiveIntensity: 0.6 })
          );
          lock.position.set(0, 0.88, (o.h - 0.1) / 2);
          this.cabinetLights[o.stageKey] = lock;
          g.add(body, lock);
        } else if (o.type === 'broken_case') {
          const stand = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.16, 0.72, o.h - 0.16),
            new THREE.MeshStandardMaterial({ color: 0x451a03 })
          );
          stand.position.y = 0.36;
          const glass = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.22, 0.75, o.h - 0.22),
            new THREE.MeshStandardMaterial({ color: 0x7dd3fc, transparent: true, opacity: 0.32, roughness: 0.15 })
          );
          glass.position.y = 1.08;
          g.add(stand, glass);
        } else if (o.type === 'pedestal') {
          const stand = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.25, 0.85, o.h - 0.25),
            new THREE.MeshStandardMaterial({ color: 0x5c2d16 })
          );
          stand.position.y = 0.425;
          const relic = new THREE.Mesh(
            new THREE.BoxGeometry(0.65, 0.45, 0.2),
            new THREE.MeshStandardMaterial({ color: 0xd97706, emissive: 0x451a03, emissiveIntensity: 0.4 })
          );
          relic.position.y = 1.1;
          const glass = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.35, 0.8, o.h - 0.35),
            new THREE.MeshStandardMaterial({ color: 0xbae6fd, transparent: true, opacity: 0.28 })
          );
          glass.position.y = 1.25;
          g.add(stand, relic, glass);
        } else if (o.type === 'screen') {
          const scr = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.15, 1.5, 0.22),
            new THREE.MeshStandardMaterial({ color: 0xfef3c7, roughness: 0.85 })
          );
          scr.position.y = 0.8;
          const fr = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.05, 1.6, 0.14),
            new THREE.MeshStandardMaterial({ color: 0x78350f })
          );
          fr.position.y = 0.8;
          g.add(fr, scr);
        } else if (o.type === 'cabinet') {
          const cab = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.2, 1.45, o.h - 0.2),
            new THREE.MeshStandardMaterial({ color: 0x334155, metalness: 0.35, roughness: 0.6 })
          );
          cab.position.y = 0.725;
          const led = new THREE.Mesh(
            new THREE.SphereGeometry(0.08, 10, 10),
            new THREE.MeshBasicMaterial({ color: 0xef4444 })
          );
          led.position.set(0.35, 1.25, (o.h - 0.18) / 2);
          this.cabinetLights[o.stageKey] = led;
          g.add(cab, led);
        } else if (o.type === 'bookshelf') {
          const bTex = this.makeTex(128, 128, (c, w, h) => {
            c.fillStyle = "#4a2c16"; c.fillRect(0, 0, w, h);
            const cols = ["#dc2626", "#2563eb", "#d97706", "#059669", "#7c3aed"];
            for (let row = 0; row < 4; row++) {
              for (let i = 0; i < 9; i++) {
                c.fillStyle = cols[(row * 3 + i) % cols.length];
                c.fillRect(6 + i * 13, 6 + row * 31, 10, 24);
              }
            }
          });
          const shelf = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.08, 1.85, o.h - 0.18),
            new THREE.MeshStandardMaterial({ map: bTex, roughness: 0.85 })
          );
          shelf.position.y = 0.925;
          g.add(shelf);
        } else if (o.type === 'capsule_box') {
          // 3D 황금 타임캡슐 (평소엔 닫힌 상자, 범인 검거 후 찬란하게 부유+황금 발광!)
          const ped = new THREE.Mesh(
            new THREE.BoxGeometry(o.w - 0.35, 0.5, o.h - 0.25),
            new THREE.MeshStandardMaterial({ color: 0x44403c, roughness: 0.85 })
          );
          ped.position.y = 0.25;
          g.add(ped);

          this.capsuleGroup = new THREE.Group();
          this.capsuleGroup.position.y = 0.78;

          this.capsuleMesh = new THREE.Mesh(
            new THREE.CylinderGeometry(0.24, 0.24, 0.72, 20),
            new THREE.MeshStandardMaterial({ color: 0xd97706, metalness: 0.65, roughness: 0.25, emissive: 0x451a03, emissiveIntensity: 0.2 })
          );
          this.capsuleMesh.rotation.z = Math.PI / 2;
          this.capsuleGroup.add(this.capsuleMesh);

          const band = new THREE.Mesh(
            new THREE.CylinderGeometry(0.26, 0.26, 0.12, 20),
            new THREE.MeshStandardMaterial({ color: 0xfef08a, metalness: 0.8, roughness: 0.2, emissive: 0xf59e0b, emissiveIntensity: 0.3 })
          );
          band.rotation.z = Math.PI / 2;
          this.capsuleGroup.add(band);

          // 황금 빛 후광 고리 2개 + 점광원 + 반짝이 입자 (범인 검거 시 활성화)
          const ringMat = new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0.75, side: THREE.DoubleSide });
          this.capsuleRing1 = new THREE.Mesh(new THREE.TorusGeometry(0.56, 0.025, 8, 32), ringMat);
          this.capsuleRing2 = new THREE.Mesh(new THREE.TorusGeometry(0.72, 0.02, 8, 32), ringMat);
          this.capsuleRing1.visible = false;
          this.capsuleRing2.visible = false;
          this.capsuleGroup.add(this.capsuleRing1, this.capsuleRing2);

          this.capsuleLight = new THREE.PointLight(0xfde047, 0, 8.5, 1.4);
          this.capsuleLight.position.set(0, 0.2, 0);
          this.capsuleGroup.add(this.capsuleLight);

          this.capsuleSparks = [];
          const sparkGeo = new THREE.OctahedronGeometry(0.045);
          const sparkMat = new THREE.MeshBasicMaterial({ color: 0xfef9c3 });
          for (let i = 0; i < 12; i++) {
            const sp = new THREE.Mesh(sparkGeo, sparkMat);
            sp.visible = false;
            this.capsuleGroup.add(sp);
            this.capsuleSparks.push({ mesh: sp, angle: (i / 12) * Math.PI * 2, radius: 0.45 + (i % 3) * 0.16, speed: 1 + (i % 2) * 0.5 });
          }

          g.add(this.capsuleGroup);
        } else if (o.type === 'plant') {
          const pot = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.18, 0.42, 10), new THREE.MeshStandardMaterial({ color: 0x9a3412 }));
          pot.position.y = 0.21;
          const leaves = new THREE.Mesh(new THREE.DodecahedronGeometry(0.36), new THREE.MeshStandardMaterial({ color: 0x15803d }));
          leaves.position.y = 0.68;
          g.add(pot, leaves);
        } else if (o.type === 'vase_case') {
          const stand = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.75, 0.7), new THREE.MeshStandardMaterial({ color: 0x334155 }));
          stand.position.y = 0.375;
          const vase = new THREE.Mesh(new THREE.SphereGeometry(0.18, 12, 12), new THREE.MeshStandardMaterial({ color: 0x2dd4bf, roughness: 0.25 }));
          vase.scale.set(0.85, 1.3, 0.85); vase.position.y = 1.0;
          g.add(stand, vase);
        } else if (o.type === 'noticeboard' || o.type === 'plaque') {
          const brd = new THREE.Mesh(new THREE.BoxGeometry(o.w - 0.15, 0.95, 0.12), new THREE.MeshStandardMaterial({ color: 0xd97706 }));
          brd.position.y = 1.25;
          g.add(brd);
        }

        this.scene.add(g);
      },

      createNpc3D(npc) {
        const g = new THREE.Group();
        g.position.set(npc.x / TILE, 0, npc.y / TILE);

        const isLib = !!npc.isLibrarian;
        const sp = isLib ? null : GAME_CONFIG.suspects[npc.suspectIdx];
        const skinMat = new THREE.MeshStandardMaterial({ color: 0xffe4cc, roughness: 0.65 });

        // ============================================================
        // A. 김진서 선생님 (잠만보 스타일 3D 캐릭터)
        // ============================================================
        if (isLib) {
          const tealMat = new THREE.MeshStandardMaterial({ color: 0x166d8c, roughness: 0.72 });
          const creamMat = new THREE.MeshStandardMaterial({ color: 0xf4ecd8, roughness: 0.78 });
          const clawMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.45 });
          const lineMat = new THREE.MeshBasicMaterial({ color: 0x18181b });

          // 1) 크림색 발 2개 + 발톱 3개씩
          [-0.27, 0.27].forEach(fx => {
            const foot = new THREE.Mesh(new THREE.SphereGeometry(0.145, 16, 12), creamMat);
            foot.scale.set(1.15, 0.52, 1.32);
            foot.position.set(fx, 0.075, 0.10);
            g.add(foot);
            [-0.065, 0, 0.065].forEach(cx => {
              const fClaw = new THREE.Mesh(new THREE.ConeGeometry(0.022, 0.065, 6), clawMat);
              fClaw.rotation.x = Math.PI / 2.2;
              fClaw.position.set(fx + cx, 0.06, 0.27);
              g.add(fClaw);
            });
          });

          // 2) 푸짐하고 둥근 청록색 몸통 + 크림색 큰 배
          const body = new THREE.Mesh(new THREE.SphereGeometry(0.45, 24, 20), tealMat);
          body.scale.set(1.14, 1.06, 0.96);
          body.position.set(0, 0.61, 0);
          g.add(body);

          const belly = new THREE.Mesh(new THREE.SphereGeometry(0.37, 24, 20), creamMat);
          belly.scale.set(1.06, 1.03, 0.76);
          belly.position.set(0, 0.59, 0.165);
          g.add(belly);

          // 3) 양옆으로 뻗은 두툼한 팔 + 흰 발톱 3개씩
          [-1, 1].forEach(side => {
            const armGroup = new THREE.Group();
            armGroup.position.set(side * 0.47, 0.74, 0.04);
            armGroup.rotation.z = side * 0.78;
            armGroup.rotation.y = -side * 0.18;

            const arm = new THREE.Mesh(new THREE.SphereGeometry(0.155, 16, 14), tealMat);
            arm.scale.set(0.88, 1.95, 0.85);
            arm.position.y = -0.14;
            armGroup.add(arm);

            [-0.055, 0, 0.055].forEach(cz => {
              const claw = new THREE.Mesh(new THREE.ConeGeometry(0.022, 0.07, 6), clawMat);
              claw.rotation.x = Math.PI;
              claw.position.set(0, -0.44, cz);
              armGroup.add(claw);
            });
            g.add(armGroup);
          });

          // 4) 머리 그룹 (뾰족 귀 + V자 이마 크림색 얼굴 + 실눈 + 송곳니 2개)
          const headGroup = new THREE.Group();
          headGroup.position.y = 1.24;

          const head = new THREE.Mesh(new THREE.SphereGeometry(0.30, 24, 20), tealMat);
          head.scale.set(1.06, 0.98, 0.94);
          headGroup.add(head);

          // 양쪽 뾰족한 귀 2개
          [-0.20, 0.20].forEach(ex => {
            const ear = new THREE.Mesh(new THREE.ConeGeometry(0.115, 0.25, 12), tealMat);
            ear.position.set(ex, 0.26, 0.0);
            ear.rotation.z = ex < 0 ? 0.26 : -0.26;
            headGroup.add(ear);
          });

          // 크림색 얼굴 패치 (볼 + 좌우 둥근 이마 + 중앙 청록 V자 쐐기)
          const faceBase = new THREE.Mesh(new THREE.SphereGeometry(0.245, 22, 18), creamMat);
          faceBase.scale.set(1.03, 0.94, 0.62);
          faceBase.position.set(0, -0.025, 0.135);
          headGroup.add(faceBase);

          [-0.088, 0.088].forEach(bx => {
            const browLobe = new THREE.Mesh(new THREE.SphereGeometry(0.115, 16, 14), creamMat);
            browLobe.scale.set(1.08, 1.0, 0.68);
            browLobe.position.set(bx, 0.115, 0.175);
            headGroup.add(browLobe);
          });

          const vForehead = new THREE.Mesh(new THREE.ConeGeometry(0.095, 0.16, 10), tealMat);
          vForehead.rotation.z = Math.PI;
          vForehead.scale.set(1.1, 1.0, 0.65);
          vForehead.position.set(0, 0.185, 0.22);
          headGroup.add(vForehead);

          // 평온하게 감은 실눈 2개
          [-0.095, 0.095].forEach(ex => {
            const eyeLine = new THREE.Mesh(new THREE.BoxGeometry(0.105, 0.015, 0.014), lineMat);
            eyeLine.position.set(ex, 0.055, 0.282);
            eyeLine.rotation.z = ex < 0 ? 0.08 : -0.08;
            headGroup.add(eyeLine);
          });

          // 일자 입 + 양쪽 앙증맞은 흰 송곳니 2개
          const mouthLine = new THREE.Mesh(new THREE.BoxGeometry(0.125, 0.014, 0.014), lineMat);
          mouthLine.position.set(0, -0.045, 0.288);
          headGroup.add(mouthLine);

          [-0.052, 0.052].forEach(tx => {
            const tooth = new THREE.Mesh(new THREE.ConeGeometry(0.018, 0.042, 6), clawMat);
            tooth.position.set(tx, -0.022, 0.292);
            headGroup.add(tooth);
          });

          g.add(headGroup);
          g.userData.headGroup = headGroup;
          g.userData.baseHeadY = 1.24;

          const lblSprite = this.makeNameSprite("김진서 선생님", false);
          lblSprite.position.set(0, 1.84, 0);
          lblSprite.visible = false;
          g.add(lblSprite);
          this.npcLabels[npc.id] = { sprite: lblSprite, unmet: false, isLib: true };

          this.scene.add(g);
          this.npcMeshes[npc.id] = g;
          return;
        }

        // ============================================================
        // B. 용의자 4명 (성별 · 가방 색 · 안경 유무 · 새 복장이 3D로 선명하게!)
        // ============================================================
        const isFemale = sp.gender === "여자";
        const shirtMat = new THREE.MeshStandardMaterial({ color: sp.shirtHex, roughness: 0.7 });
        const accentMat = new THREE.MeshStandardMaterial({ color: sp.accentHex, roughness: 0.7 });
        const hairMat = new THREE.MeshStandardMaterial({ color: sp.hairHex, roughness: 0.78 });
        const pantsMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.8 });
        const whiteMat = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.55 });
        const shoeMat = new THREE.MeshStandardMaterial({ color: isFemale ? 0x27272a : 0xf8fafc, roughness: 0.5 });

        // 1) 다리 & 신발 (장한나는 여학생 치마 + 흰 양말 + 로퍼 / 남학생 3명은 바지 + 운동화)
        if (isFemale) {
          [-0.085, 0.085].forEach(lx => {
            const shoe = new THREE.Mesh(new THREE.SphereGeometry(0.07, 12, 10), shoeMat);
            shoe.scale.set(1, 0.62, 1.32);
            shoe.position.set(lx, 0.045, 0.025);
            const sock = new THREE.Mesh(new THREE.CylinderGeometry(0.048, 0.044, 0.16, 12), whiteMat);
            sock.position.set(lx, 0.14, 0);
            const knee = new THREE.Mesh(new THREE.CylinderGeometry(0.052, 0.048, 0.16, 12), skinMat);
            knee.position.set(lx, 0.28, 0);
            g.add(shoe, sock, knee);
          });
          // 귀여운 네이비 플리츠 스커트
          const skirt = new THREE.Mesh(new THREE.CylinderGeometry(0.17, 0.27, 0.24, 18), pantsMat);
          skirt.position.y = 0.42;
          g.add(skirt);
        } else {
          [-0.095, 0.095].forEach(lx => {
            const shoe = new THREE.Mesh(new THREE.SphereGeometry(0.075, 12, 10), shoeMat);
            shoe.scale.set(1, 0.65, 1.35);
            shoe.position.set(lx, 0.05, 0.03);
            const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.062, 0.056, 0.34, 12), pantsMat);
            leg.position.set(lx, 0.23, 0);
            g.add(shoe, leg);
          });
        }

        // 2) 캐릭터별 개성 있는 상체 복장
        const torso = new THREE.Mesh(
          new THREE.CylinderGeometry(isFemale ? 0.15 : 0.17, isFemale ? 0.19 : 0.21, 0.42, 16),
          shirtMat
        );
        torso.position.y = isFemale ? 0.64 : 0.58;
        g.add(torso);

        if (sp.outfitType === "sporty") {
          // 정성빈: 스포티 야구점퍼 흰색 소매 & 가슴 스트라이프
          const stripe = new THREE.Mesh(new THREE.BoxGeometry(0.07, 0.34, 0.04), whiteMat);
          stripe.position.set(0, 0.59, 0.19);
          g.add(stripe);
        } else if (sp.outfitType === "skirt") {
          // 장한나: 블라우스 칼라 + 예쁜 리본
          const collar = new THREE.Mesh(new THREE.TorusGeometry(0.125, 0.03, 8, 16), whiteMat);
          collar.rotation.x = Math.PI / 2; collar.position.y = 0.83;
          const bow = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.055, 0.04), accentMat);
          bow.position.set(0, 0.78, 0.16);
          g.add(collar, bow);
        } else if (sp.outfitType === "hoodie") {
          // 주재훈: 후드티 목둘레 후드 + 앞끈 2개
          const hood = new THREE.Mesh(new THREE.TorusGeometry(0.15, 0.045, 8, 16), accentMat);
          hood.rotation.x = Math.PI / 2.2; hood.position.set(0, 0.77, -0.02);
          [-0.04, 0.04].forEach(sx => {
            const cord = new THREE.Mesh(new THREE.CylinderGeometry(0.009, 0.009, 0.14, 6), whiteMat);
            cord.position.set(sx, 0.67, 0.195);
            g.add(cord);
          });
          g.add(hood);
        } else if (sp.outfitType === "vest") {
          // 진태현: 니트 조끼 + 흰 셔츠 칼라 + 넥타이
          const collar = new THREE.Mesh(new THREE.TorusGeometry(0.13, 0.032, 8, 16), whiteMat);
          collar.rotation.x = Math.PI / 2; collar.position.y = 0.78;
          const tie = new THREE.Mesh(new THREE.BoxGeometry(0.045, 0.20, 0.03), accentMat);
          tie.position.set(0, 0.67, 0.195);
          g.add(collar, tie);
        }

        // 양팔 & 손
        const armMat = (sp.outfitType === "sporty" || sp.outfitType === "vest") ? whiteMat : shirtMat;
        [-1, 1].forEach(side => {
          const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.046, 0.30, 12), armMat);
          arm.position.set(side * 0.23, isFemale ? 0.65 : 0.60, 0.02);
          arm.rotation.z = side * 0.26;
          const hand = new THREE.Mesh(new THREE.SphereGeometry(0.056, 12, 12), skinMat);
          hand.position.set(side * 0.27, isFemale ? 0.50 : 0.45, 0.03);
          g.add(arm, hand);
        });

        // 3) 선명한 책가방 (파란색 vs 검은색이 어둠 속에서도 정면·측면·후면 모두 또렷하게!)
        const isBlackBag = sp.bagColorName === "검은색";
        const bMat = new THREE.MeshStandardMaterial({
          color: isBlackBag ? 0x1e2430 : 0x2563eb,
          roughness: 0.45,
          metalness: isBlackBag ? 0.18 : 0.08
        });
        const trimMat = new THREE.MeshStandardMaterial({
          color: isBlackBag ? 0x94a3b8 : 0x93c5fd,
          roughness: 0.4,
          emissive: isBlackBag ? 0x1e293b : 0x1d4ed8,
          emissiveIntensity: 0.25
        });
        const bagBody = new THREE.Mesh(new THREE.BoxGeometry(0.39, 0.39, 0.21), bMat);
        bagBody.position.set(0, 0.60, -0.22);
        const bagTop = new THREE.Mesh(new THREE.CylinderGeometry(0.105, 0.105, 0.39, 12), bMat);
        bagTop.rotation.z = Math.PI / 2; bagTop.position.set(0, 0.79, -0.22);
        const pocket = new THREE.Mesh(new THREE.BoxGeometry(0.30, 0.17, 0.07), bMat);
        pocket.position.set(0, 0.52, -0.33);
        const zipper = new THREE.Mesh(new THREE.BoxGeometry(0.31, 0.025, 0.02), trimMat);
        zipper.position.set(0, 0.60, -0.365);
        // 앞쪽 굵은 어깨끈 (정면에서 봐도 검은 가방 / 파란 가방 색상이 한눈에!)
        const strapL = new THREE.Mesh(new THREE.TorusGeometry(0.15, 0.038, 8, 16, Math.PI), bMat);
        strapL.rotation.y = Math.PI / 2; strapL.position.set(-0.145, 0.68, -0.01);
        const strapR = strapL.clone(); strapR.position.x = 0.145;
        g.add(bagBody, bagTop, pocket, zipper, strapL, strapR);

        // 4) 귀여운 머리 그룹
        const headGroup = new THREE.Group();
        const baseHeadY = isFemale ? 1.07 : 1.04;
        headGroup.position.y = baseHeadY;

        const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.058, 0.068, 0.10, 10), skinMat);
        neck.position.y = -0.22;
        headGroup.add(neck);

        const head = new THREE.Mesh(new THREE.SphereGeometry(0.255, 22, 18), skinMat);
        head.scale.set(1.04, 0.96, 0.98);
        headGroup.add(head);

        [-0.25, 0.25].forEach(ex => {
          const ear = new THREE.Mesh(new THREE.SphereGeometry(0.052, 10, 10), skinMat);
          ear.position.set(ex, -0.01, 0.01);
          headGroup.add(ear);
        });

        const eyeBlack = new THREE.MeshBasicMaterial({ color: 0x18181b });
        const eyeSpark = new THREE.MeshBasicMaterial({ color: 0xffffff });
        const blushMat = new THREE.MeshBasicMaterial({ color: 0xf472b6, transparent: true, opacity: isFemale ? 0.55 : 0.38 });
        [-0.095, 0.095].forEach(ex => {
          const eye = new THREE.Mesh(new THREE.SphereGeometry(0.038, 12, 12), eyeBlack);
          eye.scale.set(0.95, 1.12, 0.5);
          eye.position.set(ex, -0.005, 0.232);
          const spark = new THREE.Mesh(new THREE.SphereGeometry(0.014, 8, 8), eyeSpark);
          spark.position.set(ex - 0.012, 0.012, 0.251);
          const blush = new THREE.Mesh(new THREE.SphereGeometry(0.042, 10, 8), blushMat);
          blush.scale.set(1.25, 0.65, 0.3);
          blush.position.set(ex * 1.48, -0.068, 0.21);
          headGroup.add(eye, spark, blush);
        });

        const smile = new THREE.Mesh(
          new THREE.TorusGeometry(0.036, 0.009, 6, 12, Math.PI),
          new THREE.MeshBasicMaterial({ color: 0x9a3412 })
        );
        smile.rotation.z = Math.PI;
        smile.position.set(0, -0.088, 0.24);
        headGroup.add(smile);

        // 5) 스타일별 3D 머리카락
        const crown = new THREE.Mesh(new THREE.SphereGeometry(0.28, 22, 18), hairMat);
        crown.scale.set(1.04, 1.0, 1.04);
        crown.position.set(0, 0.045, -0.045);
        headGroup.add(crown);

        if (sp.hairStyle === "spiky") {
          // 정성빈: 발랄한 뾰족 스포츠 숏컷
          [[-0.14, 0.14, 0.20, 0.25], [-0.05, 0.16, 0.22, 0.05], [0.05, 0.16, 0.22, -0.08], [0.14, 0.14, 0.20, -0.25]].forEach(([bx, by, bz, rz]) => {
            const tuft = new THREE.Mesh(new THREE.ConeGeometry(0.072, 0.15, 10), hairMat);
            tuft.position.set(bx, by, bz);
            tuft.rotation.set(0.55, 0, Math.PI + rz);
            headGroup.add(tuft);
          });
          [[-0.08, 0.31, 0.02, 0.22], [0.02, 0.34, 0.05, -0.08], [0.12, 0.30, -0.02, -0.32]].forEach(([sx, sy, sz, rz]) => {
            const spk = new THREE.Mesh(new THREE.ConeGeometry(0.068, 0.15, 10), hairMat);
            spk.position.set(sx, sy, sz);
            spk.rotation.z = rz;
            headGroup.add(spk);
          });
        } else if (sp.hairStyle === "dandy") {
          // 진태현: 차분한 댄디컷
          [-0.12, -0.04, 0.04, 0.12].forEach(bx => {
            const b = new THREE.Mesh(new THREE.SphereGeometry(0.076, 12, 10), hairMat);
            b.scale.set(1.0, 1.25, 0.78);
            b.position.set(bx, 0.15, 0.202);
            headGroup.add(b);
          });
          [-0.23, 0.23].forEach(sx => {
            const side = new THREE.Mesh(new THREE.SphereGeometry(0.08, 10, 10), hairMat);
            side.scale.set(0.8, 1.32, 0.9);
            side.position.set(sx, 0.0, 0.03);
            headGroup.add(side);
          });
        } else if (sp.hairStyle === "long") {
          // 장한나: 긴 갈색 생머리 + 귀여운 핑크 리본 머리띠
          const backLong = new THREE.Mesh(new THREE.BoxGeometry(0.48, 0.56, 0.15), hairMat);
          backLong.position.set(0, -0.22, -0.17);
          headGroup.add(backLong);
          [-0.23, 0.23].forEach(sx => {
            const strand = new THREE.Mesh(new THREE.CylinderGeometry(0.068, 0.078, 0.48, 12), hairMat);
            strand.position.set(sx, -0.16, 0.02);
            headGroup.add(strand);
          });
          [-0.11, -0.035, 0.035, 0.11].forEach(bx => {
            const b = new THREE.Mesh(new THREE.SphereGeometry(0.072, 12, 10), hairMat);
            b.scale.set(0.95, 1.25, 0.75);
            b.position.set(bx, 0.15, 0.206);
            headGroup.add(b);
          });
          const headband = new THREE.Mesh(
            new THREE.TorusGeometry(0.275, 0.022, 8, 22, Math.PI),
            new THREE.MeshStandardMaterial({ color: 0xfb7185, emissive: 0x881337, emissiveIntensity: 0.25 })
          );
          headband.position.set(0, 0.06, 0.03);
          const ribbon = new THREE.Mesh(new THREE.BoxGeometry(0.13, 0.05, 0.04), new THREE.MeshStandardMaterial({ color: 0xfda4af }));
          ribbon.position.set(-0.18, 0.24, 0.12);
          ribbon.rotation.z = 0.45;
          headGroup.add(headband, ribbon);
        } else {
          // 주재훈: 깔끔한 6:4 가르마 남자 머리
          const leftSweep = new THREE.Mesh(new THREE.SphereGeometry(0.13, 14, 12), hairMat);
          leftSweep.scale.set(1.3, 0.85, 0.75);
          leftSweep.position.set(-0.08, 0.16, 0.19);
          leftSweep.rotation.z = 0.25;
          const rightSweep = new THREE.Mesh(new THREE.SphereGeometry(0.105, 14, 12), hairMat);
          rightSweep.scale.set(1.1, 0.85, 0.75);
          rightSweep.position.set(0.12, 0.15, 0.19);
          rightSweep.rotation.z = -0.35;
          [-0.225, 0.225].forEach(sx => {
            const side = new THREE.Mesh(new THREE.SphereGeometry(0.078, 10, 10), hairMat);
            side.scale.set(0.8, 1.32, 0.9);
            side.position.set(sx, 0.01, 0.04);
            headGroup.add(side);
          });
          headGroup.add(leftSweep, rightSweep);
        }

        // 6) 또렷한 동글이 안경 (정성빈·장한나·진태현 착용 / 범인 주재훈 미착용!)
        if (sp.hasGlasses) {
          const glMat = new THREE.MeshStandardMaterial({ color: 0x27272a, metalness: 0.45, roughness: 0.3 });
          const lensMat = new THREE.MeshBasicMaterial({ color: 0xe0f2fe, transparent: true, opacity: 0.46, side: THREE.DoubleSide });
          [-0.095, 0.095].forEach(gx => {
            const ring = new THREE.Mesh(new THREE.TorusGeometry(0.068, 0.015, 8, 22), glMat);
            ring.position.set(gx, -0.005, 0.255);
            const lens = new THREE.Mesh(new THREE.CircleGeometry(0.064, 18), lensMat);
            lens.position.set(gx, -0.005, 0.253);
            headGroup.add(ring, lens);
          });
          const bridge = new THREE.Mesh(new THREE.BoxGeometry(0.056, 0.015, 0.014), glMat);
          bridge.position.set(0, -0.005, 0.256);
          headGroup.add(bridge);
        }

        g.add(headGroup);
        g.userData.headGroup = headGroup;
        g.userData.baseHeadY = baseHeadY;

        // 7) 캐릭터 위 이름표 스프라이트 (가까이 갔을 때만 표시!)
        const unmet = !state.metSuspects.includes(sp.id);
        const lblText = unmet ? "❓ 누군가 있다!" : sp.name;
        const lblSprite = this.makeNameSprite(lblText, unmet);
        lblSprite.position.set(0, 1.56, 0);
        lblSprite.visible = false;
        g.add(lblSprite);
        this.npcLabels[npc.id] = { sprite: lblSprite, unmet, isLib: false };

        this.scene.add(g);
        this.npcMeshes[npc.id] = g;
      },

      bindPointerLook(el) {
        const onStart = (cx, cy) => {
          if (isModalOpen() || isDialogOpen()) return;
          this.dragging = true;
          this.lastPointerX = cx;
          this.lastPointerY = cy;
        };
        const onMove = (cx, cy) => {
          if (!this.dragging) return;
          const dx = cx - this.lastPointerX;
          const dy = cy - this.lastPointerY;
          this.lastPointerX = cx;
          this.lastPointerY = cy;
          state.fpYaw = normalizeAngle(state.fpYaw + dx * 0.0048);
          state.fpPitch = Math.max(-0.35, Math.min(0.35, state.fpPitch - dy * 0.0032));
        };
        const onEnd = () => { this.dragging = false; };

        el.addEventListener('mousedown', (e) => onStart(e.clientX, e.clientY));
        window.addEventListener('mousemove', (e) => onMove(e.clientX, e.clientY));
        window.addEventListener('mouseup', onEnd);

        el.addEventListener('touchstart', (e) => {
          if (e.touches.length === 1) onStart(e.touches[0].clientX, e.touches[0].clientY);
        }, { passive: true });
        el.addEventListener('touchmove', (e) => {
          if (this.dragging && e.touches.length === 1) onMove(e.touches[0].clientX, e.touches[0].clientY);
        }, { passive: true });
        el.addEventListener('touchend', onEnd);
        el.addEventListener('touchcancel', onEnd);
      },

      resize() {
        if (!this.ready) return;
        this.camera.aspect = window.innerWidth / window.innerHeight;
        this.camera.updateProjectionMatrix();
        this.renderer.setSize(window.innerWidth, window.innerHeight);
      },

      render(moving) {
        if (!this.ready) return;

        // 1인칭 카메라 위치·시선 방향 및 손전등·손 흔들림 업데이트
        const px3 = state.px / TILE;
        const pz3 = state.py / TILE;
        const bob = moving ? Math.sin(walkPhase * 2) * 0.045 : Math.sin(animTick * 0.04) * 0.008;
        const eyeY = 1.24 + bob;
        this.camera.position.set(px3, eyeY, pz3);

        const lookX = px3 + Math.cos(state.fpYaw) * Math.cos(state.fpPitch) * 6;
        const lookY = eyeY + Math.sin(state.fpPitch) * 6;
        const lookZ = pz3 + Math.sin(state.fpYaw) * Math.cos(state.fpPitch) * 6;
        this.camera.lookAt(lookX, lookY, lookZ);

        this.spotLight.position.set(px3, eyeY - 0.08, pz3);
        this.spotTarget.position.set(lookX, lookY - 0.15, lookZ);
        this.nearLight.position.set(px3, eyeY + 0.05, pz3);

        if (this.handGroup) {
          this.handGroup.position.x = 0.24 + (moving ? Math.cos(walkPhase) * 0.015 : 0);
          this.handGroup.position.y = -0.23 + (moving ? Math.abs(Math.sin(walkPhase)) * 0.02 : Math.sin(animTick * 0.04) * 0.004);
        }

        // NPC들이 탐정 쪽을 부드럽게 바라보고 귀엽게 숨쉬기 애니메이션 + 근거리 이름표 갱신
        NPCS.forEach((n, idx) => {
          const m = this.npcMeshes[n.id];
          if (!m) return;
          m.lookAt(px3, 0, pz3);
          const hg = m.userData.headGroup;
          if (hg) {
            const baseY = m.userData.baseHeadY || 1.04;
            hg.position.y = baseY + Math.sin(animTick * 0.06 + idx * 1.4) * 0.015;
            hg.rotation.z = Math.sin(animTick * 0.035 + idx * 2.1) * 0.045;
          }

          const lblInfo = this.npcLabels[n.id];
          if (lblInfo) {
            const dist = Math.hypot(px3 - n.x / TILE, pz3 - n.y / TILE);
            lblInfo.sprite.visible = dist < 4.5;
            if (!lblInfo.isLib) {
              const sp = GAME_CONFIG.suspects[n.suspectIdx];
              const nowUnmet = !state.metSuspects.includes(sp.id);
              if (nowUnmet !== lblInfo.unmet) {
                m.remove(lblInfo.sprite);
                const newSp = this.makeNameSprite(nowUnmet ? "❓ 누군가 있다!" : sp.name, nowUnmet);
                newSp.position.set(0, 1.56, 0);
                m.add(newSp);
                this.npcLabels[n.id] = { sprite: newSp, unmet: nowUnmet, isLib: false };
              }
            }
          }
        });

        // 파일함/사물함 해결 LED 색 업데이트
        Object.keys(this.cabinetLights).forEach(sk => {
          const m = this.cabinetLights[sk];
          if (m && m.material) {
            m.material.color.set(state.solved[sk] ? 0x34d399 : (sk === 's1' ? 0xfbbf24 : 0xef4444));
          }
        });

        // 다음 목표 부유 마커 업데이트
        const gPos = getGoalWorldPos();
        if (this.goalBeacon) {
          if (gPos && !state.ended) {
            this.goalBeacon.visible = true;
            this.goalBeacon.position.set(gPos.x / TILE, 1.88 + Math.sin(animTick * 0.12) * 0.12, gPos.y / TILE);
          } else {
            this.goalBeacon.visible = false;
          }
        }

        // 황금 타임캡슐 빛남 애니메이션 (범인 검거 후!)
        if (this.capsuleGroup) {
          const glowing = state.culpritCaught;
          if (glowing) {
            const pulse = 0.5 + 0.5 * Math.sin(animTick * 0.12);
            this.capsuleGroup.position.y = 0.92 + Math.sin(animTick * 0.09) * 0.1;
            this.capsuleMesh.rotation.y += 0.028;
            this.capsuleMesh.material.emissive.set(0xf59e0b);
            this.capsuleMesh.material.emissiveIntensity = 1.1 + pulse * 0.8;
            this.capsuleRing1.visible = true;
            this.capsuleRing2.visible = true;
            this.capsuleRing1.rotation.x += 0.03;
            this.capsuleRing1.rotation.y += 0.025;
            this.capsuleRing2.rotation.y -= 0.035;
            this.capsuleRing2.rotation.z += 0.02;
            this.capsuleLight.intensity = 2.6 + pulse * 1.4;
            this.capsuleSparks.forEach(sp => {
              sp.mesh.visible = true;
              const a = sp.angle + animTick * 0.035 * sp.speed;
              sp.mesh.position.set(Math.cos(a) * sp.radius, Math.sin(a * 2) * 0.35, Math.sin(a) * sp.radius);
              sp.mesh.rotation.y += 0.08;
            });
          } else {
            this.capsuleGroup.position.y = 0.78;
            this.capsuleMesh.material.emissiveIntensity = 0.18;
            this.capsuleRing1.visible = false;
            this.capsuleRing2.visible = false;
            this.capsuleLight.intensity = 0;
            this.capsuleSparks.forEach(sp => sp.mesh.visible = false);
          }
        }

        this.renderer.render(this.scene, this.camera);
      }
    };

    window.addEventListener('resize', () => {
      fpEngine.resize();
    });

    /* =========================================================================
     * 15. 메인 게임 루프 (1인칭 3D 전용 구동)
     * ========================================================================= */
    function gameLoop() {
      animTick++;
      let moving = false;

      if (state.started && !isModalOpen() && !isDialogOpen()) {
        // 1인칭 3D 이동: ↑↓ 전진/후진, ←→ 좌/우 시선 회전
        const moveSpeed = 3.6;
        const turnSpeed = 0.048;
        if (keys.left) state.fpYaw = normalizeAngle(state.fpYaw - turnSpeed);
        if (keys.right) state.fpYaw = normalizeAngle(state.fpYaw + turnSpeed);

        let moveDir = 0;
        if (keys.up) moveDir += 1;
        if (keys.down) moveDir -= 0.85;

        if (moveDir !== 0) {
          const dx = Math.cos(state.fpYaw) * moveSpeed * moveDir;
          const dy = Math.sin(state.fpYaw) * moveSpeed * moveDir;
          if (dx !== 0 && canMoveTo(state.px + dx, state.py)) state.px += dx;
          if (dy !== 0 && canMoveTo(state.px, state.py + dy)) state.py += dy;
          walkPhase += 0.085;
          moving = true;
        }

        // 근처 상호작용 대상 안내 라벨 (우하단 + 중앙 조준점)
        const near = findNearbyTarget();
        const lbl = document.getElementById('nearbyLabel');
        const fpPrompt = document.getElementById('fpPrompt');
        const fpDot = document.getElementById('fpDot');
        if (near) {
          lbl.textContent = `🔦 ${near.label}`;
          lbl.classList.remove('hidden');
          fpPrompt.textContent = `🔦 ${near.label} (Space)`;
          fpPrompt.classList.remove('hidden');
          fpDot.style.transform = "scale(1.5)";
        } else {
          lbl.classList.add('hidden');
          fpPrompt.classList.add('hidden');
          fpDot.style.transform = "scale(1)";
        }
      }

      if (fpEngine.ready) {
        fpEngine.render(moving);
      }
      drawMinimap();
      requestAnimationFrame(gameLoop);
    }

    window.onload = function () {
      document.getElementById('introTreasureName').textContent = GAME_CONFIG.treasureName;
      fpEngine.init();
      renderStartCustomizer();
      if (state.started) {
        document.getElementById('continueBtn').classList.remove('hidden');
      }
      gameLoop();
    };
  </script>
</body>
</html>
