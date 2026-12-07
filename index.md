---
layout: default
title: Welcome
---

<style>
.portfolio-projects { display: grid; gap: 18px; }
.portfolio-project { display: flex; align-items: center; gap: 16px; padding: 16px; border: 1px solid #e2e8f0; border-radius: 12px; background: #fff; box-shadow: 0 3px 12px rgba(0,0,0,.06); }
.portfolio-project-info { flex: 1; min-width: 0; }
.portfolio-project h3 { margin: 0 0 8px; color: #18334a; }
.portfolio-project p { margin: 0 0 12px; }
.portfolio-project img { width: 150px; max-width: 35%; height: auto; object-fit: contain; }
.portfolio-project a { display: inline-block; background: #333; color: #fff; padding: 7px 12px; border-radius: 6px; text-decoration: none; }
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
@media (max-width: 768px) {
  .ai-search-fixed { right: 16px; bottom: 90px; width: calc(100vw - 32px); max-width: 400px; max-height: calc(100vh - 106px); }
  #ai-launcher { right: max(16px, env(safe-area-inset-right)); bottom: max(16px, env(safe-area-inset-bottom)); }
  .portfolio-project { flex-direction: column; align-items: flex-start; }
  .portfolio-project img { width: 100%; max-width: 100%; max-height: 180px; }
}
</style>

<div class="portfolio-projects">
  <article class="portfolio-project">
    <div class="portfolio-project-info"><h3>Fine-tuned Sentiment Analysis using Distilled BERT</h3><p>Fine-tuning a pretrained NLP model for sentiment classification.</p><a href="https://github.com/saisrivatsa123/BERT">View on GitHub</a></div>
    <img src="{{ '/assets/img/BERT.png' | relative_url }}" alt="BERT Sentiment Analysis" />
  </article>
  <article class="portfolio-project">
    <div class="portfolio-project-info"><h3>Denoising Autoencoders</h3><p>Image restoration using a deep learning autoencoder.</p><a href="https://github.com/saisrivatsa123/Denoising-Auto_encoders">View on GitHub</a></div>
    <img src="{{ '/assets/img/denoise.png' | relative_url }}" alt="Denoising Autoencoder" />
  </article>
  <article class="portfolio-project">
    <div class="portfolio-project-info"><h3>LendingClub Case Study</h3><p>Machine learning for lending risk and default analysis.</p><a href="https://github.com/saisrivatsa123/LendingClubCaseStudy">View on GitHub</a></div>
    <img src="{{ '/assets/img/Loan_image.png' | relative_url }}" alt="LendingClub Analysis" />
  </article>
  <article class="portfolio-project">
    <div class="portfolio-project-info"><h3>Long Short-Term Memory (LSTM)</h3><p>Sequence modeling and forecasting with recurrent neural networks.</p><a href="https://github.com/saisrivatsa123/LSTM">View on GitHub</a></div>
    <img src="{{ '/assets/img/LSTM.png' | relative_url }}" alt="LSTM Model" />
  </article>
</div>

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
  const API_BASE = "https://srivathsa96-portfolio.hf.space";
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
    try { data = JSON.parse(text); } catch (_) { data = {}; }
    if (!response.ok) {
      let message = data.detail || data.error || `HTTP ${response.status}`;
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
    const data = await parseResponse(await fetch(`${API_BASE}/upload-resume`, {method:'POST', body:formData}));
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
        headers: {'Content-Type':'application/json'},
        body: JSON.stringify({resume_id: resumeId, question: question})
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
