<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>HOANGDZ VIPP - ROBOT 90° G16</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
:root { --neon: #00ffcc; --tai: #ffffff; --xiu: #ffcc00; --bg: rgba(0, 15, 10, 0.95); --glow: 0 0 15px var(--neon); }
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; font-family: 'Share Tech Mono', monospace; }
body, html { margin: 0; padding: 0; width: 100%; height: 100%; background: #000; overflow: hidden; color: #fff; }

/* MÀN HÌNH GIỚI THIỆU */
#gameHub { position: fixed; inset: 0; z-index: 100000; background: radial-gradient(circle, #002b20 0%, #000 100%); display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 20px; }
.hub-logo { font-family: 'Orbitron'; font-size: 35px; color: var(--neon); text-shadow: var(--glow); margin-bottom: 10px; }
.hub-desc { max-width: 500px; background: rgba(0, 255, 204, 0.1); border: 1px solid var(--neon); border-radius: 15px; padding: 20px; margin-bottom: 30px; font-size: 13px; color: #00ffcc; line-height: 1.6; box-shadow: inset 0 0 20px rgba(0,255,204,0.2); }
.game-grid { display: grid; grid-template-columns: repeat(3, 115px); gap: 15px; }
.game-card { background: rgba(0, 40, 30, 0.8); border: 2px solid var(--neon); border-radius: 15px; padding: 12px; cursor: pointer; transition: 0.3s; }
.game-card:hover { transform: scale(1.1); box-shadow: var(--glow); }
.game-card img { width: 55px; height: 55px; border-radius: 12px; margin-bottom: 8px; }

/* APP CHÍNH - FULL SCREEN */
#mainApp { display: none; width: 100vw; height: 100vh; position: relative; }
#gameIframe { width: 100%; height: 100%; border: none; background: #000; display: block; }

/* NÚT THOÁT - GÓC TRÁI TRÊN */
#exitBtn { position: absolute; top: 15px; left: 15px; z-index: 1000000; background: rgba(255, 0, 0, 0.6); border: 2px solid #ff4444; color: #fff; padding: 8px 15px; border-radius: 8px; font-weight: 900; cursor: pointer; text-shadow: 0 0 5px #000; }

/* TOOL ROBOT 90 ĐỘ */
#masterTool {
    position: absolute; left: 30px; top: 50%;
    z-index: 999999; transform-origin: left center;
    display: flex; align-items: center; gap: 15px;
    touch-action: none; transform: translateY(-50%) scale(0.9);
}

.robot-img { width: 110px; filter: drop-shadow(0 0 15px var(--neon)); animation: float 3s infinite ease-in-out; pointer-events: none; }
@keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }

.panel-horizontal {
    display: flex; flex-direction: row; align-items: center;
    background: var(--bg); backdrop-filter: blur(15px);
    border: 2px solid var(--neon); border-radius: 20px; padding: 15px 25px;
    gap: 20px; box-shadow: 0 0 40px rgba(0, 255, 204, 0.4);
}

.zoom-ctrl { display: flex; flex-direction: column; gap: 8px; }
.zoom-ctrl button { background: #000; border: 1.5px solid var(--neon); color: var(--neon); width: 35px; height: 35px; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 20px; }

.input-area { display: flex; flex-direction: column; gap: 5px; width: 180px; }
.input-md5 { background: #000; border: 1.5px solid var(--neon); padding: 12px; color: var(--neon); text-align: center; border-radius: 10px; outline: none; font-size: 14px; font-weight: 900; }

.result-display { min-width: 160px; text-align: center; background: rgba(0,0,0,0.8); border-radius: 15px; padding: 10px; border: 1px solid var(--neon); position: relative; }
#resTxt { font-family: 'Orbitron'; font-size: 32px; font-weight: 900; color: #fff; margin: 4px 0; }
#analyzing { font-size: 11px; color: #00ff88; display: none; font-weight: bold; animation: pulse 1s infinite; }
@keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.5; } }

