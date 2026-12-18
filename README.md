<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>اشتراک متن و آهنگ</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/lz-string@1.5.0/libs/lz-string.min.js"></script>
<style>
:root {
  color-scheme: light dark;
  --bg: #ffffff;
  --text: #111111;
  --card: #f4f4f7;
  --border: #d1d1d6;
  --accent: #6c5ce7;
  --accent-hover: #5a4bd1;
  --danger: #e53935;
  --success: #10b981;
  --audio: #00b894;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #121216;
    --text: #f0f0f5;
    --card: #1c1c24;
    --border: #2e2e3a;
  }
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'Vazirmatn', Tahoma, sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  padding: 30px 20px;
  line-height: 1.9;
  display: flex;
  align-items: center;
  justify-content: center;
}
.container { width: 100%; max-width: 600px; }
.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 30px;
}
h1 { font-size: 1.5rem; margin-bottom: 15px; text-align: center; }
h1 + p { text-align: center; opacity: 0.75; font-size: 14px; margin-bottom: 20px; }
label { display: block; font-size: 13px; margin: 12px 0 6px; opacity: 0.85; }
input, textarea {
  width: 100%;
  padding: 12px 14px;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 10px;
  color: var(--text);
  font-family: inherit;
  font-size: 15px;
  outline: none;
  transition: border-color 0.2s;
}
input:focus, textarea:focus { border-color: var(--accent); }
textarea { min-height: 180px; resize: vertical; line-height: 1.9; }
button {
  width: 100%;
  padding: 12px;
  background: var(--accent);
  color: #fff;
  border: none;
  border-radius: 10px;
  font-family: inherit;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  margin-top: 15px;
  transition: background 0.2s;
}
button:hover { background: var(--accent-hover); }
button:disabled { opacity: 0.6; cursor: wait; }
button.success { background: var(--success); }
button.secondary {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border);
}
button.audio-btn { background: var(--audio); color: #fff; }
button.audio-btn:hover { background: #00997a; }
.error { color: var(--danger); text-align: center; margin-top: 12px; font-size: 14px; }
.hidden { display: none; }

.content-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 25px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--border);
}
.content-image {
  width: 60px;
  height: 60px;
  border-radius: 12px;
  background: var(--bg);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  flex-shrink: 0;
  overflow: hidden;
  border: 1px solid var(--border);
}
.content-image img { width: 100%; height: 100%; object-fit: cover; }
.content-title { font-size: 1.3rem; font-weight: 700; flex: 1; }
.content-text { white-space: pre-wrap; font-size: 16px; line-height: 2; }

.action-buttons {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 25px;
  padding-top: 20px;
  border-top: 1px solid var(--border);
}
.action-buttons button { margin-top: 0; }

.link-box {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 12px;
  margin-bottom: 12px;
  word-break: break-all;
  font-size: 13px;
  font-family: monospace;
  max-height: 150px;
  overflow-y: auto;
}
audio { width: 100%; margin-top: 15px; border-radius: 10px; }
</style>
</head>
<body>

