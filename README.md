<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blog Basis Data - UBP Karawang</title>
  <style>
    :root {
      --primary: rgb(149, 149, 0);
      --primary-light: #b4b666;
      --background: #3c3810;
      --text: #ffffff;
      --radius: 14px;
    }
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    .container {
      max-width: 1000px;   
      margin: 0 auto;    
      padding: 0 20px;     
    }

    body {
      font-family: Arial, sans-serif;
      background: var(--background);
      color: var(--text);
      line-height: 1.6;
    }
    /* Navbar */
    header {
      background: var(--primary);
      color: #fff;
      padding: 14px 28px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 {
      font-size: 20px;
    }
    nav a {
      margin: 20px;
      text-decoration: none;
      color: #fff;
      font-weight: bold;
      transition: 0.3s;
    }
    nav a:hover {
      color: var(--primary-light);
    }

        .profile-card {
      background: linear-gradient(180deg, #464e59, #82868b);
      border-radius: var(--radius);
      box-shadow: 0 6px 18px rgba(20,20,50,0.08);
      padding: 20px;
      display: flex;
      gap: 20px;
      align-items: center;
      position: relative;
      overflow: hidden;
      max-width: 700px;
      margin: 30px auto;
    }
    .profile-card::before {
      content: '';
      position: absolute;
      top: -40px;
      right: -40px;
      width: 120px;
      height: 120px;
      background: rgba(237, 250, 0, 0.15);
      border-radius: 50%;
    }
    .profile-card::after {
      content: '';
      position: absolute;
      bottom: -50px;
      left: -30px;
      width: 160px;
      height: 160px;
      background: rgba(246, 221, 59, 0.267);
      border-radius: 50%;
    }
    .avatar {
      width: 100px;
      height: 100px;
      border-radius: 50%;
      overflow: hidden;
      flex: 0 0 100px;
      background: #e0f2fe;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1;
      border: 3px solid var(--primary);
    }
    .avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
    }
    .info {
      z-index: 1;
    }
    .info h2 {
      margin-bottom: 6px;
      color:rgb(255, 255, 255);
    }
    .info p {
      margin-bottom: 4px;
      color:rgb(255, 255, 255);
    }
    .chip {
      display: inline-block;
      background: var(--primary-light);
      color: #fff;
      padding: 3px 10px;
      border-radius: 12px;
      font-size: 12px;
      text-decoration: none;}

        /* Hero Video */
    .hero {
      text-align: center;
      margin-top: 20px;
    }
    .hero iframe {
      width: 100%;
      max-width: 720px;
      height: 405px;
      border-radius: 12px;
      border: none;
      box-shadow: var(--card-shadow);
    }
    /* Konten */
    .post {
      background:linear-gradient(180deg,#464e59,#82868b);
      border-radius:14px;
      box-shadow:var(--card-shadow);
      padding:20px;
      margin-top:20px;
    }
    .post h1 { color:#b4b666; margin-top:0; }
    .post p { line-height:1.6; color:#ffffff; }
    .post ul { margin:10px 0 10px 20px; }

    /* Footer */
    footer {
      text-align: center;
      padding: 16px;
      margin-top: 40px;
      background: var(--primary);
      font-size: 14px;
    }
    footer a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
  </style>
</head>
<body>
<div class="container">
  <header>
    <h1>Blog Basis Data</h1>
    <nav>
      <a href="fachry.html">Profile</a>
      <a href="#posts">Posts</a>
      <a href="https://www.ubpkarawang.ac.id" target="_blank">UBP Karawang</a>
    </nav>
  </header>

    <section id="profile" class="profile-card">
    <div class="avatar">
      <img src="gambar1.jpg" alt="Foto Profil">
    </div>
    <div class="info">
      <h2>MUHAMMAD FACHRY ALBANY</h2>
      <p><b>NIM:</b>24416255201012</p>
      <p><b>Kelas:</b> IF24B</p>
      <p><b>Email:</b><u> if24.muhammadalbany@mhs.ubpkarawang.ac.id</u></p>
      <p><b>Phone:</b> +62 896-0465-4616</p>
      <p><b>Lokasi:</b> Karawang</p>
      <p><b>Status:</b> Aktif</p>
      <a class="chip" href="https://www.ubpkarawang.ac.id" target="_blank">UBP Karawang</a>
    </div>
  </section>

  <!-- Hero Video -->
  <div class="hero">
    <iframe src="https://www.youtube.com/embed/jLKEQDzLCj0?si=232AtuNbt1OHX6au" 
      title="YouTube video" allowfullscreen></iframe>
  </div>

  <div class="container">
    <div class="post">
      <h1>Post 2: Apa itu Attribute, Entitas, dan Relasi dalam ERD?</h1>
      <p>Dalam <em>Entity Relationship Diagram (ERD)</em>, ada tiga komponen utama yang digunakan untuk memodelkan data:</p>

      <ul>
        <li><strong>Entitas (Entity)</strong> → Entitas adalah objek nyata atau konsep yang datanya ingin disimpan.  
          <br>Contoh di toko online : <em>Produk, Pelanggan, Pesanan.</em>.</li>
          <p>Produk = barang yang dijual.</p> 
          <p>Pelanggan = orang yang membeli.</p> 
          <p>Pesanan = transaksi pembelian.</p>
        <li><strong>Relasi (Relationship)</strong> → Relasi adalah hubungan antar entitas.  
          <br>Contoh:</li>
          <p>Pelanggan membuat Pesanan</p> 
          <p>Pesanan berisi Produk</p> 
        <li><strong>Atribut (Attribute)</strong> → Atribut adalah ciri atau informasi yang dimiliki entitas.  
          <br>Contoh:</li>
          <p>Produk → <strong>ID Produk, Nama Produk, Harga, Stok</strong></p> 
          <p>Pelanggan → <strong>Pelanggan, Nama, Email, Alamat</strong></p>
          <p>Pesanan → <strong>Pesanan, Tanggal Pesan, Total Harga</strong></p> 
      </ul>

      <p>ERD membantu kita menggambarkan struktur data secara konseptual sehingga lebih mudah dipahami sebelum diimplementasikan menjadi tabel dalam basis data.</p>
    </div>
  <footer>
    <div class="container"></div>
    © 2025 Blog Basis Data | Dibuat oleh Mahasiswa UBP Karawang | Fachry <br>
    <a href="https://www.ubpkarawang.ac.id" target="_blank">www.ubpkarawang.ac.id</a>
  </footer>

</body>
</html>
