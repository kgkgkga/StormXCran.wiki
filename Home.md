<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>StormX Cran</title>
  <style>
    body {
      margin: 0;
      font-family: "Segoe UI", sans-serif;
      background: #121212;
      color: #ffffff;
    }

    header {
      background: linear-gradient(to right, #1e90ff, #00bfff);
      padding: 1.5rem;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-size: 2.5rem;
      letter-spacing: 1px;
    }

    nav {
      background-color: #1a1a1a;
      display: flex;
      justify-content: center;
      gap: 2rem;
      padding: 1rem 0;
    }

    nav a {
      color: #00bfff;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    section {
      max-width: 900px;
      margin: 2rem auto;
      padding: 1rem;
    }

    h2 {
      color: #00bfff;
      margin-bottom: 0.5rem;
    }

    .team-info, .members, .activities {
      background-color: #1e1e1e;
      border-radius: 10px;
      padding: 1.5rem;
      margin-bottom: 2rem;
      box-shadow: 0 0 10px rgba(0,0,0,0.6);
    }

    .member-card {
      display: flex;
      align-items: center;
      background-color: #2a2a2a;
      border-radius: 8px;
      padding: 1rem;
      margin: 0.5rem 0;
    }

    .member-card img {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      margin-right: 1rem;
    }

    .member-name {
      font-size: 1.2rem;
      font-weight: bold;
    }

    .role {
      color: #aaa;
      font-size: 0.9rem;
    }

    footer {
      background-color: #0e0e0e;
      text-align: center;
      padding: 1rem;
      font-size: 0.8rem;
      color: #888;
    }

    @media screen and (max-width: 600px) {
      .member-card {
        flex-direction: column;
        align-items: flex-start;
      }

      .member-card img {
        margin-bottom: 0.5rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>StormX eSports</h1>
  </header>

  <nav>
    <a href="#about">チーム紹介</a>
    <a href="#members">メンバー紹介</a>
    <a href="#activities">活動内容</a>
  </nav>

  <section id="about" class="team-info">
    <h2>🎮 チーム紹介</h2>
    <p>StormXは、フォートナイトを中心に活動するクランです。競技志向のプレイヤーからエンジョイ勢、猛者など、様々なメンバーが集結し、日々技術を磨いています。</p>
    <p>「勝ち」にこだわりつつも、仲間との連携と楽しさも大切にする、それがStormXのスタイル。</p>
  </section>

  <section id="members" class="members">
    <h2>👥 メンバー紹介</h2>

    <div class="member-card">
      <img src="https://via.placeholder.com/60" alt=""C:\Users\user\Favorites\Downloads\ChatGPT Image 2025年7月22日 09_09_31.png"">
      <div>
        <div class="member-name">SX_StormX</div>
        <div class="role">リーダー / IGL（インゲームリーダー）</div>
      </div>
    </div>

    <div class="member-card">
      <img src="https://via.placeholder.com/60" alt="プレイヤー画像">
      <div>
        <div class="member-name">SX_</div>
        <div class="role"></div>
      </div>
    </div>

    <div class="member-card">
      <img src="https://via.placeholder.com/60" alt="プレイヤー画像">
      <div>
        <div class="member-name">SX_</div>
        <div class="role"></div>
      </div>
    </div>

    <!-- メンバー追加したい場合は、上の構造をコピーして使ってね！ -->
  </section>

  <section id="activities" class="activities">
    <h2>クラン加入条件</h2>
    <ul>
      <li>🔹 加入後、IDにSX_を付けること</li>
      <li>🔹 ボイスチャットなし、ありどちらでもok</li>
      <li>🔹 エンジョイ勢、猛者、競技勢</li>
      <li>✅ 参加希望用リンク https://discord.gg/qq8yMRD9</li>
    </ul>
  </section>

  <footer>
    &copy; 2025 StormX eSports Team - All rights reserved.
  </footer>

</body>
</html>

