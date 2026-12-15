
<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AMT Music Cover AI</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 20px;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #100b24, #241044, #10172e);
      color: white;
    }

    .container {
      max-width: 520px;
      margin: 25px auto;
      padding: 25px;
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.15);
      border-radius: 20px;
      box-shadow: 0 10px 35px rgba(0,0,0,0.35);
    }

    h1 {
      text-align: center;
      color: #d9b5ff;
      font-size: 27px;
    }

    .subtitle {
      text-align: center;
      color: #c8b9df;
      margin-bottom: 28px;
    }

    h2 {
      font-size: 21px;
      color: #e3c7ff;
      text-align: center;
    }

    .section {
      margin-top: 24px;
    }

    label {
      display: block;
      margin-bottom: 10px;
      font-weight: bold;
    }

    input[type="file"], select {
      width: 100%;
      padding: 14px;
      border: 1px solid #7654a8;
      border-radius: 10px;
      background: #211735;
      color: white;
      font-size: 15px;
    }

    select option {
      background: #211735;
      color: white;
    }

    button {
      width: 100%;
      padding: 16px;
      margin-top: 25px;
      border: none;
      border-radius: 12px;
      background: linear-gradient(90deg, #963cff, #5d63ff);
      color: white;
      font-size: 17px;
      font-weight: bold;
      cursor: pointer;
    }

    button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .preview {
      margin-top: 18px;
      padding: 14px;
      background: rgba(255,255,255,0.06);
      border-radius: 12px;
    }

    audio {
      width: 100%;
      margin-top: 10px;
    }

    .status {
      margin-top: 18px;
      padding: 13px;
      background: rgba(255,255,255,0.08);
      border-radius: 10px;
      color: #e5d7ff;
      text-align: center;
      line-height: 1.6;
    }

    .download {
      display: none;
      text-align: center;
      margin-top: 18px;
      padding: 15px;
      background: #167b55;
      border-radius: 10px;
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    .note {
      color: #c6b8d8;
      font-size: 13px;
      line-height: 1.6;
    }

    footer {
      text-align: center;
      margin-top: 30px;
      color: #aa9bbd;
      font-size: 13px;
    }
  </style>
</head>

<body>

  <div class="container">

    <h1>🎵 AMT Music Cover AI</h1>

    <p class="subtitle">
      Create Your AI Voice Cover
    </p>

    <h2>AI Music Cover Studio</h2>

    <div class="section">
      <label for="song">၁။ သီချင်းဖိုင် Upload လုပ်ပါ</label>

      <input
        type="file"
        id="song"
        accept="audio/*"
      >

      <p class="note">
        MP3, WAV နှင့် အခြားအသံဖိုင်များကို ရွေးချယ်နိုင်သည်။
        ၃ မိနစ်နှင့် ၄ မိနစ်သီချင်းများကို အသုံးပြုနိုင်ရန် ရည်ရွယ်ထားသည်။
      </p>

      <div id="fileInfo" class="preview" style="display:none">
        <div id="fileName"></div>
        <div id="duration"></div>
        <audio id="originalAudio" controls></audio>
      </div>
    </div>

    <div class="section">
      <label for="voice">၂။ AI Voice ရွေးချယ်ပါ</label>

      <select id="voice">
        <option value="male">👨 အမျိုးသားအသံ (Male Voice)</option>
        <option value="female">👩 အမျိုးသမီးအသံ (Female Voice)</option>
      </select>
    </div>

    <div class="section">
      <label for="quality">၃။ Output Quality</label>

      <select id="quality">
        <option value="standard">Standard Quality</option>
        <option value="high">High Quality</option>
      </select>
    </div>

    <button id="createButton" onclick="createCover()">
      🎤 Create AI Cover
    </button>

    <div id="status" class="status">
      သီချင်းဖိုင် Upload လုပ်ရန် အသင့်ဖြစ်ပါပြီ။
    </div>

    <div id="result" class="preview" style="display:none">
      <h3>🎵 AI Cover Result</h3>
      <audio id="resultAudio" controls></audio>

      <a id="downloadLink" class="download" download="AMT-AI-Cover.wav">
        ⬇️ Download AI Cover
      </a>
    </div>

    <p class="note">
      မှတ်ချက် - AI အသံပြောင်းလဲမှု အမှန်တကယ်လုပ်ဆောင်ရန်
      RVC AI Backend နှင့် Voice Model များ ချိတ်ဆက်ထားရန် လိုအပ်သည်။
    </p>

    <footer>
      © 2026 AMT Music Cover AI<br>
      Powered by AMT AI Studio
    </footer>

  </div>

  <script>
    // AI Backend ချိတ်ဆက်မည့် URL
    // Backend မတည်ဆောက်ရသေးသဖြင့် ယခုအချိန်တွင် အလွတ်ထားပါ။
    const API_BASE = "";

    const songInput = document.getElementById("song");
    const fileInfo = document.getElementById("fileInfo");
    const fileName = document.getElementById("fileName");
    const durationText = document.getElementById("duration");
    const originalAudio = document.getElementById("originalAudio");
    const statusBox = document.getElementById("status");
    const createButton = document.getElementById("createButton");

    let selectedFile = null;
    let originalURL = null;
    let resultURL = null;

    songInput.addEventListener("change", function() {
      selectedFile = songInput.files[0];

      fileInfo.style.display = "none";
      document.getElementById("result").style.display = "none";

      if (originalURL) {
        URL.revokeObjectURL(originalURL);
      }

      if (resultURL) {
        URL.revokeObjectURL(resultURL);
      }

      if (!selectedFile) {
        statusBox.textContent = "သီချင်းဖိုင် Upload လုပ်ရန် အသင့်ဖြစ်ပါပြီ။";
        return;
      }

      if (!selectedFile.type.startsWith("audio/")) {
        selectedFile = null;
        songInput.value = "";
        statusBox.textContent = "အသံဖိုင်တစ်ခုကိုသာ ရွေးချယ်ပါ။";
        return;
      }

      const maxSize = 100 * 1024 * 1024;

      if (selectedFile.size > maxSize) {
        selectedFile = null;
        songInput.value = "";
        statusBox.textContent = "ဖိုင်အရွယ်အစား 100MB ထက် မကျော်ရပါ။";
        return;
      }

      originalURL = URL.createObjectURL(selectedFile);

      originalAudio.src = originalURL;
      fileName.textContent = "📁 " + selectedFile.name;

      const tempAudio = new Audio();

      tempAudio.preload = "metadata";
      tempAudio.src = originalURL;

      tempAudio.onloadedmetadata = function() {
        const seconds = Math.floor(tempAudio.duration);
        const minutes = Math.floor(seconds / 60);
        const remaining = seconds % 60;

        durationText.textContent =
          "⏱ သီချင်းအရှည်: " +
          minutes + " မိနစ် " + remaining + " စက္ကန့်";

        fileInfo.style.display = "block";
        statusBox.textContent =
          "သီချင်းဖိုင် Upload လုပ်ပြီးပါပြီ။ AI Voice ရွေးချယ်နိုင်ပါပြီ။";
      };

      tempAudio.onerror = function() {
        statusBox.textContent =
          "အသံဖိုင်ကို ဖတ်မရပါ။ အခြား MP3 သို့မဟုတ် WAV ဖိုင် စမ်းကြည့်ပါ။";
      };
    });

    async function createCover() {

      if (!selectedFile) {
        statusBox.textContent = "ကျေးဇူးပြု၍ သီချင်းဖိုင် Upload လုပ်ပါ။";
        return;
      }

      if (!API_BASE) {
        statusBox.textContent =
          "AI Engine မချိတ်ဆက်ရသေးပါ။ နောက်တစ်ဆင့်တွင် RVC Backend ချိတ်ဆက်ရပါမည်။";
        return;
      }

      const voice = document.getElementById("voice").value;
      const quality = document.getElementById("quality").value;

      const formData = new FormData();

      formData.append("song", selectedFile);
      formData.append("voice", voice);
      formData.append("quality", quality);

      createButton.disabled = true;
      createButton.textContent = "⏳ AI Cover ပြုလုပ်နေပါသည်...";

      statusBox.textContent =
        "သီချင်းကို AI စနစ်သို့ ပို့နေပါသည်။ ခဏစောင့်ပေးပါ။";

      try {

        const response = await fetch(
          API_BASE.replace(/\/$/, "") + "/api/convert",
          {
            method: "POST",
            body: formData
          }
        );

        if (!response.ok) {
          throw new Error("AI Backend Error: " + response.status);
        }

        const audioBlob = await response.blob();

        if (!audioBlob.type.startsWith("audio/")) {
          throw new Error("AI မှ အသံဖိုင် ပြန်မပို့ပေးနိုင်ပါ။");
        }

        if (resultURL) {
          URL.revokeObjectURL(resultURL);
        }

        resultURL = URL.createObjectURL(audioBlob);

        const resultAudio = document.getElementById("resultAudio");
        const downloadLink = document.getElementById("downloadLink");

        resultAudio.src = resultURL;
        downloadLink.href = resultURL;
        downloadLink.style.display = "block";

        document.getElementById("result").style.display = "block";

        statusBox.textContent =
          "🎉 AI Cover ပြောင်းလဲမှု အောင်မြင်ပါပြီ။";

      } catch (error) {

        statusBox.textContent =
          "အမှားဖြစ်နေပါသည်။ " + error.message;

      } finally {

        createButton.disabled = false;
        createButton.textContent = "🎤 Create AI Cover";

      }
    }
  </script>

</body>
</html>
