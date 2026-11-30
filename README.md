
<!DOCTYPE html>
<html lang="am">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#086846">
<title>Ethiopian Christians Fellowship</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background: #f1f7f4;
  color: #222;
  padding-bottom: 85px;
}

header {
  background: #086846;
  color: white;
  padding: 30px 15px;
  text-align: center;
}

header h1 {
  font-size: 25px;
  margin-bottom: 12px;
}

header p {
  font-size: 15px;
}

nav {
  background: white;
  display: flex;
  overflow-x: auto;
  position: sticky;
  top: 0;
  z-index: 10;
  box-shadow: 0 2px 8px #ddd;
}

nav button {
  border: none;
  background: white;
  color: #086846;
  padding: 17px 15px;
  font-size: 14px;
  font-weight: bold;
  white-space: nowrap;
  cursor: pointer;
}

nav button.active {
  background: #e0f2e9;
  border-bottom: 3px solid #086846;
}

.page {
  display: none;
  padding: 18px;
}

.page.active {
  display: block;
}

.hero {
  background: #dff2e9;
  padding: 35px 18px;
  text-align: center;
  border-radius: 15px;
  margin-bottom: 20px;
}

.hero h2 {
  color: #086846;
  margin-bottom: 15px;
}

.card {
  background: white;
  padding: 22px;
  border-radius: 16px;
  margin-bottom: 16px;
  box-shadow: 0 3px 12px #00000010;
}

.card h2 {
  color: #086846;
  margin-bottom: 15px;
  font-size: 21px;
}

.card p {
  line-height: 1.9;
  margin-bottom: 12px;
}

button.action {
  background: #086846;
  color: white;
  border: none;
  padding: 13px 20px;
  border-radius: 9px;
  font-size: 15px;
  cursor: pointer;
}

input, textarea, select {
  width: 100%;
  padding: 13px;
  margin: 9px 0 15px;
  border: 1px solid #ccc;
  border-radius: 9px;
  font-size: 15px;
  font-family: inherit;
}

textarea {
  min-height: 110px;
}

.section-title {
  color: #086846;
  margin: 10px 0 18px;
}

.verse {
  background: #086846;
  color: white;
  padding: 24px;
  border-radius: 14px;
  line-height: 2;
  margin: 15px 0;
}

.item {
  border-bottom: 1px solid #eee;
  padding: 15px 0;
}

.bottom {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  display: flex;
  justify-content: space-around;
  padding: 12px 3px;
  box-shadow: 0 -3px 12px #00000015;
  z-index: 20;
}

.bottom button {
  background: none;
  border: none;
  color: #086846;
  font-size: 12px;
  cursor: pointer;
}

.bottom span {
  display: block;
  font-size: 22px;
  margin-bottom: 4px;
}

footer {
  background: #086846;
  color: white;
  text-align: center;
  padding: 25px;
  line-height: 2;
}

.notice {
  background: #fff4d6;
  color: #72530a;
  padding: 13px;
  border-radius: 9px;
  font-size: 13px;
  line-height: 1.7;
}

</style>
</head>

<body>

<header>
  <h1>የክርስቲያኖች ህብረት</h1>
  <p>Ethiopian Christians Fellowship ❤️</p>
  <p>እንደ አንድ አካል በፍቅር እንኑር!</p>
</header>

<nav>
  <button class="active" onclick="showPage('home',this)">ቤት</button>
  <button onclick="showPage('bible',this)">መጽሐፍ ቅዱስ</button>
  <button onclick="showPage('prayer',this)">ጸሎት</button>
  <button onclick="showPage('community',this)">ህብረት</button>
  <button onclick="showPage('videos',this)">ቪዲዮ</button>
  <button onclick="showPage('live',this)">LIVE</button>
</nav>

<!-- HOME -->

<section id="home" class="page active">

<div class="hero">
  <h2>እንኳን ወደ ህብረታችን በሰላም መጣችሁ!</h2>
  <p>በክርስቶስ ፍቅር አንድ እንሁን።</p>
