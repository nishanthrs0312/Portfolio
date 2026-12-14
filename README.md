# Ex01 Portfolio
## Date:01/11/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Nishanth R. S. | Computer Science Engineering Student, AI/ML Enthusiast and Software Developer.">
    <title>Nishanth R. S. | Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        :root {
            --primary: #7055e8;
            --secondary: #00bcd4;
            --accent: #ffbd59;
            --background: #f8f8ff;
            --surface: #fff;
            --text: #25243a;
            --muted: #73738a;
            --border: #e9e7f5;
            --shadow: 0 12px 35px rgba(61,47,120,.09);
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: var(--background);
            color: var(--text);
            line-height: 1.7;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        img {
            max-width: 100%;
            display: block;
        }

        .container {
            width: min(1120px, 90%);
            margin: auto;
        }

        header {
            position: sticky;
            top: 0;
            z-index: 1000;
            background: rgba(255,255,255,.94);
            backdrop-filter: blur(14px);
            border-bottom: 1px solid var(--border);
        }

        nav {
            min-height: 76px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 25px;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--primary);
        }

        .logo span {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 25px;
            list-style: none;
        }

        .nav-links a {
            font-size: .92rem;
            font-weight: 600;
            transition: color .3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .menu-button {
            display: none;
            border: none;
            background: var(--primary);
            color: white;
            padding: 10px 13px;
            border-radius: 10px;
            font-size: 1.2rem;
            cursor: pointer;
        }

        /* HERO */

        .hero {
            min-height: 88vh;
            display: grid;
            grid-template-columns: 1.2fr .8fr;
            align-items: center;
            gap: 60px;
            padding: 75px 0;
        }

        .eyebrow {
            display: inline-block;
            background: #eeeaff;
            color: var(--primary);
            padding: 8px 15px;
            border-radius: 30px;
            font-size: .85rem;
            font-weight: 700;
            margin-bottom: 22px;
        }

        .hero h1 {
            font-size: clamp(2.8rem,6vw,5rem);
            line-height: 1.12;
            letter-spacing: -2px;
            margin-bottom: 20px;
        }

        .hero h1 span {
            color: var(--primary);
        }

        .hero p {
            max-width: 580px;
            color: var(--muted);
            font-size: 1.08rem;
            margin-bottom: 28px;
        }

        .button-group {
            display: flex;
            flex-wrap: wrap;
            gap: 14px;
        }

        .button {
            display: inline-block;
            padding: 13px 22px;
            border-radius: 12px;
            font-weight: 700;
            transition: .3s;
            border: 2px solid transparent;
            cursor: pointer;
        }

        .button-primary {
            background: var(--primary);
            color: white;
        }

        .button-primary:hover {
            background: #5940c7;
            transform: translateY(-3px);
        }

        .button-outline {
            border-color: var(--border);
            background: white;
        }

        .button-outline:hover {
            border-color: var(--primary);
            color: var(--primary);
            transform: translateY(-3px);
        }

        .hero-image {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .image-background {
            width: min(360px,100%);
            aspect-ratio: 1;
            border-radius: 45% 55% 55% 45% / 45% 45% 55% 55%;
            background: linear-gradient(135deg,#d9d0ff,#d6f4ff,#ffe9bd);
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 15px;
            box-shadow: var(--shadow);
        }

        .image-background img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: inherit;
            border: 5px solid white;
        }

        .image-placeholder {
            width: 100%;
            height: 100%;
            border-radius: inherit;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            background: linear-gradient(135deg,#7357ff,#00bcd4);
            color: white;
            text-align: center;
            padding: 20px;
        }

        .image-placeholder span {
            font-size: 5rem;
        }

        .image-placeholder p {
            color: white;
            font-weight: 700;
            margin: 0;
        }

        .floating-card {
            position: absolute;
            background: white;
            padding: 13px 18px;
            border-radius: 15px;
            box-shadow: var(--shadow);
            font-weight: 700;
            font-size: .9rem;
        }

        .floating-one {
            top: 12%;
            left: -8%;
        }

        .floating-two {
            bottom: 12%;
            right: -7%;
        }

        /* GENERAL SECTIONS */

        section {
            padding: 85px 0;
            scroll-margin-top: 75px;
        }

        .section-heading {
            text-align: center;
            margin-bottom: 45px;
        }

        .section-heading span {
            color: var(--primary);
            font-size: .85rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .section-heading h2 {
            font-size: clamp(2rem,4vw,3rem);
            margin: 8px 0;
        }

        .section-heading p {
            color: var(--muted);
            max-width: 620px;
            margin: auto;
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 35px;
        }

        .about-card,
        .info-card,
        .skill-card,
        .project-card,
        .education-card,
        .goal-card,
        .contact-card,
        .achievement {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 22px;
            padding: 30px;
            box-shadow: var(--shadow);
        }

        .about-card h3,
        .info-card h3 {
            font-size: 1.35rem;
            margin-bottom: 15px;
        }

        .about-card p,
        .info-card p {
            color: var(--muted);
            margin-bottom: 15px;
        }

        .info-list {
            list-style: none;
        }

        .info-list li {
            display: flex;
            justify-content: space-between;
            gap: 20px;
            padding: 12px 0;
            border-bottom: 1px solid var(--border);
        }

        .info-list li:last-child {
            border-bottom: none;
        }

        .info-list span {
            color: var(--muted);
            text-align: right;
        }

        /* SKILLS */

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(3,1fr);
            gap: 22px;
        }

        .skill-card {
            transition: transform .3s,border-color .3s;
        }

        .skill-card:hover,
        .project-card:hover,
        .education-card:hover {
            transform: translateY(-6px);
            border-color: #c9beff;
        }

        .skill-icon {
            width: 55px;
            height: 55px;
            display: grid;
            place-items: center;
            border-radius: 16px;
            background: #eeeaff;
            font-size: 1.7rem;
            margin-bottom: 18px;
        }

        .skill-card h3 {
            margin-bottom: 10px;
        }

        .skill-card p {
            color: var(--muted);
            font-size: .95rem;
        }

        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 16px;
        }

        .tag {
            padding: 6px 11px;
            border-radius: 20px;
            background: #f1efff;
            color: #5944c7;
            font-size: .78rem;
            font-weight: 700;
        }

        /* EDUCATION */

        .education-list {
            display: grid;
            gap: 20px;
            max-width: 850px;
            margin: auto;
        }

        .education-card {
            display: flex;
            gap: 22px;
            align-items: flex-start;
            transition: .3s;
        }

        .education-icon {
            min-width: 55px;
            height: 55px;
            display: grid;
            place-items: center;
            background: #eeeaff;
            border-radius: 16px;
            font-size: 1.6rem;
        }

        .education-card h3 {
            margin-bottom: 5px;
        }

        .education-card h4 {
            color: var(--primary);
            font-size: .95rem;
            margin-bottom: 7px;
        }

        .education-card p {
            color: var(--muted);
        }

        .education-date {
            display: inline-block;
            color: var(--muted);
            font-size: .82rem;
            margin-top: 8px;
        }

        /* PROJECTS */

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(2,1fr);
            gap: 25px;
        }

        .project-card {
            overflow: hidden;
            transition: .3s;
        }

        .project-visual {
            min-height: 190px;
            border-radius: 16px;
            display: grid;
            place-items: center;
            font-size: 4rem;
            margin-bottom: 22px;
            background: linear-gradient(135deg,#e7e1ff,#dce8ff);
        }

        .project-card:nth-child(2) .project-visual {
            background: linear-gradient(135deg,#d9f7ed,#dce8ff);
        }

        .project-card:nth-child(3) .project-visual {
            background: linear-gradient(135deg,#fff0d8,#ffe0e6);
        }

        .project-card:nth-child(4) .project-visual {
            background: linear-gradient(135deg,#dce8ff,#e7e1ff);
        }

        .project-card:nth-child(5) .project-visual {
            background: linear-gradient(135deg,#d9f7ed,#eeeaff);
        }

        .project-card h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        .project-card p {
            color: var(--muted);
            margin-bottom: 18px;
        }

        /* ACHIEVEMENTS */

        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(3,1fr);
            gap: 22px;
        }

        .achievement {
            text-align: center;
            padding: 25px;
        }

        .achievement span {
            font-size: 2.3rem;
        }

        .achievement h3 {
            margin: 12px 0 8px;
        }

        .achievement p {
            color: var(--muted);
            font-size: .93rem;
        }

        /* GOALS */

        .goals-grid {
            display: grid;
            grid-template-columns: repeat(2,1fr);
            gap: 24px;
        }

        .goal-card h3 {
            margin-bottom: 12px;
        }

        .goal-card p {
            color: var(--muted);
        }

        .goal-card:first-child {
            border-top: 5px solid var(--primary);
        }

        .goal-card:last-child {
            border-top: 5px solid var(--secondary);
        }

        /* CONTACT */

        .contact-wrapper {
            display: grid;
            grid-template-columns: .9fr 1.1fr;
            gap: 30px;
        }

        .contact-card h3 {
            font-size: 1.4rem;
            margin-bottom: 15px;
        }

        .contact-card p {
            color: var(--muted);
            margin-bottom: 18px;
        }

        .contact-detail {
            padding: 14px 0;
            border-bottom: 1px solid var(--border);
            overflow-wrap: anywhere;
        }

        .contact-detail strong {
            display: block;
            margin-bottom: 3px;
        }

        .contact-detail a {
            color: var(--primary);
        }

        .contact-form {
            display: grid;
            gap: 15px;
        }

        .contact-form label {
            font-weight: 700;
            font-size: .9rem;
        }

        .contact-form input,
        .contact-form textarea {
            width: 100%;
            padding: 13px 15px;
            margin-top: 6px;
            border: 1px solid var(--border);
            border-radius: 11px;
            font: inherit;
            outline: none;
            background: #fcfbff;
        }

        .contact-form input:focus,
        .contact-form textarea:focus {
            border-color: var(--primary);
        }

        .contact-form textarea {
            min-height: 125px;
            resize: vertical;
        }

        footer {
            padding: 28px 0;
            background: #24213b;
            color: white;
            text-align: center;
        }

        footer p {
            color: #d1cde4;
            font-size: .9rem;
        }

        footer a {
            color: #c6baff;
        }

        /* RESPONSIVE */

        @media(max-width:850px) {
            .nav-links {
                gap: 14px;
            }

            .hero {
                gap: 35px;
            }

            .skills-grid,
            .achievements-grid {
                grid-template-columns: repeat(2,1fr);
            }

            .floating-one {
                left: 0;
            }

            .floating-two {
                right: 0;
            }
        }

        @media(max-width:650px) {
            .menu-button {
                display: block;
            }

            .nav-links {
                display: none;
                position: absolute;
                top: 76px;
                left: 0;
                width: 100%;
                background: white;
                padding: 20px 5%;
                flex-direction: column;
                align-items: flex-start;
                border-bottom: 1px solid var(--border);
            }

            .nav-links.active {
                display: flex;
            }

            .hero {
                grid-template-columns: 1fr;
                text-align: center;
                padding: 60px 0;
            }

            .hero p {
                margin-left: auto;
                margin-right: auto;
            }

            .button-group {
                justify-content: center;
            }

            .hero-image {
                grid-row: 1;
                margin-bottom: 15px;
            }

            .image-background {
                width: 270px;
            }

            .floating-one {
                left: 2%;
            }

            .floating-two {
                right: 2%;
            }

            .about-grid,
            .skills-grid,
            .projects-grid,
            .achievements-grid,
            .goals-grid,
            .contact-wrapper {
                grid-template-columns: 1fr;
            }

            section {
                padding: 65px 0;
            }

            .about-card,
            .info-card,
            .skill-card,
            .project-card,
            .education-card,
            .goal-card,
            .contact-card {
                padding: 23px;
            }

            .info-list li {
                flex-direction: column;
                gap: 3px;
            }

            .info-list span {
                text-align: left;
            }

            .education-card {
                gap: 15px;
            }

            .section-heading {
                margin-bottom: 30px;
            }
        }
    </style>
</head>

<body>

<header>
    <nav class="container" aria-label="Main navigation">
        <a href="#home" class="logo">Nishanth<span>.</span></a>

        <button class="menu-button" id="menuButton"
            aria-label="Toggle navigation" aria-expanded="false">
            ☰
        </button>

        <ul class="nav-links" id="navLinks">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#education">Education</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<main>

    <!-- HERO SECTION -->

    <section class="container hero" id="home">

        <div class="hero-content">

            <span class="eyebrow">WELCOME TO MY PORTFOLIO</span>

            <h1>Hi, I'm <span>Nishanth.</span></h1>

            <p>
                A Computer Science Engineering student at Saveetha
                Engineering College with a passion for technology,
                problem-solving, and innovation.

                I enjoy exploring Artificial Intelligence, Machine Learning,
                Data Analytics, and Software Development.

                I believe in learning by building, turning ideas into
                practical solutions, and continuously improving my
                technical skills. My goal is to become a skilled
                technology professional and create solutions that
                make a meaningful impact.
            </p>

            <div class="button-group">
                <a href="#projects" class="button button-primary">
                    Explore My Work →
                </a>

                <a href="#contact" class="button button-outline">
                    Contact Me
                </a>
            </div>

        </div>

        <div class="hero-image">

            <div class="image-background">

                <!-- Add your photograph as profile.jpg -->

                <img src="profile.jpg" alt="Portrait of Nishanth"
                    onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">

                <div class="image-placeholder" style="display:none;">
                    <span>👨‍💻</span>
                    <p>Add your photo as profile.jpg</p>
                </div>

            </div>

            <div class="floating-card floating-one">
                🤖 AI/ML Enthusiast
            </div>

            <div class="floating-card floating-two">
                💻 Developer
            </div>

        </div>

    </section>

    <!-- ABOUT SECTION -->

    <section id="about">

        <div class="container">

            <div class="section-heading">
                <span>About Me</span>
                <h2>Technology meets creativity.</h2>
                <p>
                    Building my future through computer science,
                    artificial intelligence, and continuous learning.
                </p>
            </div>

            <div class="about-grid">

                <article class="about-card">

                    <h3>My Story</h3>

                    <p>
                        I'm Nishanth R. S., a Computer Science Engineering
                        student passionate about technology, software
                        development, and solving real-world problems.
                    </p>

                    <p>
                        My interests include Artificial Intelligence,
                        Machine Learning, Data Analytics, and Internet
                        of Things. I enjoy experimenting with new
                        technologies and developing practical projects
                        that improve my understanding of computing.
                    </p>

                    <p>
                        I believe that consistency, curiosity, and
                        hands-on experience are essential for becoming
                        a successful engineer.
                    </p>

                </article>

                <aside class="info-card">

                    <h3>Personal Profile</h3>

                    <ul class="info-list">
                        <li>
                            <strong>Name</strong>
                            <span>Nishanth R. S.</span>
                        </li>

                        <li>
                            <strong>College</strong>
                            <span>Saveetha Engineering College</span>
                        </li>

                        <li>
                            <strong>Department</strong>
                            <span>Computer Science Engineering</span>
                        </li>

                        <li>
                            <strong>Interests</strong>
                            <span>AI/ML & Data Analytics</span>
                        </li>

                        <li>
                            <strong>Focus</strong>
                            <span>Software Development</span>
                        </li>

                        <li>
                            <strong>Career Goal</strong>
                            <span>Technology Professional</span>
                        </li>
                    </ul>

                </aside>

            </div>

        </div>

    </section>

    <!-- EDUCATION -->

    <section id="education">

        <div class="container">

            <div class="section-heading">
                <span>Education</span>
                <h2>My learning journey.</h2>
                <p>
                    Developing a strong foundation in computer science
                    and emerging technologies.
                </p>
            </div>

            <div class="education-list">

                <article class="education-card">

                    <div class="education-icon">🎓</div>

                    <div>
                        <h3>Bachelor of Engineering</h3>

                        <h4>
                            Computer Science and Engineering
                        </h4>

                        <p>
                            Saveetha Engineering College.
                            Currently developing knowledge in
                            programming, data structures,
                            software engineering, artificial
                            intelligence, and emerging technologies.
                        </p>

                        <span class="education-date">
                            Currently Pursuing
                        </span>
                    </div>

                </article>

                <article class="education-card">

                    <div class="education-icon">📚</div>

                    <div>
                        <h3>Independent Technical Learning</h3>

                        <h4>
                            AI, Machine Learning & Data Analytics
                        </h4>

                        <p>
                            Exploring Python, data analysis,
                            machine learning concepts, and
                            practical software development
                            through projects and self-learning.
                        </p>

                        <span class="education-date">
                            Ongoing
                        </span>
                    </div>

                </article>

            </div>

        </div>

    </section>

    <!-- SKILLS -->

    <section id="skills">

        <div class="container">

            <div class="section-heading">
                <span>Skills & Interests</span>
                <h2>What I work on.</h2>
                <p>
                    My developing technical skill set and
                    areas of interest.
                </p>
            </div>

            <div class="skills-grid">

                <article class="skill-card">

                    <div class="skill-icon">🐍</div>

                    <h3>Programming</h3>

                    <p>
                        Learning programming fundamentals and
                        developing logical problem-solving skills.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">Python</span>
                        <span class="tag">Java</span>
                        <span class="tag">C</span>
                        <span class="tag">JavaScript</span>
                    </div>

                </article>

                <article class="skill-card">

                    <div class="skill-icon">🤖</div>

                    <h3>AI & Machine Learning</h3>

                    <p>
                        Exploring intelligent systems,
                        machine learning algorithms,
                        and computer vision applications.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">Machine Learning</span>
                        <span class="tag">TensorFlow</span>
                        <span class="tag">OpenCV</span>
                        <span class="tag">AI</span>
                    </div>

                </article>

                <article class="skill-card">

                    <div class="skill-icon">📊</div>

                    <h3>Data Analytics</h3>

                    <p>
                        Working with datasets to extract
                        insights and create meaningful
                        visualizations.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">Pandas</span>
                        <span class="tag">NumPy</span>
                        <span class="tag">Matplotlib</span>
                        <span class="tag">Seaborn</span>
                    </div>

                </article>

                <article class="skill-card">

                    <div class="skill-icon">🌐</div>

                    <h3>Web Development</h3>

                    <p>
                        Building responsive web interfaces
                        and exploring modern frontend
                        development technologies.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">HTML</span>
                        <span class="tag">CSS</span>
                        <span class="tag">JavaScript</span>
                        <span class="tag">React</span>
                    </div>

                </article>

                <article class="skill-card">

                    <div class="skill-icon">🔌</div>

                    <h3>IoT & Embedded Systems</h3>

                    <p>
                        Exploring microcontrollers,
                        sensor integration, embedded
                        programming, and communication.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">STM32</span>
                        <span class="tag">UART</span>
                        <span class="tag">GPIO</span>
                        <span class="tag">IoT</span>
                    </div>

                </article>

                <article class="skill-card">

                    <div class="skill-icon">🛠️</div>

                    <h3>Tools & Technologies</h3>

                    <p>
                        Using development tools and
                        collaborative platforms to
                        build and manage projects.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">Git</span>
                        <span class="tag">GitHub</span>
                        <span class="tag">VS Code</span>
                        <span class="tag">Google Colab</span>
                    </div>

                </article>

            </div>

        </div>

    </section>

    <!-- PROJECTS -->

    <section id="projects">

        <div class="container">

            <div class="section-heading">
                <span>Projects & Development</span>
                <h2>Ideas into reality.</h2>
                <p>
                    Projects and practical experiences
                    that reflect my technical journey.
                </p>
            </div>

            <div class="projects-grid">

                <article class="project-card">

                    <div class="project-visual">🧠</div>

                    <h3>Emotion-Aware Adaptive Learning Companion</h3>

                    <p>
                        An AI-powered learning concept that uses
                        facial expression analysis to understand
                        learner emotions and support adaptive
                        learning experiences.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">Python</span>
                        <span class="tag">OpenCV</span>
                        <span class="tag">TensorFlow</span>
                        <span class="tag">DeepFace</span>
                    </div>

                </article>

                <article class="project-card">

                    <div class="project-visual">🛡️</div>

                    <h3>AgentWall</h3>

                    <p>
                        A mini project exploring runtime policy
                        enforcement for LLM tool-calling systems,
                        with the aim of controlling agent actions
                        through configurable security policies.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">LLM</span>
                        <span class="tag">Python</span>
                        <span class="tag">YAML</span>
                        <span class="tag">Security</span>
                    </div>

                </article>

                <article class="project-card">

                    <div class="project-visual">📈</div>

                    <h3>Expense Tracker & Data Analysis</h3>

                    <p>
                        A data analysis project focused on
                        organizing expense information,
                        identifying spending patterns,
                        and presenting insights through
                        visualizations.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">Python</span>
                        <span class="tag">Pandas</span>
                        <span class="tag">Matplotlib</span>
                        <span class="tag">Seaborn</span>
                    </div>

                </article>

                <article class="project-card">

                    <div class="project-visual">🎙️</div>

                    <h3>VoiceForAll</h3>

                    <p>
                        A Tech for Good project developed
                        as part of the IBM Z Datathon,
                        focusing on backend and database
                        development for an accessibility-oriented
                        solution.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">IBM Z Datathon</span>
                        <span class="tag">Backend</span>
                        <span class="tag">Database</span>
                        <span class="tag">Tech for Good</span>
                    </div>

                </article>

                <article class="project-card">

                    <div class="project-visual">🔬</div>

                    <h3>STM32 Interrupt & IoT Experiments</h3>

                    <p>
                        Embedded systems experiments involving
                        GPIO external interrupts, sensor inputs,
                        UART communication, and serial monitor
                        visualization using STM32.
                    </p>

                    <div class="skill-tags">
                        <span class="tag">STM32</span>
                        <span class="tag">C</span>
                        <span class="tag">UART</span>
                        <span class="tag">IoT</span>
                    </div>

                </article>

            </div>

        </div>

    </section>

    <!-- EXPERIENCE -->

    <section id="experience">

        <div class="container">

            <div class="section-heading">
                <span>Experience</span>
                <h2>Learning beyond academics.</h2>
                <p>
                    Practical exposure and professional development.
                </p>
            </div>

            <div class="education-list">

                <article class="education-card">

                    <div class="education-icon">💼</div>

                    <div>
                        <h3>Technical Internship</h3>

                        <h4>Arjun Vision Tech</h4>

                        <p>
                            Gained practical exposure to
                            technology and development workflows
                            during an internship, strengthening
                            my understanding of professional
                            project execution.
                        </p>

                        <span class="education-date">
                            02 July 2025 – 04 August 2025
                        </span>
                    </div>

                </article>

            </div>

        </div>

    </section>

    <!-- ACHIEVEMENTS -->

    <section id="achievements">

        <div class="container">

            <div class="section-heading">
                <span>Milestones</span>
                <h2>Progress through practice.</h2>
                <p>
                    Important experiences in my technical
                    and academic journey.
                </p>
            </div>

            <div class="achievements-grid">

                <article class="achievement">
                    <span>🏆</span>
                    <h3>AI ASCEND Finalist</h3>
                    <p>
                        Reached the finalist stage with
                        an AI-based adaptive learning
                        companion project.
                    </p>
                </article>

                <article class="achievement">
                    <span>💻</span>
                    <h3>Project Development</h3>
                    <p>
                        Exploring and developing projects
                        across AI, software development,
                        and embedded systems.
                    </p>
                </article>

                <article class="achievement">
                    <span>🌱</span>
                    <h3>Continuous Learning</h3>
                    <p>
                        Continuously improving technical
                        knowledge through practical
                        experimentation and learning.
                    </p>
                </article>

            </div>

        </div>

    </section>

    <!-- GOALS -->

    <section id="goals">

        <div class="container">

            <div class="section-heading">
                <span>Future Goals</span>
                <h2>Where I'm heading.</h2>
            </div>

            <div class="goals-grid">

                <article class="goal-card">

                    <h3>Become a Skilled Software Engineer</h3>

                    <p>
                        Strengthen programming fundamentals,
                        data structures, algorithms, and
                        software development skills to build
                        reliable and scalable applications.
                    </p>

                </article>

                <article class="goal-card">

                    <h3>Explore AI & Data Science</h3>

                    <p>
                        Develop deeper expertise in artificial
                        intelligence, machine learning,
                        data analytics, and intelligent
                        application development.
                    </p>

                </article>

            </div>

        </div>

    </section>

    <!-- CONTACT -->

    <section id="contact">

        <div class="container">

            <div class="section-heading">
                <span>Contact</span>
                <h2>Let's connect.</h2>
                <p>
                    Open to learning opportunities,
                    technical discussions, and
                    collaborative projects.
                </p>
            </div>

            <div class="contact-wrapper">

                <article class="contact-card">

                    <h3>Get in Touch</h3>

                    <p>
                        Interested in discussing technology,
                        projects, AI, or potential
                        collaborations? Feel free to connect.
                    </p>

                    <div class="contact-detail">
                        <strong>Email</strong>
                        <a href="mailto:YOUR_EMAIL@example.com">
                            YOUR_EMAIL@example.com
                        </a>
                    </div>

                    <div class="contact-detail">
                        <strong>GitHub</strong>
                        <a href="https://github.com/nishanthrs0312"
                           target="_blank"
                           rel="noopener noreferrer">
                            github.com/nishanthrs0312
                        </a>
                    </div>

                    <div class="contact-detail">
                        <strong>LinkedIn</strong>
                        <a href="https://www.linkedin.com/"
                           target="_blank"
                           rel="noopener noreferrer">
                            Add your LinkedIn profile
                        </a>
                    </div>

                </article>

                <article class="contact-card">

                    <h3>Send a Message</h3>

                    <form class="contact-form" id="contactForm">

                        <label>
                            Your Name
                            <input type="text" name="name"
                                placeholder="Enter your name" required>
                        </label>

                        <label>
                            Your Email
                            <input type="email" name="email"
                                placeholder="Enter your email" required>
                        </label>

                        <label>
                            Message
                            <textarea name="message"
                                placeholder="What would you like to discuss?"
                                required></textarea>
                        </label>

                        <button class="button button-primary"
                            type="submit">
                            Prepare Email →
                        </button>

                        <p style="font-size:.8rem;color:var(--muted)">
                            Replace YOUR_EMAIL@example.com in the
                            script with your actual email address.
                        </p>

                    </form>

                </article>

            </div>

        </div>

    </section>

</main>

<!-- FOOTER -->

<footer>
    <div class="container">
        <p>
            © <span id="year"></span>
            Nishanth R. S. Built with creativity and curiosity.
        </p>

        <p>
            <a href="#home">Back to top ↑</a>
        </p>
    </div>
</footer>

<!-- JAVASCRIPT -->

<script>

    // Mobile navigation

    const menuButton = document.getElementById('menuButton');
    const navLinks = document.getElementById('navLinks');

    menuButton.addEventListener('click', () => {

        const open = navLinks.classList.toggle('active');

        menuButton.setAttribute(
            'aria-expanded',
            String(open)
        );

    });

    navLinks.querySelectorAll('a').forEach(link => {

        link.addEventListener('click', () => {

            navLinks.classList.remove('active');

            menuButton.setAttribute(
                'aria-expanded',
                'false'
            );

        });

    });


    // Automatic copyright year

    document.getElementById('year').textContent =
        new Date().getFullYear();


    // Contact form

    document.getElementById('contactForm')
        .addEventListener('submit', event => {

            event.preventDefault();

            const data = new FormData(event.currentTarget);

            const recipient = 'YOUR_EMAIL@example.com';

            const subject = encodeURIComponent(
                'Portfolio enquiry from ' + data.get('name')
            );

            const body = encodeURIComponent(
                'Name: ' + data.get('name') +
                '\nEmail: ' + data.get('email') +
                '\n\nMessage:\n' + data.get('message')
            );

            window.location.href =
                'mailto:' + recipient +
                '?subject=' + subject +
                '&body=' + body;

        });

</script>

</body>
</html>
```

## OUTPUT
<img width="1917" height="1096" alt="image" src="https://github.com/user-attachments/assets/0fee432c-a96f-4340-8434-dc9241fcec41" />
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/476dcc85-7870-45ae-b5e1-0ef870e3480f" />
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/5323a08a-07b7-4f26-8893-d30951c859d9" />
<img width="1916" height="1093" alt="image" src="https://github.com/user-attachments/assets/5612fe0c-0744-4bc0-8b7b-e17e82159286" />

## RESULT

The program for creating Portfolio using HTML and CSS is executed successfully.



## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
