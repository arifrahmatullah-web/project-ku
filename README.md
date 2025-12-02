# project-ku
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio Arif Rahmatullah</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            box-sizing: border-box;
        }
        body {
            font-family: 'Poppins', sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 50%, #74b9ff 100%); /* Gradien biru modern */
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
            animation: bgShift 10s ease-in-out infinite alternate;
        }
        @keyframes bgShift {
            0% { background-position: 0% 50%; }
            100% { background-position: 100% 50%; }
        }
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(20px);
            z-index: 1000;
            padding: 15px 0;
            transition: all 0.3s;
        }
        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            margin: 0;
            padding: 0;
        }
        nav li {
            margin: 0 20px;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
        }
        nav a:hover {
            color: #00f2fe;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            padding-top: 100px; /* Offset for fixed nav */
        }
        header {
            text-align: center;
            padding: 80px 0;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            margin-bottom: 50px;
            backdrop-filter: blur(20px);
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            position: relative;
        }
        header::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 50px;
            height: 5px;
            background: linear-gradient(90deg, #4facfe, #00f2fe);
            border-radius: 5px;
        }
        header h1 {
            font-size: 4rem;
            margin: 0;
            color: #fff;
            text-shadow: 0 5px 15px rgba(0,0,0,0.3);
            animation: textGlow 2s ease-in-out infinite alternate;
        }
        @keyframes textGlow {
            from { text-shadow: 0 5px 15px rgba(0,0,0,0.3); }
            to { text-shadow: 0 5px 25px rgba(255,255,255,0.5); }
        }
        header p {
            font-size: 1.4rem;
            color: #f0f0f0;
            margin-top: 15px;
        }
        .profile-img {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            background: #ccc;
            margin: 30px auto;
            display: block;
            border: 8px solid #fff;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            transition: transform 0.5s, box-shadow 0.5s;
        }
        .profile-img:hover {
            transform: rotate(5deg) scale(1.05);
            box-shadow: 0 15px 40px rgba(0,0,0,0.4);
        }
        section {
            background: rgba(255, 255, 255, 0.95);
            padding: 50px;
            margin-bottom: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            transition: all 0.3s;
            opacity: 0;
            transform: translateY(50px);
            animation: slideUp 0.8s ease-out forwards;
        }
        @keyframes slideUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        section:nth-child(1) { animation-delay: 0.2s; }
        section:nth-child(2) { animation-delay: 0.4s; }
        section:nth-child(3) { animation-delay: 0.6s; }
        section:nth-child(4) { animation-delay: 0.8s; }
        section:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
        }
        section h2 {
            color: #4facfe;
            border-bottom: 4px solid #00f2fe;
            padding-bottom: 20px;
            font-size: 2.2rem;
            text-align: center;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }
        .skill, .project {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        .skill:hover, .project:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        .skill i, .project i {
            font-size: 3rem;
            color: #4facfe;
            margin-bottom: 15px;
        }
        .contact {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }
        .contact-item {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        .contact-item:hover {
            transform: translateY(-15px) rotate(2deg);
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
        }
        .contact-item i {
            font-size: 3rem;
            color: #4facfe;
            margin-bottom: 15px;
        }
        .contact-item a {
            color: #4facfe;
            text-decoration: none;
            font-weight: 600;
        }
        .contact-item a:hover {
            text-decoration: underline;
        }
        footer {
            text-align: center;
            padding: 40px;
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            border-radius: 20px;
            backdrop-filter: blur(20px);
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }
        @media (max-width: 768px) {
            header h1 {
                font-size: 3rem;
            }
            nav ul {
                flex-direction: column;
            }
            nav li {
                margin: 10px 0;
            }
            .grid, .contact {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <nav>
        <ul>
            <li><a href="#about">Tentang</a></li>
            <li><a href="#education">Pendidikan</a></li>
            <li><a href="#skills">Keterampilan</a></li>
            <li><a href="#projects">Proyek</a></li>
            <li><a href="#contact">Kontak</a></li>
        </ul>
    </nav>
    <div class="container">
        <header>
            <img src="Sword of Coming.jpg" alt="Foto Profil Arif Rahmatullah" class="profile-img">
            <h1>Arif Rahmatullah</h1>
            <p>Mahasiswa Teknik Informatika | Universitas Hamzanwadi</p>
        </header>

        <section id="about">
            <h2>Tentang Saya</h2>
            <p>Saya adalah mahasiswa semester 3 di Universitas Hamzanwadi, jurusan Teknik Informatika. Saya memiliki minat besar dalam pengembangan perangkat lunak, desain web, dan teknologi informasi. Saya selalu berusaha untuk belajar hal baru dan mengembangkan keterampilan saya di bidang ini.</p>
        </section>

        <section id="education">
            <h2>Pendidikan</h2>
            <ul>
                <li><strong>Universitas Hamzanwadi</strong> - Teknik Informatika</li>
            </ul>
        </section>

        <section id="skills">
            <h2>Keterampilan</h2>
            <div class="grid">
                <div class="skill">
                    <i class="fas fa-code"></i>
                    <p>Programming</p>
                </div>
                <div class="skill">
                    <i class="fas fa-palette"></i>
                    <p>Web Design</p>
                </div>
                <div class="skill">
                    <i class="fas fa-database"></i>
                    <p>Database</p>
                </div>
                <div class="skill">
                    <i class="fas fa-mobile-alt"></i>
                    <p>Mobile Dev</p>
                </div>
            </div>
        </section>

        <section id="projects">
            <h2>Proyek</h2>
            <div class="grid">
                <div class="project">
                    <i class="fas fa-project-diagram"></i>
                    <h3>Proyek 1</h3>
                    <p>Deskripsi singkat proyek pertama.</p>
                </div>
                <div class="project">
                    <i class="fas fa-code-branch"></i>
                    <h3>Proyek 2</h3>
                    <p>Deskripsi singkat proyek kedua.</p>
                </div>
            </div>
        </section>

        <section id="contact">
            <h2>Kontak</h2>
            <div class="contact">
                <div class="contact-item">
                    <i class="fab fa-instagram"></i>
                    <h3>Instagram</h3>
                    <a href="https://www.instagram.com/rhmtllh_2002" target="_blank">@rhmtllh_2002</a>
                </div>
                <div class="contact-item">
                    <i class="fab fa-facebook"></i>
                    <h3>Facebook</h3>
                    <a href="https://www.facebook.com/Arif Rahmatullah" target="_blank">Arif Rahmatullah</a>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <h3>Email</h3>
                    <a href="mailto:arifrahmatullah020@gmail.com">arifrahmatullah020@gmail.com</a>
                </div>
            </div>
        </section>
    </div>

    <footer>
        <p>&copy; 2025 Arif Rahmatullah. Dibuat dengan ❤️ untuk portofolio.</p>
    </footer>
</body>
</html>
