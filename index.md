---
layout: portfolio
title: Portfolio
---
<style>

:root { color-scheme:light; --bg:#f6f7f9; --paper:#fff; --ink:#142c46; --muted:#52657b; --gold:#94764d; --line:#dce3eb; --shadow:0 12px 32px #142c4609; }
:root[data-theme="dark"] {color-scheme:dark; --bg:#101b29; --paper:#182738; --ink:#e7edf5; --muted:#b3c1d1; --gold:#d4b17c; --line:#34475b; --shadow:none;}
* {box-sizing:border-box;} html {scroll-behavior:smooth;scroll-padding-top:100px;} body {margin:0;background:var(--bg);color:var(--ink);font:16px/1.65 system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;} a {color:inherit;} button,input {font:inherit;} a:focus-visible,button:focus-visible,input:focus-visible {outline:3px solid var(--gold);outline-offset:4px;} img {max-width:100%;} [hidden] {display:none!important;} .shell {width:min(1160px,calc(100% - 64px));margin:auto;} .nav {position:sticky;top:0;z-index:100;background:var(--paper);border-bottom:1px solid var(--line);} .nav-inner {min-height:76px;display:flex;align-items:center;justify-content:space-between;gap:22px;} .brand {font:700 30px Georgia,serif;text-decoration:none;letter-spacing:-2px;} .brand span {color:var(--gold);} .nav-links {display:flex;flex-wrap:wrap;gap:22px;align-items:center;} .nav-links a {text-decoration:none;font-size:14px;font-weight:600;color:var(--muted);} .nav-links a:hover {color:var(--gold);} .theme-toggle {border:1px solid var(--line);border-radius:50%;width:40px;height:40px;background:var(--paper);color:var(--ink);cursor:pointer;} .hero {display:grid;grid-template-columns:1.5fr .8fr;gap:64px;align-items:center;padding:80px 0 52px;} .eyebrow {font-size:12px;font-weight:750;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin:0 0 14px;} h1,h2,h3,p {margin-top:0;} h1,h2 {font-family:Georgia,'Times New Roman',serif;letter-spacing:-.035em;line-height:1.13;} h1 {font-size:clamp(42px,5.7vw,76px);margin-bottom:22px;} h2 {font-size:clamp(30px,3.6vw,44px);margin-bottom:14px;} h3 {font-size:19px;line-height:1.35;margin-bottom:10px;} .lead {font-size:clamp(21px,2.5vw,30px);line-height:1.4;color:var(--muted);margin-bottom:20px;} .muted {color:var(--muted);} .actions {display:flex;gap:12px;flex-wrap:wrap;margin-top:26px;} .btn {display:inline-flex;align-items:center;justify-content:center;border:1px solid var(--ink);border-radius:7px;padding:11px 19px;text-decoration:none;font-weight:650;font-size:14px;cursor:pointer;background:transparent;color:var(--ink);} .btn.primary {background:var(--ink);color:var(--paper);} .btn:hover {transform:translateY(-2px);} .portrait {padding:12px;background:var(--paper);border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow);max-width:360px;justify-self:end;margin:0;} .portrait img {display:block;width:100%;border-radius:11px;aspect-ratio:3/4;object-fit:cover;} .portrait figcaption {padding:13px 8px 4px;font-size:13px;color:var(--muted);} .stats,.expertise,.cert-grid,.project-grid,.apps {display:grid;gap:18px;} .stats {grid-template-columns:repeat(3,1fr);} .stat,.tile,.project-card,.cert,.app-card,.timeline {background:var(--paper);border:1px solid var(--line);border-radius:14px;box-shadow:var(--shadow);padding:25px;} .stat strong {display:block;font:700 26px Georgia,serif;margin-bottom:6px;} .stat span {color:var(--muted);font-size:14px;} .section {padding-top:78px;} .section-intro {max-width:700px;color:var(--muted);margin-bottom:25px;} .expertise {grid-template-columns:repeat(2,1fr);} .tile {min-height:168px;} .tile .number {color:var(--gold);font-size:12px;letter-spacing:.15em;font-weight:700;} .tile h3 {margin-top:12px;} .tile p,.project-card p,.cert p,.app-card p {color:var(--muted);margin-bottom:0;} .timeline {padding:8px 30px;} .job {display:grid;grid-template-columns:minmax(120px,1fr) 2fr;gap:24px;padding:25px 0;border-bottom:1px solid var(--line);} .job:last-child {border:0;} .job h3,.job p {margin:0;} .job small {color:var(--gold);font-weight:700;letter-spacing:.06em;text-transform:uppercase;} .project-grid {grid-template-columns:repeat(2,1fr);} .project-card {display:flex;flex-direction:column;gap:12px;min-width:0;transition:transform .2s,box-shadow .2s;} .project-card:hover {transform:translateY(-3px);} .project-card .btn {align-self:flex-start;margin-top:auto;} .project-card h3 {margin:0;} .project-visual {height:140px;display:grid;place-items:center;border-radius:10px;background:var(--bg);border:1px solid var(--line);color:var(--ink);overflow:hidden;} .project-visual svg {width:88%;height:100%;} .tags {display:flex;flex-wrap:wrap;gap:6px;} .tags span {font-size:11px;font-weight:650;padding:4px 9px;border-radius:20px;border:1px solid var(--line);color:var(--muted);} .archive-title {margin:32px 0 16px;} .legacy-project img {order:-1;height:128px;width:100%;object-fit:contain;background:#fff;border-radius:8px;} .portfolio-project-info {display:flex;flex-direction:column;gap:10px;flex:1;} .portfolio-project-info a,.text-link {color:var(--ink);font-size:14px;font-weight:700;text-underline-offset:4px;margin-top:auto;} .cert-grid,.apps {grid-template-columns:repeat(3,1fr);} .cert .issuer {font-weight:750;font-size:12px;letter-spacing:.1em;color:var(--gold);text-transform:uppercase;} .cert h3 {margin:12px 0;} .app-card {display:flex;flex-direction:column;gap:12px;} .contact {margin-top:78px;padding:40px;border:1px solid var(--line);background:var(--paper);border-radius:16px;} .footer {padding:32px 0 100px;color:var(--muted);font-size:13px;} .skip {position:absolute;left:10px;top:-100px;background:var(--paper);padding:10px;z-index:1000;} .skip:focus {top:10px;} 
@media(max-width:850px){.shell{width:calc(100% - 40px);} .nav-inner{flex-wrap:wrap;padding:12px 0;gap:10px;} .nav-links{gap:13px;order:3;width:100%;} .hero{gap:28px;padding-top:45px;} .cert-grid,.apps{grid-template-columns:repeat(2,1fr);} .section{padding-top:55px;} }
@media(max-width:580px){html{scroll-padding-top:135px;} .shell{width:calc(100% - 32px);} .hero{grid-template-columns:1fr;padding-top:32px;} .portrait{justify-self:start;max-width:250px;} .stats,.expertise,.project-grid,.cert-grid,.apps{grid-template-columns:1fr;} .job{grid-template-columns:1fr;gap:8px;} .tile,.stat,.project-card,.cert,.app-card{padding:20px;} .contact{padding:24px;} .nav-links a{font-size:12px;} }
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto;} *{transition:none!important;}}
#ai-launcher { position: fixed; right: max(25px, env(safe-area-inset-right)); bottom: max(25px, env(safe-area-inset-bottom)); z-index: 99999; width: 60px; height: 60px; display: grid; place-items: center; padding: 0; line-height: 1; border: 0; border-radius: 50%; background: #0073b1; color: white; font-size: 27px; cursor: pointer; box-shadow: 0 4px 18px #0003; }
.ai-search-fixed { position: fixed; right: 25px; bottom: 100px; width: 380px; max-width: calc(100vw - 50px); max-height: calc(100vh - 125px); overflow-y: auto; box-sizing: border-box; z-index: 99998; background: white; color: #263746; border: 1px solid #0073b1; border-radius: 14px; padding: 16px; box-shadow: 0 8px 30px #0003; }
.ai-search-fixed[hidden] { display: none !important; }
.ai-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
.ai-header h3 { margin: 0; color: #18334a; }
#ai-close { border: 0; background: transparent; color: #333; cursor: pointer; font-size: 24px; }
.ai-upload-btn, #ai-send { background: #0073b1; color: white; border: 0; border-radius: 7px; padding: 10px; cursor: pointer; }
.ai-upload-btn { width: 100%; background: #218838; }
.ai-search-label { display: block; font-weight: bold; margin: 14px 0 7px; }
.ai-input-row { display: flex; gap: 8px; }
.ai-search-input { flex: 1; min-width: 0; width: 100%; padding: 10px; border: 1px solid #b8c4ce; border-radius: 7px; font-size: 14px; box-sizing: border-box; }
.ai-search-fixed button:disabled, .ai-search-input:disabled { opacity: .55; cursor: not-allowed; }
.upload-status { font-size: 12px; margin-top: 8px; overflow-wrap: anywhere; }
.ai-answer { display: none; margin-top: 12px; background: #f1f6fa; border-radius: 8px; padding: 12px; white-space: pre-wrap; overflow-wrap: anywhere; max-height: 38vh; overflow-y: auto; }
.ai-error { color: #b42318; background: #fff1f0; }
.ai-loading { color: #005b8c; }
.ai-note { font-size: 11px; color: #566573; margin: 9px 0 0; }

#ai-launcher {background:#142c46;right:max(25px,env(safe-area-inset-right));bottom:max(25px,env(safe-area-inset-bottom));} .ai-search-fixed {border-color:var(--line);background:var(--paper);color:var(--ink);max-height:calc(100dvh - 125px);} .ai-header h3,#ai-close {color:var(--ink);} .ai-search-input {background:var(--paper);color:var(--ink);} .ai-answer {background:var(--bg);color:var(--ink);} .ai-error {color:#b42318;background:#fff1f0;} .ai-loading {color:var(--muted);} .ai-note {color:var(--muted);} @media(max-width:580px){.ai-search-fixed{right:16px;bottom:90px;width:calc(100vw - 32px);max-height:calc(100dvh - 106px);}#ai-launcher{right:16px;bottom:16px;}}

</style>

<a class="skip" href="#home">Skip to content</a>
<nav class="nav" aria-label="Main navigation"><div class="shell nav-inner"><a class="brand" href="#home" aria-label="Srivathsa home">SB<span>.</span></a><div class="nav-links"><a href="#home">Home</a><a href="#about">About</a><a href="#experience">Experience</a><a href="#projects">Projects</a><a href="#contact">Contact</a></div><button class="theme-toggle" id="theme-toggle" aria-label="Toggle dark mode" type="button">◐</button></div></nav>
<main class="shell" id="home">
<div class="hero"><div><p class="eyebrow">Data Engineering · AI &amp; ML</p><h1>Hello, I'm Srivathsa.</h1><p class="lead">Building intelligent data systems and AI solutions.</p><p class="muted">Master of Science (Artificial Intelligence and Machine Learning) — Liverpool John Moores University (LJMU). Data engineer with an interest in scalable data platforms, applied machine learning and generative AI.</p><div class="actions"><a class="btn primary" href="{{ '/blob/My_resume.pdf' | relative_url }}" download>Download Resume</a><a class="btn" href="#projects">Explore Projects ↓</a></div></div><figure class="portrait"><img src="{{ '/assets/img/my_pi.jpeg' | relative_url }}" alt="Sai Srivathsa B" width="360" height="480"><figcaption>Sai Srivathsa. B · Data Engineering &amp; AI</figcaption></figure></div>
<div class="stats"><div class="stat"><strong>M.Sc.</strong><span>AI &amp; Machine Learning · LJMU</span></div><div class="stat"><strong>Data Engineer</strong><span>Professional experience</span></div><div class="stat"><strong>3</strong><span>Professional certifications earned</span></div></div>
<section class="section" id="about"><p class="eyebrow">01 / Expertise</p><h2>Technical expertise</h2><p class="section-intro">From enterprise data pipelines to intelligent applications.</p><div class="expertise"><article class="tile"><span class="number">01 — DATA</span><h3>Data Engineering</h3><p>Microsoft Fabric · Databricks · PySpark · SQL · Python · Delta Lake · HL7 · FHIR</p></article><article class="tile"><span class="number">02 — GEN AI</span><h3>Generative AI</h3><p>LLMs · RAG · LangChain · Fine-tuning · GGUF</p></article><article class="tile"><span class="number">03 — ML</span><h3>Machine Learning</h3><p>Deep Learning · NLP · Computer Vision · Model evaluation</p></article><article class="tile"><span class="number">04 — CLOUD</span><h3>Cloud &amp; Deployment</h3><p>Azure · Docker · CI/CD · MLOps · API deployment</p></article></div></section>
<section class="section" id="experience"><p class="eyebrow">02 / Career</p><h2>Professional experience</h2><div class="timeline"><div class="job"><div><small>Current role</small><h3>YASH Technologies</h3></div><p>Data Engineering — metadata-driven ingestion, lakehouse architecture and scalable data transformation.</p></div><div class="job"><div><small>Previous role</small><h3>Dartin Technologies</h3></div><p>Data Science — applied machine learning and analytics.</p></div><div class="job"><div><small>Previous role</small><h3>Cognizant</h3></div><p>Software Engineering — enterprise software development.</p></div><div class="job"><div><small>Early career</small><h3>Flipchip Electronics</h3></div><p>Trainee.</p></div></div></section>
<section class="section" id="projects"><p class="eyebrow">03 / Selected work</p><h2>Featured projects</h2><p class="section-intro">A selection of enterprise architecture and personal AI experiments.</p><div class="project-grid">
<article class="project-card"><div class="project-visual"><svg viewBox="0 0 300 110" role="img" aria-label="Bronze Silver Gold architecture"><g fill="none" stroke="currentColor" stroke-width="1.5"><path d="M93 55H112M188 55H207"/><rect x="10" y="30" width="83" height="50" rx="7" fill="#ad7950" stroke="none"/><rect x="108" y="30" width="83" height="50" rx="7" fill="#8797aa" stroke="none"/><rect x="206" y="30" width="83" height="50" rx="7" fill="#b59a57" stroke="none"/></g><g fill="white" font-size="12" font-family="sans-serif" text-anchor="middle"><text x="51" y="59">Bronze</text><text x="149" y="59">Silver</text><text x="247" y="59">Gold</text></g></svg></div><h3>Medallion Data Architecture</h3><p>Metadata-driven ingestion and transformation across Bronze, Silver and Gold layers. High-level architecture overview; no internal client details.</p><div class="tags"><span>Fabric</span><span>PySpark</span><span>Delta Lake</span></div></article>
<article class="project-card"><div class="project-visual"><svg viewBox="0 0 300 110" role="img" aria-label="Conceptual finance analytics chart"><g fill="#94764d"><rect x="35" y="68" width="30" height="24" rx="3"/><rect x="78" y="43" width="30" height="49" rx="3"/><rect x="121" y="23" width="30" height="69" rx="3"/></g><circle cx="225" cy="55" r="32" fill="none" stroke="#52657b" stroke-width="13"/><path d="M225 23 A32 32 0 0 1 253 70" stroke="#94764d" stroke-width="13" fill="none"/></svg></div><h3>Private Finance AI</h3><p>Personal finance assistant for structured transaction extraction and retrieval-based analytics.</p><div class="tags"><span>GPT-2</span><span>RAG</span><span>Neon PostgreSQL</span></div></article>
<article class="project-card"><div class="project-visual"><svg viewBox="0 0 300 110" role="img" aria-label="Resume document and AI conversation"><g fill="none" stroke="currentColor" stroke-width="2"><rect x="45" y="15" width="70" height="80" rx="6"/><path d="M58 35H101M58 48H101M58 61H91M58 74H91M115 55H160"/><rect x="160" y="30" width="100" height="48" rx="10"/><path d="M179 47H240M179 60H224"/></g></svg></div><h3>AI Resume Assistant</h3><p>Ask questions about a resume using a fine-tuned Qwen model, retrieval and FastAPI.</p><div class="tags"><span>Qwen</span><span>GGUF</span><span>FastAPI</span><span>RAG</span></div><button class="btn" id="open-assistant" type="button">Try the AI assistant</button></article>
<article class="project-card"><div class="project-visual"><img src="{{ '/assets/img/BERT.png' | relative_url }}" alt="Distilled BERT architecture" style="max-height:132px;background:white;object-fit:contain;border-radius:6px"></div><h3>Sentiment Analysis</h3><p>Fine-tuning DistilBERT for sentiment classification.</p><div class="tags"><span>DistilBERT</span><span>NLP</span><span>Fine-tuning</span></div><a class="btn" href="https://github.com/saisrivatsa123/BERT">View on GitHub ↗</a></article></div>
<h3 class="archive-title">More machine learning projects</h3>
<div class="project-grid archive-grid">
  <article class="project-card legacy-project">
    <div class="portfolio-project-info"><h3>Denoising Autoencoders</h3><p>Image restoration using a deep learning autoencoder.</p><a href="https://github.com/saisrivatsa123/Denoising-Auto_encoders">View on GitHub</a></div>
    <img src="{{ '/assets/img/denoise.png' | relative_url }}" alt="Denoising Autoencoder" />
  </article>
  <article class="project-card legacy-project">
    <!-- <div class="portfolio-project-info"><h3>LendingClub Case Study</h3><p>Machine learning for lending risk and default analysis.</p><a href="https://github.com/saisrivatsa123/LendingClubCaseStudy">View on GitHub</a></div> -->
    <img src="{{ '/assets/img/Loan_image.png' | relative_url }}" alt="LendingClub Analysis" />
  </article>
  <article class="project-card legacy-project">
    <div class="portfolio-project-info"><h3>Long Short-Term Memory (LSTM)</h3><p>Sequence modeling and forecasting with recurrent neural networks.</p><a href="https://github.com/saisrivatsa123/LSTM">View on GitHub</a></div>
    <img src="{{ '/assets/img/LSTM.png' | relative_url }}" alt="LSTM Model" />
  </article>
</div></section>
<section class="section" id="certifications"><p class="eyebrow">04 / Credentials</p><h2>Certifications</h2><div class="cert-grid"><article class="cert"><span class="issuer">Databricks</span><h3>Certified Data Engineer Associate</h3><p>Earned November 2025</p></article><article class="cert"><span class="issuer">Microsoft · DP-700</span><h3>Fabric Data Engineer Associate</h3><p>Earned May 2025</p></article><article class="cert"><span class="issuer">Microsoft · DP-203</span><h3>Azure Data Engineer Associate</h3><p>Earned September 2024</p></article></div></section>
<!-- <section class="section" id="applications"><p class="eyebrow">05 / Experiments</p><h2>Interactive AI applications</h2><div class="apps"><article class="app-card"><h3>Gemini Chatbot</h3><p>Conversational AI experiment.</p><a class="text-link" href="https://huggingface.co/spaces/srivathsa96/Gemini_chatbot">Open Space ↗</a></article><article class="app-card"><h3>Ollama Operations</h3><p>Explore local model workflows.</p><a class="text-link" href="https://huggingface.co/spaces/srivathsa96/Ollama_operations">Open Space ↗</a></article><article class="app-card"><h3>LangChain QA Chatbot</h3><p>Question answering with LangChain.</p><a class="text-link" href="https://huggingface.co/spaces/srivathsa96/Langchain-QA-Chatbot-OpenAI">Open Space ↗</a></article></div></section> -->
<section class="contact" id="contact"><p class="eyebrow">06 / Connect</p><h2>Let's connect.</h2><p class="muted">Explore my work or connect with me about data engineering and AI.</p><div class="actions"><a class="btn primary" href="https://www.linkedin.com/in/sai-srivathsa-data-engineer">LinkedIn ↗</a><a class="btn" href="https://github.com/saisrivatsa123">GitHub ↗</a><a class="btn" href="{{ '/blob/My_resume.pdf' | relative_url }}">Resume</a></div></section>
<footer class="footer">Sai Srivathsa. B · Data Engineering &amp; Artificial Intelligence</footer></main>
<button type="button" id="ai-launcher" aria-label="Open AI resume assistant" aria-controls="ai-panel" aria-expanded="false">🤖</button>
<div id="ai-panel" class="ai-search-fixed" hidden>
  <div class="ai-header"><h3>AI Resume Assistant</h3><button type="button" id="ai-close" aria-label="Close assistant">×</button></div>
  <input type="file" id="resume-upload" accept=".pdf,.docx,.txt" hidden />
  <button type="button" id="ai-upload-button" class="ai-upload-btn">📄 Upload Resume</button>
  <div id="auto-load-status" class="upload-status" role="status"></div>
  <div id="upload-status" class="upload-status" role="status"></div>
  <label class="ai-search-label" for="profile-search">🤖 Ask about my profile:</label>
  <form id="ai-question-form" class="ai-input-row">
    <input type="text" id="profile-search" class="ai-search-input" placeholder="Skills? Fabric experience?" maxlength="1000" disabled />
    <button type="submit" id="ai-send" disabled>Ask</button>
  </form>
  <div id="ai-answer" class="ai-answer" role="status" aria-live="polite"></div>
  <p class="ai-note">Uploaded documents are sent to the resume API for processing. Avoid uploading sensitive documents.</p>
</div>

<script>
(function () {
  // const API_BASE = "https://srivathsa96-portfolio.hf.space";
  const API_BASE = "https://a751-100-58-240-173.ngrok-free.app";
  const RESUME_PATH = "{{ '/blob/My_resume.pdf' | relative_url }}";
  const byId = id => document.getElementById(id);
  const panel = byId('ai-panel');
  const launcher = byId('ai-launcher');
  const searchInput = byId('profile-search');
  const answerDiv = byId('ai-answer');
  const uploadStatus = byId('upload-status');
  const autoLoadStatus = byId('auto-load-status');
  const resumeUpload = byId('resume-upload');
  const uploadButton = byId('ai-upload-button');
  const sendButton = byId('ai-send');
  let resumeId = null;
  let busy = false;
  let attemptedAutoLoad = false;


  function getApiHeaders(isJson = false) {
    const headers = {};
    const hostname = new URL(API_BASE).hostname;
    if (/(^|\.)ngrok(?:-free)?\.(app|dev|io)$/.test(hostname)) {
      headers['ngrok-skip-browser-warning'] = 'true';
    }
    if (isJson) headers['Content-Type'] = 'application/json';
    return headers;
  }

  function syncControls() {
    searchInput.disabled = busy || !resumeId;
    sendButton.disabled = busy || !resumeId;
    resumeUpload.disabled = busy;
    uploadButton.disabled = busy;
  }


  
  function setStatus(el, message, color) {
    el.textContent = message;
    el.style.color = color;
  }
  function showAnswer(message, type = '') {
    answerDiv.className = 'ai-answer' + (type ? ' ai-' + type : '');
    answerDiv.style.display = 'block';
    answerDiv.textContent = message;
  }
  async function parseResponse(response) {
    const text = await response.text();
    let data;
    try {
      data = JSON.parse(text);
    } catch (_) {
      const error = new Error(`HTTP ${response.status}: API returned non-JSON content. Check the API URL, tunnel and server logs.`);
      error.status = response.status;
      throw error;
    }
    if (!response.ok) {
      let message = data?.detail || data?.error || `HTTP ${response.status}`;
      if (Array.isArray(message)) message = message.map(item => item.msg).join(', ');
      const error = new Error(typeof message === 'string' ? message : JSON.stringify(message));
      error.status = response.status;
      throw error;
    }
    return data;
  }
  async function uploadResume(file, filename, statusDiv) {
    if (file.size > 5 * 1024 * 1024) throw new Error('Maximum file size is 5 MB');
    const formData = new FormData();
    formData.append('file', file, filename);
    const response = await fetch(`${API_BASE}/upload-resume`, {
      method: 'POST',
      headers: getApiHeaders(),
      body: formData
    });
    const data = await parseResponse(response);
    if (data.status !== 'success' || !data.resume_id) throw new Error('Resume session ID was not returned');
    resumeId = data.resume_id;
    setStatus(statusDiv, `✓ ${data.filename || filename} loaded successfully!`, '#218838');
  }
  async function autoLoadResume() {
    if (busy || resumeId) return;
    busy = true;
    syncControls();
    setStatus(autoLoadStatus, 'Loading portfolio resume…', '#0073b1');
    try {
      const response = await fetch(RESUME_PATH);
      if (!response.ok) throw new Error('Default resume file not found');
      await uploadResume(await response.blob(), 'My_resume.pdf', autoLoadStatus);
      uploadStatus.textContent = '';
    } catch (error) {
      setStatus(autoLoadStatus, `${error.message}. Please upload a resume manually.`, '#b42318');
    } finally { busy = false; syncControls(); }
  }
  function setPanel(open) {
    panel.hidden = !open;
    launcher.setAttribute('aria-expanded', String(open));
    launcher.setAttribute('aria-label', open ? 'Close AI resume assistant' : 'Open AI resume assistant');
    if (open && !attemptedAutoLoad) {
      attemptedAutoLoad = true;
      autoLoadResume();
    }
  }
  launcher.addEventListener('click', () => setPanel(panel.hidden));
  byId('ai-close').addEventListener('click', () => setPanel(false));
  uploadButton.addEventListener('click', () => resumeUpload.click());
  resumeUpload.addEventListener('change', async () => {
    const file = resumeUpload.files[0];
    if (!file || busy) return;
    if (file.size > 5 * 1024 * 1024) {
      setStatus(uploadStatus, 'Maximum file size is 5 MB', '#b42318');
      resumeUpload.value = '';
      return;
    }
    busy = true;
    resumeId = null;
    syncControls();
    autoLoadStatus.textContent = '';
    answerDiv.style.display = 'none';
    setStatus(uploadStatus, 'Uploading and processing resume…', '#0073b1');
    try { await uploadResume(file, file.name, uploadStatus); }
    catch (error) { setStatus(uploadStatus, error.message, '#b42318'); }
    finally { busy = false; resumeUpload.value = ''; syncControls(); }
  });
  async function askProfile(question) {
    question = question.trim();
    if (busy || !question) return;
    if (!resumeId) { showAnswer('Please upload a resume first.', 'error'); return; }
    busy = true;
    syncControls();
    showAnswer('Searching resume and generating answer…', 'loading');
    try {
      const response = await fetch(`${API_BASE}/ask`, {
        method: 'POST',
        headers: getApiHeaders(true),
        body: JSON.stringify({
          question: question,
          resume_id: resumeId
        })
      });
      const data = await parseResponse(response);
      showAnswer(data.answer == null ? 'No answer returned.' : String(data.answer));
    } catch (error) {
      if (error.status === 404) {
        resumeId = null;
        showAnswer('Resume session expired. Please upload the resume again.', 'error');
      } else { showAnswer(error.message, 'error'); }
    } finally { busy = false; syncControls(); }
  }
  byId('ai-question-form').addEventListener('submit', event => {
    event.preventDefault();
    askProfile(searchInput.value);
  });
  syncControls();
})();
</script>

<script>
(function(){const root=document.documentElement;const button=document.getElementById('theme-toggle');function update(){button.setAttribute('aria-pressed',String(root.dataset.theme==='dark'));button.title=root.dataset.theme==='dark'?'Switch to light mode':'Switch to dark mode';}button.addEventListener('click',()=>{root.dataset.theme=root.dataset.theme==='dark'?'light':'dark';try{localStorage.setItem('portfolio-theme',root.dataset.theme);}catch(e){}update();});update();document.getElementById('open-assistant').addEventListener('click',()=>{if(document.getElementById('ai-panel').hidden)document.getElementById('ai-launcher').click();});})();
</script>
