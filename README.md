
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8"/>
<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&family=DM+Sans:wght@300;400;500;600&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: #f9f9f7;
    color: #1a1a1a;
    padding: 24px;
    font-size: 14px;
    line-height: 1.6;
  }

  .readme {
    max-width: 760px;
    margin: 0 auto;
    background: #fff;
    border: 1px solid #e8e8e4;
    border-radius: 12px;
    overflow: hidden;
  }

  /* HEADER */
  .header {
    background: #0c0c0c;
    padding: 52px 48px 44px;
    position: relative;
    overflow: hidden;
  }
  .header::before {
    content: '';
    position: absolute;
    bottom: -60px; right: -60px;
    width: 200px; height: 200px;
    background: radial-gradient(circle, rgba(0,200,212,0.12) 0%, transparent 70%);
    border-radius: 50%;
  }
  .header-name {
    font-family: 'DM Mono', monospace;
    font-size: 32px;
    font-weight: 500;
    color: #ffffff;
    letter-spacing: -0.5px;
    margin-bottom: 6px;
  }
  .header-title {
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 300;
    color: #7a9aa8;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 28px;
  }
  .header-tagline {
    font-size: 13.5px;
    color: #8a8a8a;
    font-weight: 300;
    max-width: 420px;
    line-height: 1.7;
    margin-bottom: 32px;
  }

  /* BUTTONS */
  .btn-row {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
  }
  .btn {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    padding: 9px 18px;
    border-radius: 6px;
    font-family: 'DM Mono', monospace;
    font-size: 11.5px;
    font-weight: 400;
    letter-spacing: 0.3px;
    text-decoration: none;
    transition: all 0.18s ease;
    cursor: pointer;
    border: none;
  }
  .btn-primary {
    background: #ffffff;
    color: #0c0c0c;
  }
  .btn-primary:hover { background: #e0fafb; }

  .btn-outline {
    background: transparent;
    color: #aaaaaa;
    border: 1px solid #2e2e2e;
  }
  .btn-outline:hover { border-color: #555; color: #ddd; }

  .btn-icon {
    width: 16px; height: 16px;
    flex-shrink: 0;
  }

  /* BODY */
  .body {
    padding: 40px 48px;
  }

  /* SECTION */
  .section {
    margin-bottom: 40px;
  }
  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    font-weight: 500;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: #b0b0b0;
    margin-bottom: 18px;
  }

  /* ABOUT TABLE */
  .about-table {
    width: 100%;
    border-collapse: collapse;
  }
  .about-table tr {
    border-bottom: 1px solid #f0f0ec;
  }
  .about-table tr:last-child { border-bottom: none; }
  .about-table td {
    padding: 10px 0;
    font-size: 13.5px;
    vertical-align: top;
  }
  .about-table td:first-child {
    font-family: 'DM Mono', monospace;
    font-size: 11.5px;
    color: #888;
    width: 160px;
    padding-right: 16px;
    padding-top: 12px;
  }
  .about-table td:last-child {
    color: #333;
    font-weight: 300;
    line-height: 1.65;
    padding-top: 11px;
  }

  /* TECH STACK */
  .tech-group {
    margin-bottom: 20px;
  }
  .tech-group-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: #c0c0bc;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    margin-bottom: 10px;
  }
  .tech-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .tech-pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 13px;
    background: #f5f5f2;
    border: 1px solid #eaeae6;
    border-radius: 5px;
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    color: #444;
    font-weight: 400;
  }
  .tech-pill .em {
    font-size: 14px;
    line-height: 1;
  }

  /* PROJECTS */
  .project-card {
    border: 1px solid #ebebE7;
    border-radius: 8px;
    padding: 22px 24px;
    margin-bottom: 14px;
    transition: border-color 0.15s;
    position: relative;
  }
  .project-card:hover { border-color: #c8c8c0; }
  .project-card::before {
    content: '';
    position: absolute;
    left: 0; top: 12px; bottom: 12px;
    width: 2px;
    background: #00c8d4;
    border-radius: 0 2px 2px 0;
  }
  .project-name {
    font-family: 'DM Mono', monospace;
    font-size: 14px;
    font-weight: 500;
    color: #1a1a1a;
    margin-bottom: 4px;
  }
  .project-sub {
    font-size: 11px;
    color: #aaa;
    letter-spacing: 1px;
    text-transform: uppercase;
    font-family: 'DM Mono', monospace;
    margin-bottom: 10px;
  }
  .project-desc {
    font-size: 13px;
    color: #555;
    font-weight: 300;
    line-height: 1.65;
    margin-bottom: 14px;
  }
  .tag-row {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .tag {
    font-family: 'DM Mono', monospace;
    font-size: 10.5px;
    color: #888;
    background: #f5f5f2;
    padding: 3px 9px;
    border-radius: 3px;
    border: 1px solid #ebebE7;
  }

  /* PRINCIPLES */
  .principle-block {
    background: #0c0c0c;
    border-radius: 8px;
    padding: 24px 28px;
    font-family: 'DM Mono', monospace;
    font-size: 12.5px;
    color: #888;
    line-height: 2.1;
  }
  .principle-block span.accent {
    color: #00c8d4;
  }
  .principle-block span.white {
    color: #ccc;
  }

  /* DIVIDER */
  hr {
    border: none;
    border-top: 1px solid #f0f0ec;
    margin: 0 0 36px;
  }

  /* FOOTER */
  .footer {
    background: #0c0c0c;
    padding: 24px 48px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .footer-quote {
    font-family: 'DM Mono', monospace;
    font-size: 10.5px;
    color: #444;
    max-width: 480px;
    line-height: 1.6;
  }
  .footer-quote em {
    color: #555;
  }

  /* Copy badge */
  .copy-note {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: #888;
    background: #1a1a1a;
    border: 1px solid #2a2a2a;
    padding: 5px 12px;
    border-radius: 4px;
    white-space: nowrap;
  }
</style>
</head>
<body>
<div class="readme">

  <!-- HEADER -->
  <div class="header">
    <div class="header-name">Dhanush Atmakuri</div>
    <div class="header-title">AI Systems Engineer · Full Stack Architect</div>
    <div class="header-tagline">Building AI-powered systems at scale. Operating at the full depth of the stack — from model pipelines down to product experience.</div>

    <div class="btn-row">
      <a class="btn btn-primary" href="https://dhanush-portfolio-self.vercel.app/">
        <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
        Portfolio
      </a>
      <a class="btn btn-outline" href="https://linkedin.com/in/dhanush1376/">
        <svg class="btn-icon" viewBox="0 0 24 24" fill="currentColor"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
        LinkedIn
      </a>
      <a class="btn btn-outline" href="mailto:dhanush1376@gmail.com">
        <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
        Email
      </a>
    </div>
  </div>

  <!-- BODY -->
  <div class="body">

    <!-- ABOUT -->
    <div class="section">
      <div class="section-label">About</div>
      <table class="about-table">
        <tr>
          <td>AI Engineering</td>
          <td>LLM pipelines, OCR/NLP automation, adaptive inference systems</td>
        </tr>
        <tr>
          <td>Architecture</td>
          <td>Scalable backends, real-time infrastructure, clean API design</td>
        </tr>
        <tr>
          <td>Performance</td>
          <td>Latency-aware design, efficient data flow, production reliability</td>
        </tr>
        <tr>
          <td>Product Thinking</td>
          <td>Building for real users, not just demos</td>
        </tr>
      </table>
    </div>

    <hr/>

    <!-- TECH STACK -->
    <div class="section">
      <div class="section-label">Tech Stack</div>

      <div class="tech-group">
        <div class="tech-group-label">Languages</div>
        <div class="tech-row">
          <span class="tech-pill"><span class="em">🐍</span> Python</span>
          <span class="tech-pill"><span class="em">🟨</span> JavaScript</span>
          <span class="tech-pill"><span class="em">☕</span> Java</span>
          <span class="tech-pill"><span class="em">⚙️</span> C++</span>
        </div>
      </div>

      <div class="tech-group">
        <div class="tech-group-label">Frontend</div>
        <div class="tech-row">
          <span class="tech-pill"><span class="em">⚛️</span> React</span>
          <span class="tech-pill"><span class="em">🌊</span> Tailwind CSS</span>
          <span class="tech-pill"><span class="em">🌐</span> HTML5</span>
          <span class="tech-pill"><span class="em">🎨</span> CSS3</span>
        </div>
      </div>

      <div class="tech-group">
        <div class="tech-group-label">Backend & Infra</div>
        <div class="tech-row">
          <span class="tech-pill"><span class="em">🟢</span> Node.js</span>
          <span class="tech-pill"><span class="em">🐬</span> MySQL</span>
          <span class="tech-pill"><span class="em">▲</span> Vercel</span>
          <span class="tech-pill"><span class="em">🌿</span> Git</span>
        </div>
      </div>
    </div>

    <hr/>

    <!-- PROJECTS -->
    <div class="section">
      <div class="section-label">Projects</div>

      <div class="project-card">
        <div class="project-name">TutorBoard</div>
        <div class="project-sub">AI Learning Engine</div>
        <div class="project-desc">AI-powered system that generates dynamic visual explanations from natural language queries. Built for clarity over speed — adapts to user intent, applies structured reasoning, and renders multi-step breakdowns visually.</div>
        <div class="tag-row">
          <span class="tag">Python</span>
          <span class="tag">React</span>
          <span class="tag">LLM</span>
          <span class="tag">Adaptive UI</span>
        </div>
      </div>

      <div class="project-card">
        <div class="project-name">hLPU Platform</div>
        <div class="project-sub">Mentorship & Hiring Ecosystem</div>
        <div class="project-desc">Scalable platform connecting students with alumni for mentorship, hiring, and structured growth. Includes real-time communication, role-based workflows, and matching algorithms designed for network-scale adoption.</div>
        <div class="tag-row">
          <span class="tag">Node.js</span>
          <span class="tag">React</span>
          <span class="tag">MySQL</span>
          <span class="tag">Real-time Systems</span>
        </div>
      </div>

      <div class="project-card">
        <div class="project-name">AI Invoice Intelligence</div>
        <div class="project-sub">Document Automation Pipeline</div>
        <div class="project-desc">OCR + NLP pipeline that converts unstructured invoice documents into structured, automation-ready data. Handles diverse input formats with high field-extraction accuracy and feeds directly into downstream workflow automation.</div>
        <div class="tag-row">
          <span class="tag">Python</span>
          <span class="tag">OCR</span>
          <span class="tag">NLP</span>
          <span class="tag">Pipeline Architecture</span>
        </div>
      </div>
    </div>

    <hr/>

    <!-- PRINCIPLES -->
    <div class="section" style="margin-bottom:0">
      <div class="section-label">Principles</div>
      <div class="principle-block">
        <div><span class="accent">Systems</span> <span class="white">&gt; Features</span> &nbsp;&nbsp;—&nbsp;&nbsp; A well-designed system outlives any single feature</div>
        <div><span class="accent">Clarity</span> <span class="white">&gt; Complexity</span> &nbsp;&nbsp;—&nbsp;&nbsp; If it needs a long explanation, redesign it</div>
        <div><span class="accent">Execution</span> <span class="white">&gt; Ideas</span> &nbsp;&nbsp;—&nbsp;&nbsp; Ideas are cheap; working systems are not</div>
      </div>
    </div>

  </div>

  <!-- FOOTER -->
  <div class="footer">
    <div class="footer-quote">
      <em>"A year spent in artificial intelligence is enough to make one believe in God."</em><br/>— Alan Perlis
    </div>
    <div class="copy-note">README.md</div>
  </div>

</div>
</body>
</html>
