<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Perfume Composer — APT Repository & Help</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  :root{
    --ink:#0f172a;           /* slate-900 */
    --sub:#334155;           /* slate-700 */
    --muted:#64748b;         /* slate-500 */
    --accent:#3b4cc0;        /* Azure-ish */
    --accent-dark:#2a3995;
    --bg:#f8fafc;            /* slate-50 */
    --card:#ffffff;
    --chip:#eef2ff;
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,"Helvetica Neue",Arial}
  .wrap{max-width:960px;margin:auto;padding:36px 18px}
  header h1{margin:0 0 8px 0;font-size:32px;color:var(--ink)}
  header p{margin:0;color:var(--sub)}
  .hero{display:flex;gap:24px;flex-wrap:wrap;align-items:center;margin:28px 0 14px}
  .hero .badges{display:flex;gap:8px;flex-wrap:wrap}
  .chip{background:var(--chip);color:var(--accent);border-radius:999px;padding:6px 10px;font-weight:600}
  .grid{display:grid;gap:18px}
  @media(min-width:860px){.grid{grid-template-columns:1.1fr .9fr}}
  .card{background:var(--card);border:1px solid #e5e7eb;border-radius:14px;padding:18px}
  h2{margin:8px 0 10px 0;color:var(--ink)}
  h3{margin:10px 0 6px 0;color:var(--sub);font-size:18px}
  pre{background:#0b1220;color:#e5e7eb;padding:14px;border-radius:10px;overflow:auto}
  code{font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono","Courier New",monospace}
  a{color:var(--accent);text-decoration:none}
  a:hover{text-decoration:underline}
  .button{
    display:inline-block;background:var(--accent);color:#fff !important;
    padding:10px 14px;border-radius:10px;font-weight:700;text-decoration:none
  }
  .button:hover{background:var(--accent-dark);text-decoration:none}
  .list{margin:0;padding-left:18px}
  .thumbs{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  .thumbs img{width:100%;height:auto;border-radius:10px;border:1px solid #e5e7eb;background:#fff}
  footer{margin-top:28px;color:var(--muted);font-size:14px}
  .muted{color:var(--muted)}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <h1>Perfume Composer</h1>
    <p>Professional fragrance composition and formulation tool — distributed via a signed APT repository.</p>
    <div class="hero">
      <div class="badges">
        <span class="chip">Latest: 1.0.4</span>
        <span class="chip">Debian/Ubuntu/Mint</span>
        <span class="chip">AppStream Enabled</span>
      </div>
      <a class="button" href="pool/main/p/perfume-composer/PerfumeComposer_1.0.4.deb">⬇️ Download .deb (1.0.4)</a>
    </div>
  </header>

  <section class="grid">
    <div class="card">
      <h2>Install via APT</h2>
      <p class="muted">Recommended: adds the signed repository for automatic updates.</p>
      <pre><code>curl -fsSL https://perfume-composer.github.io/perfume-composer-apt/PERFUME-COMPOSER.gpg.key | \
sudo gpg --dearmor -o /usr/share/keyrings/perfume-composer.gpg

echo "deb [signed-by=/usr/share/keyrings/perfume-composer.gpg] \
https://perfume-composer.github.io/perfume-composer-apt stable main" | \
sudo tee /etc/apt/sources.list.d/perfume-composer.list

sudo apt update
sudo apt install perfumecomposer
</code></pre>

      <h3>Update to the latest release</h3>
      <pre><code>sudo apt update
sudo apt upgrade</code></pre>
    </div>

    <div class="card">
      <h2>Features</h2>
      <ul class="list">
        <li>IFRA compliance validation</li>
        <li>Fragrance recipe &amp; bank management</li>
        <li>Label printing integration (Bluetooth labelers)</li>
        <li>Price-per-gram calculations</li>
        <li>JSON/CSV import &amp; export</li>
        <li>Azure dark theme for extended comfort</li>
      </ul>

      <h3>Screenshots</h3>
      <div class="thumbs">
        <a href="public/screenshots/professional-perfume-composer.png">
          <img src="public/screenshots/professional-perfume-composer.png" alt="Perfume Composer main interface">
        </a>
        <a href="public/screenshots/professional-perfume-composer-screenshot.png">
          <img src="public/screenshots/professional-perfume-composer-screenshot.png" alt="Perfume Composer dark theme">
        </a>
      </div>
    </div>
  </section>

  <section class="grid" style="margin-top:18px">
    <div class="card">
      <h2>AppStream</h2>
      <p>
        The Software Manager entry is powered by AppStream metadata.
        You can view the live catalog here:
      </p>
      <p><a href="appstream/perfume-composer.xml.gz">appstream/perfume-composer.xml.gz</a></p>
      <p class="muted">Screenshots and links inside the catalog are hosted on this site for fast display.</p>
    </div>

    <div class="card">
      <h2>Links</h2>
      <ul class="list">
        <li>Homepage (APT repo): <a href="https://perfume-composer.github.io/perfume-composer-apt/">perfume-composer-apt</a></li>
        <li>Help / Wiki: <a href="https://github.com/Perfume-Composer/perfume-composer-apt/wiki">GitHub Wiki</a></li>
        <li>Bug tracker: <a href="https://github.com/Perfume-Composer/perfume-composer-apt/issues">Issues</a></li>
      </ul>
    </div>
  </section>

  <section class="card" style="margin-top:18px">
    <h2>Maintainer Release Checklist</h2>
    <ol class="list">
      <li>Remove previous .deb:
        <pre><code>git rm pool/main/p/perfume-composer/PerfumeComposer_1.0.4.deb</code></pre>
      </li>
      <li>Add new .deb:
        <pre><code>cp path/to/PerfumeComposer_1.0.5.deb pool/main/p/perfume-composer/
git add pool/main/p/perfume-composer/PerfumeComposer_1.0.5.deb</code></pre>
      </li>
      <li>Update AppStream (.metainfo.xml): bump
        <code>&lt;release version="..." date="YYYY-MM-DD"&gt;</code></li>
      <li>(Optional) Update the download button on this page.</li>
      <li>Commit &amp; push:
        <pre><code>git commit -m "Release PerfumeComposer 1.0.5"
git push origin main</code></pre>
      </li>
    </ol>
    <p class="muted">GitHub Pages redeploys automatically; Software Manager reflects the new version shortly after.</p>
  </section>

  <footer>
    <p>© Christophe — Perfume Composer. Licensed GPL-3.0-or-later.</p>
  </footer>

</div>
</body>
</html>

