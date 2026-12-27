<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>미국 주식 실시간 체결가</title>
<style>
  :root { color-scheme: light; --bg:#eef1f4; --panel:#fff; --text:#17202b; --line:#cbd3dc; --up:#c62828; --down:#1557c0; }
  @media (prefers-color-scheme: dark) {
    :root { color-scheme: dark; --bg:#131a24; --panel:#1b2431; --text:#e7ecf3; --line:#354257; --up:#ff7b72; --down:#79b0ff; }
  }
  body { max-width: 640px; margin: 0 auto; padding: 16px; background: var(--bg); color: var(--text);
         font-family: "Apple SD Gothic Neo", "Malgun Gothic", sans-serif; }
  h1 { font-size: 1.3rem; }
  form { display: flex; gap: 8px; margin-bottom: 8px; }
  input, button { font: inherit; padding: 8px 12px; border: 1px solid var(--line); border-radius: 6px; background: var(--panel); color: var(--text); }
  input { flex: 1; min-width: 0; }
  table { width: 100%; border-collapse: collapse; background: var(--panel); font-variant-numeric: tabular-nums; }
  th, td { padding: 12px; border-bottom: 1px solid var(--line); text-align: right; }
  th:first-child, td:first-child { text-align: left; }
  .up { color: var(--up); } .down { color: var(--down); }
</style>
</head>
<body>
<h1>미국 주식 실시간 체결가</h1>
<form id="keyForm">
  <input id="key" type="password" placeholder="Finnhub API 키 붙여넣기" aria-label="API 키">
  <button>연결</button>
</form>
<form id="addForm">
  <input id="ticker" placeholder="종목 추가 (예: AMZN)" aria-label="종목 코드">
  <button>추가</button>
</form>
<p id="status" role="status">API 키를 입력하고 연결을 누르세요.</p>
<table>
  <thead><tr><th>종목</th><th>현재가($)</th><th>전일 대비</th><th>체결 시각</th></tr></thead>
  <tbody id="rows"></tbody>
</table>

<script>
const symbols = ["AAPL", "NVDA", "TSLA", "MSFT", "GOOGL"];
const data = {};   // 종목별 { row, prevClose, time }
let key = "", socket = null;
const $ = (id) => document.getElementById(id);

function addRow(symbol) {
  const row = $("rows").insertRow();
  for (let i = 0; i < 4; i++) row.insertCell().textContent = i ? "-" : symbol;
  data[symbol] = { row, prevClose: 0, time: 0 };
}

function update(symbol, price, time) {
  const item = data[symbol];
  if (!item || time < item.time) return;   // 더 오래된 값은 무시
  item.time = time;
  const cells = item.row.cells;
  cells[1].textContent = price.toFixed(2);
  cells[3].textContent = new Date(time).toLocaleTimeString("ko-KR");
  if (item.prevClose) {
    const rate = (price / item.prevClose - 1) * 100;
    cells[2].textContent = (rate > 0 ? "+" : "") + rate.toFixed(2) + "%";
    item.row.className = rate > 0 ? "up" : rate < 0 ? "down" : "";
  }
}

// 처음 한 번: 마지막 가격과 전일 종가 조회
async function loadQuote(symbol) {
  try {
    const res = await fetch(`https://finnhub.io/api/v1/quote?symbol=${encodeURIComponent(symbol)}&token=${encodeURIComponent(key)}`);
    if (!res.ok) throw new Error(res.status);
    const q = await res.json();
    if (!q.c) { $("status").textContent = symbol + ": 데이터가 없습니다. 종목 코드를 확인하세요."; return; }
    data[symbol].prevClose = q.pc;
    update(symbol, q.c, q.t * 1000);
  } catch (e) {
    $("status").textContent = symbol + " 조회 실패. API 키와 인터넷 연결을 확인하세요.";
  }
}

const subscribe = (symbol) => socket.send(JSON.stringify({ type: "subscribe", symbol }));

// 실시간 연결: 체결이 생길 때마다 가격이 들어옵니다
function connect() {
  if (socket) { socket.onclose = null; socket.close(); }
  socket = new WebSocket("wss://ws.finnhub.io?token=" + encodeURIComponent(key));
  socket.onopen = () => {
    symbols.forEach(subscribe);
    $("status").textContent = "연결됨. 장중에는 체결 즉시 갱신됩니다.";
  };
  socket.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    if (msg.type === "trade") for (const t of msg.data) update(t.s, t.p, t.t);
    if (msg.type === "error") $("status").textContent = "오류: " + msg.msg;
  };
  socket.onclose = () => {
    $("status").textContent = "연결이 끊겼습니다. 5초 후 다시 연결합니다.";
    setTimeout(connect, 5000);
  };
}

$("keyForm").onsubmit = (e) => {
  e.preventDefault();
  key = $("key").value.trim();
  if (!key) return;
  try { localStorage.setItem("finnhubKey", key); } catch (err) {}
  symbols.forEach(loadQuote);
  connect();
};

$("addForm").onsubmit = (e) => {
  e.preventDefault();
  const symbol = $("ticker").value.trim().toUpperCase();
  $("ticker").value = "";
  if (!symbol || data[symbol]) return;
  symbols.push(symbol);
  addRow(symbol);
  if (key) loadQuote(symbol);
  if (socket && socket.readyState === WebSocket.OPEN) subscribe(symbol);
};

symbols.forEach(addRow);
try { $("key").value = localStorage.getItem("finnhubKey") || ""; } catch (err) {}
if ($("key").value) $("keyForm").requestSubmit();
</script>
</body>
</html>