.action-btns { display: flex; flex-direction: column; gap: 8px; }
.btn-v { padding: 10px 20px; border: none; border-radius: 10px; font-weight: 900; font-size: 12px; cursor: pointer; text-transform: uppercase; transition: 0.2s; }
.btn-tai { background: #fff; color: #000; box-shadow: 0 0 10px #fff; }
.btn-xiu { background: #ffcc00; color: #000; box-shadow: 0 0 10px #ffcc00; }
.btn-v:active { transform: scale(0.9); }

/* POPUP CHÚC MỪNG */
#winPopup {
    display: none; position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
    z-index: 2000000; background: rgba(0, 255, 204, 0.95); color: #000;
    padding: 30px; border-radius: 20px; text-align: center;
    box-shadow: 0 0 100px var(--neon); border: 5px solid #fff;
    animation: winIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
@keyframes winIn { from { transform: translate(-50%, -50%) scale(0); } to { transform: translate(-50%, -50%) scale(1); } }
#winPopup h2 { font-family: 'Orbitron'; margin: 0; font-size: 24px; }
#winPopup p { font-weight: 900; font-size: 18px; margin: 10px 0; }
</style>
</head>
<body>

<div id="gameHub">
    <div class="hub-logo">HOANGDZ VIPP</div>
    <div class="hub-desc">
        <b>ROBOT PHÂN TÍCH MD5 G16 PRO</b><br>
        Chào mừng cao thủ! Hệ thống AI đã sẵn sàng phân tích thuật toán mã hóa MD5. Dán mã vào Tool để Robot thực hiện "Hex-Sum Analysis". <br>
        <i>Cơ chế Adjustment: Tự động bẻ cầu x2.5 khi gặp chuỗi sai.</i>
    </div>
    <div class="game-grid">
        <div class="game-card" onclick="launch('https://play.betvip.fit/?utm_source=betvip.ceo&utm_campaign=betvip.ceo&utm_medium=betvip.ceo&utm_term=betvip.ceo')">
            <img src="https://i.postimg.cc/ZqqrCCjQ/A3EFE26C-7E67-4AFF-A21F-130E42D235EE.png"><div>BETVIP</div>
        </div>
        <div class="game-card" onclick="launch('https://lc79b.bet')">
            <img src="https://i.postimg.cc/JnLWCgjm/3E497BE2-D59F-46D3-BCCF-FDC2E3A9929C.png"><div>LC79</div>
        </div>
        <div class="game-card" onclick="launch('https://68gbvn88.bar')">
            <img src="https://i.postimg.cc/mD7XFp9t/68gamebai.png"><div>68GB</div>
        </div>
    </div>
</div>

<div id="mainApp">
    <button id="exitBtn" onclick="location.reload()">THOÁT GAME</button>
    <iframe id="gameIframe" src=""></iframe>
    
    <div id="masterTool">
        <img class="robot-img" src="https://i.postimg.cc/63bdy9D9/robotics-1.gif">
        <div class="panel-horizontal">
            <div class="zoom-ctrl">
                <button onclick="zoomTool(0.1)">+</button>
                <button onclick="zoomTool(-0.1)">-</button>
            </div>
            
            <div class="input-area">
                <span style="font-size:10px; color:var(--neon); text-align:center; font-weight:900;">DÁN MÃ MD5 TẠI ĐÂY</span>
                <input type="text" id="md5Input" class="input-md5" placeholder="32 KÝ TỰ..." autocomplete="off">
            </div>

            <div class="result-display">
                <div id="analyzing">ĐANG PHÂN TÍCH... <span id="timer">3</span></div>
                <div id="resTxt">SẴN SÀNG</div>
                <div class="stats-info">Tin cậy: <b id="percVal">0%</b></div>
            </div>

            <div class="action-btns">
                <button class="btn-v btn-tai" onclick="processWin(true)">TÀI</button>
                <button class="btn-v btn-xiu" onclick="processWin(false)">XỈU</button>
            </div>

            <div class="stats-info" style="border-left: 2px solid #333; padding-left: 15px;">
                ADJ: <b id="adjVal">0.000</b><br>
                SAI: <b id="failCnt">0</b>
            </div>
        </div>
    </div>
</div>

<div id="winPopup">
    <h2>HOANGDZ VIPP</h2>
    <p>DỰ ĐOÁN CHÍNH XÁC!</p>
    <div style="font-size:12px">Hệ thống đang tiếp tục soi cầu...</div>
</div>

<script>
let hist = []; let streak = 0; let adj = 0.0; let lastP = ""; let scale = 0.9;

function runAI(md5, a) {
    let sum = 0;
    for (let c of md5) if (!isNaN(parseInt(c, 16))) sum += parseInt(c, 16);
    let ratio = (sum % 100) / 100;
    ratio = Math.min(1, Math.max(0, ratio + a));
    return (ratio * 100).toFixed(2);
}

document.getElementById('md5Input').addEventListener('input', function() {
    let val = this.value.trim().toLowerCase();
    if (val.length === 32) {
        let resTxt = document.getElementById('resTxt'), analyzing = document.getElementById('analyzing'), timer = document.getElementById('timer');
        resTxt.style.display = "none"; analyzing.style.display = "block";
        let count = 3; timer.innerText = count;

        let countdown = setInterval(() => {
            count--; timer.innerText = count;
            if (count <= 0) {
                clearInterval(countdown);
                analyzing.style.display = "none"; resTxt.style.display = "block";
                let tP = parseFloat(runAI(val, adj));
                let xP = (100 - tP).toFixed(2);
                lastP = tP > xP ? 'tài' : 'xiu';
                resTxt.innerText = lastP === 'tài' ? "TÀI" : "XỈU";
                resTxt.style.color = lastP === 'tài' ? "#fff" : "#ffcc00";
                document.getElementById('percVal').innerText = Math.max(tP, xP) + "%";
                document.getElementById('md5Input').value = "";
            }
        }, 700);
    }
});

function processWin(isTai) {
    let act = isTai ? 'tài' : 'xiu';
    // CHÚC MỪNG NẾU ĐÚNG
    if (act === lastP) {
        streak = 0;
        let pop = document.getElementById('winPopup');
        pop.style.display = 'block';
        setTimeout(() => { pop.style.display = 'none'; }, 2000);
    } else {
        streak++;
    }
    hist.push(act);
    let tc = hist.filter(v => v === 'tài').length, xc = hist.filter(v => v === 'xiu').length;
    adj = (tc > xc) ? Math.min(0.1, 0.06 + 0.01 * streak) : Math.max(-0.1, -0.09 - 0.01 * streak);
    if (streak >= 3) adj *= 2.5;
    document.getElementById('adjVal').innerText = adj.toFixed(3);
    document.getElementById('failCnt').innerText = streak;
}

function zoomTool(d) { scale = Math.max(0.2, Math.min(1.5, scale + d)); document.getElementById('masterTool').style.transform = `translateY(-50%) scale(${scale})`; }
function launch(u) { document.getElementById('gameHub').style.display = 'none'; document.getElementById('mainApp').style.display = 'block'; document.getElementById('gameIframe').src = u; }

let tool = document.getElementById('masterTool'), drag = false, sx, sy;
tool.addEventListener('touchstart', e => { drag = true; sx = e.touches[0].clientX - tool.offsetLeft; sy = e.touches[0].clientY - tool.offsetTop; });
document.addEventListener('touchmove', e => { if (drag) { tool.style.left = (e.touches[0].clientX - sx) + 'px'; tool.style.top = (e.touches[0].clientY - sy) + 'px'; }});
document.addEventListener('touchend', () => drag = false);
</script>
</body>
</html>
