# SSR_HALF_MARATHON
<!DOCTYPE html>
<html>
  <head>
    <title>HalfMarathon, ssr!</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Proposal Sponsorship - Salatiga Semua Run 2027</title>
    <style>
        /* --- RESET & GLOBAL STYLES --- */
        :root {
            --primary-blue: #87CEEB; /* Biru Langit */
            --dark-blue: #0077b6;
            --text-dark: #333;
            --text-light: #f4f4f4;
            --white: #ffffff;
            --accent: #FFD700; /* Emas untuk highlight */
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: var(--text-dark);
            background-color: #f9fbfd;
        }

        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }

        /* --- UTILITIES --- */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 20px;
        }
        .text-center { text-align: center; }
        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: var(--dark-blue);
            color: var(--white);
            border-radius: 50px;
            font-weight: bold;
            transition: 0.3s;
            border: none;
            cursor: pointer;
        }
        .btn:hover {
            background-color: var(--primary-blue);
            transform: translateY(-2px);
        }

        /* --- BATIK PLUMPUNGAN PATTERN (Placeholder Style) --- */
        /* Ganti url() dengan gambar batik plumpungan asli Anda */
        .batik-accent {
            background-image: linear-gradient(rgba(135, 206, 235, 0.9), rgba(135, 206, 235, 0.9)), url('path-to-your-batik-plumpungan.png'); 
            background-size: cover;
        }

        /* --- HEADER --- */
        header {
            background: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            z-index: 1000;
        }
        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
        }
        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--dark-blue);
        }
        .nav-links a {
            margin-left: 20px;
            font-weight: 500;
            color: var(--text-dark);
        }
        .nav-links a:hover { color: var(--primary-blue); }

        /* --- HERO SECTION --- */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://images.unsplash.com/photo-1552674605-5d226f5bf74c?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80'); /* Gambar Lari Placeholder */
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            padding-top: 60px;
        }
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        .hero h2 {
            font-size: 1.5rem;
            font-weight: 300;
            margin-bottom: 30px;
            color: var(--primary-blue);
        }
        .hero p {
            max-width: 600px;
            margin: 0 auto 30px;
            font-size: 1.1rem;
        }

        /* --- ABOUT & GOALS --- */
        .section { padding: 80px 0; }
        .bg-light { background-color: #f0f8ff; } /* Light Blue Tint */

        .section-title {
            font-size: 2.2rem;
            margin-bottom: 40px;
            color: var(--dark-blue);
            text-align: center;
            position: relative;
        }
        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: var(--primary-blue);
            margin: 10px auto 0;
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }
        .goals-list li {
            margin-bottom: 15px;
            display: flex;
            align-items: flex-start;
        }
        .goals-list li::before {
            content: '✓';
            color: var(--dark-blue);
            font-weight: bold;
            margin-right: 10px;
        }

        /* --- PERSUASION (WHY SPONSOR) --- */
        .persuasion-card {
            background: var(--white);
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 20px;
            border-left: 5px solid var(--primary-blue);
        }
        .persuasion-text {
            font-size: 1.1rem;
            color: #555;
            font-style: italic;
        }

        /* --- ROUTE --- */
        .route-timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px 0;
        }
        .route-item {
            padding: 20px;
            background: var(--white);
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
            border-left: 4px solid var(--primary-blue);
        }
        .route-item h4 { color: var(--dark-blue); margin-bottom: 5px; }

        /* --- PACKAGES --- */
        .packages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .package-card {
            background: var(--white);
            border: 1px solid #ddd;
            border-radius: 10px;
            padding: 30px 20px;
            text-align: center;
            transition: 0.3s;
            position: relative;
            overflow: hidden;
        }
        .package-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            border-color: var(--primary-blue);
        }
        .package-card.main-sponsor {
            background: linear-gradient(135deg, var(--dark-blue), #004e64);
            color: var(--white);
            border: none;
        }
        .package-card.main-sponsor h3, 
        .package-card.main-sponsor .price { color: var(--white); }
        .package-card.main-sponsor li { border-bottom: 1px solid rgba(255,255,255,0.2); }

        .package-card h3 { font-size: 1.5rem; margin-bottom: 10px; }
        .package-card .price {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--dark-blue);
            margin-bottom: 20px;
            display: block;
        }
        .package-card ul { text-align: left; margin-bottom: 25px; }
        .package-card li {
            margin-bottom: 10px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
            font-size: 0.9rem;
        }

        /* --- AGREEMENT FORM --- */
        .agreement-box {
            background: var(--white);
            padding: 40px;
            border: 2px dashed var(--dark-blue);
            border-radius: 10px;
            max-width: 800px;
            margin: 0 auto;
        }
        .form-group { margin-bottom: 20px; }
        .form-group label { display: block; margin-bottom: 5px; font-weight: bold; }
        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        .signature-area {
            display: flex;
            justify-content: space-between;
            margin-top: 50px;
            text-align: center;
        }
        .sig-line {
            margin-top: 60px;
            border-top: 1px solid #333;
            width: 200px;
            margin-left: auto;
            margin-right: auto;
        }

        /* --- FOOTER --- */
        footer {
            background: var(--dark-blue);
            color: var(--white);
            padding: 40px 0;
            text-align: center;
        }
        .contact-info p { margin: 5px 0; }
        .contact-highlight {
            font-size: 1.2rem;
            font-weight: bold;
            color: var(--primary-blue);
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            .about-grid { grid-template-columns: 1fr; }
            .hero h1 { font-size: 2.5rem; }
            .nav-links { display: none; } /* Sederhana untuk mobile */
            .signature-area { flex-direction: column; gap: 40px; }
        }
    </style>