<div class="container">

  <!-- ورود ادمین -->
  <div id="adminPasswordView" class="card hidden">
    <h1>🔐 ورود ادمین</h1>
    <p>برای ساخت لینک جدید، رمز ادمین را وارد کنید</p>
    <input id="adminPassInput" type="password" placeholder="رمز ادمین" autofocus>
    <button onclick="checkAdminPassword()">ورود</button>
    <p id="adminPassError" class="error hidden">رمز اشتباه است</p>
  </div>

  <!-- فرم ساخت -->
  <div id="adminFormView" class="card hidden">
    <h1>📝 ساخت لینک</h1>
    <p>عنوان، متن، عکس و لینک آهنگ را وارد کنید</p>
    <label>عنوان</label>
    <input id="titleInput" type="text" placeholder="مثلاً نام آهنگ">
    <label>متن</label>
    <textarea id="textInput" placeholder="متن را اینجا بنویسید..."></textarea>
    <label>عکس کنار عنوان (ایموجی یا لینک عکس)</label>
    <input id="imageInput" type="text" placeholder="مثلاً 🎵 یا https://example.com/image.jpg">
    <label>لینک مستقیم فایل صوتی آهنگ (اختیاری - MP3)</label>
    <input id="audioInput" type="text" placeholder="https://example.com/song.mp3">
    <button onclick="generateLink()" id="generateBtn">ساخت لینک کوتاه</button>
    <p id="formError" class="error hidden"></p>
  </div>

  <!-- نتیجه -->
  <div id="resultView" class="card hidden">
    <h1>✅ لینک ساخته شد</h1>
    <p>لینک زیر را در گروه یا تلگرام قرار دهید</p>
    <label>لینک:</label>
    <div class="link-box" id="linkBox"></div>
    <button class="success" onclick="copyAll()">📋 کپی لینک</button>
    <button class="secondary" onclick="createNew()" style="margin-top:10px">➕ ساخت لینک جدید</button>
  </div>

  <!-- نمایش محتوا -->
  <div id="contentView" class="card hidden">
    <div class="content-header">
      <div class="content-image" id="contentImage"></div>
      <div class="content-title" id="contentTitle"></div>
    </div>
    <div class="content-text" id="contentText"></div>

    <div id="audioPlayerWrap" class="hidden">
      <audio id="audioPlayer" controls></audio>
    </div>

    <div class="action-buttons">
      <button class="audio-btn hidden" id="downloadAudioBtn" onclick="downloadAudio()">🎵 دانلود آهنگ (MP3)</button>
      <button class="secondary" onclick="downloadText()">📄 دانلود متن آهنگ</button>
      <button class="secondary" onclick="copyText()">📋 کپی متن</button>
    </div>
  </div>

  <!-- در حال بارگذاری -->
  <div id="loadingView" class="card hidden">
    <h1>⏳ در حال بارگذاری...</h1>
  </div>

  <!-- خطای لینک -->
  <div id="errorView" class="card hidden">
    <h1>❌ خطا</h1>
    <p id="errorText"></p>
  </div>

</div>

<script>
// ⚠️ رمز ادمین را اینجا عوض کن
const ADMIN_PASSWORD = "Admin@2024!";

let currentData = null;

function show(viewId) {
  document.querySelectorAll('.card').forEach(el => el.classList.add('hidden'));
  document.getElementById(viewId).classList.remove('hidden');
}

function checkAdminPassword() {
  const pass = document.getElementById('adminPassInput').value;
  if (pass === ADMIN_PASSWORD) {
    show('adminFormView');
  } else {
    document.getElementById('adminPassError').classList.remove('hidden');
  }
}

function renderContent(data) {
  currentData = data;

  document.getElementById('contentTitle').textContent = data.t || 'بدون عنوان';
  document.getElementById('contentText').textContent = data.x || '';

  const imgEl = document.getElementById('contentImage');
  imgEl.innerHTML = '';
  const img = data.i || '🎵';
  if (img.startsWith('http://') || img.startsWith('https://')) {
    const im = document.createElement('img');
    im.src = img;
    im.alt = '';
    im.onerror = () => { im.remove(); imgEl.textContent = '🎵'; };
    imgEl.appendChild(im);
  } else {
    imgEl.textContent = img;
  }

  // بخش آهنگ
  const audioWrap = document.getElementById('audioPlayerWrap');
  const audioBtn = document.getElementById('downloadAudioBtn');
  const audioPlayer = document.getElementById('audioPlayer');

  if (data.a) {
    audioPlayer.src = data.a;
    audioWrap.classList.remove('hidden');
    audioBtn.classList.remove('hidden');
  } else {
    audioWrap.classList.add('hidden');
    audioBtn.classList.add('hidden');
  }

  document.title = data.t || 'اشتراک متن';
  show('contentView');
}

function downloadText() {
  if (!currentData) return;
  const content = `${currentData.t}\n\n${currentData.x}`;
  const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `${(currentData.t || 'متن').replace(/[\\/:*?"<>|]/g, '_')}.txt`;
  a.click();
  URL.revokeObjectURL(url);
}

