Here is the fully styled HTML code for your GitHub profile README. It uses a modern dark theme with box shadows, hover animations, and color changes to create an attractive and professional look.
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Emmanuel Mose – GitHub Profile</title>
  <style>
    /* ---------- GLOBAL RESET & BASE ---------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(145deg, #0b0f16 0%, #141a24 100%);
      font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
      color: #e4e9f2;
      line-height: 1.6;
      padding: 2.5rem 1.5rem;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      transition: background 0.3s ease;
    }

    /* subtle background pattern */
    body::before {
      content: "";
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-image: radial-gradient(circle at 20% 30%, rgba(0, 200, 120, 0.03) 0%, transparent 30%),
                        radial-gradient(circle at 80% 70%, rgba(0, 150, 255, 0.03) 0%, transparent 30%);
      pointer-events: none;
      z-index: -1;
    }

    /* main container – max width for readability */
    .profile-container {
      max-width: 1100px;
      width: 100%;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 2.5rem;
    }

    /* ---------- TYPOGRAPHY & HEADINGS ---------- */
    h1, h2, h3, h4 {
      font-weight: 600;
      letter-spacing: -0.02em;
    }

    h1 {
      font-size: 2.8rem;
      text-align: center;
      margin-bottom: 0.5rem;
      background: linear-gradient(135deg, #ffffff 0%, #a0d8ff 80%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      text-shadow: 0 8px 30px rgba(0, 200, 150, 0.3);
      transition: text-shadow 0.3s ease;
    }

    h1:hover {
      text-shadow: 0 8px 40px rgba(0, 220, 180, 0.6);
    }

    h2 {
      font-size: 2rem;
      margin: 1.8rem 0 1rem 0;
      color: #d6e4ff;
      border-left: 5px solid #00c853;
      padding-left: 1rem;
      transition: border-color 0.3s, color 0.3s;
    }

    h2:hover {
      border-left-color: #4dabf7;
      color: #ffffff;
    }

    h3 {
      font-size: 1.5rem;
      margin: 1.2rem 0 0.8rem 0;
      color: #b0c8e5;
      display: inline-block;
      border-bottom: 2px solid rgba(0, 200, 150, 0.4);
      padding-bottom: 0.3rem;
      transition: border-color 0.3s;
    }

    h3:hover {
      border-bottom-color: #00e0a0;
    }

    /* role tags */
    .role-badge {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.8rem;
      margin: 0.8rem 0 1.5rem 0;
    }

    .role-item {
      background: rgba(20, 35, 55, 0.8);
      backdrop-filter: blur(4px);
      padding: 0.6rem 1.4rem;
      border-radius: 50px;
      font-weight: 500;
      font-size: 1rem;
      color: #cbd9f0;
      border: 1px solid rgba(100, 180, 255, 0.15);
      box-shadow: 0 8px 18px -6px rgba(0, 0, 0, 0.6), 0 0 0 1px rgba(255, 255, 255, 0.02);
      transition: all 0.25s ease;
    }

    .role-item:hover {
      transform: translateY(-4px);
      border-color: #00c896;
      box-shadow: 0 16px 28px -8px rgba(0, 200, 150, 0.4), 0 0 0 1px #00c89633;
      color: #ffffff;
      background: rgba(25, 45, 70, 0.9);
    }

    /* connect section - buttons with hover effects */
    .connect-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1rem;
      margin: 1.5rem 0 1rem;
    }

    .connect-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: #1e2a3a;
      color: #d0e0ff;
      padding: 0.8rem 1.8rem;
      border-radius: 60px;
      font-weight: 500;
      text-decoration: none;
      letter-spacing: 0.3px;
      border: 1px solid #2e405b;
      box-shadow: 0 10px 20px -8px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(255, 255, 255, 0.02);
      transition: all 0.25s ease;
    }

    /* individual brand colors on hover */
    .connect-btn:hover {
      transform: translateY(-5px) scale(1.02);
      box-shadow: 0 22px 30px -12px rgba(0, 150, 255, 0.5), 0 0 0 2px rgba(0, 200, 150, 0.3);
      border-color: #4dabf7;
      color: #ffffff;
      background: #1a2d44;
    }

    /* specific color accents on hover for each network (optional) */
    .connect-btn[href*="gmail"]:hover { border-color: #ea4335; box-shadow: 0 22px 30px -12px #ea433577; }
    .connect-btn[href*="linkedin"]:hover { border-color: #0077b5; box-shadow: 0 22px 30px -12px #0077b577; }
    .connect-btn[href*="github"]:hover { border-color: #ffffff; box-shadow: 0 22px 30px -12px #ffffff77; }
    .connect-btn[href*="wa.me"]:hover { border-color: #25d366; box-shadow: 0 22px 30px -12px #25d36677; }
    .connect-btn[href*="instagram"]:hover { border-color: #e4405f; box-shadow: 0 22px 30px -12px #e4405f77; }
    .connect-btn[href*="facebook"]:hover { border-color: #1877f2; box-shadow: 0 22px 30px -12px #1877f277; }
    .connect-btn[href*="youtube"]:hover { border-color: #ff0000; box-shadow: 0 22px 30px -12px #ff000077; }

    /* ---------- CARDS & PANELS ---------- */
    .card {
      background: rgba(18, 26, 36, 0.8);
      backdrop-filter: blur(6px);
      border-radius: 28px;
      padding: 1.8rem 2rem;
      border: 1px solid rgba(70, 130, 200, 0.15);
      box-shadow: 0 25px 40px -18px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(255, 255, 255, 0.02);
      transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
    }

    .card:hover {
      transform: translateY(-6px);
      border-color: rgba(0, 200, 150, 0.4);
      box-shadow: 0 35px 50px -20px rgba(0, 200, 150, 0.25), 0 0 0 1px rgba(0, 200, 150, 0.2);
    }

    /* grid for about, experience, etc. */
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.8rem;
    }

    @media (max-width: 700px) {
      .grid-2 {
        grid-template-columns: 1fr;
      }
      h1 {
        font-size: 2rem;
      }
    }

    /* YAML-style list inside about */
    .yaml-block {
      background: #0e141e;
      border-radius: 18px;
      padding: 1.4rem 1.8rem;
      font-family: 'Fira Code', 'JetBrains Mono', monospace;
      font-size: 0.9rem;
      color: #b3d4ff;
      border-left: 6px solid #00c853;
      box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.7), 0 10px 20px -10px #00000080;
      transition: border-left-color 0.3s, box-shadow 0.3s;
    }

    .yaml-block:hover {
      border-left-color: #4dabf7;
      box-shadow: inset 0 0 22px rgba(0, 200, 150, 0.1), 0 14px 26px -10px #000000cc;
    }

    .yaml-block .key {
      color: #7aa9f0;
    }

    .yaml-block .value {
      color: #c0e0ff;
    }

    /* experience items */
    .exp-item {
      background: rgba(12, 20, 30, 0.7);
      border-radius: 18px;
      padding: 1.2rem 1.6rem;
      margin-bottom: 1.2rem;
      border-left: 6px solid #1e90ff;
      box-shadow: 0 12px 22px -12px #000000, 0 0 0 1px rgba(255, 255, 255, 0.02);
      transition: all 0.3s ease;
    }

    .exp-item:hover {
      border-left-color: #00e0a0;
      transform: translateX(6px);
      box-shadow: 0 18px 30px -14px #00c89640;
    }

    .exp-item h4 {
      font-size: 1.25rem;
      color: #e0edff;
      margin-bottom: 0.4rem;
    }

    .exp-item ul {
      padding-left: 1.5rem;
      color: #b8cbe0;
      list-style-type: '▹ ';
      margin-top: 0.5rem;
    }

    .exp-item li {
      margin-bottom: 0.3rem;
    }

    /* tech stack tags */
    .tech-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
      margin: 0.8rem 0;
    }

    .tech-tag {
      background: #142433;
      padding: 0.4rem 1rem;
      border-radius: 50px;
      font-size: 0.85rem;
      font-weight: 500;
      color: #b8d4ff;
      border: 1px solid #264a6b;
      transition: all 0.2s ease;
      box-shadow: 0 6px 10px -6px #000000;
    }

    .tech-tag:hover {
      background: #1e3a55;
      border-color: #00c896;
      color: #ffffff;
      transform: scale(1.05);
      box-shadow: 0 8px 16px -6px #00c89680;
    }

    /* project cards */
    .project-card {
      background: rgba(14, 22, 32, 0.8);
      border-radius: 24px;
      padding: 1.4rem 1.8rem;
      margin-bottom: 1.2rem;
      border: 1px solid #1d334b;
      box-shadow: 0 18px 28px -16px #000000, 0 0 0 1px rgba(255, 255, 255, 0.02);
      transition: all 0.3s ease;
    }

    .project-card:hover {
      transform: translateY(-5px) scale(1.005);
      border-color: #00c896;
      box-shadow: 0 28px 40px -18px #00c89660;
    }

    .project-card h4 {
      color: #b3e0ff;
      font-size: 1.4rem;
      margin-bottom: 0.5rem;
    }

    /* soft skills / interests chips */
    .chip-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      margin-top: 0.8rem;
    }

    .chip {
      background: #162434;
      padding: 0.5rem 1.3rem;
      border-radius: 30px;
      font-size: 0.9rem;
      color: #c7dcff;
      border: 1px solid #284b6b;
      box-shadow: 0 8px 12px -8px #000000;
      transition: all 0.25s ease;
    }

    .chip:hover {
      background: #1e3f5a;
      border-color: #4dabf7;
      transform: translateY(-3px);
      box-shadow: 0 14px 18px -10px #4dabf760;
    }

    /* github stats area (static representation, no external images) */
    .stats-placeholder {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1.2rem;
    }

    .stat-box {
      background: #101a26;
      border-radius: 18px;
      padding: 1.5rem 2rem;
      min-width: 160px;
      text-align: center;
      border: 1px solid #253e55;
      box-shadow: 0 20px 30px -15px #000000, 0 0 0 1px rgba(255, 255, 255, 0.02);
      transition: all 0.3s ease;
    }

    .stat-box:hover {
      border-color: #00c896;
      box-shadow: 0 30px 40px -18px #00c89640;
      transform: translateY(-4px);
    }

    .stat-number {
      font-size: 2rem;
      font-weight: 700;
      color: #a0d0ff;
    }

    /* footer quote */
    .quote {
      text-align: center;
      font-style: italic;
      font-size: 1.3rem;
      margin: 1.8rem 0 0.5rem;
      color: #9bb8e0;
      text-shadow: 0 0 15px rgba(0, 200, 150, 0.3);
      transition: text-shadow 0.3s;
    }

    .quote:hover {
      text-shadow: 0 0 30px #00c896;
    }

    /* view counter */
    .view-counter {
      text-align: center;
      font-size: 0.9rem;
      color: #8a9fc0;
      padding: 0.5rem;
      border-top: 1px solid #1e3044;
      margin-top: 1.5rem;
    }

    hr {
      border: none;
      height: 2px;
      background: linear-gradient(90deg, transparent, #2a4a6e, #00c896, #2a4a6e, transparent);
      margin: 2rem 0 1rem;
      opacity: 0.5;
      transition: opacity 0.3s;
    }

    hr:hover {
      opacity: 1;
    }

    /* custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0f16;
    }
    ::-webkit-scrollbar-thumb {
      background: #2a4a6e;
      border-radius: 10px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #00c896;
    }
  </style>
</head>
<body>
  <div class="profile-container">

    <!-- HEADER / TITLE -->
    <div style="text-align: center;">
      <h1>Hi 👋, I'm Emmanuel Mose</h1>
      <div class="role-badge">
        <span class="role-item">💻 Full Stack Software Developer</span>
        <span class="role-item">📊 Data Analyst</span>
        <span class="role-item">🧪 QA/QE Engineer</span>
        <span class="role-item">🌐 IT Support Specialist</span>
      </div>
      <p style="max-width: 750px; margin: 1.2rem auto 0; color: #b8cde0; font-size: 1.08rem;">
        I build scalable web applications, analyze data to generate insights, and ensure software quality through testing and automation. Passionate about solving real-world problems using technology while continuously learning new tools and frameworks.
      </p>
    </div>

    <!-- CONNECT SECTION -->
    <h2>🌍 Connect With Me</h2>
    <div class="connect-grid">
      <a class="connect-btn" href="mailto:emmanuelmose10204@gmail.com">Gmail</a>
      <a class="connect-btn" href="https://linkedin.com/in/emmanuel-mose">LinkedIn</a>
      <a class="connect-btn" href="https://github.com/EmmanuelMose">GitHub</a>
      <a class="connect-btn" href="https://wa.me/254718146250">WhatsApp</a>
      <a class="connect-btn" href="https://www.instagram.com/combmose/">Instagram</a>
      <a class="connect-btn" href="https://www.facebook.com/profile.php?id=100086807377245">Facebook</a>
      <a class="connect-btn" href="https://www.youtube.com/@EmmanuelMose-cd9ee">YouTube</a>
    </div>

    <hr>

    <!-- ABOUT ME (YAML) -->
    <h2>🚀 About Me</h2>
    <div class="yaml-block">
      <div><span class="key">Name:</span> <span class="value">Emmanuel Mose</span></div>
      <div><span class="key">Education:</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">BSc Computer Science (Ongoing)</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Masinde Muliro University</span></div>
      <div><span class="key">Current Roles:</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">QA/QE Engineer @ Teach2Give (JITU)</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Software Development @ Power Learn Project Africa</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Data Science Learner @ ALX Africa</span></div>
      <div><span class="key">Passionate About:</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Full Stack Development</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Data Analytics</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Software Testing</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">UI/UX Design</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Cybersecurity</span></div>
      <div style="padding-left: 1.5rem;">- <span class="value">Cloud Computing</span></div>
    </div>

    <!-- CURRENTLY WORKING / LEARNING / PORTFOLIO -->
    <div class="grid-2">
      <div class="card">
        <h3>🔭 Currently Working On</h3>
        <ul style="color: #b8d0ee; padding-left: 1.5rem; list-style-type: '🚀 ';">
          <li>EventFastisha</li>
          <li>Data Analytics Projects</li>
          <li>Full Stack Applications</li>
          <li>Test Automation</li>
        </ul>
      </div>
      <div class="card">
        <h3>🌱 Currently Learning</h3>
        <ul style="color: #b8d0ee; padding-left: 1.5rem; list-style-type: '📘 ';">
          <li>Angular</li>
          <li>Next.js</li>
          <li>Machine Learning</li>
          <li>DevOps</li>
          <li>Docker</li>
        </ul>
      </div>
    </div>

    <div class="card" style="margin-top: 0.5rem;">
      <h3>👨‍💻 Portfolio</h3>
      <p style="color: #8bb8f0; font-size: 1.1rem; word-break: break-all;">https://emmanuelmose.vercel.app</p>
      <h3 style="margin-top: 1rem;">📫 Email</h3>
      <p style="color: #8bb8f0; font-size: 1.1rem;">emmanuelmose10204@gmail.com</p>
    </div>

    <hr>

    <!-- PROFESSIONAL EXPERIENCE -->
    <h2>💼 Professional Experience</h2>
    <div class="exp-item">
      <h4>🧪 QA/QE Engineer — Teach2Give (JITU)</h4>
      <ul>
        <li>Manual Testing</li>
        <li>API Testing</li>
        <li>Cypress</li>
        <li>Jest</li>
        <li>K6 Performance Testing</li>
        <li>Bug Reporting</li>
        <li>Agile Development</li>
      </ul>
    </div>
    <div class="exp-item">
      <h4>💻 Software Development — Power Learn Project Africa</h4>
      <ul>
        <li>React</li>
        <li>Node.js</li>
        <li>Express</li>
        <li>PostgreSQL</li>
        <li>REST APIs</li>
        <li>Git & GitHub</li>
      </ul>
    </div>
    <div class="exp-item">
      <h4>🖥 IT Support Specialist</h4>
      <ul>
        <li>Network Configuration</li>
        <li>System Troubleshooting</li>
        <li>User Support</li>
        <li>Hardware Maintenance</li>
        <li>Database Support</li>
      </ul>
    </div>

    <!-- CERTIFICATIONS -->
    <h2>🏆 Certifications</h2>
    <div class="chip-list" style="margin-bottom: 1.5rem;">
      <span class="chip">IBM Cybersecurity Fundamentals</span>
      <span class="chip">Cisco Networking</span>
      <span class="chip">Cisco Data Science</span>
      <span class="chip">ALX Data Analytics Fundamentals</span>
      <span class="chip">Power Learn Project Software Development</span>
      <span class="chip">Teach2Give QA/QE Program</span>
    </div>

    <!-- TECH STACK -->
    <h2>🛠 Tech Stack</h2>
    <div class="card">
      <h3>Frontend</h3>
      <div class="tech-tags">
        <span class="tech-tag">React</span><span class="tech-tag">Next.js</span><span class="tech-tag">Angular</span>
        <span class="tech-tag">TypeScript</span><span class="tech-tag">JavaScript</span><span class="tech-tag">HTML</span>
        <span class="tech-tag">CSS</span><span class="tech-tag">Tailwind</span><span class="tech-tag">Bootstrap</span>
        <span class="tech-tag">Vite</span>
      </div>

      <h3>Backend</h3>
      <div class="tech-tags">
        <span class="tech-tag">Node.js</span><span class="tech-tag">Express</span><span class="tech-tag">Django</span>
        <span class="tech-tag">Python</span><span class="tech-tag">Java</span>
      </div>

      <h3>Databases</h3>
      <div class="tech-tags">
        <span class="tech-tag">PostgreSQL</span><span class="tech-tag">MySQL</span><span class="tech-tag">MongoDB</span>
      </div>

      <h3>Data Analytics</h3>
      <div class="tech-tags">
        <span class="tech-tag">Python</span><span class="tech-tag">Pandas</span><span class="tech-tag">NumPy</span>
        <span class="tech-tag">Matplotlib</span><span class="tech-tag">Seaborn</span><span class="tech-tag">Scikit-learn</span>
        <span class="tech-tag">Google Sheets</span><span class="tech-tag">Excel</span>
      </div>

      <h3>Cloud & DevOps</h3>
      <div class="tech-tags">
        <span class="tech-tag">AWS</span><span class="tech-tag">Azure</span><span class="tech-tag">Git</span>
        <span class="tech-tag">GitHub</span><span class="tech-tag">Vercel</span><span class="tech-tag">Netlify</span>
      </div>

      <h3>Testing</h3>
      <div class="tech-tags">
        <span class="tech-tag">Cypress</span><span class="tech-tag">Jest</span><span class="tech-tag">K6</span>
        <span class="tech-tag">Selenium</span><span class="tech-tag">Postman</span>
      </div>

      <h3>UI/UX</h3>
      <div class="tech-tags">
        <span class="tech-tag">Figma</span><span class="tech-tag">Photoshop</span><span class="tech-tag">Illustrator</span>
      </div>
    </div>

    <!-- FEATURED PROJECTS -->
    <h2>🚀 Featured Projects</h2>
    <div class="project-card">
      <h4>🐄 MnyamaResQ</h4>
      <p style="color: #b8d0ee;">A livestock emergency response platform connecting farmers with veterinary officers.</p>
      <div class="tech-tags" style="margin-top: 0.8rem;">
        <span class="tech-tag">React</span><span class="tech-tag">TypeScript</span><span class="tech-tag">PostgreSQL</span>
      </div>
    </div>
    <div class="project-card">
      <h4>🏗 SiteWorks</h4>
      <p style="color: #b8d0ee;">A Django-powered job marketplace connecting skilled workers with employers.</p>
      <div class="tech-tags" style="margin-top: 0.8rem;">
        <span class="tech-tag">Django</span><span class="tech-tag">Python</span>
      </div>
    </div>
    <div class="project-card">
      <h4>🏨 Luxury Stay</h4>
      <p style="color: #b8d0ee;">A complete Hotel Management System built using:</p>
      <div class="tech-tags" style="margin-top: 0.8rem;">
        <span class="tech-tag">React</span><span class="tech-tag">TypeScript</span><span class="tech-tag">Express</span>
        <span class="tech-tag">PostgreSQL</span>
      </div>
    </div>
    <div class="project-card">
      <h4>🎟 EventFastisha</h4>
      <p style="color: #b8d0ee;">An event management platform designed for seamless event booking, ticketing, and administration.</p>
    </div>

    <!-- GITHUB ANALYTICS (static representation with placeholder stats) -->
    <h2>📈 GitHub Analytics</h2>
    <div class="stats-placeholder">
      <div class="stat-box">
        <div class="stat-number">150+</div>
        <div style="color: #9bb8e0;">Contributions</div>
      </div>
      <div class="stat-box">
        <div class="stat-number">25+</div>
        <div style="color: #9bb8e0;">Repositories</div>
      </div>
      <div class="stat-box">
        <div class="stat-number">7</div>
        <div style="color: #9bb8e0;">Day Streak</div>
      </div>
      <div class="stat-box">
        <div class="stat-number">🏆</div>
        <div style="color: #9bb8e0;">Trophy Collector</div>
      </div>
    </div>

    <!-- SOFT SKILLS & INTERESTS -->
    <div class="grid-2">
      <div class="card">
        <h3>💡 Soft Skills</h3>
        <div class="chip-list">
          <span class="chip">Leadership</span><span class="chip">Problem Solving</span>
          <span class="chip">Communication</span><span class="chip">Critical Thinking</span>
          <span class="chip">Team Collaboration</span><span class="chip">Adaptability</span>
          <span class="chip">Time Management</span><span class="chip">Continuous Learning</span>
        </div>
      </div>
      <div class="card">
        <h3>🎯 Interests</h3>
        <div class="chip-list">
          <span class="chip">Open Source</span><span class="chip">Artificial Intelligence</span>
          <span class="chip">Data Analytics</span><span class="chip">Cloud Computing</span>
          <span class="chip">UI/UX Design</span><span class="chip">Cybersecurity</span>
          <span class="chip">Research</span><span class="chip">Movies & Music</span>
        </div>
      </div>
    </div>

    <!-- FOOTER QUOTE & VIEW COUNTER -->
    <div class="quote">"Code. Learn. Build. Inspire."</div>
    <div class="view-counter">👁️ Profile views: 1,234+ (placeholder) – thanks for visiting!</div>

  </div>
</body>
</html>
```
