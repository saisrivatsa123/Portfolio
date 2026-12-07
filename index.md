
<script>
const API_BASE = "https://srivathsa96-portfolio.hf.space";

const searchInput = document.getElementById('profile-search');
const answerDiv = document.getElementById('ai-answer');
const uploadStatus = document.getElementById('upload-status');
const autoLoadStatus = document.getElementById('auto-load-status');
const resumeUpload = document.getElementById('resume-upload');

const RESUME_PATH = "blob/My_resume.pdf";

// Store the current resume session
let resumeId = null;
let isUploading = false;
let isAsking = false;

searchInput.disabled = true;
searchInput.maxLength = 1000;


// --------------------------------------------------
// API response handling
// --------------------------------------------------

async function parseResponse(response) {

    const data = await response.json();

    if (!response.ok) {

        let message = data.detail || data.error;

        if (Array.isArray(message)) {
            message = message.map(
                item => item.msg
            ).join(", ");
        }

        throw new Error(
            message || `HTTP ${response.status}`
        );
    }

    return data;
}


// --------------------------------------------------
// Upload resume
// --------------------------------------------------

async function uploadResume(file, filename, statusDiv) {

    const formData = new FormData();

    formData.append("file", file, filename);

    const response = await fetch(
        `${API_BASE}/upload-resume`,
        {
            method: "POST",
            body: formData
        }
    );

    const data = await parseResponse(response);

    if (data.status !== "success" || !data.resume_id) {

        throw new Error(
            "Resume session ID was not returned"
        );
    }

    // IMPORTANT: Store the resume ID
    resumeId = data.resume_id;

    console.log("Resume session initialized");

    statusDiv.textContent =
        `✅ ${data.filename} loaded successfully!`;

    statusDiv.style.color = "#28a745";
}


// --------------------------------------------------
// Automatically load your portfolio resume
// --------------------------------------------------

async function autoLoadResume() {

    if (isUploading || isAsking) return;

    isUploading = true;

    searchInput.disabled = true;
    resumeUpload.disabled = true;

    autoLoadStatus.style.display = "block";

    autoLoadStatus.textContent =
        "🔄 Loading portfolio resume...";

    autoLoadStatus.style.color = "#0073b1";

    try {

        const response = await fetch(RESUME_PATH);

        if (!response.ok) {

            throw new Error(
                "Default resume file not found"
            );
        }

        const blob = await response.blob();

        await uploadResume(
            blob,
            "resume.pdf",
            autoLoadStatus
        );

        uploadStatus.style.display = "none";

    } catch (error) {

        console.error("Auto-load error:", error);

        autoLoadStatus.textContent =
            `❌ ${error.message}. Try manual upload.`;

        autoLoadStatus.style.color = "#dc3545";

    } finally {

        isUploading = false;

        resumeUpload.disabled = false;
        searchInput.disabled = !resumeId;
    }
}

window.addEventListener("load", autoLoadResume);


// --------------------------------------------------
// Manual resume upload
// --------------------------------------------------

resumeUpload.addEventListener(
    "change",
    async function(e) {

        const file = e.target.files[0];

        if (!file || isUploading || isAsking) return;

        if (file.size > 5 * 1024 * 1024) {

            uploadStatus.style.display = "block";

            uploadStatus.textContent =
                "❌ Maximum file size is 5 MB";

            uploadStatus.style.color = "#dc3545";

            resumeUpload.value = "";

            return;
        }

        isUploading = true;

        resumeId = null;

        searchInput.disabled = true;
        resumeUpload.disabled = true;

        uploadStatus.style.display = "block";
        autoLoadStatus.style.display = "none";
        answerDiv.style.display = "none";

        uploadStatus.textContent =
            "📤 Uploading and processing resume...";

        uploadStatus.style.color = "#0073b1";

        try {

            await uploadResume(
                file,
                file.name,
                uploadStatus
            );

        } catch (error) {

            console.error("Upload error:", error);

            uploadStatus.textContent =
                `❌ ${error.message}`;

            uploadStatus.style.color = "#dc3545";

        } finally {

            isUploading = false;

            resumeUpload.disabled = false;
            resumeUpload.value = "";
            searchInput.disabled = !resumeId;
        }
    }
);


// --------------------------------------------------
// Ask questions about the uploaded resume
// --------------------------------------------------

async function askProfile(question) {

    question = question.trim();

    if (question.length < 3) return;

    if (isAsking || isUploading) return;

    if (!resumeId) {

        answerDiv.style.display = "block";
        answerDiv.className = "ai-answer ai-error";

        answerDiv.textContent =
            "❌ Please upload a resume first.";

        return;
    }

    isAsking = true;

    searchInput.disabled = true;
    resumeUpload.disabled = true;

    answerDiv.style.display = "block";
    answerDiv.className = "ai-answer ai-loading";

    answerDiv.textContent =
        "🔍 Searching resume and generating answer...";

    try {

        const response = await fetch(
            `${API_BASE}/ask`,
            {
                method: "POST",

                headers: {
                    "Content-Type": "application/json"
                },

                // IMPORTANT: Send both required fields
                body: JSON.stringify({
                    resume_id: resumeId,
                    question: question
                })
            }
        );

        if (response.status === 404) {

            resumeId = null;

            throw new Error(
                "Resume session expired. Please upload again."
            );
        }

        const data = await parseResponse(response);

        answerDiv.className = "ai-answer";

        answerDiv.style.whiteSpace = "pre-wrap";

        answerDiv.textContent =
            `💡 ${data.answer}`;

    } catch (error) {

        console.error("Q&A error:", error);

        answerDiv.className = "ai-answer ai-error";

        answerDiv.textContent =
            `❌ ${error.message}`;

    } finally {

        isAsking = false;

        searchInput.disabled = !resumeId;
        resumeUpload.disabled = false;
    }
}


// --------------------------------------------------
// Submit question when Enter is pressed
// --------------------------------------------------

searchInput.addEventListener(
    "keydown",
    function(e) {

        if (e.key === "Enter") {

            e.preventDefault();

            askProfile(this.value);
        }
    }
);


// --------------------------------------------------
// Suggested questions
// --------------------------------------------------

searchInput.addEventListener(
    "focus",
    function() {

        if (!this.value) {

            this.placeholder =
                "Ask a question and press Enter...";
        }
    }
);

</script>
