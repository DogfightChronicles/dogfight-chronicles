[dogfight-chronicles (1).html](https://github.com/user-attachments/files/24408397/dogfight-chronicles.1.html)
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dogfight Chronicles - Aviation Militaire & Dogfights Réalistes</title>
    <link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@300;400;500;600;700&family=Saira+Condensed:wght@400;600;700&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-dark: #0a0e14;
            --secondary-dark: #151922;
            --aviation-blue: #1a4d7a;
            --accent-blue: #2d7ab5;
            --highlight-blue: #4a9fd8;
            --danger-red: #d32f2f;
            --accent-red: #ff4444;
            --gray-medium: #3a4454;
            --gray-light: #7a8694;
            --text-white: #e8ecf1;
            --cockpit-green: #00ff88;
        }

        body {
            font-family: 'Rajdhani', sans-serif;
            background: var(--primary-dark);
            color: var(--text-white);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* Background Animation */
        .background-grid {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(26, 77, 122, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(26, 77, 122, 0.03) 1px, transparent 1px);
            background-size: 50px 50px;
            z-index: 0;
            pointer-events: none;
        }

        .radar-scan {
            position: fixed;
            top: 50%;
            left: 50%;
            width: 600px;
            height: 600px;
            margin-left: -300px;
            margin-top: -300px;
            border: 1px solid rgba(26, 77, 122, 0.1);
            border-radius: 50%;
            z-index: 0;
            pointer-events: none;
        }

        .radar-scan::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            width: 2px;
            height: 50%;
            background: linear-gradient(to bottom, var(--accent-blue), transparent);
            transform-origin: bottom center;
            animation: radar-sweep 8s linear infinite;
        }

        @keyframes radar-sweep {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Container */
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
            position: relative;
            z-index: 1;
        }

        /* Header / Navigation */
        header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: rgba(10, 14, 20, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 2px solid var(--aviation-blue);
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 28px;
            font-weight: 900;
            letter-spacing: 2px;
            color: var(--text-white);
            text-transform: uppercase;
            text-shadow: 0 0 20px rgba(74, 159, 216, 0.5);
            position: relative;
        }

        .logo::before {
            content: '▸';
            color: var(--accent-red);
            margin-right: 10px;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .nav-links {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-white);
            text-decoration: none;
            font-size: 16px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            padding: 8px 16px;
            border: 1px solid transparent;
            transition: all 0.3s ease;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            width: 0;
            height: 2px;
            background: var(--accent-red);
            transition: all 0.3s ease;
            transform: translateX(-50%);
        }

        .nav-links a:hover::after {
            width: 80%;
        }

        .nav-links a:hover {
            color: var(--highlight-blue);
        }

        /* Main Content */
        main {
            margin-top: 80px;
            min-height: calc(100vh - 80px);
        }

        section {
            padding: 80px 20px;
            display: none;
            animation: fadeIn 0.6s ease-in-out;
        }

        section.active {
            display: block;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h1, h2 {
            font-family: 'Orbitron', sans-serif;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        h1 {
            font-size: 48px;
            margin-bottom: 20px;
            color: var(--text-white);
            text-shadow: 0 0 30px rgba(74, 159, 216, 0.6);
        }

        h2 {
            font-size: 36px;
            margin-bottom: 40px;
            color: var(--text-white);
            position: relative;
            display: inline-block;
        }

        h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(to right, var(--accent-red), var(--accent-blue));
        }

        /* Landing Gate */
        #landing-gate {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            text-align: center;
            background: 
                radial-gradient(ellipse at center, rgba(26, 77, 122, 0.15) 0%, transparent 70%),
                linear-gradient(135deg, var(--primary-dark) 0%, var(--secondary-dark) 100%);
        }

        #landing-gate.hidden {
            display: none;
        }

        .gate-content {
            max-width: 600px;
            padding: 60px 40px;
            background: rgba(21, 25, 34, 0.8);
            border: 2px solid var(--aviation-blue);
            border-radius: 4px;
            box-shadow: 
                0 0 50px rgba(26, 77, 122, 0.3),
                inset 0 0 30px rgba(0, 0, 0, 0.5);
            position: relative;
        }

        .gate-content::before,
        .gate-content::after {
            content: '';
            position: absolute;
            width: 20px;
            height: 20px;
            border: 2px solid var(--accent-red);
        }

        .gate-content::before {
            top: -2px;
            left: -2px;
            border-right: none;
            border-bottom: none;
        }

        .gate-content::after {
            bottom: -2px;
            right: -2px;
            border-left: none;
            border-top: none;
        }

        .gate-title {
            font-size: 42px;
            margin-bottom: 15px;
            color: var(--text-white);
            text-shadow: 0 0 20px rgba(74, 159, 216, 0.8);
        }

        .gate-subtitle {
            font-size: 18px;
            color: var(--gray-light);
            margin-bottom: 40px;
            letter-spacing: 1px;
        }

        .form-group {
            margin-bottom: 25px;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            text-transform: uppercase;
            font-size: 14px;
            letter-spacing: 1px;
            color: var(--highlight-blue);
        }

        input, select, textarea {
            width: 100%;
            padding: 15px;
            background: rgba(10, 14, 20, 0.8);
            border: 1px solid var(--gray-medium);
            color: var(--text-white);
            font-family: 'Rajdhani', sans-serif;
            font-size: 16px;
            border-radius: 2px;
            transition: all 0.3s ease;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: var(--accent-blue);
            box-shadow: 0 0 15px rgba(74, 159, 216, 0.3);
        }

        textarea {
            min-height: 120px;
            resize: vertical;
        }

        .btn {
            padding: 15px 40px;
            background: linear-gradient(135deg, var(--aviation-blue), var(--accent-blue));
            color: var(--text-white);
            border: none;
            font-family: 'Saira Condensed', sans-serif;
            font-size: 18px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2px;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(45, 122, 181, 0.4);
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s ease;
        }

        .btn:hover::before {
            left: 100%;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(45, 122, 181, 0.6);
        }

        .btn-danger {
            background: linear-gradient(135deg, var(--danger-red), var(--accent-red));
            box-shadow: 0 4px 15px rgba(211, 47, 47, 0.4);
        }

        .btn-danger:hover {
            box-shadow: 0 6px 25px rgba(211, 47, 47, 0.6);
        }

        /* Videos Section */
        .videos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .video-card {
            background: rgba(21, 25, 34, 0.8);
            border: 1px solid var(--gray-medium);
            border-radius: 4px;
            overflow: hidden;
            transition: all 0.3s ease;
            position: relative;
        }

        .video-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-blue);
            box-shadow: 0 10px 30px rgba(26, 77, 122, 0.4);
        }

        .video-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(to right, var(--accent-red), var(--accent-blue));
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .video-card:hover::before {
            transform: scaleX(1);
        }

        .video-thumbnail {
            width: 100%;
            height: 200px;
            object-fit: cover;
            background: var(--secondary-dark);
        }

        .video-info {
            padding: 20px;
        }

        .video-title {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 10px;
            color: var(--text-white);
        }

        .video-date {
            font-size: 14px;
            color: var(--gray-light);
            margin-bottom: 15px;
        }

        .video-link {
            display: inline-block;
            padding: 10px 20px;
            background: rgba(26, 77, 122, 0.3);
            color: var(--highlight-blue);
            text-decoration: none;
            font-weight: 600;
            text-transform: uppercase;
            font-size: 14px;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            border: 1px solid var(--aviation-blue);
        }

        .video-link:hover {
            background: var(--aviation-blue);
            color: var(--text-white);
        }

        /* About Section */
        .about-content {
            max-width: 900px;
            margin: 0 auto;
            background: rgba(21, 25, 34, 0.6);
            padding: 50px;
            border-left: 4px solid var(--accent-red);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
        }

        .about-content p {
            font-size: 18px;
            line-height: 1.8;
            margin-bottom: 20px;
            color: var(--text-white);
        }

        .about-highlight {
            background: rgba(26, 77, 122, 0.2);
            padding: 30px;
            margin: 30px 0;
            border-left: 3px solid var(--accent-blue);
        }

        .about-highlight h3 {
            font-size: 24px;
            margin-bottom: 15px;
            color: var(--highlight-blue);
        }

        /* Footer */
        footer {
            background: rgba(10, 14, 20, 0.95);
            border-top: 2px solid var(--aviation-blue);
            padding: 40px 20px;
            margin-top: 80px;
            text-align: center;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .footer-links a {
            color: var(--text-white);
            text-decoration: none;
            font-size: 16px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s ease;
        }

        .footer-links a:hover {
            color: var(--accent-red);
            text-shadow: 0 0 10px rgba(255, 68, 68, 0.5);
        }

        .copyright {
            color: var(--gray-light);
            font-size: 14px;
            letter-spacing: 1px;
        }

        /* HUD Elements */
        .hud-element {
            position: fixed;
            font-family: 'Orbitron', monospace;
            font-size: 12px;
            color: var(--cockpit-green);
            z-index: 10;
            opacity: 0.6;
            pointer-events: none;
        }

        .hud-top-left {
            top: 100px;
            left: 20px;
        }

        .hud-top-right {
            top: 100px;
            right: 20px;
            text-align: right;
        }

        /* Loading State */
        .loading {
            text-align: center;
            padding: 60px;
            color: var(--gray-light);
            font-size: 18px;
        }

        .loading::after {
            content: '...';
            animation: dots 1.5s steps(4, end) infinite;
        }

        @keyframes dots {
            0%, 20% { content: '.'; }
            40% { content: '..'; }
            60%, 100% { content: '...'; }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                flex-direction: column;
                gap: 15px;
            }

            h1 {
                font-size: 32px;
            }

            h2 {
                font-size: 28px;
            }

            .gate-content {
                padding: 40px 30px;
            }

            .videos-grid {
                grid-template-columns: 1fr;
            }

            .about-content {
                padding: 30px 20px;
            }

            .hud-element {
                display: none;
            }
        }

        /* Success Message */
        .success-message {
            position: fixed;
            top: 100px;
            right: 20px;
            background: rgba(0, 255, 136, 0.15);
            border: 2px solid var(--cockpit-green);
            padding: 20px 30px;
            border-radius: 4px;
            color: var(--cockpit-green);
            font-weight: 600;
            z-index: 2000;
            animation: slideInRight 0.5s ease, fadeOut 0.5s ease 2.5s forwards;
        }

        @keyframes slideInRight {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        @keyframes fadeOut {
            to {
                opacity: 0;
                transform: translateX(400px);
            }
        }
    </style>
</head>
<body>
    <!-- Background Effects -->
    <div class="background-grid"></div>
    <div class="radar-scan"></div>

    <!-- HUD Elements -->
    <div class="hud-element hud-top-left">
        <div>SYSTEM: ACTIVE</div>
        <div>STATUS: OPERATIONAL</div>
    </div>
    <div class="hud-element hud-top-right">
        <div id="hud-time"></div>
        <div>DOGFIGHT CHRONICLES</div>
    </div>

    <!-- Landing Gate -->
    <div id="landing-gate">
        <div class="gate-content">
            <h1 class="gate-title">DOGFIGHT CHRONICLES</h1>
            <p class="gate-subtitle">Aviation Militaire & Dogfights Réalistes</p>
            
            <form id="entry-form">
                <div class="form-group">
                    <label for="gate-nom">Nom</label>
                    <input type="text" id="gate-nom" required>
                </div>
                <div class="form-group">
                    <label for="gate-prenom">Prénom</label>
                    <input type="text" id="gate-prenom" required>
                </div>
                <div class="form-group">
                    <label for="gate-age">Âge</label>
                    <input type="number" id="gate-age" min="13" required>
                </div>
                <button type="submit" class="btn">Entrer dans Dogfight Chronicles</button>
            </form>
        </div>
    </div>

    <!-- Main Site -->
    <div id="main-site" style="display: none;">
        <!-- Header -->
        <header>
            <nav>
                <div class="logo">Dogfight Chronicles</div>
                <ul class="nav-links">
                    <li><a href="#" data-section="videos">Vidéos</a></li>
                    <li><a href="#" data-section="join">Rejoindre</a></li>
                    <li><a href="#" data-section="about">À Propos</a></li>
                </ul>
            </nav>
        </header>

        <!-- Main Content -->
        <main>
            <!-- Videos Section -->
            <section id="videos" class="active">
                <div class="container">
                    <h2>Dernières Vidéos</h2>
                    <div id="videos-container" class="videos-grid">
                        <div class="loading">Chargement des vidéos</div>
                    </div>
                </div>
            </section>

            <!-- Join Section -->
            <section id="join">
                <div class="container">
                    <h2>Rejoindre l'Équipe</h2>
                    <div class="about-content">
                        <p style="margin-bottom: 30px;">Rejoignez l'équipe Dogfight Chronicles et participez à la création de contenus réalistes et immersifs sur l'aviation militaire.</p>
                        
                        <form id="join-form">
                            <div class="form-group">
                                <label for="join-nom">Nom</label>
                                <input type="text" id="join-nom" required>
                            </div>
                            <div class="form-group">
                                <label for="join-prenom">Prénom</label>
                                <input type="text" id="join-prenom" required>
                            </div>
                            <div class="form-group">
                                <label for="join-age">Âge</label>
                                <input type="number" id="join-age" min="13" required>
                            </div>
                            <div class="form-group">
                                <label for="join-email">Adresse e-mail</label>
                                <input type="email" id="join-email" required>
                            </div>
                            <div class="form-group">
                                <label for="join-role">Rôle souhaité</label>
                                <select id="join-role" required>
                                    <option value="">Sélectionnez un rôle</option>
                                    <option value="voix-fr">🎤 Voix off (FR)</option>
                                    <option value="voix-en">🎤 Voix off (EN)</option>
                                    <option value="miniaturiste">🎬 Miniaturiste</option>
                                    <option value="joueur">🎮 Joueur / Acteur (War Thunder / simulation)</option>
                                    <option value="scenariste">✍️ Scénariste</option>
                                    <option value="sound-design">🎧 Sound Design</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label for="join-message">Message / Motivation</label>
                                <textarea id="join-message" required placeholder="Expliquez votre motivation et votre expérience..."></textarea>
                            </div>
                            <button type="submit" class="btn btn-danger">Postuler à Dogfight Chronicles</button>
                        </form>
                    </div>
                </div>
            </section>

            <!-- About Section -->
            <section id="about">
                <div class="container">
                    <h2>À Propos</h2>
                    <div class="about-content">
                        <p>
                            <strong>Dogfight Chronicles</strong> est un projet dédié à l'aviation militaire moderne, 
                            aux combats aériens réalistes et à la création de contenus YouTube immersifs et professionnels.
                        </p>
                        
                        <div class="about-highlight">
                            <h3>Notre Mission</h3>
                            <p>
                                Offrir aux passionnés d'aviation une expérience unique combinant réalisme historique, 
                                précision technique et narration cinématographique. Chaque vidéo est conçue avec un 
                                souci du détail exceptionnel pour immerger le spectateur dans l'univers des dogfights.
                            </p>
                        </div>

                        <p>
                            Notre équipe se compose de passionnés d'aviation, de créateurs de contenu, de joueurs 
                            expérimentés sur War Thunder et DCS, et de professionnels du montage et du sound design. 
                            Ensemble, nous reconstituons des combats aériens légendaires et créons des scénarios 
                            originaux basés sur des tactiques militaires authentiques.
                        </p>

                        <div class="about-highlight">
                            <h3>Nos Valeurs</h3>
                            <p>
                                <strong>Réalisme</strong> : Recherche historique approfondie et respect des procédures militaires<br>
                                <strong>Immersion</strong> : Qualité cinématographique et attention aux détails<br>
                                <strong>Communauté</strong> : Collaboration et partage de passion<br>
                                <strong>Excellence</strong> : Standards professionnels dans chaque production
                            </p>
                        </div>

                        <p>
                            Que vous soyez fan d'histoire militaire, joueur passionné, ou simplement fasciné par 
                            l'aviation, Dogfight Chronicles vous transporte au cœur de l'action avec des vidéos 
                            qui repoussent les limites du contenu gaming sur YouTube.
                        </p>
                    </div>
                </div>
            </section>
        </main>

        <!-- Footer -->
        <footer>
            <div class="footer-links">
                <a href="https://www.youtube.com/@DogfightChronicles-zc3mh" target="_blank">YouTube</a>
                <a href="https://discord.gg/ktgXnkyq" target="_blank">Discord</a>
                <a href="mailto:contact@dogfightchronicles.com">Contact</a>
            </div>
            <p class="copyright">© Dogfight Chronicles – Aviation militaire & dogfights réalistes</p>
        </footer>
    </div>

    <script>
        // HUD Time Update
        function updateHUDTime() {
            const now = new Date();
            const timeString = now.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
            const hudTime = document.getElementById('hud-time');
            if (hudTime) {
                hudTime.textContent = `TIME: ${timeString}`;
            }
        }
        setInterval(updateHUDTime, 1000);
        updateHUDTime();

        // Entry Form Handler
        document.getElementById('entry-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Store user data (could be sent to a backend)
            const userData = {
                nom: document.getElementById('gate-nom').value,
                prenom: document.getElementById('gate-prenom').value,
                age: document.getElementById('gate-age').value
            };
            
            console.log('User entered:', userData);
            
            // Hide landing gate and show main site
            document.getElementById('landing-gate').classList.add('hidden');
            document.getElementById('main-site').style.display = 'block';
            
            // Load videos
            loadYouTubeVideos();
        });

        // Navigation Handler
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                const targetSection = this.getAttribute('data-section');
                
                // Hide all sections
                document.querySelectorAll('section').forEach(section => {
                    section.classList.remove('active');
                });
                
                // Show target section
                document.getElementById(targetSection).classList.add('active');
            });
        });

        // Join Form Handler
        document.getElementById('join-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = {
                nom: document.getElementById('join-nom').value,
                prenom: document.getElementById('join-prenom').value,
                age: document.getElementById('join-age').value,
                email: document.getElementById('join-email').value,
                role: document.getElementById('join-role').value,
                message: document.getElementById('join-message').value
            };
            
            console.log('Application submitted:', formData);
            
            // Show success message
            showSuccessMessage('Candidature envoyée avec succès ! Nous vous contacterons bientôt.');
            
            // Reset form
            this.reset();
        });

        // Success Message
        function showSuccessMessage(message) {
            const messageDiv = document.createElement('div');
            messageDiv.className = 'success-message';
            messageDiv.textContent = message;
            document.body.appendChild(messageDiv);
            
            setTimeout(() => {
                messageDiv.remove();
            }, 3000);
        }

        // YouTube Videos Loader
        async function loadYouTubeVideos() {
            const container = document.getElementById('videos-container');
            
            // Vidéos réelles de Dogfight Chronicles
            const videos = [
                { id: 'OecAebDIhII', date: '2024-12-20' },
                { id: 'bJ1cgeFalEU', date: '2024-12-22' },
                { id: 'TtCNMwpq4uw', date: '2024-12-24' },
                { id: 'y0CJLcEHmlw', date: '2024-12-26' },
                { id: 'lw5HDhaoVT0', date: '2024-12-28' },
                { id: 'fsUAVFprCyk', date: '2024-12-30' },
                { id: '0WS05QGfjg8', date: '2025-01-01' }
            ];
            
            // Clear loading message
            container.innerHTML = '';
            
            // Create video cards with dynamic title loading
            for (const video of videos) {
                const card = document.createElement('div');
                card.className = 'video-card';
                
                // Thumbnail URL - essayer maxresdefault, sinon utiliser hqdefault
                const thumbnailUrl = `https://img.youtube.com/vi/${video.id}/maxresdefault.jpg`;
                const fallbackThumbnail = `https://img.youtube.com/vi/${video.id}/hqdefault.jpg`;
                
                card.innerHTML = `
                    <img src="${thumbnailUrl}" 
                         alt="Vidéo Dogfight Chronicles" 
                         class="video-thumbnail"
                         onerror="this.src='${fallbackThumbnail}'">
                    <div class="video-info">
                        <h3 class="video-title" id="title-${video.id}">Chargement du titre...</h3>
                        <p class="video-date">${new Date(video.date).toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' })}</p>
                        <a href="https://www.youtube.com/watch?v=${video.id}" target="_blank" class="video-link">Voir sur YouTube</a>
                    </div>
                `;
                container.appendChild(card);
                
                // Récupérer le titre via oEmbed API (pas de clé nécessaire)
                fetchVideoTitle(video.id);
            }
        }
        
        // Fonction pour récupérer le titre d'une vidéo YouTube
        async function fetchVideoTitle(videoId) {
            try {
                const response = await fetch(`https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=${videoId}&format=json`);
                const data = await response.json();
                const titleElement = document.getElementById(`title-${videoId}`);
                if (titleElement && data.title) {
                    titleElement.textContent = data.title;
                }
            } catch (error) {
                console.error(`Erreur lors du chargement du titre pour ${videoId}:`, error);
                const titleElement = document.getElementById(`title-${videoId}`);
                if (titleElement) {
                    titleElement.textContent = 'Dogfight Chronicles - Vidéo';
                }
            }
        }

        // Instructions pour intégrer de vraies vidéos YouTube :
        // 1. Créez une clé API YouTube sur https://console.cloud.google.com/
        // 2. Remplacez 'YOUR_YOUTUBE_API_KEY' par votre clé
        // 3. Remplacez 'UCxxxxxxxxxxxxx' par l'ID de votre chaîne YouTube
        // 4. Décommentez et utilisez le code suivant :
        
        /*
        async function loadYouTubeVideos() {
            const container = document.getElementById('videos-container');
            const CHANNEL_ID = 'UCxxxxxxxxxxxxx'; // Votre ID de chaîne
            const API_KEY = 'YOUR_YOUTUBE_API_KEY'; // Votre clé API
            
            try {
                const response = await fetch(
                    `https://www.googleapis.com/youtube/v3/search?key=${API_KEY}&channelId=${CHANNEL_ID}&part=snippet,id&order=date&maxResults=6`
                );
                const data = await response.json();
                
                container.innerHTML = '';
                
                data.items.forEach(item => {
                    if (item.id.videoId) {
                        const card = document.createElement('div');
                        card.className = 'video-card';
                        card.innerHTML = `
                            <img src="${item.snippet.thumbnails.high.url}" alt="${item.snippet.title}" class="video-thumbnail">
                            <div class="video-info">
                                <h3 class="video-title">${item.snippet.title}</h3>
                                <p class="video-date">${new Date(item.snippet.publishedAt).toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' })}</p>
                                <a href="https://www.youtube.com/watch?v=${item.id.videoId}" target="_blank" class="video-link">Voir sur YouTube</a>
                            </div>
                        `;
                        container.appendChild(card);
                    }
                });
            } catch (error) {
                console.error('Erreur lors du chargement des vidéos:', error);
                container.innerHTML = '<p class="loading">Impossible de charger les vidéos. Vérifiez votre clé API YouTube.</p>';
            }
        }
        */
    </script>
</body>
</html>