function copyText() {
  if (!currentData) return;
  const content = `${currentData.t}\n\n${currentData.x}`;
  navigator.clipboard.writeText(content).then(() => {
    alert('✅ متن کپی شد');
  }).catch(() => {
    alert('❌ کپی خودکار ممکن نشد');
  });
}

function downloadAudio() {
  if (!currentData || !currentData.a) return;
  const a = document.createElement('a');
  a.href = currentData.a;
  a.download = `${(currentData.t || 'آهنگ')}.mp3`;
  a.target = '_blank';
  document.body.appendChild(a);
  a.click();
  a.remove();
}

// بارگذاری از JSONBlob یا لینک فشرده
async function loadFromHash() {
  const hash = location.hash.slice(1);
  if (!hash) {
    show('adminPasswordView');
    const input = document.getElementById('adminPassInput');
    input.focus();
    input.addEventListener('keydown', e => {
      if (e.key === 'Enter') checkAdminPassword();
    });
    return;
  }

  show('loadingView');

  if (hash.startsWith('id=')) {
    const id = hash.slice(3);
    try {
      const res = await fetch(`https://jsonblob.com/api/jsonBlob/${id}`);
      if (!res.ok) throw new Error('not found');
      const data = await res.json();
      renderContent(data);
    } catch (e) {
      document.getElementById('errorText').textContent = 'متن پیدا نشد یا لینک منقضی شده است.';
      show('errorView');
    }
    return;
  }

  try {
    const json = LZString.decompressFromEncodedURIComponent(hash);
    if (!json) throw new Error('bad data');
    const data = JSON.parse(json);
    renderContent(data);
  } catch (e) {
    document.getElementById('errorText').textContent = 'لینک نامعتبر است.';
    show('errorView');
  }
}

async function generateLink() {
  const title = document.getElementById('titleInput').value.trim();
  const text = document.getElementById('textInput').value.trim();
  const image = document.getElementById('imageInput').value.trim() || '🎵';
  const audio = document.getElementById('audioInput').value.trim();

  const errEl = document.getElementById('formError');
  errEl.classList.add('hidden');

  if (!title || !text) {
    errEl.textContent = 'لطفاً عنوان و متن را وارد کنید';
    errEl.classList.remove('hidden');
    return;
  }

  const btn = document.getElementById('generateBtn');
  btn.disabled = true;
  btn.textContent = 'در حال ساخت...';

  const payload = { t: title, x: text, i: image };
  if (audio) payload.a = audio;

  let link = '';

  try {
    const res = await fetch('https://jsonblob.com/api/jsonBlob', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      body: JSON.stringify(payload)
    });

    if (!res.ok) throw new Error('JSONBlob failed');

    let loc = res.headers.get('Location') || res.headers.get('location') || res.headers.get('X-jsonblob');
    let id = '';

    if (loc) {
      id = loc.split('/').filter(Boolean).pop();
    } else {
      const bodyText = await res.text();
      const m = bodyText.match(/[a-zA-Z0-9_-]{10,}/);
      if (m) id = m[0];
    }

    if (!id) throw new Error('No id');

    link = location.origin + location.pathname + '#id=' + id;
  } catch (e) {
    const compressed = LZString.compressToEncodedURIComponent(JSON.stringify(payload));
    link = location.origin + location.pathname + '#' + compressed;
  }

  document.getElementById('linkBox').textContent = link;
  document.getElementById('resultView').dataset.link = link;
  show('resultView');

  btn.disabled = false;
  btn.textContent = 'ساخت لینک کوتاه';
}

function copyAll() {
  const link = document.getElementById('resultView').dataset.link;
  navigator.clipboard.writeText(link).then(() => {
    alert('✅ لینک کپی شد');
  }).catch(() => {
    alert('❌ کپی خودکار ممکن نشد. لطفاً دستی انتخاب کنید.');
  });
}

function createNew() {
  document.getElementById('titleInput').value = '';
  document.getElementById('textInput').value = '';
  document.getElementById('imageInput').value = '';
  document.getElementById('audioInput').value = '';
  document.getElementById('generateBtn').disabled = false;
  document.getElementById('generateBtn').textContent = 'ساخت لینک کوتاه';
  show('adminFormView');
}

loadFromHash();
</script>
</body>
</html>
