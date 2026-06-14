[돼지 왕국 캡슐 뽑기.html](https://github.com/user-attachments/files/28928338/default.html)
<!DOCTYPE html>
<!-- saved from url=(0062)http://127.0.0.1:8017/pig-gacha-game.html?v=capsule-clean-exit -->
<html lang="ko"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>돼지 왕국 캡슐 뽑기</title>
  <link rel="stylesheet" href="./돼지 왕국 캡슐 뽑기_files/pig-gacha-style.css">
</head>
<body>
  <main class="game-shell">
    <header class="topbar">
      <h1>돼지 캡슐을 열어 보세요!</h1>
      <div class="wallet">
        <span>총 점수</span>
        <strong id="totalScore">91</strong>
      </div>
    </header>

    <section class="game-layout simple-mode" aria-label="돼지 왕국 캡슐 뽑기 게임">
      <section class="capsule-zone">
        <div class="machine idle" id="machine">
          <div class="machine-top">
            <span></span><span></span><span></span><span></span><span></span>
          </div>
          <div class="glass-orb" id="glassOrb">
            <div class="orb-shine"></div>
            <div class="capsules" id="capsules"><span class="mini-capsule" style="left:24px;top:92px;--r:-28deg;--a:#ffd45a;--b:#7db7ff;--d:0s"></span><span class="mini-capsule" style="left:80px;top:70px;--r:24deg;--a:#ff7aa9;--b:#caa7ff;--d:-0.38s"></span><span class="mini-capsule" style="left:174px;top:78px;--r:-12deg;--a:#87f7c1;--b:#66a6ff;--d:-0.76s"></span><span class="mini-capsule" style="left:210px;top:136px;--r:34deg;--a:#ffe66d;--b:#ff9a38;--d:-1.1400000000000001s"></span><span class="mini-capsule" style="left:48px;top:182px;--r:18deg;--a:#ffd45a;--b:#7db7ff;--d:-1.52s"></span><span class="mini-capsule" style="left:128px;top:180px;--r:-34deg;--a:#ff7aa9;--b:#caa7ff;--d:-1.9s"></span><span class="mini-capsule" style="left:196px;top:210px;--r:15deg;--a:#87f7c1;--b:#66a6ff;--d:-2.2800000000000002s"></span><span class="mini-capsule" style="left:88px;top:242px;--r:-12deg;--a:#ffe66d;--b:#ff9a38;--d:-2.66s"></span></div>
            <div class="capsule-stage" id="capsuleStage">
              <div class="capsule active" id="mainCapsule">
                <div class="cap-top" style="background: linear-gradient(120deg, rgb(255, 212, 90), rgb(255, 240, 111) 55%, rgb(255, 212, 90));"></div>
                <div class="cap-band"></div>
                <div class="cap-bottom" style="background: linear-gradient(120deg, rgba(235, 246, 255, 0.94), rgb(120, 183, 255));"></div>
              </div>
              <div class="character-card" id="characterCard">
                <div class="pig-character pig-honey" id="pigCharacter">
    <span class="ear left"></span>
    <span class="ear right"></span>
    <span class="snout"></span>
    <span class="honey"></span>
  </div>
                <strong class="character-name" id="characterName" style="color: rgb(255, 178, 60); box-shadow: rgba(255, 178, 60, 0.4) 0px 0px 22px, rgba(0, 0, 0, 0.28) 0px 8px 24px;">꿀돼지</strong>
              </div>
            </div>
          </div>
          <div class="machine-base">
            <div class="coin-slot"></div>
            <div class="door"></div>
            <div class="stickers">
              <b>8</b><i>★</i><em>♥</em>
            </div>
          </div>
        </div>
        <div class="announce" id="announce">10회 뽑기가 끝났습니다.</div>
        <div class="controls">
          <button type="button" class="draw-main-button" id="drawButton">뽑기</button>
          <button type="button" class="ten-button" id="autoButton">10회 뽑기</button>
          <button type="button" class="skip-button" id="skipButton" disabled="">스킵</button>
          <button type="button" class="reset-button" id="resetButton">초기화</button>
        </div>
      </section>

      <aside class="result-sidebar">
        <div class="result-panel">
          <div>
            <p id="rarityText" style="color: rgb(255, 178, 60);">SWEET</p>
            <h2 id="resultName" style="color: rgb(255, 178, 60);">달콤한 꿀돼지가 통통 튀어나왔습니다.</h2>
          </div>
          <strong id="resultScore" style="color: rgb(255, 178, 60);">+2점</strong>
        </div>

        <div class="bottom-grid">
          <section>
            <h2>확률표</h2>
            <div id="oddsList">
      <div class="odds-row">
        <span style="color:#ffd45a">돼지 신</span>
        <strong>0.7%</strong>
      </div>
    
      <div class="odds-row">
        <span style="color:#ff4d6d">돼지 왕</span>
        <strong>3.0%</strong>
      </div>
    
      <div class="odds-row">
        <span style="color:#18d8ff">돼지 부자</span>
        <strong>5.9%</strong>
      </div>
    
      <div class="odds-row">
        <span style="color:#5ef08d">돼지 평민</span>
        <strong>11.9%</strong>
      </div>
    
      <div class="odds-row">
        <span style="color:#dce8ff">돼지 노예</span>
        <strong>23.7%</strong>
      </div>
    
      <div class="odds-row">
        <span style="color:#ffb23c">꿀돼지</span>
        <strong>47.4%</strong>
      </div>
    
      <div class="odds-row">
        <span style="color:#9b6cff">돼지 배신자</span>
        <strong>7.4%</strong>
      </div>
    </div>
          </section>
          <section>
            <h2>이번 판 기록</h2>
            <div id="history">
    <div class="history-row">
      <span style="color:#ffb23c">1. 꿀돼지</span>
      <strong>+2</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#dce8ff">2. 돼지 노예</span>
      <strong>+5</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#dce8ff">3. 돼지 노예</span>
      <strong>+5</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#9b6cff">4. 돼지 배신자</span>
      <strong>-30</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#18d8ff">5. 돼지 부자</span>
      <strong>+25</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#ff4d6d">6. 돼지 왕</span>
      <strong>+50</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#ffb23c">7. 꿀돼지</span>
      <strong>+2</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#dce8ff">8. 돼지 노예</span>
      <strong>+5</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#ffb23c">9. 꿀돼지</span>
      <strong>+2</strong>
    </div>
  
    <div class="history-row">
      <span style="color:#18d8ff">10. 돼지 부자</span>
      <strong>+25</strong>
    </div>
  </div>
          </section>
        </div>
      </aside>
    </section>
  </main>

  <script src="./돼지 왕국 캡슐 뽑기_files/pig-gacha-game.js.다운로드"></script>


</body></html>
