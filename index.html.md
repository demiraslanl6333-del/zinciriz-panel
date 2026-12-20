<!DOCTYPE html>  
<html lang="tr">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Zincirİz — BNB Chain Canlı Takip</title>  
  <style>  
    :root {  
      --bg: #0b0f17;  
      --card: #121826;  
      --line: #232d42;  
      --text: #e6edf7;  
      --muted: #94a3b8;  
      --accent: #f0b90b;  
      --ok: #22c55e;  
      --err: #ef4444;  
    }  
    * { box-sizing: border-box; }  
    body {  
      margin: 0;  
      font-family: system-ui, -apple-system, sans-serif;  
      background: var(--bg);  
      color: var(--text);  
      padding: 20px;  
    }  
    .wrap { max-width: 1080px; margin: 0 auto; }  
    .top {  
      display: flex; flex-wrap: wrap; gap: 12px;  
      justify-content: space-between; align-items: center;  
      margin-bottom: 16px;  
    }  
    h1 { margin: 0; font-size: 1.35rem; }  
    .badge {  
      font-size: 0.8rem; padding: 4px 10px; border-radius: 999px;  
      background: rgba(240,185,11,0.14); color: var(--accent); border: 1px solid rgba(240,185,11,0.35);  
    }  
    .panel {  
      background: var(--card); border: 1px solid var(--line);  
      border-radius: 14px; padding: 16px; margin-bottom: 16px;  
    }  
    .grid {  
      display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));  
      gap: 12px;  
    }  
    label { display: block; font-size: 0.78rem; color: var(--muted); margin-bottom: 6px; }  
    input, select, button {  
      width: 100%; padding: 10px 12px; border-radius: 10px;  
      border: 1px solid var(--line); background: #0d1320; color: var(--text);  
      font-size: 0.92rem;  
    }  
    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 12px; align-items: center; }  
    button {  
      width: auto; cursor: pointer; font-weight: 600;  
      background: var(--accent); color: #111; border: none;  
    }  
    button.secondary { background: #1c2538; color: var(--text); border: 1px solid var(--line); }  
    .status { font-size: 0.85rem; color: var(--muted); margin-left: auto; }  
    .status.ok { color: var(--ok); }  
    .status.err { color: var(--err); }  
    .table-wrap { overflow-x: auto; }  
    table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }  
    th, td {  
      padding: 10px 12px; border-bottom: 1px solid var(--line);  
      text-align: left; white-space: nowrap;  
    }  
    th { color: var(--muted); font-weight: 600; }  
    a { color: var(--accent); text-decoration: none; }  
    a:hover { text-decoration: underline; }  
  </style>  