</head>
<body>

    <header>
        <div class="container nav-container">
            <div class="logo">Salatiga Semua Run</div>
            <nav class="nav-links">
                <a href="#tentang">Tentang</a>
                <a href="#benefit">Benefit</a>
                <a href="#rute">Rute</a>
                <a href="#paket">Paket Sponsor</a>
                <a href="#kontak">Kontak</a>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h1>Salatiga Semua Run 2027</h1>
            <h2>Merayakan 1277 Tahun Kota Tertua di Indonesia</h2>
            <p>Menyatukan semangat olahraga, sejarah, dan keindahan alam dalam satu langkah bersama di City of Sport Diplomacy.</p>
            <a href="#paket" class="btn" style="background-color: var(--primary-blue); color: var(--text-dark);">Lihat Paket Sponsorship</a>
        </div>
    </section>

    <section id="tentang" class="section batik-accent">
        <div class="container">
            <div class="about-grid">
                <div>
                    <h2 class="section-title" style="text-align: left;">Semangat Kebersamaan</h2>
                    <p><strong>Salatiga Semua Run</strong> hadir sebagai wadah perayaan inklusif yang menyatukan masyarakat lokal, atlet nasional, dan wisatawan melalui olahraga lari. Nama <em>"Semua"</em> merepresentasikan semangat kebersamaan tanpa batasan usia maupun latar belakang.</p>
                    <br>
                    <p>Di usia ke-1277 pada tahun 2027 nanti, Salatiga membuktikan diri sebagai kota yang tidak hanya kaya sejarah, namun juga dinamis sebagai destinasi <em>Sport Tourism</em> dengan udara pegunungan yang sejuk.</p>
                </div>
                <div style="background: white; padding: 20px; border-radius: 10px;">
                    <h3 style="margin-bottom: 15px; color: var(--dark-blue);">Tujuan Acara</h3>
                    <ul class="goals-list">
                        <li>Merayakan Hari Jadi Kota Salatiga ke-1277 secara meriah.</li>
                        <li>Mempromosikan potensi wisata sejarah dan alam Kota Salatiga.</li>
                        <li>Mendorong gaya hidup sehat dan sportivitas di masyarakat.</li>
                        <li>Menggerakkan roda ekonomi lokal (UMKM & Perhotelan).</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="benefit" class="section bg-light">
        <div class="container">
            <h2 class="section-title">Mengapa Bermitra Dengan Kami?</h2>

            <div class="persuasion-card">
                <p class="persuasion-text text-center">
                    "Ini bukan sekadar menempelkan logo. Ini adalah kesempatan <strong>Brand Anda</strong> untuk menjadi bagian dari sejarah kota tertua di Indonesia."
                </p>
            </div>

            <div class="packages-grid">
                <div class="text-center" style="padding: 20px;">
                    <h3 style="color: var(--dark-blue);">Eksposur Masif</h3>
                    <p>Ribuan pelari, penonton, dan wisatawan akan memadati jalanan Salatiga. Brand Anda akan dilihat secara langsung dan melalui publikasi digital kami.</p>
                </div>
                <div class="text-center" style="padding: 20px;">
                    <h3 style="color: var(--dark-blue);">Citra Positif</h3>
                    <p>Asosiasikan brand Anda dengan gaya hidup sehat, inklusivitas, dan dukungan terhadap ekonomi lokal (UMKM) Salatiga.</p>
                </div>
                <div class="text-center" style="padding: 20px;">
                    <h3 style="color: var(--dark-blue);">Akses Langsung</h3>
                    <p>Berinteraksi langsung dengan target pasar potensial Anda di area Race Village dan titik-titik strategis sepanjang rute.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="rute" class="section">
        <div class="container">
            <h2 class="section-title">Rute Historical & Nature</h2>
            <p class="text-center" style="margin-bottom: 30px;">Melintasi sejarah, membelah keindahan alam.</p>

            <div class="route-timeline">
                <div class="route-item">
                    <h4>START: Jantung Kota</h4>
                    <p>Dimulai dari <strong>Jl. Diponegoro (Korem 073/Makutarama)</strong>, pelari akan merasakan detak jantung kota melewati Lapangan Pancasila dan keramaian Pasar Raya.</p>
                </div>
                <div class="route-item">
                    <h4>Jejak Sejarah</h4>
                    <p>Menyisiri sisi heritage kota yang memukau: bangunan bersejarah <strong>GPIB Tamansari</strong> dan kampus legendaris <strong>UKSW</strong>.</p>
                </div>
                <div class="route-item">
                    <h4>Nuansa Pedesaan</h4>
                    <p>Rute bergerak ke Barat menuju ikon alam <strong>Pohon Pengantin</strong>, menyuguhkan pemandangan sawah dan suasana pedesaan yang asri.</p>
                </div>
                <div class="route-item">
                    <h4>Tanjakan Menantang</h4>
                    <p>Melewati Jalan Lingkar Selatan (JLS) menuju kemegahan kampus <strong>UIN Salatiga</strong>, lalu sedikit menanjak ke arah sejuknya <strong>Salib Putih</strong>.</p>
                </div>
                <div class="route-item">
                    <h4>FINISH: Kemenangan</h4>
                    <p>Kembali turun dan menyelesaikan perjuangan di titik finish: <strong>Korem 073/Makutarama</strong>.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="paket" class="section bg-light">
        <div class="container">
            <h2 class="section-title">Pilihan Kemitraan</h2>
            <div class="packages-grid">

                <div class="package-card">
                    <h3>BRONZE</h3>
                    <span class="price">Rp 1.000.000</span>
                    <ul>
                        <li>Logo Kecil di Backdrop Foto</li>
                        <li>Logo di Website Event</li>
                        <li>Ad-libs MC saat acara (1x)</li>
                        <li>Sertifikat Apresiasi</li>
                    </ul>
                    <a href="#kontak" class="btn">Pilih Bronze</a>
                </div>

                <div class="package-card">
                    <h3>SILVER</h3>
                    <span class="price">Rp 5.000.000</span>
                    <ul>
                        <li>Logo Sedang di Jersey Peserta</li>
                        <li>Logo di Semua Materi Promosi Cetak</li>
                        <li>Booth Stand Ukuran 2x2m</li>
                        <li>Ad-libs MC saat acara (3x)</li>
                        <li>Social Media Blast (2x)</li>
                    </ul>
                    <a href="#kontak" class="btn">Pilih Silver</a>
                </div>

                <div class="package-card">
                    <h3>GOLD</h3>
                    <span class="price">Rp 10.000.000</span>
                    <ul>
                        <li>Logo Besar di Jersey & Nomor Dada</li>
                        <li>Booth Stand Strategis Ukuran 3x3m</li>
                        <li>Pemasangan Umbul-umbul di Venue</li>
                        <li>Logo Prioritas di Backdrop & Gate</li>
                        <li>Social Media Blast (5x)</li>
                    </ul>
                    <a href="#kontak" class="btn">Pilih Gold</a>
                </div>

                <div class="package-card main-sponsor">
                    <div style="background: var(--accent); color: #333; font-size: 0.8rem; padding: 5px; position: absolute; top: 0; right: 0; left: 0;">TITLE SPONSOR</div>
                    <h3 style="margin-top: 20px;">PLATINUM</h3>
                    <span class="price">80% Total Biaya</span>
                    <ul>
                        <li><strong>Naming Rights:</strong> "Brand X Salatiga Semua Run"</li>
                        <li>Dominasi Branding di Seluruh Area Rute & Venue</li>
                        <li>Hak Eksklusif Kategori Produk</li>
                        <li>Logo Terbesar di Jersey & Medali</li>
                        <li>Slot Peserta VIP Gratis</li>
                        <li>Liputan Media Partner Khusus</li>
                    </ul>
                    <a href="#kontak" class="btn" style="background: var(--white); color: var(--dark-blue);">Hubungi Kami</a>
                </div>

            </div>
        </div>
    </section>

    <section class="section">
        <div class="container">
            <h2 class="section-title">Lembar Kesepakatan Kerjasama</h2>
            <div class="agreement-box">
                <p class="text-center" style="margin-bottom: 30px;">Kami yang bertanda tangan di bawah ini menyatakan bersedia berpartisipasi sebagai sponsor dalam acara <strong>Salatiga Semua Run 2027</strong>.</p>

                <form action="mailto:evoganesha@gmail.com" method="post" enctype="text/plain">
                    <div class="form-group">
                        <label>Nama Perusahaan / Instansi:</label>
                        <input type="text" name="perusahaan" placeholder="Masukkan nama perusahaan">
                    </div>
                    <div class="form-group">
                        <label>Nama Penanggung Jawab:</label>
                        <input type="text" name="pic" placeholder="Nama lengkap PIC">
                    </div>
                    <div class="form-group">
                        <label>Nomor Telepon / WhatsApp:</label>
                        <input type="text" name="kontak" placeholder="08...">
                    </div>
                    <div class="form-group">
                        <label>Pilihan Paket Sponsorship:</label>
                        <select name="paket">
                            <option value="Bronze">Bronze (Rp 1.000.000)</option>
                            <option value="Silver">Silver (Rp 5.000.000)</option>
                            <option value="Gold">Gold (Rp 10.000.000)</option>
                            <option value="Platinum">Platinum (80% Total Biaya)</option>
                            <option value="Lainnya">Lainnya (Negosiasi)</option>
                        </select>
                    </div>

                    <div class="signature-area">
                        <div>
                            <p>Pihak Sponsor</p>
                            <div class="sig-line"></div>
                            <p style="font-size: 0.9rem; color: #777;">(Tanda Tangan & Stempel)</p>
                        </div>
                        <div>
                            <p>Panitia Salatiga Semua Run</p>
                            <div class="sig-line"></div>
                            <p style="font-size: 0.9rem; color: #777;">(Ketua Pelaksana)</p>
                        </div>
                