</div>

<div class="card">
  <h2>📖 የዛሬ መልዕክት</h2>
  <div class="verse">
    <h3>ኢሳይያስ 43:19</h3>
    <p>እግዚአብሔር በሕይወታችን አዲስ ነገር ማድረግ ይችላል። በእርሱ ተስፋ እንዳንቆርጥ።</p>
  </div>
  <button class="action" onclick="showPage('bible')">የበለጠ አንብብ</button>
</div>

<div class="card">
  <h2>🙏 የጸሎት ጥያቄ</h2>
  <p>ለጸሎት የሚያስፈልግህ ጉዳይ አለ?</p>
  <button class="action" onclick="showPage('prayer')">የጸሎት ጥያቄ ላክ</button>
</div>

<div class="card">
  <h2>🤝 የክርስቲያን ህብረት</h2>
  <p>ከሌሎች አማኞች ጋር በፍቅር እንገናኝ።</p>
  <button class="action" onclick="showPage('community')">ወደ ህብረት ግባ</button>
</div>

</section>

<!-- BIBLE -->

<section id="bible" class="page">

<h2 class="section-title">📖 መጽሐፍ ቅዱስ</h2>

<div class="card">
  <h2>የዕለቱ ጥቅስ</h2>
  <h3>ዮሐንስ 3:16</h3>
  <p>የእግዚአብሔርን ታላቅ ፍቅር የሚያስታውስ ቃል።</p>
</div>

<div class="card">
  <h2>የመጽሐፍ ቅዱስ ጥናት</h2>
  <div class="item">
    <h3>1. እምነት</h3>
    <p>ዕብራውያን 11:1</p>
  </div>
  <div class="item">
    <h3>2. ፍቅር</h3>
    <p>1ኛ ቆሮንቶስ 13</p>
  </div>
  <div class="item">
    <h3>3. ጸሎት</h3>
    <p>ማቴዎስ 6:5-13</p>
  </div>
  <div class="item">
    <h3>4. ድነት</h3>
    <p>ኤፌሶን 2:8-9</p>
  </div>
</div>

</section>

<!-- PRAYER -->

<section id="prayer" class="page">

<h2 class="section-title">🙏 የጸሎት ጥያቄ</h2>

<div class="card">
  <h2>የጸሎት ጥያቄህን አስገባ</h2>

  <form id="prayerForm">
    <label>ስም (አማራጭ)</label>
    <input id="prayerName" placeholder="ስምህን አስገባ">

    <label>የጸሎት ጉዳይ</label>
    <textarea id="prayerText" required placeholder="የጸሎት ጥያቄህን ጻፍ..."></textarea>

    <button class="action" type="submit">ጥያቄውን አስቀምጥ</button>
  </form>
</div>

<div class="card">
  <h2>የጸሎት ማስታወሻ</h2>
  <p>እርስ በርሳችን በፍቅር እንደጋገፍ።</p>
</div>

</section>

<!-- COMMUNITY -->

<section id="community" class="page">

<h2 class="section-title">🤝 የክርስቲያን ህብረት</h2>

<div class="card">
  <h2>ወደ ህብረታችን እንኳን ደህና መጣህ!</h2>
  <p>የእምነት ልምዶቻችንን፣ ሀሳቦቻችንንና ምስክርነቶቻችንን እንካፈል።</p>
</div>

<div class="card">
  <h2>✍️ መልዕክት ጻፍ</h2>
  <form id="postForm">
    <input id="postName" placeholder="ስምህ">
    <textarea id="postText" required placeholder="መልዕክትህን ጻፍ..."></textarea>
    <button class="action" type="submit">አስገባ</button>
  </form>
</div>

<div class="card">
  <h2>የህብረት መልዕክቶች</h2>
  <div id="posts">
    <p>እዚህ የሚጻፉ መልዕክቶች ይታያሉ።</p>
  </div>
</div>

</section>