</head>  
<body>  
  <div class="wrap">  
    <div class="top">  
      <h1>Zincirİz — Canlı Cüzdan Takibi</h1>  
      <span class="badge">BNB Smart Chain • chainid=56</span>  
    </div>  
  
    <div class="panel">  
      <div class="grid">  
        <div>  
          <label for="apiKey">Etherscan V2 API Key</label>  
          <input id="apiKey" type="password" placeholder="API anahtarını yapıştır" />  
        </div>  
        <div>  
          <label for="address">Takip Adresi (0x...)</label>  
          <input id="address" type="text" value="0x8e1e6bf7e13c400269987b65ab2b5724b016caef" />  
        </div>  
        <div>  
          <label for="mode">İşlem Türü</label>  
          <select id="mode">  
            <option value="tokentx">BEP-20 Token Transferleri (tokentx)</option>  
            <option value="txlist">BNB Ana İşlemler (txlist)</option>  
          </select>  
        </div>  
        <div>  
          <label for="intervalSec">Otomatik Yenileme</label>  
          <select id="intervalSec">  
            <option value="10" selected>Her 10 saniye</option>  
            <option value="20">Her 20 saniye</option>  
            <option value="0">Kapalı (Manuel)</option>  
          </select>  
        </div>  
      </div>  
  
      <div class="actions">  
        <button id="fetchBtn" type="button">Şimdi Çek / Kaydet</button>  
        <button id="toggleAutoBtn" class="secondary" type="button">Otomatik: Açık</button>  
        <span id="status" class="status">Hazır</span>  
      </div>  
    </div>  
  
    <div class="panel table-wrap">  
      <table>  
        <thead>  
          <tr>  
            <th>Zaman</th>  
            <th>Tür / Varlık</th>  
            <th>Gönderen</th>  
            <th>Alıcı</th>  
            <th>Miktar</th>  
            <th>Hash</th>  
          </tr>  
        </thead>  
        <tbody id="rows">  
          <tr><td colspan="6" style="color:var(--muted);">API anahtarını girip "Şimdi Çek / Kaydet" butonuna bas.</td></tr>  
        </tbody>  
      </table>  
    </div>  
  </div>  
  
  <script>  
    const STORAGE_KEY = "zinciriz_etherscan_v2_key";  
    const apiKeyEl = document.getElementById("apiKey");  
    const addressEl = document.getElementById("address");  
    const modeEl = document.getElementById("mode");  
    const intervalEl = document.getElementById("intervalSec");  
    const statusEl = document.getElementById("status");  
    const rowsEl = document.getElementById("rows");  
    const fetchBtn = document.getElementById("fetchBtn");  
    const toggleAutoBtn = document.getElementById("toggleAutoBtn");  
  
    let timerId = null;  
    let autoEnabled = true;  
  
    apiKeyEl.value = localStorage.getItem(STORAGE_KEY) || "";  
  
    function shortAddr(addr) {  
      if (!addr) return "-";  
      return addr.slice(0, 6) + "..." + addr.slice(-4);  
    }  
  
    function setStatus(text, kind = "") {  
      statusEl.textContent = text;  
      statusEl.className = "status " + kind;  
    }  
  
    function formatAmount(raw, decimals) {  
      const dec = Number(decimals || 18);  
      const val = Number(raw) / Math.pow(10, dec);  
      if (!Number.isFinite(val)) return raw;  
      return val.toLocaleString("tr-TR", { maximumFractionDigits: 4 });  
    }  
  
    async function fetchTx() {  
      const key = apiKeyEl.value.trim();  
      const addr = addressEl.value.trim();  
      const action = modeEl.value;  
  
      if (!key) {  
        setStatus("Önce Etherscan V2 API anahtarını gir.", "err");  
        return;  
      }  
      if (!/^0x[a-fA-F0-9]{40}$/.test(addr)) {  
        setStatus("Geçerli bir 0x... adresi gir.", "err");  
        return;  
      }  
  
      localStorage.setItem(STORAGE_KEY, key);  
      setStatus("Sorgulanıyor...", "");  
  
      const url = new URL("https://api.etherscan.io/v2/api");  
      url.searchParams.set("chainid", "56");  
      url.searchParams.set("module", "account");  
      url.searchParams.set("action", action);  
      url.searchParams.set("address", addr);  
      url.searchParams.set("page", "1");  
      url.searchParams.set("offset", "25");  
      url.searchParams.set("sort", "desc");  
      url.searchParams.set("apikey", key);  
  
      try {  
        const res = await fetch(url.toString());  
        const data = await res.json();  
  
        if (data.status !== "1" || !Array.isArray(data.result)) {  
          const msg = typeof data.result === "string" ? data.result : (data.message || "Kayıt bulunamadı");  
          rowsEl.innerHTML = `<tr><td colspan="6" style="color:var(--muted);">${msg}</td></tr>`;  
          setStatus("Uyarı: " + msg, "err");  
          return;  
        }  
  
        const nowLabel = new Date().toLocaleTimeString("tr-TR");  
        rowsEl.innerHTML = data.result.map((tx) => {  
          const dateStr = new Date(Number(tx.timeStamp) * 1000).toLocaleString("tr-TR");  
          const asset = action === "tokentx" ? (tx.tokenSymbol || "BEP-20") : "BNB";  
          const decimals = action === "tokentx" ? tx.tokenDecimal : 18;  
          const amount = formatAmount(tx.value, decimals);  
          return `  
            <tr>  
              <td>${dateStr}</td>  
              <td>${asset}</td>  
              <td title="${tx.from}">${shortAddr(tx.from)}</td>  
              <td title="${tx.to}">${shortAddr(tx.to)}</td>  
              <td>${amount} ${asset}</td>  
              <td><a href="https://bscscan.com/tx/${tx.hash}" target="_blank" rel="noopener">${shortAddr(tx.hash)}</a></td>  
            </tr>  
          `;  
        }).join("");  
  
        setStatus(`Güncel (${nowLabel}) • ${data.result.length} kayıt`, "ok");  
      } catch (err) {  
        setStatus("Ağ hatası: " + err.message, "err");  
      }  
    }  
  
    function restartTimer() {  
      if (timerId) clearInterval(timerId);  
      const sec = Number(intervalEl.value);  
      if (autoEnabled && sec > 0) {  
        timerId = setInterval(fetchTx, sec * 1000);  
        toggleAutoBtn.textContent = `Otomatik: Açık (${sec}sn)`;  
      } else {  
        toggleAutoBtn.textContent = "Otomatik: Kapalı";  
      }  
    }  
  
    fetchBtn.addEventListener("click", () => {  
      fetchTx();  
      restartTimer();  
    });  
  
    intervalEl.addEventListener("change", restartTimer);  
  
    toggleAutoBtn.addEventListener("click", () => {  
      autoEnabled = !autoEnabled;  
      restartTimer();  
      if (autoEnabled) fetchTx();  
    });  
  
    restartTimer();  
  </script>  
</body>  
</html>  
