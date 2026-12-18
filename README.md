<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Your Name — Data Analyst Portfolio</title>

  <!-- Clean geometric font with safe system fallback -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />

  <style>
    :root {
      --nav-bg: #eceee6;
      --nav-text: #1c2026;
      --nav-muted: #5f666f;
      --bg-top: #373c44;
      --bg-mid: #1a1f26;
      --bg-deep: #0b0e12;
      --card-bg: rgba(255, 255, 255, 0.04);
      --card-border: rgba(255, 255, 255, 0.11);
      --headline: #eaecdf;
      --text: #f3f5f8;
      --text-muted: #aeb6c2;
      --accent: #38bdf8;
      --accent-hover: #5cc9fa;
      --accent-glow: rgba(56, 189, 248, 0.35);
      --available: #4ade80;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg-deep);
      color: var(--text);
      line-height: 1.65;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    /* ===== Light Sticky Top Navbar ===== */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 58px;
      background: var(--nav-bg);
      color: var(--nav-text);
      border-bottom: 1px solid rgba(0, 0, 0, 0.06);
      z-index: 1000;
      display: flex;
      align-items: center;
    }

    .nav-inner {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 28px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .nav-brand {
      font-size: 1.05rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--nav-text);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 28px;
      list-style: none;
    }

    .nav-links a {
      font-size: 0.87rem;
      font-weight: 500;
      color: var(--nav-muted);
      transition: color 0.2s ease;
    }

    .nav-links a:hover,
    .nav-links a.active {
      color: var(--nav-text);
      font-weight: 600;
    }

    .nav-toggle {
      display: none;
      background: none;
      border: none;
      cursor: pointer;
      padding: 6px;
      color: var(--nav-text);
    }

    /* ===== Full-Screen Dark Gradient Hero ===== */
    .hero {
      min-height: 100vh;
      padding: 110px 24px 56px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      position: relative;
      background:
        radial-gradient(ellipse 80% 50% at 50% 0%, rgba(110, 118, 128, 0.28), transparent 65%),
        linear-gradient(180deg, var(--bg-top) 0%, #242930 34%, var(--bg-mid) 68%, var(--bg-deep) 100%);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      padding: 7px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: #d6dce4;
      font-size: 0.8rem;
      font-weight: 500;
      margin-bottom: 34px;
      backdrop-filter: blur(6px);
    }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--available);
      box-shadow: 0 0 8px rgba(74, 222, 128, 0.8);
    }

    .hero-name {
      font-size: clamp(2.9rem, 8.2vw, 5.9rem);
      font-weight: 800;
      letter-spacing: -0.035em;
      line-height: 1.05;
      color: var(--headline);
      margin-bottom: 22px;
    }

    .hero-role {
      font-size: clamp(1.05rem, 2.2vw, 1.45rem);
      font-weight: 700;
      color: #f4f6f9;
      margin-bottom: 14px;
    }

    .hero-role .divider {
      color: rgba(255, 255, 255, 0.45);
      margin: 0 10px;
      font-weight: 400;
    }

    .hero-tagline {
      max-width: 560px;
      font-size: clamp(0.98rem, 1.6vw, 1.15rem);
      color: #ced5df;
      line-height: 1.6;
      margin-bottom: 42px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 16px;
      margin-bottom: 44px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 13px 28px;
      border-radius: 999px;
      font-size: 0.92rem;
      font-weight: 600;
      transition: transform 0.2s ease, box-shadow 0.25s ease, background 0.2s ease, border-color 0.2s ease;
      cursor: pointer;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: linear-gradient(135deg, #2ca9f5, #47c5fb);
      color: #ffffff;
      border: 1px solid transparent;
      box-shadow: 0 8px 26px var(--accent-glow);
    }

    .btn-primary:hover {
      box-shadow: 0 10px 32px rgba(56, 189, 248, 0.52);
    }

    .btn-accent-outline {
      background: rgba(56, 189, 248, 0.08);
      color: #f3f7fc;
      border: 1.5px solid var(--accent);
      box-shadow: 0 0 0 rgba(56, 189, 248, 0);
    }

    .btn-accent-outline:hover {
      background: rgba(56, 189, 248, 0.18);
      box-shadow: 0 0 24px rgba(56, 189, 248, 0.3);
    }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.04);
      color: #e6ebf2;
      border: 1px solid rgba(255, 255, 255, 0.34);
    }

    .btn-ghost:hover {
      background: rgba(255, 255, 255, 0.11);
      border-color: rgba(255, 255, 255, 0.6);
    }

    .scroll-cue {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      color: rgba(255, 255, 255, 0.62);
      font-size: 0.68rem;
      letter-spacing: 0.18em;
      font-weight: 600;
      text-transform: uppercase;
    }

    .scroll-line {
      width: 1px;
      height: 36px;
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0.05));
    }

    /* ===== Shared Section Styling ===== */
    section.content-section {
      padding: 88px 24px;
      scroll-margin-top: 58px;
    }

    section.alt-bg {
      background: #0f1319;
      border-top: 1px solid rgba(255, 255, 255, 0.05);
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    }

    .container {
      max-width: 1080px;
      margin: 0 auto;
    }

    .section-eyebrow {
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 8px;
    }

    .section-title {
      font-size: clamp(1.8rem, 3.6vw, 2.5rem);
      font-weight: 800;
      letter-spacing: -0.025em;
      color: var(--headline);
      margin-bottom: 12px;
    }

    .section-lead {
      color: var(--text-muted);
      max-width: 660px;
      margin-bottom: 42px;
      font-size: 1rem;
    }

    /* ===== About Section ===== */
    .about-grid {
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 44px;
      align-items: start;
    }

    .profile-frame {
      width: 100%;
      aspect-ratio: 1 / 1;
      border-radius: 20px;
      overflow: hidden;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .profile-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .img-fallback {
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
      width: 100%;
      height: 100%;
      color: var(--text-muted);
      font-size: 0.82rem;
      border: 1px dashed rgba(255, 255, 255, 0.2);
      border-radius: inherit;
    }

    .img-fallback code {
      margin-top: 6px;
      color: var(--accent);
      font-size: 0.78rem;
    }

    .about-text p {
      color: #d4dbe4;
      margin-bottom: 18px;
      font-size: 1.02rem;
    }

    .skill-groups {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-top: 26px;
    }

    .skill-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 18px;
    }

    .skill-card h3 {
      font-size: 0.9rem;
      color: var(--headline);
      margin-bottom: 10px;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tag {
      padding: 4px 11px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.25);
      color: #cdeeff;
      font-size: 0.77rem;
      font-weight: 500;
    }

    /* ===== Projects Section ===== */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 24px;
    }

    .project-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.22s ease, border-color 0.22s ease;
    }

    .project-card:hover {
      transform: translateY(-4px);
      border-color: rgba(56, 189, 248, 0.45);
    }

    .project-thumb {
      width: 100%;
      aspect-ratio: 16 / 10;
      background: #141921;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 0;
    }

    .project-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .project-body {
      padding: 22px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .project-body h3 {
      font-size: 1.15rem;
      color: var(--headline);
      margin-bottom: 10px;
    }

    .project-body p {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .project-body .tags {
      margin-bottom: 18px;
    }

    .project-links {
      margin-top: auto;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .link-btn {
      font-size: 0.82rem;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: #e6ecf3;
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .link-btn:hover {
      background: rgba(255, 255, 255, 0.08);
      border-color: var(--accent);
    }

    .link-btn.pdf {
      border-color: rgba(56, 189, 248, 0.45);
      color: #9be0ff;
    }

    /* ===== Experience Timeline ===== */
    .timeline {
      border-left: 2px solid rgba(56, 189, 248, 0.35);
      padding-left: 28px;
      display: flex;
      flex-direction: column;
      gap: 32px;
    }

    .timeline-item {
      position: relative;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 16px;
      padding: 22px 24px;
    }

    .timeline-item::before {
      content: "";
      position: absolute;
      left: -36px;
      top: 26px;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 12px var(--accent-glow);
    }

    .timeline-meta {
      font-size: 0.82rem;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .timeline-item h3 {
      font-size: 1.1rem;
      color: var(--headline);
      margin-bottom: 8px;
    }

    .timeline-item ul {
      padding-left: 18px;
      color: var(--text-muted);
      font-size: 0.92rem;
    }

    .timeline-item li {
      margin-bottom: 6px;
    }

    /* ===== Gallery Grid (Click to Enlarge) ===== */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
    }

    .gallery-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .gallery-card:hover {
      transform: translateY(-3px);
      border-color: rgba(56, 189, 248, 0.5);
    }

    .gallery-img-wrap {
      aspect-ratio: 16 / 10;
      background: #141921;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .gallery-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .gallery-caption {
      padding: 12px 14px;
      font-size: 0.85rem;
      color: #d7dee8;
      font-weight: 500;
    }

    /* ===== Contact & Footer ===== */
    .contact-card {
      background: linear-gradient(145deg, rgba(56, 189, 248, 0.08), rgba(255, 255, 255, 0.03));
      border: 1px solid rgba(56, 189, 248, 0.22);
      border-radius: 22px;
      padding: 46px 32px;
      text-align: center;
    }

    .contact-card h2 {
      font-size: clamp(1.7rem, 3vw, 2.3rem);
      color: var(--headline);
      margin-bottom: 12px;
    }

    .contact-card p {
      color: var(--text-muted);
      max-width: 520px;
      margin: 0 auto 28px;
    }

    footer {
      text-align: center;
      padding: 28px 20px 44px;
      color: #7c8594;
      font-size: 0.82rem;
    }

    /* ===== Floating Back-to-Top Button ===== */
    .back-to-top {
      position: fixed;
      right: 26px;
      bottom: 26px;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(20, 24, 30, 0.78);
      color: #f3f5f8;
      font-size: 1.1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      backdrop-filter: blur(8px);
      transition: background 0.2s ease, transform 0.2s ease, border-color 0.2s ease;
      z-index: 900;
    }

    .back-to-top:hover {
      background: rgba(56, 189, 248, 0.22);
      border-color: var(--accent);
      transform: translateY(-3px);
    }

    /* ===== Image Lightbox ===== */
    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(6, 8, 12, 0.92);
      z-index: 2000;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox img {
      max-width: 92vw;
      max-height: 85vh;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.15);
    }

    .lightbox-close {
      position: absolute;
      top: 20px;
      right: 26px;
      background: none;
      border: none;
      color: #ffffff;
      font-size: 2rem;
      cursor: pointer;
    }

    /* ===== Mobile Responsive ===== */
    @media (max-width: 780px) {
      .nav-toggle {
        display: block;
      }

      .nav-links {
        display: none;
        position: absolute;
        top: 58px;
        left: 0;
        right: 0;
        background: var(--nav-bg);
        flex-direction: column;
        padding: 18px 24px;
        gap: 16px;
        border-bottom: 1px solid rgba(0, 0, 0, 0.08);
      }

      .nav-links.open {
        display: flex;
      }

      .about-grid {
        grid-template-columns: 1fr;
      }

      .profile-frame {
        max-width: 240px;
        margin: 0 auto;
      }

      .hero-actions {
        flex-direction: column;
        width: 100%;
        max-width: 280px;
      }

      .hero-actions .btn {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <!-- ===== TOP NAVIGATION BAR ===== -->
  <nav class="navbar">
    <div class="nav-inner">
      <!-- EDIT: Short brand / first name -->
      <a href="#top" class="nav-brand">YourFirstName</a>

      <button class="nav-toggle" id="navToggle" aria-label="Toggle menu">
        &#9776;
      </button>

      <ul class="nav-links" id="navLinks">
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
  </nav>

  <!-- ===== HERO SECTION ===== -->
  <header class="hero" id="top">
    <div class="status-pill">
      <span class="status-dot"></span>
      <!-- EDIT: Availability label -->
      Available for opportunities
    </div>

    <!-- EDIT: Your full name -->
    <h1 class="hero-name">Your Full Name</h1>

    <!-- EDIT: Your titles -->
    <p class="hero-role">
      Data Analyst <span class="divider">|</span> BI &amp; Reporting Specialist
    </p>

    <!-- EDIT: 2-line tagline -->
    <p class="hero-tagline">
      Turning messy operational data into clear decisions.<br />
      Building insights that drive business impact.
    </p>

    <div class="hero-actions">
      <!-- Upload resume.pdf inside your files/ folder -->
      <a href="files/resume.pdf" target="_blank" rel="noopener" class="btn btn-primary">
        Resume
      </a>
      <a href="#projects" class="btn btn-accent-outline">
        Explore my work &rsaquo;
      </a>
      <a href="#contact" class="btn btn-ghost">
        Get in touch
      </a>
    </div>

    <a href="#about" class="scroll-cue" aria-label="Scroll down to About section">
      <span class="scroll-line"></span>
      <span>Scroll</span>
    </a>
  </header>

  <!-- ===== ABOUT SECTION ===== -->
  <section class="content-section" id="about">
    <div class="container">
      <p class="section-eyebrow">About Me</p>
      <h2 class="section-title">Data clarity for real business teams</h2>

      <div class="about-grid">
        <div class="profile-frame">
          <!-- Upload profile-photo.jpg inside your images/ folder -->
          <img
            src="images/profile-photo.jpg"
            alt="Profile photo"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
          />
          <div class="img-fallback">
            <span>Upload your headshot to</span>
            <code>images/profile-photo.jpg</code>
          </div>
        </div>

        <div class="about-text">
          <!-- EDIT: Short bio -->
          <p>
            I am a Data Analyst with <strong>[X years]</strong> of experience turning raw operational
            spreadsheets and databases into reliable dashboards, automated reports, and clear recommendations
            for stakeholders.
          </p>
          <p>
            My focus spans <strong>[retail / finance / operations]</strong> analytics—combining clean SQL
            modeling, interactive Power BI/Tableau dashboards, and practical Excel automation to save hours
            of manual reporting every month.
          </p>

          <div class="skill-groups">
            <div class="skill-card">
              <h3>Data &amp; Querying</h3>
              <div class="tags">
                <span class="tag">SQL</span>
                <span class="tag">PostgreSQL</span>
                <span class="tag">BigQuery</span>
                <span class="tag">Excel / Power Query</span>
              </div>
            </div>
            <div class="skill-card">
              <h3>Visualization &amp; BI</h3>
              <div class="tags">
                <span class="tag">Power BI</span>
                <span class="tag">Tableau</span>
                <span class="tag">Looker Studio</span>
                <span class="tag">DAX</span>
              </div>
            </div>
            <div class="skill-card">
              <h3>Analysis &amp; Code</h3>
              <div class="tags">
                <span class="tag">Python</span>
                <span class="tag">pandas</span>
                <span class="tag">KPI Design</span>
                <span class="tag">A/B Testing</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== PROJECTS SECTION ===== -->
  <section class="content-section alt-bg" id="projects">
    <div class="container">
      <p class="section-eyebrow">Featured Work</p>
      <h2 class="section-title">Selected Analytics Projects</h2>
      <p class="section-lead">
        Case studies rebuilt with public or anonymized data to showcase SQL queries, dashboards, and measurable business outcomes.
      </p>

      <div class="projects-grid">
        <!-- Project 1 -->
        <article class="project-card">
          <div class="project-thumb">
            <img
              src="images/churn-dashboard.png"
              alt="Customer Churn Analysis Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload dashboard screenshot</span>
              <code>images/churn-dashboard.png</code>
            </div>
          </div>
          <div class="project-body">
            <h3>Customer Churn Analysis</h3>
            <p>
              Identified the top customer segments driving monthly churn and built an interactive Power BI dashboard tracking retention drivers.
            </p>
            <div class="tags">
              <span class="tag">SQL</span>
              <span class="tag">Power BI</span>
              <span class="tag">DAX</span>
            </div>
            <div class="project-links">
              <a href="files/churn-case-study.pdf" target="_blank" rel="noopener" class="link-btn pdf">PDF Report</a>
              <a href="https://github.com/zawyechris-007" target="_blank" rel="noopener" class="link-btn">GitHub Code</a>
            </div>
          </div>
        </article>

        <!-- Project 2 -->
        <article class="project-card">
          <div class="project-thumb">
            <img
              src="images/sales-dashboard.png"
              alt="Automated Monthly Sales Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload dashboard screenshot</span>
              <code>images/sales-dashboard.png</code>
            </div>
          </div>
          <div class="project-body">
            <h3>Automated Monthly Sales Dashboard</h3>
            <p>
              Streamlined monthly reporting across multiple regional spreadsheets using Power Query transformations and executive KPI cards.
            </p>
            <div class="tags">
              <span class="tag">Excel</span>
              <span class="tag">Power Query</span>
              <span class="tag">Pivot Tables</span>
            </div>
            <div class="project-links">
              <a href="files/sales-report.pdf" target="_blank" rel="noopener" class="link-btn pdf">PDF Export</a>
              <a href="https://github.com/zawyechris-007" target="_blank" rel="noopener" class="link-btn">GitHub Code</a>
            </div>
          </div>
        </article>

        <!-- Project 3 -->
        <article class="project-card">
          <div class="project-thumb">
            <img
              src="images/sql-report-cover.png"
              alt="E-Commerce SQL Cohort Analysis"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload report cover image</span>
              <code>images/sql-report-cover.png</code>
            </div>
          </div>
          <div class="project-body">
            <h3>Cohort &amp; Revenue SQL Case Study</h3>
            <p>
              Analyzed repeat purchase behavior using CTEs and window functions to pinpoint high-lifetime-value acquisition channels.
            </p>
            <div class="tags">
              <span class="tag">PostgreSQL</span>
              <span class="tag">Python</span>
              <span class="tag">Storytelling</span>
            </div>
            <div class="project-links">
              <a href="files/sql-case-study.pdf" target="_blank" rel="noopener" class="link-btn pdf">PDF Slides</a>
              <a href="https://github.com/zawyechris-007" target="_blank" rel="noopener" class="link-btn">GitHub Code</a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ===== EXPERIENCE & CERTIFICATES ===== -->
  <section class="content-section" id="experience">
    <div class="container">
      <p class="section-eyebrow">Career &amp; Credentials</p>
      <h2 class="section-title">Experience</h2>
      <p class="section-lead">Roles, key deliverables, and verified certifications.</p>

      <div class="timeline">
        <div class="timeline-item">
          <div class="timeline-meta">2023 – Present · [Company Name]</div>
          <h3>Data Analyst</h3>
          <ul>
            <li>Built automated KPI dashboards tracking weekly sales, margins, and operational bottlenecks.</li>
            <li>Wrote reusable SQL queries across multi-table reporting databases to support leadership reviews.</li>
            <li>Reduced manual spreadsheet prep time by consolidating recurring reports into refreshable templates.</li>
          </ul>
        </div>

        <div class="timeline-item">
          <div class="timeline-meta">2021 – 2023 · [Previous Company]</div>
          <h3>Junior Data / Reporting Analyst</h3>
          <ul>
            <li>Cleaned and validated monthly operational datasets across Excel and BI reporting tools.</li>
            <li>Partnered with department managers to define clear KPIs and monthly variance commentary.</li>
          </ul>
        </div>

        <div class="timeline-item">
          <div class="timeline-meta">Certification · [Year]</div>
          <h3>[Certification Name, e.g., Google Data Analytics / PL-300]</h3>
          <ul>
            <li>
              Credential PDF:
              <a href="files/certificate.pdf" target="_blank" rel="noopener" style="color: #7dd3fc; text-decoration: underline;">
                View Certificate (PDF)
              </a>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== GALLERY SECTION (Click screenshots to enlarge) ===== -->
  <section class="content-section alt-bg" id="gallery">
    <div class="container">
      <p class="section-eyebrow">Visuals</p>
      <h2 class="section-title">Dashboard Gallery</h2>
      <p class="section-lead">Click any dashboard preview to inspect it full screen.</p>

      <div class="gallery-grid">
        <div class="gallery-card" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/churn-dashboard.png"
              alt="Churn Overview Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <code>images/churn-dashboard.png</code>
            </div>
          </div>
          <div class="gallery-caption">Churn Overview Dashboard</div>
        </div>

        <div class="gallery-card" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/churn-kpi-view.png"
              alt="KPI Breakdown View"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <code>images/churn-kpi-view.png</code>
            </div>
          </div>
          <div class="gallery-caption">KPI Breakdown View</div>
        </div>

        <div class="gallery-card" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/sales-dashboard.png"
              alt="Monthly Sales Tracker"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <code>images/sales-dashboard.png</code>
            </div>
          </div>
          <div class="gallery-caption">Monthly Sales Tracker</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== CONTACT SECTION ===== -->
  <section class="content-section" id="contact">
    <div class="container">
      <div class="contact-card">
        <p class="section-eyebrow">Contact</p>
        <h2>Let's work together</h2>
        <p>
          Open to Data Analyst and BI roles, reporting automation projects, or connecting with fellow analysts.
        </p>
        <div class="hero-actions" style="margin-bottom: 0;">
          <!-- EDIT: Your email & LinkedIn URL -->
          <a href="mailto:you@example.com" class="btn btn-primary">Email Me</a>
          <a href="https://linkedin.com/in/your-profile" target="_blank" rel="noopener" class="btn btn-accent-outline">LinkedIn</a>
          <a href="https://github.com/zawyechris-007" target="_blank" rel="noopener" class="btn btn-ghost">GitHub</a>
        </div>
      </div>
    </div>
  </section>

  <footer>
    &copy; 2026 Your Full Name · Hosted on GitHub Pages
  </footer>

  <!-- Floating Back-to-Top Button -->
  <button class="back-to-top" id="backToTop" aria-label="Scroll back to top">&uarr;</button>

  <!-- Lightbox Modal -->
  <div class="lightbox" id="lightbox" onclick="closeLightbox(event)">
    <button class="lightbox-close" aria-label="Close preview">&times;</button>
    <img id="lightboxImg" src="" alt="Expanded dashboard preview" />
  </div>

  <script>
    // Mobile navigation toggle
    const navToggle = document.getElementById("navToggle");
    const navLinks = document.getElementById("navLinks");
    navToggle.addEventListener("click", () => navLinks.classList.toggle("open"));
    navLinks.querySelectorAll("a").forEach(link => {
      link.addEventListener("click", () => navLinks.classList.remove("open"));
    });

    // Back-to-top button
    document.getElementById("backToTop").addEventListener("click", () => {
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Gallery lightbox popup
    const lightbox = document.getElementById("lightbox");
    const lightboxImg = document.getElementById("lightboxImg");

    function openLightbox(card) {
      const img = card.querySelector("img");
      if (!img || img.style.display === "none") return;
      lightboxImg.src = img.src;
      lightboxImg.alt = img.alt;
      lightbox.classList.add("open");
    }

    function closeLightbox(event) {
      if (event.target.id === "lightbox" || event.target.classList.contains("lightbox-close")) {
        lightbox.classList.remove("open");
      }
    }

    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape") lightbox.classList.remove("open");
    });
  </script>
</body>
</html>