<!-- VIDEOS -->

<section id="videos" class="page">

<h2 class="section-title">🎵 መዝሙርና ቪዲዮ</h2>

<div class="card">
  <h2>የክርስቲያን መዝሙሮች</h2>
  <p>የመዝሙርና የወንጌል ቪዲዮዎች የሚቀርቡበት ክፍል።</p>
  <div class="notice">
    የቪዲዮ ማስገቢያ ስርዓቱ በቀጣይ ይገነባል።
  </div>
</div>

</section>

<!-- LIVE -->

<section id="live" class="page">

<h2 class="section-title">🔴 LIVE</h2>

<div class="card">
  <h2>የቀጥታ የክርስቲያን ህብረት</h2>
  <p>የመጽሐፍ ቅዱስ ትምህርትና የጸሎት ስብሰባዎች።</p>
  <div class="notice">
    LIVE ስርጭት ለማስጀመር የቪዲዮ ስትሪሚንግ አገልግሎት ማገናኘት ያስፈልጋል።
  </div>
</div>

</section>

<footer>
  <h3>Ethiopian Christians Fellowship</h3>
  <p>በክርስቶስ ፍቅር አንድ እንሁን!</p>
  <p>© 2026 All Rights Reserved</p>
</footer>

<div class="bottom">
  <button onclick="showPage('home')"><span>🏠</span>ቤት</button>
  <button onclick="showPage('bible')"><span>📖</span>ቃል</button>
  <button onclick="showPage('prayer')"><span>🙏</span>ጸሎት</button>
  <button onclick="showPage('community')"><span>🤝</span>ህብረት</button>
  <button onclick="showPage('videos')"><span>🎵</span>ቪዲዮ</button>
</div>

<script>

function showPage(page, button) {
  document.querySelectorAll('.page').forEach(p => {
    p.classList.remove('active');
  });

  document.getElementById(page).classList.add('active');

  document.querySelectorAll('nav button').forEach(b => {
    b.classList.remove('active');
  });

  if(button) {
    button.classList.add('active');
  } else {
    document.querySelectorAll('nav button').forEach(b => {
      if(b.getAttribute('onclick').includes("'" + page + "'")) {
        b.classList.add('active');
      }
    });
  }

  window.scrollTo(0,0);
}

document.getElementById('prayerForm').addEventListener('submit', function(e) {
  e.preventDefault();

  const name = document.getElementById('prayerName').value;
  const prayer = document.getElementById('prayerText').value;

  let prayers = JSON.parse(localStorage.getItem('prayers') || '[]');

  prayers.push({
    name: name,
    prayer: prayer
  });

  localStorage.setItem('prayers', JSON.stringify(prayers));

  alert('የጸሎት ጥያቄህ በዚህ ስልክ ላይ ተቀምጧል!');

  this.reset();
});

function loadPosts() {
  const posts = JSON.parse(localStorage.getItem('posts') || '[]');
  const container = document.getElementById('posts');

  container.replaceChildren();

  if(posts.length === 0) {
    container.textContent = 'ገና ምንም መልዕክት የለም።';
    return;
  }

  posts.slice().reverse().forEach(post => {
    const item = document.createElement('div');
    item.className = 'item';

    const title = document.createElement('h3');
    title.textContent = post.name || 'አባል';

    const message = document.createElement('p');
    message.textContent = post.text;

    item.append(title, message);
    container.appendChild(item);
  });
}

document.getElementById('postForm').addEventListener('submit', function(e) {
  e.preventDefault();

  const name = document.getElementById('postName').value;
  const text = document.getElementById('postText').value;

  let posts = JSON.parse(localStorage.getItem('posts') || '[]');

  posts.push({
    name: name,
    text: text
  });

  localStorage.setItem('posts', JSON.stringify(posts));

  this.reset();
  loadPosts();

  alert('መልዕክትህ በዚህ ስልክ ላይ ተቀምጧል!');
});

loadPosts();

</script>

</body>
</html>
