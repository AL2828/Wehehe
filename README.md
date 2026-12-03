# Wehehe
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AL — Personal Page</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 20px;
      transition: background 0.3s, color 0.3s;
    }
    .container {
      max-width: 680px;
      margin: 24px auto 60px;
    }
    .top-bar {
      display: flex;
      justify-content: flex-end;
      margin-bottom: 16px;
    }
    .btn-settings {
      background: var(--card);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.15);
      padding: 8px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 0.9rem;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .btn-settings:hover { border-color: var(--accent); color: var(--accent); }
    .card {
      background: var(--card);
      padding: 26px;
      border-radius: 16px;
      border: 1px solid rgba(255,255,255,0.08);
      margin-bottom: 20px;
    }
    .badge {
      display: inline-block;
      font-size: 12px;
      color: var(--accent);
      background: rgba(56, 189, 248, 0.14);
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 12px;
      font-weight: 600;
    }
    h1 { font-size: 1.9rem; margin-bottom: 8px; }
    h2 { font-size: 1.15rem; margin-bottom: 10px; }
    p { color: var(--muted); }
    .links {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 18px;
    }
    .link-btn {
      text-decoration: none;
      color: var(--text);
      background: rgba(255,255,255,0.06);
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.92rem;
      border: 1px solid rgba(255,255,255,0.1);
      transition: 0.2s;
    }
    .link-btn:hover { border-color: var(--accent); color: var(--accent); }
    ul { padding-left: 18px; color: var(--muted); }
    li { margin-bottom: 6px; }

    /* Modal Pengaturan */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.72);
      z-index: 99;
      overflow-y: auto;
      padding: 20px;
    }
    .modal-overlay.active { display: block; }
    .modal {
      background: #111827;
      color: #f9fafb;
      max-width: 540px;
      margin: 20px auto;
      padding: 24px;
      border-radius: 16px;
      border: 1px solid rgba(255,255,255,0.15);
    }
    .modal h3 { margin-bottom: 16px; font-size: 1.2rem; }
    .field { margin-bottom: 14px; }
    .field label {
      display: block;
      font-size: 0.85rem;
      color: #9ca3af;
      margin-bottom: 6px;
    }
    .field input[type="text"],
    .field textarea {
      width: 100%;
      background: #1f2937;
      border: 1px solid #374151;
      color: #f9fafb;
      padding: 10px 12px;
      border-radius: 8px;
      font-family: inherit;
      font-size: 0.92rem;
    }
    .field textarea { min-height: 76px; resize: vertical; }
    .color-row {
      display: flex;
      gap: 12px;
      align-items: center;
    }
    .color-row input[type="color"] {
      width: 44px;
      height: 36px;
      border: none;
      background: none;
      cursor: pointer;
    }
    .link-item-edit {
      display: grid;
      grid-template-columns: 1fr 1.3fr auto;
      gap: 8px;
      margin-bottom: 8px;
    }
    .btn-small {
      padding: 8px 12px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      font-size: 0.85rem;
      font-weight: 600;
    }
    .btn-danger { background: #dc2626; color: #fff; }
    .btn-add { background: #374151; color: #f9fafb; margin-top: 4px; }
    .modal-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 20px;
      padding-top: 16px;
      border-top: 1px solid #374151;
    }
    .btn-save { background: #0284c7; color: #fff; }
    .btn-cancel { background: #374151; color: #f9fafb; }
    .btn-reset { background: transparent; color: #f87171; border: 1px solid #7f1d1d; margin-left: auto; }
  </style>
</head>
<body>
  <div class="container">
    <div class="top-bar">
      <button class="btn-settings" onclick="openSettings()">⚙️ Atur Tampilan</button>
    </div>

    <div class="card">
      <span class="badge" id="viewBadge">Personal Space</span>
      <h1 id="viewTitle">Halo, gue AL.</h1>
      <p id="viewBio">Tempat nyimpen info singkat, kontak, dan hal-hal yang lagi gue jalanin.</p>
      <div class="links" id="viewLinks"></div>
    </div>

    <div class="card">
      <h2 id="viewSec1Title">Tentang Gue</h2>
      <p id="viewSec1Body">Suka ngulik hal baru, ngobrol santai, dan nyari solusi praktis buat sehari-hari.</p>
    </div>

    <div class="card">
      <h2 id="viewSec2Title">Yang Lagi Jalan</h2>
      <ul id="viewSec2List"></ul>
    </div>
  </div>

  <!-- Panel Pengaturan -->
  <div class="modal-overlay" id="settingsModal">
    <div class="modal">
      <h3>⚙️ Pengaturan Web</h3>

      <div class="field">
        <label>Warna Tema (Background / Kartu / Aksen)</label>
        <div class="color-row">
          <input type="color" id="inBg" title="Warna Background" />
          <input type="color" id="inCard" title="Warna Kartu" />
          <input type="color" id="inAccent" title="Warna Aksen" />
        </div>
      </div>

      <div class="field">
        <label>Label Kecil (Badge)</label>
        <input type="text" id="inBadge" />
      </div>

      <div class="field">
        <label>Judul Utama</label>
        <input type="text" id="inTitle" />
      </div>

      <div class="field">
        <label>Bio Singkat</label>
        <textarea id="inBio"></textarea>
      </div>

      <div class="field">
        <label>Tombol Link / Sosmed</label>
        <div id="linksEditor"></div>
        <button type="button" class="btn-small btn-add" onclick="addLinkRow()">+ Tambah Link</button>
      </div>

      <div class="field">
        <label>Judul Bagian 1</label>
        <input type="text" id="inSec1Title" />
      </div>
      <div class="field">
        <label>Isi Bagian 1</label>
        <textarea id="inSec1Body"></textarea>
      </div>

      <div class="field">
        <label>Judul Bagian 2</label>
        <input type="text" id="inSec2Title" />
      </div>
      <div class="field">
        <label>Daftar Poin Bagian 2 (pisahkan pakai baris baru / Enter)</label>
        <textarea id="inSec2List"></textarea>
      </div>

      <div class="modal-actions">
        <button class="btn-small btn-save" onclick="saveSettings()">Simpan</button>
        <button class="btn-small btn-cancel" onclick="closeSettings()">Batal</button>
        <button class="btn-small btn-add" onclick="exportConfig()">Backup Kode</button>
        <button class="btn-small btn-reset" onclick="resetDefault()">Reset</button>
      </div>
    </div>
  </div>

  <script>
    const defaultData = {
      bg: "#0f172a",
      card: "#1e293b",
      accent: "#38bdf8",
      badge: "Personal Space",
      title: "Halo, gue AL.",
      bio: "Tempat nyimpen info singkat, kontak, dan hal-hal yang lagi gue jalanin.",
      links: [
        { label: "Instagram", url: "https://instagram.com" },
        { label: "WhatsApp", url: "https://wa.me/628123456789" }
      ],
      sec1Title: "Tentang Gue",
      sec1Body: "Suka ngulik hal baru, ngobrol santai, dan nyari solusi praktis buat sehari-hari.",
      sec2Title: "Yang Lagi Jalan",
      sec2List: [
        "Eksplorasi ide & proyek pribadi",
        "Catetan dan referensi sehari-hari"
      ]
    };

    let currentData = JSON.parse(localStorage.getItem("al_personal_web")) || structuredClone(defaultData);

    function render() {
      document.documentElement.style.setProperty("--bg", currentData.bg);
      document.documentElement.style.setProperty("--card", currentData.card);
      document.documentElement.style.setProperty("--accent", currentData.accent);

      document.getElementById("viewBadge").textContent = currentData.badge;
      document.getElementById("viewTitle").textContent = currentData.title;
      document.getElementById("viewBio").textContent = currentData.bio;

      const linksBox = document.getElementById("viewLinks");
      linksBox.innerHTML = "";
      currentData.links.forEach(item => {
        if (!item.label.trim()) return;
        const a = document.createElement("a");
        a.className = "link-btn";
        a.textContent = item.label;
        a.href = item.url || "#";
        a.target = "_blank";
        linksBox.appendChild(a);
      });

      document.getElementById("viewSec1Title").textContent = currentData.sec1Title;
      document.getElementById("viewSec1Body").textContent = currentData.sec1Body;
      document.getElementById("viewSec2Title").textContent = currentData.sec2Title;

      const ul = document.getElementById("viewSec2List");
      ul.innerHTML = "";
      currentData.sec2List.forEach(text => {
        if (!text.trim()) return;
        const li = document.createElement("li");
        li.textContent = text;
        ul.appendChild(li);
      });
    }

    function openSettings() {
      document.getElementById("inBg").value = currentData.bg;
      document.getElementById("inCard").value = currentData.card;
      document.getElementById("inAccent").value = currentData.accent;
      document.getElementById("inBadge").value = currentData.badge;
      document.getElementById("inTitle").value = currentData.title;
      document.getElementById("inBio").value = currentData.bio;
      document.getElementById("inSec1Title").value = currentData.sec1Title;
      document.getElementById("inSec1Body").value = currentData.sec1Body;
      document.getElementById("inSec2Title").value = currentData.sec2Title;
      document.getElementById("inSec2List").value = currentData.sec2List.join("\n");

      const editor = document.getElementById("linksEditor");
      editor.innerHTML = "";
      currentData.links.forEach(l => addLinkRow(l.label, l.url));

      document.getElementById("settingsModal").classList.add("active");
    }

    function addLinkRow(label = "", url = "") {
      const editor = document.getElementById("linksEditor");
      const row = document.createElement("div");
      row.className = "link-item-edit";
      row.innerHTML = `
        <input type="text" placeholder="Nama tombol" value="${label}">
        <input type="text" placeholder="https://..." value="${url}">
        <button type="button" class="btn-small btn-danger" onclick="this.parentElement.remove()">X</button>
      `;
      editor.appendChild(row);
    }

    function closeSettings() {
      document.getElementById("settingsModal").classList.remove("active");
    }

    function saveSettings() {
      const linkRows = document.querySelectorAll("#linksEditor .link-item-edit");
      const updatedLinks = [];
      linkRows.forEach(row => {
        const inputs = row.querySelectorAll("input");
        updatedLinks.push({ label: inputs[0].value, url: inputs[1].value });
      });

      currentData = {
        bg: document.getElementById("inBg").value,
        card: document.getElementById("inCard").value,
        accent: document.getElementById("inAccent").value,
        badge: document.getElementById("inBadge").value,
        title: document.getElementById("inTitle").value,
        bio: document.getElementById("inBio").value,
        links: updatedLinks,
        sec1Title: document.getElementById("inSec1Title").value,
        sec1Body: document.getElementById("inSec1Body").value,
        sec2Title: document.getElementById("inSec2Title").value,
        sec2List: document.getElementById("inSec2List").value.split("\n")
      };

      localStorage.setItem("al_personal_web", JSON.stringify(currentData));
      render();
      closeSettings();
    }

    function exportConfig() {
      const jsonStr = JSON.stringify(currentData, null, 2);
      navigator.clipboard?.writeText(jsonStr);
      alert("Data pengaturan udah ke-copy ke clipboard! Simpan aja di catatan kalau sewaktu-waktu butuh.");
    }

    function resetDefault() {
      if (confirm("Yakin mau balikin semua ke pengaturan awal?")) {
        localStorage.removeItem("al_personal_web");
        currentData = structuredClone(defaultData);
        render();
        closeSettings();
      }
    }

    render();
  </script>
</body>
</html>
