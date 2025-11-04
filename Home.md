<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Perfume Composer — Help & Wiki</title>
<style>
:root {
  --ink:#0f172a;
  --sub:#334155;
  --muted:#64748b;
  --accent:#3b4cc0;
  --accent-dark:#2a3995;
  --bg:#f8fafc;
  --card:#ffffff;
  --chip:#eef2ff;
}
body {
  margin:0;
  background:var(--bg);
  color:var(--ink);
  font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,"Helvetica Neue",Arial;
}
.wrap { max-width:960px; margin:auto; padding:36px 18px; }
header h1 { margin:0 0 8px 0; font-size:34px; color:var(--ink); }
header p { margin:0; color:var(--sub); }
h2 { margin:24px 0 10px 0; color:var(--ink); }
h3 { margin:14px 0 6px 0; color:var(--sub); font-size:18px; }
pre { background:#0b1220; color:#e5e7eb; padding:14px; border-radius:10px; overflow:auto; }
code { font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono","Courier New",monospace; }
a { color:var(--accent); text-decoration:none; }
a:hover { text-decoration:underline; }
.button {
  display:inline-block;
  background:var(--accent);
  color:#fff !important;
  padding:10px 14px;
  border-radius:10px;
  font-weight:700;
  text-decoration:none;
}
.button:hover { background:var(--accent-dark); text-decoration:none; }
.card {
  background:var(--card);
  border:1px solid #e5e7eb;
  border-radius:14px;
  padding:18px;
  margin:18px 0;
}
footer { margin-top:40px; color:var(--muted); font-size:14px; text-align:center; }
details {
  background:#fff;
  border-radius:10px;
  padding:10px 14px;
  border:1px solid #e2e8f0;
  margin:10px 0;
}
summary { cursor:pointer; font-weight:600; color:var(--accent); }
summary:hover { text-decoration:underline; }
</style>
</head>
<body>
<div class="wrap">
<header>
  <h1>🧴 Perfume Composer</h1>
  <p>Professional fragrance composition and formulation tool — APT Repository & Help</p>
</header>

<section class="card">
  <h2>💻 Install via APT</h2>
  <p>Install using the official signed repository for Ubuntu and Linux Mint:</p>
  <pre><code>curl -fsSL https://perfume-composer.github.io/perfume-composer-apt/PERFUME-COMPOSER.gpg.key | \
sudo gpg --dearmor -o /usr/share/keyrings/perfume-composer.gpg

echo "deb [signed-by=/usr/share/keyrings/perfume-composer.gpg] \
https://perfume-composer.github.io/perfume-composer-apt stable main" | \
sudo tee /etc/apt/sources.list.d/perfume-composer.list

sudo apt update
sudo apt install perfumecomposer
</code></pre>
  <p><a class="button" href="https://perfume-composer.github.io/perfume-composer-apt/">⬇️ Latest Release</a></p>
</section>

<section class="card">
  <h2>🌈 Features</h2>
  <ul>
    <li>IFRA compliance validation</li>
    <li>Fragrance bank & recipe management</li>
    <li>Label printing integration (Bluetooth printers)</li>
    <li>Cost per gram calculation</li>
    <li>JSON / CSV import & export</li>
    <li>Azure dark theme for comfort</li>
  </ul>
</section>

<section class="card">
  <h2>🧩 Updating</h2>
  <p>To update to the latest version:</p>
  <pre><code>sudo apt update
sudo apt upgrade
</code></pre>
</section>

<section class="card">
  <h2>🔗 Useful Links</h2>
  <ul>
    <li><a href="https://perfume-composer.github.io/perfume-composer-apt/">Official Repository</a></li>
    <li><a href="https://github.com/Perfume-Composer/perfume-composer-apt/issues">Bug Tracker</a></li>
    <li><a href="https://github.com/Perfume-Composer/perfume-composer-apt/wiki">Project Wiki</a></li>
    <li><a href="https://perfume-composer.github.io/perfume-composer-apt/appstream/perfume-composer.xml.gz">AppStream Catalog</a></li>
  </ul>
</section>

<footer>
  © Christophe — Perfume Composer • Licensed under GPL-3.0-or-later
</footer>
</div>
</body>
</html>
