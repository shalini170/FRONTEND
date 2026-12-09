# FRONTEND

# Personal Portfolio Website

## About the Project
A responsive personal portfolio website developed using HTML5,
CSS3 and JavaScript to showcase my technical skills,
educational background and projects.

## Technologies Used
- HTML5
- CSS3
- JavaScript

## Features
- Responsive navigation bar
- Home section
- About Me section
- Technical Skills section
- Projects showcase
- Education details
- Contact section
- Mobile-friendly layout

## Project Structure
- index.html
- style.css
- script.js
## INDEX.HTML
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal portfolio of Shalini Venkatesulu, Information Technology student and aspiring software developer.">

    <title>Shalini | Developer Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation -->
    <header>
        <nav class="navbar">
            <h2 class="logo">Shalini<span>.</span></h2>

            <button class="menu-toggle" id="menuToggle"
                    aria-label="Toggle navigation"
                    aria-expanded="false">
                ☰
            </button>

            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Home Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <p class="intro">HELLO, I'M</p>

            <h1>Shalini Venkatesulu</h1>

            <h2>Aspiring Software Developer</h2>

            <p>
                Passionate about programming, problem-solving,
                web development and Generative AI.
                I enjoy building useful applications and learning
                new technologies.
            </p>

            <a href="#projects" class="btn">Explore My Projects</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section">
        <h2 class="section-title">About Me</h2>

        <div class="about-content">
            <p>
                I am a Bachelor of Technology student in Information
                Technology at Saveetha Engineering College.
                I am interested in software development and
                Generative AI.
            </p>

            <p>
                I have knowledge of Python, Java, SQL and frontend
                technologies. I enjoy developing projects that
                help me improve my technical and problem-solving skills.
            </p>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="section skills-section">
        <h2 class="section-title">My Skills</h2>

        <div class="skills-container">
            <div class="skill-card">Python</div>
            <div class="skill-card">Java</div>
            <div class="skill-card">SQL</div>
            <div class="skill-card">HTML5</div>
            <div class="skill-card">CSS3</div>
            <div class="skill-card">JavaScript</div>
            <div class="skill-card">GenAI</div>
            <div class="skill-card">OOP</div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="section">
        <h2 class="section-title">My Projects</h2>

        <div class="projects-container">

            <div class="project-card">
                <h3>Gesture Control System</h3>

                <p>
                    Developed a touchless computer interaction
                    system using Python, OpenCV and MediaPipe
                    to recognize hand gestures.
                </p>

                <span>Python | OpenCV | MediaPipe</span>
            </div>

            <div class="project-card">
                <h3>AI Legal Agreement Analyzer</h3>

                <p>
                    Developing a GenAI-based application to
                    analyze legal agreements and identify
                    important clauses and potential risks.
                </p>

                <span>Python | GenAI | RAG</span>
            </div>

            <div class="project-card">
                <h3>E-Commerce Sales Analysis</h3>

                <p>
                    Analyzed e-commerce data using SQL to
                    identify sales trends, customer behaviour
                    and product performance.
                </p>

                <span>MySQL | SQL | Data Analysis</span>
            </div>

            <div class="project-card">
                <h3>Library Management System</h3>

                <p>
                    Developed a console-based library system
                    using Java OOP concepts to manage books,
                    borrowing and returning operations.
                </p>

                <span>Java | OOP | ArrayList</span>
            </div>

        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="section skills-section">
        <h2 class="section-title">Education</h2>

        <div class="education-card">
            <h3>Bachelor of Technology - Information Technology</h3>
            <p>Saveetha Engineering College</p>
            <p>Chennai, Tamil Nadu</p>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section">
        <h2 class="section-title">Contact Me</h2>

        <div class="contact-content">
            <p>Interested in connecting or working together?</p>

            <a href="mailto:your-email@example.com" class="btn">
                Email Me
            </a>

            <a href="https://github.com/your-username"
               target="_blank" rel="noopener noreferrer"
               class="social-link">
                GitHub
            </a>

            <a href="https://www.linkedin.com/"
               target="_blank" rel="noopener noreferrer"
               class="social-link">
                LinkedIn
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 Shalini Venkatesulu. All Rights Reserved.</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
```

## STYLE.CSS
```

/* General Styling */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #0f172a;
    color: #f8fafc;
    line-height: 1.6;
}

/* Navigation */

header {
    background-color: #111c32;
    position: sticky;
    top: 0;
    z-index: 100;
}

