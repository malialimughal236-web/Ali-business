<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>NEXORA DIGITAL | Creative Digital Agency</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

    <style>
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
        }

        html{
            scroll-behavior:smooth;
        }

        :root{
            --purple:#9b5cff;
            --blue:#4169ff;
            --cyan:#29e6e6;
            --white:#ffffff;
            --muted:#a9b0c5;
        }

        body{
            font-family:'Inter',sans-serif;
            background:#070914;
            color:white;
            overflow-x:hidden;
        }

        body::before{
            content:"";
            position:fixed;
            inset:0;
            background:
                    radial-gradient(ellipse at 15% 20%,#6128b52b,transparent 35%),
                    radial-gradient(ellipse at 85% 55%,#145caa30,transparent 38%),
                    radial-gradient(ellipse at 50% 100%,#6424a51c,transparent 40%);
            pointer-events:none;
            z-index:-1;
        }

        a{
            text-decoration:none;
            color:inherit;
        }

        .container{
            width:85%;
            max-width:1250px;
            margin:auto;
        }

        /* NAVBAR */

        nav{
            position:sticky;
            top:0;
            z-index:100;
            background:rgba(7,9,20,.85);
            backdrop-filter:blur(20px);
            border-bottom:1px solid #ffffff12;
        }

        .nav-inner{
            height:85px;
            display:flex;
            align-items:center;
            justify-content:space-between;
        }

        .logo{
            font-size:27px;
            font-weight:900;
            letter-spacing:-1px;
        }

        .logo span{
            color:var(--purple);
        }

        .nav-links{
            display:flex;
            gap:32px;
        }

        .nav-links a{
            font-size:13px;
            color:#c4c9d8;
            transition:.3s;
        }

        .nav-links a:hover{
            color:var(--cyan);
        }

        .nav-btn{
            padding:12px 22px;
            border:1px solid #a36bff;
            border-radius:9px;
            font-size:13px;
            font-weight:700;
            transition:.3s;
        }

        .nav-btn:hover{
            background:var(--purple);
            box-shadow:0 0 25px #9b5cff66;
        }

        /* HERO */

        .hero{
            min-height:700px;
            display:flex;
            align-items:center;
            position:relative;
            overflow:hidden;
        }

        .hero-grid{
            display:grid;
            grid-template-columns:1.2fr .8fr;
            align-items:center;
            gap:40px;
        }

        .tag{
            display:inline-block;
            padding:10px 17px;
            border:1px solid #9b5cff55;
            border-radius:50px;
            color:#c49bff;
            font-size:11px;
            letter-spacing:2px;
            font-weight:700;
            background:#9b5cff12;
        }

        .hero h1{
            font-size:clamp(43px,6vw,78px);
            font-weight:900;
            line-height:1.08;
            letter-spacing:-3px;
            margin:25px 0;
        }

        .gradient-text{
            background:linear-gradient(90deg,#a36bff,#42d9ff);
            -webkit-background-clip:text;
            background-clip:text;
            color:transparent;
        }

        .hero p{
            font-size:16px;
            color:var(--muted);
            line-height:1.9;
            max-width:580px;
        }

        .hero-buttons{
            display:flex;
            flex-wrap:wrap;
            gap:15px;
            margin-top:35px;
        }

        .primary-btn{
            display:inline-flex;
            align-items:center;
            justify-content:center;
            gap:10px;
            padding:16px 26px;
            border-radius:9px;
            background:linear-gradient(100deg,#854cff,#4169ff);
            font-size:14px;
            font-weight:800;
            box-shadow:0 8px 30px #7546f044;
            transition:.3s;
        }

        .primary-btn:hover{
            transform:translateY(-4px);
            box-shadow:0 10px 35px #7546f077;
        }

        .secondary-btn{
            display:inline-flex;
            align-items:center;
            justify-content:center;
            padding:16px 25px;
            border:1px solid #ffffff30;
            border-radius:9px;
            font-size:14px;
            font-weight:700;
            transition:.3s;
        }

        .secondary-btn:hover{
            border-color:var(--cyan);
            color:var(--cyan);
        }

        /* HERO VISUAL */

        .visual{
            height:400px;
            display:flex;
            align-items:center;
            justify-content:center;
            position:relative;
        }

        .orbit{
            width:300px;
            height:300px;
            border-radius:50%;
            border:1px solid #a36bff55;
            display:flex;
            align-items:center;
            justify-content:center;
            position:relative;
            box-shadow:0 0 80px #7642ff22;
        }

        .orbit::before{
            content:"";
            position:absolute;
            width:220px;
            height:220px;
            border:1px solid #29e6e655;
            border-radius:50%;
        }

        .orbit::after{
            content:"";
            position:absolute;
            width:140px;
            height:140px;
            border-radius:50%;
            background:linear-gradient(135deg,#9b5cff,#29d9e6);
            filter:blur(2px);
            box-shadow:0 0 80px #8957ff88;
        }

        .orbit-logo{
            position:relative;
            z-index:2;
            font-size:38px;
            font-weight:900;
            color:white;
        }

        .float-card{
            position:absolute;
            z-index:3;
            padding:15px 20px;
            border-radius:12px;
            background:#151b30;
            border:1px solid #ffffff20;
            box-shadow:0 10px 40px #0008;
            font-size:12px;
            font-weight:700;
        }

        .float-one{
            top:45px;
            right:0;
        }

        .float-two{
            bottom:50px;
            left:0;
        }

        /* GENERAL SECTIONS */

        section{
            padding:105px 0;
        }

        .section-heading{
            text-align:center;
            margin-bottom:55px;
        }

        .section-heading h2{
            font-size:clamp(30px,4vw,46px);
            font-weight:900;
            margin:17px 0;
        }

        .section-heading p{
            color:var(--muted);
            font-size:14px;
            line-height:1.8;
        }

        /* CARDS */

        .cards{
            display:grid;
            grid-template-columns:repeat(3,1fr);
            gap:22px;
        }

        .card{
            padding:32px;
            border-radius:17px;
            background:linear-gradient(145deg,#151b31,#0c1020);
            border:1px solid #ffffff12;
            transition:.35s;
            position:relative;
            overflow:hidden;
        }

        .card:hover{
            transform:translateY(-8px);
            border-color:#9b5cff88;
            box-shadow:0 15px 45px #7546f022;
        }

        .card-icon{
            font-size:35px;
            margin-bottom:23px;
        }

        .card h3{
            font-size:19px;
            margin-bottom:13px;
        }

        .card p{
            font-size:13px;
            line-height:1.9;
            color:var(--muted);
        }

        /* ABOUT */

        .about-grid{
            display:grid;
            grid-template-columns:1fr 1fr;
            gap:65px;
            align-items:center;
        }

        .about-content h2{
            font-size:43px;
            line-height:1.2;
            margin:20px 0;
        }

        .about-content p{
            color:var(--muted);
            font-size:14px;
            line-height:2;
        }

        .about-visual{
            min-height:350px;
            border-radius:20px;
            background:
                    linear-gradient(135deg,#40217b,#111d43 65%,#103e54);
            border:1px solid #ffffff20;
            display:flex;
            align-items:center;
            justify-content:center;
            text-align:center;
            padding:30px;
        }

        .about-visual h3{
            font-size:38px;
            font-weight:900;
        }

        .about-visual span{
            color:var(--cyan);
        }

        /* PROJECTS */

        .project-card{
            min-height:220px;
            display:flex;
            flex-direction:column;
            justify-content:space-between;
        }

        .project-number{
            font-size:35px;
            font-weight:900;
            color:#a36bff;
        }

        /* PRICING */

        .price{
            font-size:34px;
            font-weight:900;
            margin:18px 0;
            color:var(--cyan);
        }

        .card ul{
            list-style:none;
            margin-top:20px;
        }

        .card li{
            color:var(--muted);
            font-size:13px;
            margin:12px 0;
        }

        .card li::before{
            content:"✓";
            color:var(--cyan);
            margin-right:10px;
        }

        /* TIKTOK */

        .tiktok-section{
            background:linear-gradient(120deg,#10182c,#16102d,#10182c);
            border-top:1px solid #ffffff12;
            border-bottom:1px solid #ffffff12;
        }

        .tiktok-box{
            max-width:850px;
            margin:auto;
            text-align:center;
            padding:55px 25px;
            border-radius:22px;
            border:1px solid #ffffff20;
            background:#ffffff06;
        }

        .tiktok-icon{
            font-size:55px;
            margin-bottom:20px;
        }

        .tiktok-box h2{
            font-size:36px;
            margin-bottom:15px;
        }

        .tiktok-box p{
            color:var(--muted);
            font-size:14px;
            margin-bottom:30px;
        }

        .tiktok-btn{
            display:inline-flex;
            align-items:center;
            gap:12px;
            padding:17px 30px;
            border-radius:10px;
            background:linear-gradient(100deg,#111,#26213b);
            border:1px solid #ff4f93;
            box-shadow:0 0 25px #ff4f9322;
            font-weight:800;
            transition:.3s;
        }

        .tiktok-btn:hover{
            transform:translateY(-5px);
            box-shadow:0 0 35px #ff4f9355;
        }

        /* CONTACT */

        .contact{
            text-align:center;
        }

        .contact p{
            color:var(--muted);
            margin:20px 0 30px;
            line-height:1.8;
        }

        /* FOOTER */

        footer{
            border-top:1px solid #ffffff15;
            padding:35px 0;
            text-align:center;
            color:var(--muted);
            font-size:12px;
        }

        footer .logo{
            color:white;
            margin-bottom:12px;
        }

        /* RESPONSIVE */

        @media(max-width:850px){

            .container{
                width:90%;
            }

            .nav-links{
                display:none;
            }

            .hero-grid{
                grid-template-columns:1fr;
            }

            .hero{
                padding:75px 0;
            }

            .visual{
                height:340px;
            }

            .cards{
                grid-template-columns:1fr 1fr;
            }

            .about-grid{
                grid-template-columns:1fr;
            }

        }

        @media(max-width:550px){

            .cards{
                grid-template-columns:1fr;
            }

            .hero h1{
                letter-spacing:-2px;
            }

            .hero{
                min-height:auto;
            }

            .visual{
                height:300px;
            }

            .orbit{
                width:230px;
                height:230px;
            }

            .orbit::before{
                width:170px;
                height:170px;
            }

            .orbit::after{
                width:110px;
                height:110px;
            }

            .float-one{
                right:-5px;
            }

            .float-two{
                left:-5px;
            }

            .about-content h2{
                font-size:34px;
            }

            .tiktok-box h2{
                font-size:27px;
            }

        }
    </style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
    <div class="container nav-inner">

        <a href="#home" class="logo">
            NEXORA<span>.</span>
        </a>

        <div class="nav-links">
            <a href="#home">Home</a>
            <a href="#services">Services</a>
            <a href="#about">About</a>
            <a href="#projects">Projects</a>
            <a href="#pricing">Pricing</a>
        </div>

        <a href="https://www.tiktok.com/@alheer11?_r=1&_t=ZS-9CDZ8dlxgzE"
           target="_blank" rel="noopener noreferrer" class="nav-btn">
            Follow Us ↗
        </a>

    </div>
</nav>

<!-- HERO -->

<header class="hero" id="home">
    <div class="container hero-grid">

        <div>

            <span class="tag">CREATIVE DIGITAL AGENCY</span>

            <h1>
                Transforming Ideas Into
                <span class="gradient-text">Digital Reality.</span>
            </h1>

            <p>
                We create stunning websites, innovative digital experiences,
                and powerful online solutions that help businesses stand out
                in the modern world.
            </p>

            <div class="hero-buttons">

                <a href="#services" class="primary-btn">
                    Explore Our Services →
                </a>

                <a href="https://www.tiktok.com/@alheer11?_r=1&_t=ZS-9CDZ8dlxgzE"
                   target="_blank" rel="noopener noreferrer" class="secondary-btn">
                    TikTok Profile ↗
                </a>

            </div>
        </div>

        <div class="visual">
            <div class="orbit">
                <div class="orbit-logo">N.</div>
            </div>

            <div class="float-card float-one">
                ✦ Creative Innovation
            </div>

            <div class="float-card float-two">
                ⚡ Digital Excellence
            </div>
        </div>

    </div>
</header>

<!-- SERVICES -->

<section id="services">
    <div class="container">

        <div class="section-heading">
            <span class="tag">WHAT WE DO</span>
            <h2>Our <span class="gradient-text">Services</span></h2>
            <p>Creative solutions designed to move your business forward.</p>
        </div>

        <div class="cards">

            <div class="card">
                <div class="card-icon">💻</div>
                <h3>Web Development</h3>
                <p>
                    Modern, responsive and professional websites
                    built to deliver exceptional digital experiences.
                </p>
            </div>

            <div class="card">
                <div class="card-icon">🎨</div>
                <h3>UI / UX Design</h3>
                <p>
                    Beautiful interfaces and thoughtful user experiences
                    that make every interaction memorable.
                </p>
            </div>

            <div class="card">
                <div class="card-icon">📈</div>
                <h3>Digital Marketing</h3>
                <p>
                    Creative online marketing strategies that help brands
                    connect with their audience.
                </p>
            </div>

            <div class="card">
                <div class="card-icon">🚀</div>
                <h3>Brand Identity</h3>
                <p>
                    Build a recognizable brand with modern visuals,
                    creative concepts and consistent design.
                </p>
            </div>

            <div class="card">
                <div class="card-icon">📱</div>
                <h3>Social Media Design</h3>
                <p>
                    Engaging social media graphics and content
                    that make your brand stand out.
                </p>
            </div>

            <div class="card">
                <div class="card-icon">⚙️</div>
                <h3>Business Solutions</h3>
                <p>
                    Smart digital tools and creative solutions
                    to improve your business presence.
                </p>
            </div>

        </div>
    </div>
</section>

<!-- ABOUT -->

<section id="about">
    <div class="container about-grid">

        <div class="about-content">
            <span class="tag">ABOUT NEXORA</span>

            <h2>
                Creativity Meets
                <span class="gradient-text">Technology.</span>
            </h2>

            <p>
                NEXORA DIGITAL is a creative digital brand focused on
                building modern online experiences.

                Our vision is to combine innovative ideas, powerful design,
                and modern technology to help businesses establish a
                strong digital identity.

                We believe every great idea deserves an outstanding
                digital presence.
            </p>

            <a href="#contact" class="primary-btn" style="margin-top:30px">
                Let's Connect →
            </a>
        </div>

        <div class="about-visual">
            <div>
                <h3>NEXORA<span>.</span></h3>
                <p style="margin-top:15px;color:#d4d7e7">
                    DESIGN. CREATE. INNOVATE.
                </p>
            </div>
        </div>

    </div>
</section>

<!-- PROJECTS -->

<section id="projects">
    <div class="container">

        <div class="section-heading">
            <span class="tag">OUR CREATIVE WORK</span>
            <h2>Featured <span class="gradient-text">Projects</span></h2>
            <p>Explore the types of digital experiences we create.</p>
        </div>

        <div class="cards">

            <div class="card project-card">
                <div class="project-number">01</div>
                <div>
                    <h3>E-Commerce Website</h3>
                    <p>Modern shopping experiences for online brands.</p>
                </div>
            </div>

            <div class="card project-card">
                <div class="project-number">02</div>
                <div>
                    <h3>Corporate Website</h3>
                    <p>Professional websites for modern businesses.</p>
                </div>
            </div>

            <div class="card project-card">
                <div class="project-number">03</div>
                <div>
                    <h3>Creative Landing Page</h3>
                    <p>Beautiful landing pages for products and services.</p>
                </div>
            </div>

        </div>
    </div>
</section>

<!-- PRICING -->

<section id="pricing">
    <div class="container">

        <div class="section-heading">
            <span class="tag">OUR PACKAGES</span>
            <h2>Simple <span class="gradient-text">Pricing</span></h2>
            <p>Flexible packages for different business requirements.</p>
        </div>

        <div class="cards">

            <div class="card">
                <h3>Starter</h3>
                <div class="price">$99</div>
                <p>Perfect for individuals and small businesses.</p>
                <ul>
                    <li>Basic Website Design</li>
                    <li>Responsive Layout</li>
                    <li>Contact Section</li>
                    <li>Basic Customization</li>
                </ul>
            </div>

            <div class="card" style="border-color:#8957ff">
                <h3>Professional</h3>
                <div class="price">$249</div>
                <p>For growing businesses that need more.</p>
                <ul>
                    <li>Premium Website Design</li>
                    <li>Advanced Layout</li>
                    <li>Animations</li>
                    <li>SEO-Friendly Structure</li>
                </ul>
            </div>

            <div class="card">
                <h3>Business</h3>
                <div class="price">$499</div>
                <p>For brands seeking a complete digital presence.</p>
                <ul>
                    <li>Custom Website Design</li>
                    <li>Advanced Features</li>
                    <li>Brand Customization</li>
                    <li>Priority Support</li>
                </ul>
            </div>

        </div>
    </div>
</section>

<!-- TIKTOK -->

<section class="tiktok-section">
    <div class="container">

        <div class="tiktok-box">

            <div class="tiktok-icon">♪</div>

            <span class="tag">FOLLOW OUR JOURNEY</span>

            <h2>
                Let's Connect on
                <span class="gradient-text">TikTok.</span>
            </h2>

            <p>
                Follow our profile for creative content,
                digital inspiration and updates.
            </p>

            <a href="https://www.tiktok.com/@alheer11?_r=1&_t=ZS-9CDZ8dlxgzE"
               target="_blank"
               rel="noopener noreferrer"
               class="tiktok-btn">

                ♪ Follow @alheer11 ↗

            </a>

        </div>
    </div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
    <div class="container">

        <span class="tag">GET IN TOUCH</span>

        <h2 style="font-size:40px;margin-top:20px">
            Have a Creative <span class="gradient-text">Idea?</span>
        </h2>

        <p>
            Let's turn your vision into something extraordinary.
            Connect with us through our social profile.
        </p>

        <a href="https://www.tiktok.com/@alheer11?_r=1&_t=ZS-9CDZ8dlxgzE"
           target="_blank" rel="noopener noreferrer"
           class="primary-btn">
            Connect With Us ↗
        </a>

    </div>
</section>

<!-- FOOTER -->

<footer>
    <div class="container">

        <div class="logo">NEXORA<span style="color:#9b5cff">.</span></div>

        <p>Building Better Digital Experiences.</p>

        <p style="margin-top:15px">
            © 2026 NEXORA DIGITAL. All Rights Reserved.
        </p>

        <p style="margin-top:12px">
            <a href="https://www.tiktok.com/@alheer11?_r=1&_t=ZS-9CDZ8dlxgzE"
               target="_blank" rel="noopener noreferrer"
               style="color:#29e6e6">
                TikTok: @alheer11
            </a>
        </p>

    </div>
</footer>

</body>
</html>
