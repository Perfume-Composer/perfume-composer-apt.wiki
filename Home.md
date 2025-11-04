<html lang="en">
<head>
<meta charset="utf-8">
</head>
<body>
<div>
<header>
  <h1>🧴 Perfume Composer</h1>
  <p>Professional fragrance composition and formulation tool — APT Repository & Help</p>
</header>

<section>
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
  <p><a href="https://perfume-composer.github.io/perfume-composer-apt/">⬇️ Latest Release</a></p>
</section>

<section>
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

<section>
  <h2>🧩 Updating</h2>
  <p>To update to the latest version:</p>
  <pre><code>sudo apt update
sudo apt upgrade
</code></pre>
</section>

<section>
  <h2>🔗 Useful Links</h2>
  <ul>
    <li><a href="https://perfume-composer.github.io/perfume-composer-apt/">Official Repository</a></li>
    <li><a href="https://github.com/Perfume-Composer/perfume-composer-apt/issues">Bug Tracker</a></li>
    <li><a href="https://github.com/Perfume-Composer/perfume-composer-apt/wiki">Project Wiki</a></li>
    <!-- <li><a href="https://perfume-composer.github.io/perfume-composer-apt/appstream/perfume-composer.xml.gz">AppStream Catalog</a></li>     -->
    <li><a href="https://raw.githubusercontent.com/Perfume-Composer/perfume-composer-apt/main/appstream/perfume-composer.xml.gz">
  AppStream Catalog
</a></li>
  </ul>
</section>

<footer>
  © Christophe — Perfume Composer • Licensed under GPL-3.0-or-later
</footer>
</div>
</body>
</html>
