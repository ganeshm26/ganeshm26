<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ganesh M | Network Support Engineer & Computer Engineering Portfolio</title>
  <meta name="description" content="Official Portfolio of Ganesh M — Diploma in Computer Engineering, Ramakrishna Mission Polytechnic College, Chennai. Networking, SD-WAN, IoT, Cybersecurity & IT Support." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-white: #ffffff;
      --bg-soft: #f8fafc;
      --bg-subtle: #f1f5f9;
      --primary: #0f4c81;
      --primary-light: #e0f2fe;
      --accent: #0284c7;
      --text-dark: #0f172a;
      --text-body: #334155;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 4px 10px -6px rgba(15, 23, 42, 0.04);
      --shadow-lg: 0 20px 35px -10px rgba(15, 23, 42, 0.12);
      --radius: 14px;
      --transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-white);
      color: var(--text-body);
      line-height: 1.65;
      overflow-x: hidden;
    }

    h1, h2, h3, h4 {
      font-family: 'Plus Jakarta Sans', sans-serif;
      color: var(--text-dark);
      line-height: 1.25;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1140px, 92%);
      margin: 0 auto;
    }

    /* Navigation */
    header.navbar {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 74px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      font-size: 1.2rem;
      color: var(--primary);
    }

    .brand-badge {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--primary), var(--accent));
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 1rem;
      font-weight: 800;
    }

    nav.nav-links {
      display: flex;
      align-items: center;
      gap: 28px;
    }

    nav.nav-links a {
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text-body);
      transition: var(--transition);
    }

    nav.nav-links a:hover {
      color: var(--accent);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 11px 22px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.92rem;
      cursor: pointer;
      transition: var(--transition);
      border: 1px solid transparent;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(15, 76, 129, 0.25);
    }

    .btn-primary:hover {
      background: #0c3d68;
      transform: translateY(-2px);
    }

    .btn-outline {
      background: #ffffff;
      color: var(--primary);
      border-color: var(--border);
    }

    .btn-outline:hover {
      border-color: var(--accent);
      background: var(--primary-light);
      transform: translateY(-2px);
    }

    .menu-toggle {
      display: none;
      background: none;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 1.2rem;
      cursor: pointer;
    }

    /* Hero Section */
    .hero {
      padding: 90px 0 70px;
      background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
      border-bottom: 1px solid var(--border);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.35fr 0.65fr;
      gap: 48px;
      align-items: center;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--primary-light);
      color: var(--primary);
      font-weight: 700;
      font-size: 0.82rem;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 20px;
      letter-spacing: 0.02em;
    }

    .hero h1 {
      font-size: clamp(2.4rem, 4.8vw, 3.6rem);
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 14px;
    }

    .hero h1 span {
      color: var(--accent);
    }

    .hero-subtitle {
      font-size: 1.12rem;
      color: var(--text-body);
      max-width: 620px;
      margin-bottom: 28px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-bottom: 36px;
    }

    .hero-meta {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
      padding-top: 24px;
      border-top: 1px solid var(--border);
    }

    .stat-value {
      font-size: 1.65rem;
      font-weight: 800;
      color: var(--primary);
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    .stat-label {
      font-size: 0.82rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    .profile-card {
      background: #ffffff;
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 32px 26px;
      box-shadow: var(--shadow-lg);
      text-align: center;
    }

    .avatar-circle {
      width: 112px;
      height: 112px;
      margin: 0 auto 18px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--primary), var(--accent));
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 2.3rem;
      font-weight: 800;
      box-shadow: 0 12px 24px rgba(2, 132, 199, 0.25);
    }

    .profile-card h3 {
      font-size: 1.3rem;
      margin-bottom: 4px;
    }

    .profile-role {
      font-size: 0.9rem;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 18px;
    }

    .quick-info {
      text-align: left;
      border-top: 1px solid var(--border);
      padding-top: 16px;
      display: grid;
      gap: 10px;
      font-size: 0.88rem;
    }

    .quick-info div {
      display: flex;
      justify-content: space-between;
      gap: 12px;
    }

    .quick-info span.label {
      color: var(--text-muted);
      font-weight: 500;
    }

    .quick-info span.val {
      color: var(--text-dark);
      font-weight: 600;
      text-align: right;
    }

    /* Sections */
    section {
      padding: 76px 0;
    }

    section.alt-bg {
      background: var(--bg-soft);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }

    .section-header {
      max-width: 680px;
      margin-bottom: 44px;
    }

    .section-tag {
      display: inline-block;
      color: var(--accent);
      font-size: 0.82rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 8px;
    }

    .section-header h2 {
      font-size: 2rem;
      font-weight: 800;
      margin-bottom: 10px;
    }

    .section-header p {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* Cards & Grids */
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .card {
      background: #ffffff;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px;
      box-shadow: var(--shadow-sm);
      transition: var(--transition);
    }

    .card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md);
      border-color: #cbd5e1;
    }

    .card h3 {
      font-size: 1.15rem;
      margin-bottom: 12px;
      color: var(--primary);
    }

    /* Tags / Badges */
    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    .pill {
      display: inline-block;
      background: var(--bg-subtle);
      color: var(--text-dark);
      border: 1px solid var(--border);
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      transition: var(--transition);
    }

    .pill:hover {
      background: var(--primary-light);
      color: var(--primary);
      border-color: #bae6fd;
    }

    /* Education Table */
    .table-wrap {
      overflow-x: auto;
      background: #ffffff;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow-sm);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      min-width: 620px;
    }

    th, td {
      padding: 16px 20px;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }

    th {
      background: var(--bg-soft);
      color: var(--primary);
      font-size: 0.86rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    tr:last-child td {
      border-bottom: none;
    }

    .score-badge {
      display: inline-block;
      background: #dcfce7;
      color: #166534;
      font-weight: 700;
      font-size: 0.84rem;
      padding: 4px 10px;
      border-radius: 999px;
    }

    /* Filter Bar for Projects */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 28px;
    }

    .filter-btn {
      padding: 8px 16px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: #ffffff;
      color: var(--text-body);
      font-size: 0.86rem;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
    }

    .filter-btn.active,
    .filter-btn:hover {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    .project-card {
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .project-type {
      display: inline-block;
      align-self: flex-start;
      background: var(--primary-light);
      color: var(--primary);
      font-size: 0.76rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 6px;
      margin-bottom: 14px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .project-card p {
      font-size: 0.94rem;
      margin-bottom: 16px;
      flex-grow: 1;
    }

    /* Lists */
    ul.clean-list {
      list-style: none;
      display: grid;
      gap: 10px;
    }

    ul.clean-list li {
      position: relative;
      padding-left: 20px;
      font-size: 0.94rem;
    }

    ul.clean-list li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: var(--accent);
      font-weight: 800;
    }

    /* Contact Section */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 28px;
    }

    .contact-item {
      display: flex;
      align-items: flex-start;
      gap: 14px;
      padding: 14px 0;
      border-bottom: 1px solid var(--border);
    }

    .contact-item:last-child {
      border-bottom: none;
    }

    .contact-icon {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      background: var(--primary-light);
      color: var(--primary);
      display: grid;
      place-items: center;
      font-size: 1.05rem;
      flex-shrink: 0;
    }

    .contact-label {
      font-size: 0.8rem;
      color: var(--text-muted);
      font-weight: 600;
      text-transform: uppercase;
    }

    .contact-value {
      font-size: 0.96rem;
      font-weight: 600;
      color: var(--text-dark);
      word-break: break-word;
    }

    footer {
      background: #ffffff;
      border-top: 1px solid var(--border);
      padding: 28px 0;
      text-align: center;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* Responsive */
    @media (max-width: 900px) {
      .hero-grid,
      .grid-3,
      .grid-2,
      .contact-grid {
        grid-template-columns: 1fr;
      }

      .hero {
        padding: 56px 0;
      }

      nav.nav-links {
        display: none;
        position: absolute;
        top: 74px;
        left: 0;
        right: 0;
        background: #ffffff;
        border-bottom: 1px solid var(--border);
        flex-direction: column;
        padding: 20px;
        gap: 16px;
        box-shadow: var(--shadow-md);
      }

      nav.nav-links.open {
        display: flex;
      }

      .menu-toggle {
        display: block;
      }
    }

    @media print {
      header.navbar, .hero-actions, .filter-bar {
        display: none !important;
      }
      body {
        background: #fff !important;
      }
      .card {
        box-shadow: none !important;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body>

  <!-- Navigation -->
  <header class="navbar">
    <div class="container nav-inner">
      <a href="#home" class="brand">
        <span class="brand-badge">GM</span>
        <span>GANESH M</span>
      </a>
      <button class="menu-toggle" aria-label="Toggle Menu" onclick="toggleMenu()">☰</button>
      <nav class="nav-links" id="navLinks">
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#certifications">Certifications</a>
        <a href="#contact" class="btn btn-primary" style="padding: 8px 16px;">Contact</a>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="hero" id="home">
    <div class="container hero-grid">
      <div>
        <span class="eyebrow">Diploma in Computer Engineering (2024–2027)</span>
        <h1>Hello, I'm <span>Ganesh M</span></h1>
        <p class="hero-subtitle">
          Motivated Computer Engineering diploma student with hands-on experience in networking, routing and switching, and IoT-based projects, including participation in a state-level hackathon. Seeking an entry-level <strong>Network Support Engineer</strong> or <strong>IT Support</strong> role.
        </p>
        <div class="hero-actions">
          <a href="#projects" class="btn btn-primary">Explore Projects</a>
          <a href="https://www.linkedin.com/in/ganesh-malappanavar-953167453" target="_blank" rel="noopener" class="btn btn-outline">LinkedIn Profile</a>
          <a href="https://github.com/ganeshm26" target="_blank" rel="noopener" class="btn btn-outline">GitHub</a>
        </div>
        <div class="hero-meta">
          <div>
            <div class="stat-value">85%</div>
            <div class="stat-label">Diploma Percentage</div>
          </div>
          <div>
            <div class="stat-value">3+</div>
            <div class="stat-label">Key Technical Projects</div>
          </div>
          <div>
            <div class="stat-value">6+</div>
            <div class="stat-label">Certifications Earned</div>
          </div>
        </div>
      </div>

      <aside class="profile-card">
        <div class="avatar-circle">GM</div>
        <h3>GANESH M</h3>
        <div class="profile-role">Network &amp; IT Support Aspirant</div>
        <div class="quick-info">
          <div>
            <span class="label">College</span>
            <span class="val">RKM Polytechnic, Chennai</span>
          </div>
          <div>
            <span class="label">Hometown</span>
            <span class="val">Dharwad, Karnataka</span>
          </div>
          <div>
            <span class="label">DOB</span>
            <span class="val">26-Feb-2008</span>
          </div>
          <div>
            <span class="label">Focus</span>
            <span class="val">Networking &amp; Cloud</span>
          </div>
          <div>
            <span class="label">Languages</span>
            <span class="val">KN • EN • HI • TA</span>
          </div>
        </div>
      </aside>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Profile Summary</span>
        <h2>About Me</h2>
        <p>Combining strong fundamentals in computer networking with practical IoT automation and problem-solving.</p>
      </div>
      <div class="grid-3">
        <div class="card">
          <h3>Career Objective</h3>
          <p>Quick learner with strong problem-solving and teamwork skills, aiming to contribute to organizational goals as a Network Support Engineer or IT Support specialist while continuously growing professionally.</p>
        </div>
        <div class="card">
          <h3>Areas of Interest</h3>
          <div class="pill-group">
            <span class="pill">Networking</span>
            <span class="pill">Cloud Technologies</span>
            <span class="pill">SD-WAN</span>
            <span class="pill">IoT Systems</span>
          </div>
        </div>
        <div class="card">
          <h3>Soft Skills &amp; Hobbies</h3>
          <div class="pill-group">
            <span class="pill">Teamwork</span>
            <span class="pill">Leadership</span>
            <span class="pill">Problem Solving</span>
            <span class="pill">Time Management</span>
            <span class="pill">Playing Cricket</span>
            <span class="pill">Listening to Music</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Education Section -->
  <section id="education" class="alt-bg">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Academic Background</span>
        <h2>Education</h2>
        <p>Consistent academic performance in Computer Engineering and foundational schooling.</p>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Course</th>
              <th>Name of the Institution</th>
              <th>Academic Year</th>
              <th>Percentage</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>Diploma in Computer Engineering</strong></td>
              <td>Ramakrishna Mission Polytechnic College, Mylapore, Chennai - 04</td>
              <td>2024–2027</td>
              <td><span class="score-badge">85%</span></td>
            </tr>
            <tr>
              <td><strong>SSLC</strong></td>
              <td>Dakshina Kannada Zilla Panchayat Government High School, Polali, KSEAB, Karnataka</td>
              <td>2023–2024</td>
              <td><span class="score-badge">66.72%</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- Technical Skills Section -->
  <section id="skills">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Core Competencies</span>
        <h2>Technical Skills</h2>
        <p>Hands-on familiarity across networking protocols, security fundamentals, IoT platforms, and industry simulation tools.</p>
      </div>
      <div class="grid-2">
        <div class="card">
          <h3>Networking &amp; Security</h3>
          <div class="pill-group">
            <span class="pill">IP Addressing</span>
            <span class="pill">Subnetting</span>
            <span class="pill">VLANs</span>
            <span class="pill">Static &amp; Dynamic Routing</span>
            <span class="pill">Switching</span>
            <span class="pill">DNS</span>
            <span class="pill">DHCP</span>
            <span class="pill">HTTP</span>
            <span class="pill">ACLs</span>
            <span class="pill">Firewall Rules</span>
            <span class="pill">CCNA</span>
          </div>
        </div>
        <div class="card">
          <h3>Technical Tools</h3>
          <div class="pill-group">
            <span class="pill">Cisco Packet Tracer</span>
            <span class="pill">GNS3</span>
            <span class="pill">PyCharm</span>
            <span class="pill">Visual Studio Code (VS Code)</span>
            <span class="pill">GitHub</span>
            <span class="pill">Arduino IDE</span>
            <span class="pill">Oracle VirtualBox</span>
          </div>
        </div>
        <div class="card">
          <h3>Operating Systems &amp; IoT</h3>
          <div class="pill-group">
            <span class="pill">Windows 10</span>
            <span class="pill">ESP32 (Basics)</span>
            <span class="pill">Arduino UNO Simulation</span>
          </div>
        </div>
        <div class="card">
          <h3>Programming &amp; Databases</h3>
          <div class="pill-group">
            <span class="pill">MySQL</span>
            <span class="pill">Python</span>
            <span class="pill">C Programming</span>
            <span class="pill">HTML</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Projects Section -->
  <section id="projects" class="alt-bg">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Portfolio Showcase</span>
        <h2>Projects</h2>
        <p>Filter projects by domain to explore networking, IoT automation, and web-based database work.</p>
      </div>

      <div class="filter-bar">
        <button class="filter-btn active" onclick="filterProjects('all', this)">All Projects</button>
        <button class="filter-btn" onclick="filterProjects('networking', this)">Networking</button>
        <button class="filter-btn" onclick="filterProjects('iot', this)">IoT &amp; Hardware</button>
        <button class="filter-btn" onclick="filterProjects('web', this)">Web &amp; Database</button>
      </div>

      <div class="grid-3" id="projectGrid">
        <article class="card project-card" data-category="networking">
          <span class="project-type">Hackathon (State Level)</span>
          <h3>SD-WAN (Software-Defined Wide Area Network)</h3>
          <p>Designed and implemented an SD-WAN architecture to optimize network connectivity, centralized control, and traffic routing across multiple branches. Enhanced network performance, reliability, and security through dynamic path selection and policy-based management.</p>
          <div class="pill-group">
            <span class="pill">SD-WAN</span>
            <span class="pill">Routing</span>
            <span class="pill">Security</span>
          </div>
        </article>

        <article class="card project-card" data-category="iot">
          <span class="project-type">Academic Project</span>
          <h3>Automatic Solar Panel Cleaning Machine</h3>
          <p>Built a cleaning machine using Arduino UNO R3 and ESP32 to monitor panel efficiency wirelessly via INA219, LDR, and DHT11 sensors. Automated a 12V mist spray pump and L298N-driven microfiber roller to clean on detecting power loss, restoring output with minimal water usage.</p>
          <div class="pill-group">
            <span class="pill">Arduino UNO R3</span>
            <span class="pill">ESP32</span>
            <span class="pill">Python</span>
            <span class="pill">C</span>
            <span class="pill">HTML</span>
          </div>
        </article>

        <article class="card project-card" data-category="web">
          <span class="project-type">Mini Project</span>
          <h3>Book Management System</h3>
          <p>Developed a web-based application to efficiently manage book inventory, records, issuing, and returns. Implemented database integration to store, search, and update book and member details accurately.</p>
          <div class="pill-group">
            <span class="pill">Python</span>
            <span class="pill">C</span>
            <span class="pill">HTML</span>
            <span class="pill">MySQL</span>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- Certifications, Co-Curricular & Awards -->
  <section id="certifications">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Credentials &amp; Growth</span>
        <h2>Certifications, Activities &amp; Awards</h2>
      </div>
      <div class="grid-3">
        <div class="card">
          <h3>Certifications</h3>
          <ul class="clean-list">
            <li>Information Network Cabling</li>
            <li>C Programming Training</li>
            <li>Cybersecurity</li>
            <li>IT Network System Administration</li>
            <li>AI (Intermediate)</li>
            <li>IoT (Internet of Things)</li>
          </ul>
        </div>
        <div class="card">
          <h3>Co-Curricular Activities</h3>
          <ul class="clean-list">
            <li>Attended "REC Class"</li>
            <li>Naan Mudhalvan Course: IT Network System Administrator</li>
            <li>Naan Mudhalvan Course: IT Infrastructure Cabling</li>
            <li>Naan Mudhalvan Course: Industrial Metaverse</li>
          </ul>
        </div>
        <div class="card">
          <h3>Awards &amp; Languages</h3>
          <ul class="clean-list" style="margin-bottom: 18px;">
            <li>Participated in a Hackathon Competition - State Level</li>
            <li>Cisco Certifications - Online</li>
            <li>Government Certification - Online</li>
          </ul>
          <h4 style="font-size: 0.92rem; color: var(--primary); margin-bottom: 8px;">Languages Known</h4>
          <div class="pill-group">
            <span class="pill">Kannada</span>
            <span class="pill">English</span>
            <span class="pill">Hindi</span>
            <span class="pill">Tamil</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="alt-bg">
    <div class="container">
      <div class="section-header">
        <span class="section-tag">Get In Touch</span>
        <h2>Contact Details</h2>
        <p>Open to entry-level Network Support Engineer and IT Support opportunities.</p>
      </div>
      <div class="contact-grid">
        <div class="card">
          <div class="contact-item">
            <div class="contact-icon">📞</div>
            <div>
              <div class="contact-label">Phone</div>
              <div class="contact-value"><a href="tel:+919900462596">+91 9900462596</a></div>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon">✉️</div>
            <div>
              <div class="contact-label">Email</div>
              <div class="contact-value"><a href="mailto:ganesh.m.2027@rkmshome.org">ganesh.m.2027@rkmshome.org</a></div>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon">📍</div>
            <div>
              <div class="contact-label">Address</div>
              <div class="contact-value">57, Naduvin Oni, Kambaraganavi, Dharwad, Hubballi Dist, Karnataka - 580007</div>
            </div>
          </div>
        </div>
        <div class="card" style="display: flex; flex-direction: column; justify-content: space-between;">
          <div>
            <h3>Connect Online</h3>
            <p style="color: var(--text-muted); font-size: 0.94rem; margin-bottom: 20px;">
              View my professional profile, networking journey, and repositories on LinkedIn and GitHub.
            </p>
            <div style="display: grid; gap: 12px;">
              <a href="https://www.linkedin.com/in/ganesh-malappanavar-953167453" target="_blank" rel="noopener" class="btn btn-primary">
                LinkedIn: ganesh-malappanavar-953167453
              </a>
              <a href="https://github.com/ganeshm26" target="_blank" rel="noopener" class="btn btn-outline">
                GitHub: github.com/ganeshm26
              </a>
            </div>
          </div>
          <p style="font-size: 0.84rem; color: var(--text-muted); margin-top: 22px;">
            Ready to download or print? Press <strong>Ctrl + P</strong> to save this portfolio as a clean PDF.
          </p>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      © 2026 Ganesh M | Computer Engineering Portfolio • Hosted on GitHub Pages
    </div>
  </footer>

  <script>
    function toggleMenu() {
      document.getElementById('navLinks').classList.toggle('open');
    }

    function filterProjects(category, btn) {
      document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.project-card').forEach(card => {
        if (category === 'all' || card.dataset.category === category) {
          card.style.display = 'flex';
        } else {
          card.style.display = 'none';
        }
      });
    }
  </script>
</body>
</html>
