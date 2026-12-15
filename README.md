# amt-music-cover-ai
Free AI Music Cover Website

<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AMT Music Cover AI</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #10101c;
  color: white;
}

header {
  padding: 22px 15px;
  text-align: center;
  background: #19192c;
  border-bottom: 1px solid #343451;
}

.logo {
  font-size: 27px;
  font-weight: bold;
  color: #a78bfa;
}

.subtitle {
  color: #aaa;
  font-size: 13px;
}

.container {
  max-width: 500px;
  margin: 25px auto;
  padding: 20px;
}

.card {
  background: #1c1c30;
  padding: 22px;
  border-radius: 16px;
  border: 1px solid #353550;
}

h2 {
  text-align: center;
  color: #c4b5fd;
}

label {
  display: block;
  margin: 18px 0 8px;
}

input, select {
  width: 100%;
  padding: 14px;
  border-radius: 9px;
  background: #292941;
  color: white;
  border: 1px solid #555570;
}

button {
  width: 100%;
  padding: 15px;
  margin-top: 20px;
  border: none;
  border-radius: 10px;
  background: linear-gradient(90deg,#7c3aed,#2563eb);
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:disabled {
  opacity: .5;
  cursor: not-allowed;
}

audio {
  width: 100%;
  margin-top: 15px;
}

.status {
  text-align: center;
  margin-top: 18px;
  color: #a78bfa;
  line-height: 1.7;
  overflow-wrap: anywhere;
}

.download {
  display: block;
  text-align: center;
  text-decoration: none;
  background: #16834c;
  color: white;
  padding: 15px;
  border-radius: 10px;
  margin-top: 15px;
  font-weight: bold;
}

footer {
  text-align: center;
  color: #888;
  padding: 25px;
  font-size: 12px;
}
</style>
</head>

<body>

<header>
  <div class="logo">🎵 AMT Music Cover AI</div>
  <p class="subtitle">Create Your AI Voice Cover</p>
</header>

<div class="container">
<div class="card">

<h2>AI Music Cover Studio</h2>

<label>၁။ သီချင်းဖိုင် Upload လုပ်ပါ</label>

<input
  type="file"
  id="song"
  accept=".mp3,.wav,.m4a,.flac,audio/*"
>

<audio id="preview" controls hidden></audio>

<label>၂။ AI Voice ရွေးချယ်ပါ</label>

<select id="voice">
  <option value="nila">Nila - နီလာ</option>
  <option value="thiha">Thiha - သီဟ</option>
  <option value="female">Female Voice</option>
  <option value="male">Male Voice</option>
</select>

<label>၃။ Output Quality</label>

<select id="quality">
  <option value="standard">Standard</option>
  <option value="high">High Quality</option>
</select>

<button id="create" onclick="createCover()">
  🎤 Create AI Cover
</button>

<div id="status" class="status">
  သီချင်းဖိုင် Upload လုပ်ရန် အသင့်ဖြစ်ပါပြီ။
</div>

<div id="result" hidden>
  <h3>🎵 Your AI Cover</h3>
  <audio id="output" controls></audio>
  <a id="download" class="download" download="AMT-Music-Cover.mp3">
    ⬇ Download MP3
  </a>
</div>

</div>
</div>

<footer>
  © 2026 AMT Music Cover AI
  <br>
  Powered by AMT AI Studio
</footer>

<script>

// Backend URL
// RVC Backend တည်ဆောက်ပြီးမှ URL ထည့်ရန်
const API_BASE = "";

const song = document.getElementById("song");
const preview = document.getElementById("preview");
const statusBox = document.getElementById("status");
const createBtn = document.getElementById("create");

let previewURL = null;
let outputURL = null;

song.addEventListener("change", function() {

  const file = this.files[0];

  document.getElementById("result").hidden = true;

  if (!file) return;

  if (file.size > 30 * 1024 * 1024) {
    statusBox.innerText = "ဖိုင်အရွယ်အစား 30MB ထက် မကျော်ရပါ။";
    this.value = "";
    preview.hidden = true;
    return;
  }

  if (previewURL) URL.revokeObjectURL(previewURL);

  previewURL = URL.createObjectURL(file);

  preview.src = previewURL;
  preview.hidden = false;

  statusBox.innerText =
    "သီချင်းဖိုင် ရွေးချယ်ပြီးပါပြီ။";

});

async function createCover() {

  const file = song.files[0];
  const voice = document.getElementById("voice").value;
  const quality = document.getElementById("quality").value;

  if (!file) {
    statusBox.innerText =
      "သီချင်းဖိုင် အရင် Upload လုပ်ပေးပါ။";
    return;
  }

  if (!API_BASE) {
    statusBox.innerText =
      "RVC AI Backend မချိတ်ဆက်ရသေးပါ။ Backend URL ထည့်ရန် လိုအပ်ပါတယ်။";
    return;
  }

  const form = new FormData();

  form.append("song", file);
  form.append("voice", voice);
  form.append("quality", quality);

  createBtn.disabled = true;
  createBtn.innerText = "Processing...";

  statusBox.innerText =
    "AI Cover ပြောင်းလဲနေပါပြီ။ ခဏစောင့်ပါ...";

  document.getElementById("result").hidden = true;

  try {

    const response = await fetch(
      API_BASE + "/api/convert",
      {
        method: "POST",
        body: form
      }
    );

    if (!response.ok) {
      const error = await response.json().catch(() => ({}));
      throw new Error(
        error.error || "AI Conversion Failed"
      );
    }

    const blob = await response.blob();

    if (!blob.size) {
      throw new Error("Output audio is empty.");
    }

    if (outputURL) URL.revokeObjectURL(outputURL);

    outputURL = URL.createObjectURL(blob);

    const output = document.getElementById("output");
    const download = document.getElementById("download");

    output.src = outputURL;
    download.href = outputURL;

    document.getElementById("result").hidden = false;

    statusBox.innerText =
      "🎉 AI Cover ပြောင်းလဲပြီးပါပြီ။ Download လုပ်နိုင်ပါပြီ။";

    createBtn.innerText = "Create Another Cover";

  } catch (error) {

    statusBox.innerText =
      "Error: " + error.message;

    createBtn.innerText = "Try Again";

  } finally {

    createBtn.disabled = false;

  }
}

</script>
</body>
</html>