.navbar {
    max-width: 1100px;
    margin: auto;
    padding: 18px 25px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 27px;
    color: #ffffff;
}

.logo span {
    color: #38bdf8;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 25px;
}

.nav-links a {
    color: #ffffff;
    text-decoration: none;
    transition: 0.3s;
}

.nav-links a:hover {
    color: #38bdf8;
}

.menu-toggle {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 26px;
    cursor: pointer;
}

/* Hero Section */

.hero {
    min-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 50px 20px;
}

.hero-content {
    max-width: 750px;
}

.intro {
    color: #38bdf8;
    letter-spacing: 4px;
    font-weight: bold;
}

.hero h1 {
    font-size: 48px;
    margin: 15px 0;
}

.hero h2 {
    color: #38bdf8;
    margin-bottom: 20px;
}

.hero p {
    color: #cbd5e1;
    margin-bottom: 30px;
}

/* Buttons */

.btn {
    display: inline-block;
    background-color: #0ea5e9;
    color: white;
    padding: 12px 25px;
    border-radius: 6px;
    text-decoration: none;
    margin: 8px;
    transition: 0.3s;
}

.btn:hover {
    background-color: #0284c7;
    transform: translateY(-3px);
}

/* Common Sections */

.section {
    padding: 75px 20px;
    text-align: center;
}

.section-title {
    font-size: 32px;
    color: #38bdf8;
    margin-bottom: 35px;
}

/* About */

.about-content {
    max-width: 750px;
    margin: auto;
    color: #cbd5e1;
}

.about-content p {
    margin-bottom: 15px;
}

/* Skills */

.skills-section {
    background-color: #17243b;
}

.skills-container {
    max-width: 850px;
    margin: auto;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 18px;
}

.skill-card {
    background-color: #243651;
    border: 1px solid #334b68;
    padding: 15px 30px;
    border-radius: 8px;
    transition: 0.3s;
}

.skill-card:hover {
    background-color: #0ea5e9;
    transform: translateY(-5px);
}

/* Projects */

.projects-container {
    max-width: 1000px;
    margin: auto;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
}

.project-card {
    background-color: #17243b;
    padding: 25px;
    border-radius: 10px;
    text-align: left;
    border: 1px solid #334b68;
    transition: 0.3s;
}

.project-card:hover {
    transform: translateY(-6px);
    border-color: #38bdf8;
}

.project-card h3 {
    color: #38bdf8;
    margin-bottom: 12px;
}

.project-card p {
    color: #cbd5e1;
    margin-bottom: 15px;
}

.project-card span {
    color: #7dd3fc;
    font-size: 14px;
}

/* Education */

.education-card {
    max-width: 650px;
    margin: auto;
    padding: 25px;
    background-color: #243651;
    border-radius: 10px;
}

.education-card h3 {
    color: #38bdf8;
    margin-bottom: 10px;
}

/* Contact */

.contact-content {
    color: #cbd5e1;
}

.social-link {
    color: #38bdf8;
    margin: 10px;
    text-decoration: none;
}

.social-link:hover {
    text-decoration: underline;
}

/* Footer */

footer {
    background-color: #111c32;
    padding: 20px;
    text-align: center;
    color: #94a3b8;
}

/* Responsive Design */

@media (max-width: 768px) {

    .menu-toggle {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 65px;
        left: 0;
        width: 100%;
        background-color: #111c32;
        flex-direction: column;
        text-align: center;
        padding: 20px;
    }

    .nav-links.active {
        display: flex;
    }

    .hero h1 {
        font-size: 34px;
    }

    .projects-container {
        grid-template-columns: 1fr;
    }
}
```
## SCRIPT.JS
```
// Select navigation elements

const menuToggle = document.getElementById("menuToggle");
const navLinks = document.getElementById("navLinks");

// Mobile navigation menu

menuToggle.addEventListener("click", function () {

    navLinks.classList.toggle("active");

    const isExpanded = navLinks.classList.contains("active");

    menuToggle.setAttribute("aria-expanded", isExpanded);

});

// Close menu after clicking a navigation link

const links = document.querySelectorAll(".nav-links a");

links.forEach(function(link) {

    link.addEventListener("click", function() {

        navLinks.classList.remove("active");

        menuToggle.setAttribute("aria-expanded", "false");

    });

});

// Welcome message in browser console

console.log("Welcome to Shalini's Portfolio!");
```
## How to Run
1. Download or clone this repository.
2. Open the project folder.
3. Open index.html in your browser.
4. Explore the portfolio website.

## Author
Shalini Venkatesulu
