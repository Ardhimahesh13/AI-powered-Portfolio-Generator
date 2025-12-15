# AI-powered-Portfolio-Generator
AI-powered Streamlit Portfolio Builder: upload your resume (PDF/DOCX), choose design style + accent color, and Gemini (LangChain) generates a complete HTML/CSS/JS portfolio site. Preview it inside the app and download the ready-to-deploy website as a ZIP (index.html, style.css, script.js).
# 🚀 AI-Generated Portfolio Website from Resume

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![LangChain](https://img.shields.io/badge/LangChain-AI-green)
![Gemini](https://img.shields.io/badge/Google-Gemini-orange)

## 📖 Introduction
This project automates the creation of a personalized, multi-section portfolio website using a **Resume (PDF/DOCX)** as the only input. 

It demonstrates an end-to-end AI pipeline that parses the resume, understands the user's career profile, and generates a fully functional **HTML/CSS/JS** website. Users can customize the design "vibe" (e.g., Cyberpunk, Professional) and download the final code as a ZIP file.

## ✨ Features
- [cite_start]**📄 Resume Parsing:** Automatically extracts text from uploaded PDF or DOCX files [cite: 54-56].
- [cite_start]**🤖 AI Content Generation:** Uses Google Gemini (via LangChain) to structure career details like Skills, Experience, and Projects [cite: 57-64].
- **🎨 Custom Design Engine:** Select unique styles (Minimalist, Cyberpunk, Corporate) and color themes before generation.
- [cite_start]**💻 Automated Coding:** Generates clean, responsive HTML, CSS, and JavaScript code [cite: 66-67].
- [cite_start]**👀 Live Preview:** Renders the generated website immediately within the Streamlit UI [cite: 68-69].
- [cite_start]**📦 One-Click Export:** Bundles all website files into a downloadable ZIP archive [cite: 70-71].

## 🛠️ Tech Stack
| Component | Technology |
|-----------|------------|
| **Frontend UI** | [cite_start]Streamlit [cite: 40] |
| **LLM Orchestration** | LangChain |
| **AI Model** | Google Gemini (gemini-2.5-flash) |
| **Document Parsing** | [cite_start]PyPDF2, python-docx [cite: 42] |
| **File Handling** | Python zipfile |

## 🚀 Installation & Setup

### 1. Clone the Repository

git clone [https://github.com/Ardhimahesh13/AI-powered-Portfolio-Generator.git](https://github.com/Ardhimahesh13/AI-powered-Portfolio-Generator.git)

### 2. Create a Virtual Environment (Optional but Recommended)
python -m venv venv
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate

### 3. Install Dependencies
pip install -r requirements.txt

## 4. Set Up API Keys
gemini="YOUR_GOOGLE_API_KEY_HERE"

### 5. Run the Application
streamlit run app.py

### 📂 Project Structure
├── app.py                # Main application logic (UI + AI Pipeline)
├── requirements.txt      # List of dependencies
├── .env                  # API Key configuration (Ignored by Git)
├── README.md             # Project documentation
└── packages/             # Generated files (temp storage)

### 💡 How It Works
### Upload: User uploads a PDF or DOCX resume.

### Configure: User selects a design style (e.g., "Dark Mode & Neon") and an accent color.

### Generate: The AI analyzes the text and writes the code.

### Preview: The website is displayed in a live frame.

### Download: User downloads the portfolio_website.zip file containing index.html, style.css, and script.js.

## 🤝 Contributing
Contributions are welcome! Please open an issue or submit a pull request for any improvements.



```bash
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
cd your-repo-name
