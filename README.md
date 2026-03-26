# Satriasetupdiscord
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website Satria</title>
  <style>
    /* ===== STYLE CSS ===== */
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(to right, #4facfe, #00f2fe);
      color: #fff;
      text-align: center;
      margin: 0;
      padding: 0;
    }

    header {
      padding: 50px 20px;
      background: rgba(0,0,0,0.2);
    }

    h1 {
      font-size: 2.5em;
    }

    main {
      padding: 30px 20px;
    }

    section {
      margin-bottom: 40px;
    }

    button {
      padding: 10px 20px;
      font-size: 1em;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background: #ff6a00;
      color: #fff;
      margin: 10px 0;
      transition: background 0.3s;
    }

    button:hover {
      background: #ee4b00;
    }

    ul {
      list-style: none;
      padding: 0;
    }

    ul li {
      margin: 5px 0;
    }
  </style>
</head>
<body>
  <header>
    <h1>Halo! Aku Satria 🚀</h1>
    <p>Ini website sederhana tapi keren, buat profile atau info bot</p>
  </header>

  <main>
    <section class="status">
      <h2>Status Bot</h2>
      <button id="cekStatus">Cek Status Bot</button>
      <p id="statusText">Klik tombol untuk lihat status bot.</p>
    </section>

    <section class="profile">
      <h2>Profile Satria</h2>
      <ul>
        <li>Nama: Satria</li>
        <li>Hobi: Coding & Gaming</li>
        <li>Discord: Online</li>
      </ul>
    </section>

    <section class="fun">
      <h2>Fun Button</h2>
      <button id="funBtn">Klik Aku!</button>
      <p id="funText">Klik tombol di atas untuk efek seru 😎</p>
    </section>
  </main>

  <script>
    /* ===== SCRIPT JS ===== */
    document.getElementById('cekStatus').addEventListener('click', () => {
      const status = document.getElementById('statusText');
      status.textContent = "Bot Satria Online! ✅"; // Bisa diganti pakai API Discord
    });

    document.getElementById('funBtn').addEventListener('click', () => {
      const funText = document.getElementById('funText');
      funText.textContent = "Yeay! Kamu klik tombol 😎🎉";
    });
  </script>
</body>
</html>
