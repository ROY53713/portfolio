<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Akshay Jabare — Developer Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0d1b2a;
    --navy-mid: #162436;
    --blue: #1e6fa5;
    --blue-light: #2c87c5;
    --sky: #a8d5f0;
    --cream: #f5f0e8;
    --warm: #e8dfd0;
    --text: #1a1a2e;
    --muted: #6b7a8d;
    --white: #ffffff;
    --border: #d8d0c4;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(13,27,42,0.97);
    backdrop-filter: blur(12px);
    padding: 0 5%;
    display: flex; align-items: center; justify-content: space-between;
    height: 64px;
    border-bottom: 1px solid rgba(168,213,240,0.12);
  }
  .nav-logo {
    font-family: 'DM Serif Display', serif;
    font-size: 1.4rem; color: var(--sky);
    letter-spacing: -0.02em;
  }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    color: rgba(245,240,232,0.7); text-decoration: none;
    font-size: 0.85rem; font-weight: 500; letter-spacing: 0.06em;
    text-transform: uppercase; transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--sky); }

  /* HERO */
  #hero {
    min-height: 100vh;
    background: var(--navy);
    display: flex; align-items: center;
    padding: 100px 8% 60px;
    position: relative; overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0; z-index: 0;
    background: radial-gradient(ellipse 80% 60% at 70% 50%, rgba(30,111,165,0.18) 0%, transparent 70%),
                radial-gradient(ellipse 40% 40% at 20% 80%, rgba(44,135,197,0.08) 0%, transparent 60%);
  }
  .hero-grid {
    position: absolute; inset: 0; z-index: 0; opacity: 0.04;
    background-image: linear-gradient(rgba(168,213,240,1) 1px, transparent 1px),
                      linear-gradient(90deg, rgba(168,213,240,1) 1px, transparent 1px);
    background-size: 60px 60px;
  }
  .hero-content { position: relative; z-index: 1; max-width: 680px; }
  .hero-tag {
    display: inline-block;
    background: rgba(30,111,165,0.25); border: 1px solid rgba(168,213,240,0.3);
    color: var(--sky); font-size: 0.78rem; font-weight: 500; letter-spacing: 0.1em;
    text-transform: uppercase; padding: 6px 16px; border-radius: 100px;
    margin-bottom: 2rem;
    animation: fadeUp 0.6s ease both;
  }
  .hero-name {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(3rem, 7vw, 5.5rem);
    line-height: 1.05; color: var(--cream);
    letter-spacing: -0.03em;
    animation: fadeUp 0.6s 0.1s ease both;
  }
  .hero-name em { font-style: italic; color: var(--sky); }
  .hero-sub {
    font-size: 1.1rem; color: rgba(245,240,232,0.6);
    margin-top: 1.2rem; line-height: 1.7;
    animation: fadeUp 0.6s 0.2s ease both;
  }
  .hero-ctas {
    display: flex; gap: 1rem; margin-top: 2.5rem; flex-wrap: wrap;
    animation: fadeUp 0.6s 0.3s ease both;
  }
  .btn-primary {
    background: var(--blue); color: #fff;
    padding: 13px 28px; border-radius: 6px;
    text-decoration: none; font-weight: 600; font-size: 0.9rem;
    transition: background 0.2s, transform 0.15s;
    display: inline-flex; align-items: center; gap: 8px;
  }
  .btn-primary:hover { background: var(--blue-light); transform: translateY(-2px); }
  .btn-outline {
    border: 1.5px solid rgba(168,213,240,0.35); color: var(--sky);
    padding: 13px 28px; border-radius: 6px;
    text-decoration: none; font-weight: 500; font-size: 0.9rem;
    transition: border-color 0.2s, background 0.2s, transform 0.15s;
    display: inline-flex; align-items: center; gap: 8px;
  }
  .btn-outline:hover { border-color: var(--sky); background: rgba(168,213,240,0.05); transform: translateY(-2px); }
  .hero-stats {
    display: flex; gap: 2.5rem; margin-top: 3.5rem;
    animation: fadeUp 0.6s 0.4s ease both;
  }
  .stat-num {
    font-family: 'DM Serif Display', serif;
    font-size: 2rem; color: var(--sky); line-height: 1;
  }
  .stat-label { font-size: 0.78rem; color: rgba(245,240,232,0.45); margin-top: 4px; text-transform: uppercase; letter-spacing: 0.06em; }

  /* SECTIONS */
  section { padding: 90px 8%; }
  .section-label {
    font-size: 0.75rem; font-weight: 600; letter-spacing: 0.15em;
    text-transform: uppercase; color: var(--blue); margin-bottom: 0.6rem;
  }
  .section-title {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(2rem, 4vw, 3rem); color: var(--navy);
    letter-spacing: -0.02em; line-height: 1.1;
  }
  .section-header { margin-bottom: 3.5rem; }
  .divider { width: 48px; height: 3px; background: var(--blue); border-radius: 2px; margin-top: 1rem; }

  /* ABOUT */
  #about { background: var(--white); }
  .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: center; }
  .about-text p { font-size: 1rem; line-height: 1.85; color: #3a4a5c; margin-bottom: 1rem; }
  .about-links { display: flex; gap: 1.2rem; margin-top: 1.8rem; flex-wrap: wrap; }
  .link-chip {
    display: inline-flex; align-items: center; gap: 6px;
    background: var(--cream); border: 1px solid var(--border);
    color: var(--blue); font-size: 0.82rem; font-weight: 500;
    padding: 8px 16px; border-radius: 100px; text-decoration: none;
    transition: background 0.2s, border-color 0.2s;
  }
  .link-chip:hover { background: var(--blue); color: #fff; border-color: var(--blue); }
  .about-card {
    background: var(--cream); border: 1px solid var(--border);
    border-radius: 12px; padding: 2.5rem;
  }
  .about-card h3 {
    font-family: 'DM Serif Display', serif;
    font-size: 1.3rem; color: var(--navy); margin-bottom: 1.5rem;
  }
  .info-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid var(--border); }
  .info-row:last-child { border-bottom: none; }
  .info-label { font-size: 0.78rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; }
  .info-val { font-size: 0.88rem; font-weight: 500; color: var(--text); }

  /* SKILLS */
  #skills { background: var(--cream); }
  .skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.5rem; }
  .skill-card {
    background: var(--white); border: 1px solid var(--border);
    border-radius: 12px; padding: 2rem;
    transition: box-shadow 0.2s, transform 0.2s;
  }
  .skill-card:hover { box-shadow: 0 8px 32px rgba(30,111,165,0.1); transform: translateY(-3px); }
  .skill-icon {
    width: 44px; height: 44px; border-radius: 10px;
    background: rgba(30,111,165,0.1); display: flex; align-items: center; justify-content: center;
    margin-bottom: 1.2rem; font-size: 1.4rem;
  }
  .skill-card h3 { font-size: 1rem; font-weight: 600; color: var(--navy); margin-bottom: 0.8rem; }
  .skill-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .tag {
    background: var(--cream); border: 1px solid var(--border);
    color: var(--text); font-size: 0.75rem; padding: 4px 10px; border-radius: 100px;
  }

  /* EDUCATION */
  #education { background: var(--white); }
  .edu-timeline { position: relative; padding-left: 2rem; }
  .edu-timeline::before {
    content: ''; position: absolute; left: 0; top: 8px; bottom: 8px;
    width: 2px; background: linear-gradient(to bottom, var(--blue), var(--sky));
    border-radius: 2px;
  }
  .edu-item { position: relative; margin-bottom: 2.5rem; }
  .edu-item::before {
    content: ''; position: absolute; left: -2.45rem; top: 8px;
    width: 14px; height: 14px; border-radius: 50%;
    background: var(--blue); border: 3px solid var(--white);
    box-shadow: 0 0 0 2px var(--blue);
  }
  .edu-year {
    font-size: 0.75rem; font-weight: 600; letter-spacing: 0.1em;
    color: var(--blue); text-transform: uppercase; margin-bottom: 0.4rem;
  }
  .edu-degree { font-family: 'DM Serif Display', serif; font-size: 1.2rem; color: var(--navy); margin-bottom: 0.3rem; }
  .edu-school { font-size: 0.9rem; color: var(--muted); }
  .edu-score {
    display: inline-block; margin-top: 0.5rem;
    background: rgba(30,111,165,0.08); border: 1px solid rgba(30,111,165,0.2);
    color: var(--blue); font-size: 0.78rem; font-weight: 600;
    padding: 3px 12px; border-radius: 100px;
  }
  .edu-badge {
    display: inline-block; margin-top: 0.5rem;
    background: rgba(16,160,90,0.08); border: 1px solid rgba(16,160,90,0.2);
    color: #10a05a; font-size: 0.78rem; font-weight: 600;
    padding: 3px 12px; border-radius: 100px;
  }

  /* PROJECTS */
  #projects { background: var(--cream); }
  .projects-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.8rem; }
  .project-card {
    background: var(--white); border: 1px solid var(--border);
    border-radius: 14px; overflow: hidden;
    transition: box-shadow 0.2s, transform 0.2s;
    display: flex; flex-direction: column;
  }
  .project-card:hover { box-shadow: 0 12px 40px rgba(30,111,165,0.12); transform: translateY(-4px); }
  .project-top {
    background: linear-gradient(135deg, var(--navy) 0%, var(--navy-mid) 100%);
    padding: 2rem 2rem 1.5rem; position: relative; overflow: hidden;
  }
  .project-top::after {
    content: ''; position: absolute; right: -20px; top: -20px;
    width: 100px; height: 100px; border-radius: 50%;
    background: rgba(30,111,165,0.2);
  }
  .project-icon { font-size: 2rem; margin-bottom: 0.8rem; position: relative; z-index: 1; }
  .project-top h3 {
    font-family: 'DM Serif Display', serif;
    font-size: 1.15rem; color: var(--cream); position: relative; z-index: 1;
    line-height: 1.3;
  }
  .project-body { padding: 1.5rem 2rem 2rem; flex: 1; display: flex; flex-direction: column; }
  .project-body p { font-size: 0.87rem; color: #4a5a6a; line-height: 1.7; flex: 1; }
  .project-stack { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 1.2rem; }
  .stack-tag {
    background: rgba(30,111,165,0.08); border: 1px solid rgba(30,111,165,0.15);
    color: var(--blue); font-size: 0.72rem; font-weight: 600;
    padding: 4px 10px; border-radius: 100px;
  }
  .project-link {
    display: inline-flex; align-items: center; gap: 6px;
    margin-top: 1.2rem; color: var(--blue); font-size: 0.83rem; font-weight: 600;
    text-decoration: none; transition: gap 0.2s;
  }
  .project-link:hover { gap: 10px; }

  /* EXPERIENCE */
  #experience { background: var(--white); }
  .exp-card {
    background: var(--cream); border: 1px solid var(--border);
    border-radius: 14px; padding: 2.5rem; max-width: 800px;
  }
  .exp-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 1rem; }
  .exp-title { font-family: 'DM Serif Display', serif; font-size: 1.4rem; color: var(--navy); }
  .exp-period {
    background: var(--blue); color: #fff;
    font-size: 0.78rem; font-weight: 600;
    padding: 6px 16px; border-radius: 100px;
  }
  .exp-bullets { list-style: none; }
  .exp-bullets li {
    display: flex; gap: 12px; align-items: flex-start;
    font-size: 0.9rem; line-height: 1.7; color: #3a4a5c; margin-bottom: 0.7rem;
  }
  .exp-bullets li::before {
    content: '→'; color: var(--blue); font-weight: 700;
    flex-shrink: 0; margin-top: 2px;
  }

  /* CERTIFICATIONS */
  #certifications { background: var(--cream); }
  .certs-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 1rem; }
  .cert-card {
    background: var(--white); border: 1px solid var(--border);
    border-radius: 10px; padding: 1.3rem 1.5rem;
    display: flex; align-items: flex-start; gap: 1rem;
    transition: box-shadow 0.2s;
  }
  .cert-card:hover { box-shadow: 0 4px 20px rgba(30,111,165,0.1); }
  .cert-dot { width: 10px; height: 10px; border-radius: 50%; background: var(--blue); flex-shrink: 0; margin-top: 5px; }
  .cert-card p { font-size: 0.85rem; line-height: 1.5; color: var(--text); font-weight: 500; }

  /* CONTACT */
  #contact { background: var(--navy); }
  #contact .section-title { color: var(--cream); }
  #contact .section-label { color: var(--sky); }
  #contact .divider { background: var(--sky); }
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: start; }
  .contact-intro { font-size: 1rem; color: rgba(245,240,232,0.6); line-height: 1.8; margin-top: 1.5rem; }
  .contact-items { display: flex; flex-direction: column; gap: 1rem; margin-top: 2rem; }
  .contact-item {
    display: flex; align-items: center; gap: 1rem;
    background: rgba(255,255,255,0.04); border: 1px solid rgba(168,213,240,0.1);
    border-radius: 10px; padding: 1rem 1.3rem;
    text-decoration: none; transition: background 0.2s, border-color 0.2s;
  }
  .contact-item:hover { background: rgba(30,111,165,0.15); border-color: rgba(168,213,240,0.25); }
  .contact-icon { font-size: 1.2rem; width: 36px; text-align: center; }
  .contact-item-label { font-size: 0.73rem; color: var(--sky); text-transform: uppercase; letter-spacing: 0.08em; }
  .contact-item-val { font-size: 0.9rem; color: var(--cream); font-weight: 500; margin-top: 2px; }
  .contact-form { background: rgba(255,255,255,0.04); border: 1px solid rgba(168,213,240,0.1); border-radius: 14px; padding: 2.5rem; }
  .contact-form h3 { font-family: 'DM Serif Display', serif; font-size: 1.3rem; color: var(--cream); margin-bottom: 1.5rem; }
  .form-group { margin-bottom: 1.2rem; }
  .form-group label { display: block; font-size: 0.78rem; color: rgba(245,240,232,0.5); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 6px; }
  .form-group input, .form-group textarea {
    width: 100%; background: rgba(255,255,255,0.05); border: 1px solid rgba(168,213,240,0.15);
    border-radius: 8px; padding: 12px 16px; color: var(--cream);
    font-family: 'DM Sans', sans-serif; font-size: 0.9rem;
    outline: none; transition: border-color 0.2s;
  }
  .form-group input:focus, .form-group textarea:focus { border-color: var(--sky); }
  .form-group textarea { resize: vertical; min-height: 100px; }
  .form-btn {
    width: 100%; background: var(--blue); color: #fff;
    border: none; border-radius: 8px; padding: 14px;
    font-family: 'DM Sans', sans-serif; font-size: 0.95rem; font-weight: 600;
    cursor: pointer; transition: background 0.2s;
  }
  .form-btn:hover { background: var(--blue-light); }

  /* FOOTER */
  footer {
    background: #070f18; color: rgba(245,240,232,0.35);
    text-align: center; padding: 2rem;
    font-size: 0.82rem; border-top: 1px solid rgba(168,213,240,0.07);
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @media (max-width: 768px) {
    nav { padding: 0 5%; }
    .nav-links { display: none; }
    #hero { padding: 120px 6% 60px; }
    .about-grid, .contact-grid { grid-template-columns: 1fr; gap: 2.5rem; }
    section { padding: 60px 6%; }
    .hero-stats { gap: 1.5rem; }
  }
</style>
</head>
<body>

<nav>
  <div class="nav-logo">AJ</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#education">Education</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#certifications">Certs</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <div class="hero-content">
    <div class="hero-tag">Available for Opportunities</div>
    <h1 class="hero-name">Akshay<br><em>Jabare</em></h1>
    <p class="hero-sub">Computer Engineering student & Freelance Developer crafting responsive web experiences and robust Python database solutions from Mumbai.</p>
    <div class="hero-ctas">
      <a href="#projects" class="btn-primary">View Projects →</a>
      <a href="#contact" class="btn-outline">Get in Touch</a>
    </div>
    <div class="hero-stats">
      <div>
        <div class="stat-num">3+</div>
        <div class="stat-label">Years Coding</div>
      </div>
      <div>
        <div class="stat-num">4</div>
        <div class="stat-label">Projects Built</div>
      </div>
      <div>
        <div class="stat-num">8</div>
        <div class="stat-label">Certifications</div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-header">
    <div class="section-label">About Me</div>
    <h2 class="section-title">Who I Am</h2>
    <div class="divider"></div>
  </div>
  <div class="about-grid">
    <div class="about-text">
      <p>I'm a results-driven Computer Engineering student at Mumbai University, building on a strong foundation from my Diploma in Computer Engineering where I scored 80.17%.</p>
      <p>My expertise spans Python backend development, web technologies, and database management across both SQL and NoSQL systems. I've built everything from REST APIs to CLI tools to responsive websites.</p>
      <p>I'm passionate about writing clean, efficient code and continuously expanding my technical skill set through certifications and real-world freelance projects.</p>
      <div class="about-links">
        <a href="https://github.com/ROY53713" class="link-chip" target="_blank">⬡ GitHub</a>
        <a href="https://share.google/sNo7By1lrEyz5Fr0R" class="link-chip" target="_blank">🌐 Portfolio</a>
        <a href="mailto:akshayjabare53713@gmail.com" class="link-chip">✉ Email</a>
      </div>
    </div>
    <div class="about-card">
      <h3>Quick Info</h3>
      <div class="info-row"><span class="info-label">Location</span><span class="info-val">Goregaon West, Mumbai</span></div>
      <div class="info-row"><span class="info-label">Phone</span><span class="info-val">+91-8830434753</span></div>
      <div class="info-row"><span class="info-label">Email</span><span class="info-val">akshayjabare53713@gmail.com</span></div>
      <div class="info-row"><span class="info-label">Education</span><span class="info-val">BE Pursuing — Mumbai Univ.</span></div>
      <div class="info-row"><span class="info-label">Status</span><span class="info-val" style="color:#10a05a; font-weight:600;">Open to Work</span></div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-header">
    <div class="section-label">Technical Skills</div>
    <h2 class="section-title">What I Work With</h2>
    <div class="divider"></div>
  </div>
  <div class="skills-grid">
    <div class="skill-card">
      <div class="skill-icon">💻</div>
      <h3>Programming Languages</h3>
      <div class="skill-tags">
        <span class="tag">Python</span><span class="tag">JavaScript</span><span class="tag">HTML5</span><span class="tag">CSS3</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🗄️</div>
      <h3>Databases</h3>
      <div class="skill-tags">
        <span class="tag">SQLite</span><span class="tag">MySQL</span><span class="tag">PostgreSQL</span><span class="tag">MongoDB</span>
        <span class="tag">DB-API 2.0</span><span class="tag">CRUD</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🐍</div>
      <h3>Python Libraries</h3>
      <div class="skill-tags">
        <span class="tag">SQLAlchemy</span><span class="tag">PyMongo</span><span class="tag">sqlite3</span><span class="tag">csv</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🛠️</div>
      <h3>Tools & Frameworks</h3>
      <div class="skill-tags">
        <span class="tag">WordPress</span><span class="tag">Git</span><span class="tag">GitHub</span><span class="tag">VS Code</span><span class="tag">Visual Studio</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🎨</div>
      <h3>Frontend</h3>
      <div class="skill-tags">
        <span class="tag">Responsive Design</span><span class="tag">Mobile-First</span><span class="tag">Web Layouts</span>
      </div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">📋</div>
      <h3>Other Skills</h3>
      <div class="skill-tags">
        <span class="tag">Project Management</span><span class="tag">Schema Design</span><span class="tag">ORM</span>
      </div>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education">
  <div class="section-header">
    <div class="section-label">Education</div>
    <h2 class="section-title">Academic Journey</h2>
    <div class="divider"></div>
  </div>
  <div class="edu-timeline">
    <div class="edu-item">
      <div class="edu-year">2024 – Present</div>
      <div class="edu-degree">BE in Computer Engineering</div>
      <div class="edu-school">Mumbai University</div>
      <span class="edu-badge">Currently Pursuing</span>
    </div>
    <div class="edu-item">
      <div class="edu-year">Graduated 2024</div>
      <div class="edu-degree">Diploma in Computer Engineering</div>
      <div class="edu-school">Sahyadri Institute of Polytechnic, Chiplun (MSBTE)</div>
      <span class="edu-score">Score: 80.17%</span>
    </div>
    <div class="edu-item">
      <div class="edu-year">2018</div>
      <div class="edu-degree">Secondary School Certificate (SSC)</div>
      <div class="edu-school">Dalwai High School, Mirjoli</div>
      <span class="edu-score">Score: 71.20%</span>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-header">
    <div class="section-label">Projects</div>
    <h2 class="section-title">What I've Built</h2>
    <div class="divider"></div>
  </div>
  <div class="projects-grid">
    <div class="project-card">
      <div class="project-top">
        <div class="project-icon">🌐</div>
        <h3>Responsive Portfolio Website</h3>
      </div>
      <div class="project-body">
        <p>A fully responsive personal website built with HTML5 and CSS3 showcasing web design principles and mobile-first optimisation.</p>
        <div class="project-stack">
          <span class="stack-tag">HTML5</span><span class="stack-tag">CSS3</span><span class="stack-tag">Responsive</span>
        </div>
        <a href="https://github.com/ROY53713" class="project-link" target="_blank">View on GitHub →</a>
      </div>
    </div>
    <div class="project-card">
      <div class="project-top">
        <div class="project-icon">🎓</div>
        <h3>Student Record Management System</h3>
      </div>
      <div class="project-body">
        <p>CLI application to store, query, update, and delete student records using SQLite. Features normalised schema, parameterised queries, and CSV import/export.</p>
        <div class="project-stack">
          <span class="stack-tag">Python</span><span class="stack-tag">SQLite</span><span class="stack-tag">sqlite3</span><span class="stack-tag">CSV</span>
        </div>
        <a href="https://github.com/ROY53713" class="project-link" target="_blank">View on GitHub →</a>
      </div>
    </div>
    <div class="project-card">
      <div class="project-top">
        <div class="project-icon">📦</div>
        <h3>Inventory Tracker</h3>
      </div>
      <div class="project-body">
        <p>Product inventory tool backed by MySQL with SQLAlchemy ORM for clean database interactions, full CRUD operations, connection pooling, and transaction management.</p>
        <div class="project-stack">
          <span class="stack-tag">Python</span><span class="stack-tag">MySQL</span><span class="stack-tag">SQLAlchemy</span><span class="stack-tag">ORM</span>
        </div>
        <a href="https://github.com/ROY53713" class="project-link" target="_blank">View on GitHub →</a>
      </div>
    </div>
    <div class="project-card">
      <div class="project-top">
        <div class="project-icon">📝</div>
        <h3>Blog REST API</h3>
      </div>
      <div class="project-body">
        <p>Backend API storing blog posts and user data in MongoDB via PyMongo. Supports insert, find, update, delete with filters, projections, and sorting.</p>
        <div class="project-stack">
          <span class="stack-tag">Python</span><span class="stack-tag">MongoDB</span><span class="stack-tag">PyMongo</span><span class="stack-tag">REST API</span>
        </div>
        <a href="https://github.com/ROY53713" class="project-link" target="_blank">View on GitHub →</a>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-header">
    <div class="section-label">Experience</div>
    <h2 class="section-title">Work History</h2>
    <div class="divider"></div>
  </div>
  <div class="exp-card">
    <div class="exp-header">
      <div>
        <div class="exp-title">Freelance Developer</div>
        <div style="color:var(--muted); font-size:0.88rem; margin-top:4px;">Self-Employed</div>
      </div>
      <div class="exp-period">2023 – Present</div>
    </div>
    <ul class="exp-bullets">
      <li>Developed multiple responsive websites using HTML5, CSS3, and JavaScript for various clients</li>
      <li>Designed and implemented WordPress solutions for business clients</li>
      <li>Completed comprehensive Python programming training and certification programs</li>
      <li>Managed all projects using Git version control, maintaining a clean commit history on GitHub</li>
    </ul>
  </div>
</section>

<!-- CERTIFICATIONS -->
<section id="certifications">
  <div class="section-header">
    <div class="section-label">Certifications & Training</div>
    <h2 class="section-title">Continuous Learning</h2>
    <div class="divider"></div>
  </div>
  <div class="certs-grid">
    <div class="cert-card"><div class="cert-dot"></div><p>Python Fundamentals for Beginners (Complete)</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>Python Advanced Programming</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>Python Database Programming: SQLite & MySQL with DB-API 2.0</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>SQLAlchemy ORM — Essentials for Python Developers</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>MongoDB with Python (PyMongo) — NoSQL Database Fundamentals</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>WordPress Website Development & Deployment</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>Project Management Fundamentals</p></div>
    <div class="cert-card"><div class="cert-dot"></div><p>HR Management & Soft Skills Development</p></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-header">
    <div class="section-label">Contact</div>
    <h2 class="section-title">Let's Connect</h2>
    <div class="divider"></div>
  </div>
  <div class="contact-grid">
    <div>
      <p class="contact-intro">I'm open to entry-level software development roles and freelance projects. Feel free to reach out — I'd love to hear from you.</p>
      <div class="contact-items">
        <a href="mailto:akshayjabare53713@gmail.com" class="contact-item">
          <div class="contact-icon">✉</div>
          <div><div class="contact-item-label">Email</div><div class="contact-item-val">akshayjabare53713@gmail.com</div></div>
        </a>
        <a href="tel:+918830434753" class="contact-item">
          <div class="contact-icon">📞</div>
          <div><div class="contact-item-label">Phone</div><div class="contact-item-val">+91-8830434753</div></div>
        </a>
        <a href="https://github.com/ROY53713" class="contact-item" target="_blank">
          <div class="contact-icon">⬡</div>
          <div><div class="contact-item-label">GitHub</div><div class="contact-item-val">github.com/ROY53713</div></div>
        </a>
        <a href="https://share.google/sNo7By1lrEyz5Fr0R" class="contact-item" target="_blank">
          <div class="contact-icon">🌐</div>
          <div><div class="contact-item-label">Portfolio</div><div class="contact-item-val">View Portfolio</div></div>
        </a>
      </div>
    </div>
    <div class="contact-form">
      <h3>Send a Message</h3>
      <div class="form-group">
        <label>Your Name</label>
        <input type="text" placeholder="John Doe">
      </div>
      <div class="form-group">
        <label>Email Address</label>
        <input type="email" placeholder="john@example.com">
      </div>
      <div class="form-group">
        <label>Message</label>
        <textarea placeholder="Tell me about the opportunity..."></textarea>
      </div>
      <button class="form-btn" onclick="alert('Thanks for reaching out! Akshay will get back to you soon.')">Send Message →</button>
    </div>
  </div>
</section>

<footer>
  <p>© 2025 Akshay Jabare · Built with HTML, CSS & JS · Mumbai, India</p>
</footer>

</body>
</html>
