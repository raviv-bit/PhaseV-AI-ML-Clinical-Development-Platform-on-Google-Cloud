<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PhaseV | AI/ML Clinical Development Platform on Google Cloud</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&family=Open+Sans:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Open Sans', sans-serif;
            color: #fff;
            overflow-x: hidden;
            position: relative;
            background: #0a0e17;
        }

        /* Dynamic Background */
        .background {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            background: linear-gradient(135deg, #0a0e17 0%, #1a1f2e 100%);
        }

        .particles {
            position: absolute;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        .particle {
            position: absolute;
            background: rgba(66, 133, 244, 0.3);
            border-radius: 50%;
            animation: float 15s infinite linear;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }

        /* Logo Style */
        .logo {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            font-size: 2.5rem;
            color: #fff;
            text-decoration: none;
            display: flex;
            align-items: center;
            position: relative;
            padding-left: 15px;
        }

        .logo-v {
            color: #4285F4;
            position: relative;
            margin-left: 5px;
        }

        .logo-v::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(90deg, #4285F4, #34A853);
            border-radius: 2px;
        }

        /* Header */
        header {
            padding: 25px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
            z-index: 10;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            font-size: 1.1rem;
            transition: color 0.3s;
            position: relative;
        }

        nav a:hover {
            color: #4285F4;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: #4285F4;
            transition: width 0.3s;
        }

        nav a:hover::after {
            width: 100%;
        }

        .cta-button {
            background: linear-gradient(90deg, #4285F4, #34A853);
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 30px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(66, 133, 244, 0.3);
        }

        /* Hero Section */
        .hero {
            padding: 100px 50px;
            max-width: 1200px;
            margin: 0 auto;
            text-align: center;
            position: relative;
            z-index: 5;
        }

        .hero h1 {
            font-family: 'Montserrat', sans-serif;
            font-size: 3.5rem;
            font-weight: 700;
            margin-bottom: 25px;
            line-height: 1.2;
            background: linear-gradient(90deg, #fff, #4285F4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            font-size: 1.3rem;
            line-height: 1.6;
            margin-bottom: 40px;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            color: #e0e0e0;
        }

        /* Google Cloud Integration Section */
        .integration {
            padding: 80px 50px;
            background: rgba(26, 31, 46, 0.8);
            margin: 50px auto;
            border-radius: 20px;
            max-width: 1200px;
            position: relative;
            z-index: 5;
        }

        .section-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 2.5rem;
            margin-bottom: 50px;
            text-align: center;
            color: #fff;
        }

        .cloud-services {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin-bottom: 50px;
        }

        .service-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 30px;
            width: 250px;
            text-align: center;
            transition: transform 0.3s, background 0.3s;
            border: 1px solid rgba(66, 133, 244, 0.2);
        }

        .service-card:hover {
            transform: translateY(-10px);
            background: rgba(66, 133, 244, 0.1);
            border-color: rgba(66, 133, 244, 0.5);
        }

        .service-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            color: #4285F4;
        }

        .service-card h3 {
            font-family: 'Montserrat', sans-serif;
            margin-bottom: 15px;
            font-size: 1.3rem;
        }

        /* Features Section */
        .features {
            padding: 80px 50px;
            max-width: 1200px;
            margin: 0 auto;
            position: relative;
            z-index: 5;
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            margin-top: 50px;
        }

        .feature-item {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 35px;
            transition: transform 0.3s;
        }

        .feature-item:hover {
            transform: translateY(-5px);
        }

        .feature-icon {
            font-size: 2.5rem;
            color: #34A853;
            margin-bottom: 20px;
        }

        .feature-item h3 {
            font-family: 'Montserrat', sans-serif;
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #fff;
        }

        .feature-item p {
            color: #e0e0e0;
            line-height: 1.6;
        }

        /* Footer */
        footer {
            padding: 50px;
            text-align: center;
            background: rgba(10, 14, 23, 0.9);
            margin-top: 100px;
            position: relative;
            z-index: 5;
        }

        .footer-logo {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            font-size: 2rem;
            margin-bottom: 30px;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .contact-item i {
            color: #4285F4;
        }

        /* Responsive */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                padding: 20px;
                gap: 20px;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
                gap: 20px;
            }
            
            .hero {
                padding: 60px 20px;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .integration, .features {
                padding: 40px 20px;
            }
            
            .section-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Dynamic Background -->
    <div class="background"></div>
    <div class="particles" id="particles"></div>

    <!-- Header -->
    <header>
        <a href="#" class="logo">
            Phase<span class="logo-v">V</span>
        </a>
        <nav>
            <ul>
                <li><a href="#about">About</a></li>
                <li><a href="#solutions">Solutions</a></li>
                <li><a href="#integration">Google Cloud</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
        <button class="cta-button" onclick="window.location.href='#contact'">Request Demo</button>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="about">
        <h1>Transforming Clinical Development with AI/ML on Google Cloud</h1>
        <p>PhaseV is a Boston-based technology company transforming clinical development with an enterprise-ready AI/ML platform that accelerates decisions, de-risks trials, and drives portfolio efficiency.</p>
        <button class="cta-button" onclick="window.location.href='#solutions'">Explore Our Solutions</button>
    </section>

    <!-- Google Cloud Integration -->
    <section class="integration" id="integration">
        <h2 class="section-title">Powered by Google Cloud</h2>
        <div class="cloud-services">
            <div class="service-card">
                <div class="service-icon"><i class="fas fa-brain"></i></div>
                <h3>Vertex AI</h3>
                <p>ML models for trial simulation and patient enrollment prediction</p>
            </div>
            <div class="service-card">
                <div class="service-icon"><i class="fas fa-database"></i></div>
                <h3>BigQuery</h3>
                <p>Scalable analytics on trial performance and real-world evidence</p>
            </div>
            <div class="service-card">
                <div class="service-icon"><i class="fas fa-chart-line"></i></div>
                <h3>Looker</h3>
                <p>Real-time dashboards for sponsors and CROs</p>
            </div>
            <div class="service-card">
                <div class="service-icon"><i class="fas fa-shield-alt"></i></div>
                <h3>Cloud Security</h3>
                <p>HIPAA/GxP compliance with Cloud IAM & Security Command Center</p>
            </div>
        </div>
        <p style="text-align: center; max-width: 800px; margin: 0 auto; font-size: 1.1rem; line-height: 1.6;">
            Our platform leverages Google Cloud's scalable infrastructure, AI/ML tools, and security capabilities to deliver measurable ROI, accelerate trials by 40%, reduce costs by 50%, and boost success rates by 30%+.
        </p>
    </section>

    <!-- Features/Solutions -->
    <section class="features" id="solutions">
        <h2 class="section-title">AI/ML Clinical Development Solutions</h2>
        <div class="feature-grid">
            <div class="feature-item">
                <div class="feature-icon"><i class="fas fa-flask"></i></div>
                <h3>Trial Optimizer</h3>
                <p>Designs smarter studies, reducing costs by up to 50%, lowering enrollment needs by 40%, shortening timelines by 40%, and boosting probability of success by 30%+.</p>
            </div>
            <div class="feature-item">
                <div class="feature-icon"><i class="fas fa-clinic-medical"></i></div>
                <h3>ClinOps Optimizer</h3>
                <p>Enhances site selection by integrating patient-level insights with real-time dashboards to track performance and optimize clinical operations.</p>
            </div>
            <div class="feature-item">
                <div class="feature-icon"><i class="fas fa-project-diagram"></i></div>
                <h3>Lifecycle Management</h3>
                <p>Combines causal evidence, development complexity, and market value to inform portfolio decisions and optimize resource allocation.</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="footer-logo">Phase<span style="color: #4285F4;">V</span></div>
        <div class="contact-info">
            <div class="contact-item">
                <i class="fas fa-map-marker-alt"></i>
                <span>Boston, Massachusetts, USA</span>
            </div>
            <div class="contact-item">
                <i class="fas fa-globe"></i>
                <a href="https://phasevtrials.info" style="color: #fff;">https://phasevtrials.info</a>
            </div>
            <div class="contact-item">
                <i class="fas fa-envelope"></i>
                <a href="mailto:raviv@phasevtrials.info" style="color: #fff;">raviv@phasevtrials.info</a>
            </div>
        </div>
        <p style="margin-top: 30px; color: #aaa; max-width: 800px; margin-left: auto; margin-right: auto;">
            PhaseV offers AI-driven solutions that enhance clinical development for biopharma sponsors and contract research organizations (CROs). Our innovative approach transforms traditional methods in clinical research, contributing to more efficient and effective drug development.
        </p>
        <p style="margin-top: 30px; color: #888;">
            © 2023 PhaseV. All rights reserved. | Built on Google Cloud
        </p>
    </footer>

    <script>
        // Create dynamic particles
        function createParticles() {
            const particlesContainer = document.getElementById('particles');
            const particleCount = 50;
            
            for (let i = 0; i < particleCount; i++) {
                const particle = document.createElement('div');
                particle.classList.add('particle');
                
                // Random size
                const size = Math.random() * 20 + 5;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                
                // Random position
                particle.style.left = `${Math.random() * 100}%`;
                particle.style.top = `${Math.random() * 100}%`;
                
                // Random color (Google Cloud colors)
                const colors = [
                    'rgba(66, 133, 244, 0.4)',   // Blue
                    'rgba(52, 168, 83, 0.4)',    // Green
                    'rgba(251, 188, 5, 0.4)',    // Yellow
                    'rgba(234, 67, 53, 0.4)'     // Red
                ];
                particle.style.background = colors[Math.floor(Math.random() * colors.length)];
                
                // Random animation
                const duration = Math.random() * 20 + 10;
                const delay = Math.random() * 5;
                particle.style.animationDuration = `${duration}s`;
                particle.style.animationDelay = `${delay}s`;
                
                particlesContainer.appendChild(particle);
            }
        }
        
        // Smooth scrolling for navigation
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetSection = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetSection.offsetTop - 80,
                    behavior: 'smooth'
                });
            });
        });
        
        // Initialize when page loads
        window.addEventListener('DOMContentLoaded', () => {
            createParticles();
        });
    </script>
</body>
</html>
