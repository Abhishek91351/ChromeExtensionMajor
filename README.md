AI Resume Analyzer – Chrome Extension

An AI-powered Chrome Extension that analyzes resumes against job descriptions to help candidates understand their suitability for a role. It identifies matching skills, missing keywords, and provides AI-generated suggestions to improve resume relevance.

🚀 Features

Upload resumes in Base64 format.

Enter job descriptions for analysis.

AI-powered resume and job description matching.

Identify matching skills and missing keywords.

Generate suggestions to improve resume quality.

Simple and user-friendly Chrome Extension interface.

🛠️ Tech Stack

Frontend: JavaScript, React

Backend: Node.js, Express.js

AI Integration: Groq API

AI Model: Llama 3.3 70B Versatile

Platform: Chrome Extension APIs

⚙️ How It Works

Upload your resume through the Chrome Extension.

Enter or paste the job description.

The extension sends the resume and job description to the backend.

The Groq AI model analyzes the content.

Receive resume matching insights, missing keywords, and improvement suggestions.

📂 Project Structure

AI-Resume-Analyzer/
├── backend/
│   ├── server.js
│   └── routes/
├── extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   └── assets/
└── README.md

Note: Adjust the folder structure to match your actual repository.

🔧 Installation

Clone the repository:

git clone https://github.com/Abhishek91351/ChromeExtensionMajor.git

Navigate to the project directory.

Install backend dependencies:

cd backend
npm install

Configure your Groq API key in the environment variables:

GROQ_API_KEY=your_api_key

Start the backend server:

npm start

Open Chrome and navigate to:

chrome://extensions/

Enable Developer Mode, click Load unpacked, and select the extension folder.

🎯 Project Objective

To simplify the resume evaluation process by leveraging AI to help job seekers identify skill gaps, optimize their resumes, and improve their chances of matching job requirements.

👨‍💻 Developer

Abhishek Yadav

GitHub: Abhishek91351

