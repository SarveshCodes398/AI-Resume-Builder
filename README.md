# 🤖 AI-Powered Job Preparation & Resume Optimization Platform

> A production-ready full-stack web application that leverages artificial intelligence to help job seekers prepare for interviews, optimize resumes, and bridge skill gaps.



---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Project Highlights](#project-highlights)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License](#license)

---

## 🎯 Overview

This platform is designed to empower job seekers with AI-driven tools for career preparation. Users can upload resumes, analyze job descriptions, identify skill gaps, generate personalized interview questions, and create ATS-optimized resumes—all powered by cutting-edge AI and professional-grade backend technologies.

**Perfect for:**
- 🎓 Students preparing for internships/first jobs
- 💼 Career switchers looking to bridge skill gaps
- 👨‍💼 Professionals aiming for better opportunities
- 🚀 Anyone wanting to optimize their job application process

---

## ✨ Key Features

### 🔐 **Secure Authentication & Authorization**
- JWT-based authentication system
- Secure password hashing with bcrypt
- Role-based access control
- Protected API endpoints

### 📄 **Resume Management**
- Upload and parse resumes in multiple formats
- AI-powered resume analysis
- Skill gap detection against job descriptions
- Resume version history tracking

### 🧠 **AI-Powered Skill Gap Detection**
- Compare user skills with job requirements
- Identify missing technical & soft skills
- Priority-ranked skill recommendations
- Learning path suggestions powered by Gemini AI

### 🎤 **Interview Preparation System**
- Generate AI-powered interview questions
- Job role-specific question generation
- Difficulty level customization (Beginner → Expert)
- Answer evaluation and feedback

### ✅ **ATS-Friendly Resume Generator**
- Create ATS-optimized resumes
- Remove graphics and emojis automatically
- Keyword optimization based on job description
- Multiple resume templates
- One-click formatting fixes

### 📑 **Dynamic PDF Generation**
- Create polished PDF resumes with Puppeteer
- Multiple export formats
- Real-time preview
- Download and share functionality

### 📱 **Responsive UI**
- Modern, mobile-first design with React + Vite
- Intuitive user experience
- Real-time feedback and notifications
- Dark/Light mode support

---

## 🛠 Tech Stack

### **Frontend**
- **React.js** - UI framework
- **Vite** - Build tool & dev server (⚡ Fast)
- **Context API** - State management
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **React Router** - Navigation

### **Backend**
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication token management
- **bcryptjs** - Password hashing

### **AI & Automation**
- **Google Gemini AI** - Resume analysis & question generation
- **Puppeteer** - Headless browser automation for PDF generation
- **pdf-parse** - PDF text extraction

### **Utilities**
- **CORS** - Cross-origin request handling
- **dotenv** - Environment variable management
- **Multer** - File upload handling
- **morgan** - HTTP request logging

---

## 📁 Project Structure

```
AI-Job-Prep-Platform/
│
├── client/                          # Frontend (React + Vite)
│   ├── src/
│   │   ├── components/              # Reusable React components
│   │   │   ├── Header.jsx
│   │   │   ├── ResumeUpload.jsx
│   │   │   ├── JobAnalyzer.jsx
│   │   │   ├── InterviewPrep.jsx
│   │   │   └── ResumeGenerator.jsx
│   │   ├── pages/                   # Page components
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Profile.jsx
│   │   ├── context/                 # Global state (Context API)
│   │   │   └── AuthContext.jsx
│   │   ├── services/                # API service calls
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/                          # Backend (Node.js + Express)
│   ├── models/                      # MongoDB schemas
│   │   ├── User.js
│   │   ├── Resume.js
│   │   ├── JobAnalysis.js
│   │   └── Interview.js
│   ├── routes/                      # API routes
│   │   ├── auth.js
│   │   ├── resume.js
│   │   ├── job.js
│   │   └── interview.js
│   ├── controllers/                 # Route handlers
│   │   ├── authController.js
│   │   ├── resumeController.js
│   │   ├── jobController.js
│   │   └── interviewController.js
│   ├── middleware/                  # Express middleware
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   └── upload.js
│   ├── utils/                       # Utility functions
│   │   ├── geminiAI.js
│   │   ├── pdfGenerator.js
│   │   └── pdfParser.js
│   ├── config/                      # Configuration files
│   │   └── db.js
│   ├── server.js                    # Entry point
│   ├── package.json
│   └── .env.example
│
└── README.md
```

---

## 📦 Prerequisites

Before you begin, ensure you have installed:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js
- **MongoDB** (local or Atlas cloud) - [Get MongoDB](https://www.mongodb.com/)
- **Git** - [Download](https://git-scm.com/)

### API Keys Required:
- **Google Gemini API Key** - [Get API Key](https://makersuite.google.com/app/apikey)
- **MongoDB Connection String** - From MongoDB Atlas or local instance

---

## 🚀 Installation & Setup

### **Step 1: Clone the Repository**
```bash
git clone https://github.com/yourusername/ai-job-prep-platform.git
cd ai-job-prep-platform
```

### **Step 2: Setup Backend**

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Update .env with your credentials
# Edit .env and add:
# - MONGODB_URI
# - GEMINI_API_KEY
# - JWT_SECRET
# - PORT

# Start the backend server
npm start
# Or for development with nodemon:
npm run dev
```

### **Step 3: Setup Frontend**

```bash
# Open new terminal, navigate to client
cd client

# Install dependencies
npm install

# Create .env file
cat > .env.local << EOF
VITE_API_URL=http://localhost:5000
EOF

# Start the development server
npm run dev
```

### **Step 4: Verify Installation**

- **Frontend**: Navigate to `http://localhost:5173`
- **Backend API**: Check `http://localhost:5000/api/health`
- **MongoDB**: Verify connection in backend logs

---

## ⚙️ Configuration

### **Backend (.env)**
```env
# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/dbname

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_this

# Gemini AI
GEMINI_API_KEY=your_google_gemini_api_key

# Server
PORT=5000
NODE_ENV=development

# File Upload
MAX_FILE_SIZE=5242880  # 5MB in bytes
UPLOAD_DIR=./uploads
```

### **Frontend (.env.local)**
```env
VITE_API_URL=http://localhost:5000
VITE_APP_NAME=AI Job Prep Platform
```

---

## 💻 Usage

### **User Workflow**

#### **1. Authentication**
```
Visit http://localhost:5173
→ Sign up with email & password
→ Email verification (optional)
→ Login to access dashboard
```

#### **2. Upload & Analyze Resume**
```
Dashboard → Upload Resume
→ Select PDF/DOCX file
→ System extracts text
→ AI analyzes skills & experience
→ View resume summary
```

#### **3. Job Analysis & Skill Gap Detection**
```
Job Analyzer → Paste job description
→ AI compares with your resume
→ View missing skills
→ Get learning recommendations
→ Priority ranking
```

#### **4. Interview Preparation**
```
Interview Prep → Select job role
→ Choose difficulty level
→ Generate AI questions (5-20 questions)
→ View suggested answers
→ Practice with feedback
```

#### **5. Generate ATS-Optimized Resume**
```
Resume Generator → Select template
→ Enter job description (optional)
→ Auto-optimize for ATS
→ Download as PDF
→ Share with recruiters
```

---

## 🔌 API Endpoints

### **Authentication**
```
POST   /api/auth/register       - Register new user
POST   /api/auth/login          - Login user
POST   /api/auth/logout         - Logout user
POST   /api/auth/refresh-token  - Refresh JWT token
GET    /api/auth/verify         - Verify token validity
```

### **Resume Management**
```
POST   /api/resume/upload       - Upload resume
GET    /api/resume/:id          - Get resume details
PUT    /api/resume/:id          - Update resume
DELETE /api/resume/:id          - Delete resume
GET    /api/resume/all          - Get all user resumes
```

### **Job Analysis**
```
POST   /api/job/analyze         - Analyze job description
GET    /api/job/analysis/:id    - Get analysis results
POST   /api/job/skill-gap       - Identify skill gaps
GET    /api/job/recommendations - Get learning paths
```

### **Interview Preparation**
```
POST   /api/interview/generate  - Generate interview questions
GET    /api/interview/:id       - Get interview session
POST   /api/interview/feedback  - Get AI feedback on answer
GET    /api/interview/history   - Get practice history
```

### **Resume Generation**
```
POST   /api/resume/generate-pdf - Generate PDF resume
POST   /api/resume/optimize     - Optimize for ATS
GET    /api/resume/templates    - Get available templates
```

---

## 🌟 Project Highlights

### **Technical Achievements**
- ✅ **Secure JWT Authentication** - Token-based auth with refresh mechanism
- ✅ **AI Integration** - Google Gemini for intelligent resume & question generation
- ✅ **PDF Generation** - Puppeteer for dynamic, professional PDF exports
- ✅ **File Processing** - Handle multiple file formats (PDF, DOCX)
- ✅ **Real-time UI** - React Context API for smooth state management
- ✅ **REST API Design** - Clean, RESTful API architecture
- ✅ **Error Handling** - Comprehensive error handling & validation
- ✅ **Responsive Design** - Mobile-first, fully responsive interface

### **Learning Outcomes**
- Full-stack MERN development
- AI API integration (Gemini)
- Automation with Puppeteer
- Database design with MongoDB
- Authentication & authorization patterns
- Modern React practices (Hooks, Context API)
- Production-ready code practices

---

## 🚢 Deployment

### **Deploy Backend (Heroku/Railway/Render)**

```bash
# Build for production
npm run build

# Set environment variables on platform
# Connect MongoDB Atlas
# Deploy:
git push heroku main
```

### **Deploy Frontend (Vercel/Netlify)**

```bash
# Build React app
npm run build

# Deploy to Vercel (recommended)
npm install -g vercel
vercel

# Or deploy to Netlify
# Connect your GitHub repo to Netlify dashboard
```

### **Environment Variables (Production)**
- Use separate `.env` files for prod/dev
- Never commit `.env` to version control
- Use platform secrets management

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### **Development Guidelines**
- Follow existing code style
- Add comments for complex logic
- Test before submitting PR
- Update documentation as needed

---

## 🐛 Troubleshooting

### **MongoDB Connection Issues**
```
Error: connect ECONNREFUSED
→ Check MongoDB is running
→ Verify MONGODB_URI in .env
→ Ensure network access (Atlas whitelist IP)
```

### **Gemini API Errors**
```
Error: Invalid API Key
→ Verify API key in .env
→ Check API is enabled in Google Cloud Console
→ Ensure API quota not exceeded
```

### **PDF Generation Fails**
```
Error: Puppeteer launch failed
→ Install required dependencies: apt-get install -y chromium
→ Increase memory/timeout limits
→ Check file permissions in /uploads directory
```

### **CORS Issues**
```
Error: Access-Control-Allow-Origin
→ Verify CORS middleware enabled in Express
→ Check frontend API URL matches backend
→ Ensure .env VITE_API_URL is correct
```

### **JWT Token Expired**
```
Error: Token expired
→ Implement token refresh logic
→ Clear localStorage and login again
→ Check server time synchronization
```

---

## 📚 Additional Resources

- **React Docs**: [react.dev](https://react.dev)
- **Node.js Docs**: [nodejs.org](https://nodejs.org/docs)
- **MongoDB Guide**: [mongodb.com/docs](https://docs.mongodb.com)
- **Gemini API Docs**: [ai.google.dev](https://ai.google.dev)
- **Express.js Guide**: [expressjs.com](https://expressjs.com)
- **Puppeteer Docs**: [pptr.dev](https://pptr.dev)

---

## 🙏 Credits

**Special thanks and full credit to:**

### 👨‍🏫 **Sheryians Coding School**
- Comprehensive MERN stack curriculum
- Production-ready project architecture
- Best practices and code organization

### 👨‍💻 **Instructor: Ankur Prajapati**
- Exceptional YouTube tutorial series
- Clear explanations and live coding sessions
- Guidance throughout the development process

This project was **inspired by and learned from** the amazing tutorials provided by Sheryians Coding School. The project structure, best practices, and implementation patterns were guided by their professional standards.

**Watch their content**: [Sheryians Coding School YouTube](https://www.youtube.com/@sheryians)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 📞 Support

Have questions or issues? 

- 📧 Email: your.email@example.com
- 🐙 GitHub Issues: [Open an issue](https://github.com/yourusername/ai-job-prep-platform/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/ai-job-prep-platform/discussions)

---

## 🎓 Author

**Sarvesh Mathur**
- 🔗 LinkedIn: [linkedin.com/in/sarveshshcodes](https://linkedin.com/in/sarveshshcodes)
- 🐙 GitHub: [@sarveshshcodes398](https://github.com/sarveshshcodes398)
- 💼 Portfolio: [yourportfolio.com](https://yourportfolio.com)

---

<div align="center">

### ⭐ If this project helped you, please give it a star!

Made with ❤️ using MERN Stack & AI

![Last Updated](https://img.shields.io/badge/Last%20Updated-June%202026-brightgreen)

</div>
