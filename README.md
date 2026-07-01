# AiLern – AI-Enhanced Learning Management System

<p align="center">
  <img src="./logo.png" alt="AiLern Logo" width="180">
</p>

<p align="center">
  <strong>AI-Enhanced Learning Management System</strong>
</p>

AiLern is an AI-powered Learning Management System (LMS) designed to streamline teaching, learning, and assessment. It provides instructors with powerful tools to manage courses, create quizzes and assignments, monitor student progress, and leverage Artificial Intelligence for question generation and grading. By combining traditional LMS functionality with intelligent automation, AiLern delivers a smarter and more engaging learning experience.

---

# 🎥 System Demo

Experience the complete AiLern platform in action—from course management and student workflows to AI-powered question generation and criteria-based grading. This walkthrough showcases the core features and demonstrates how the different system components work together to deliver an intelligent learning experience.

[▶️ Demo Video](https://drive.google.com/file/d/144VyQnFDmcfIyf1TwYIiitsO8rwgpsz0/view?usp=drive_link)

---

# ✨ Key Features

## 📚 Course & Content Management

Manage courses, learning materials, quizzes, assignments, and announcements from a unified platform.

---

## 🤖 AI Topic-Based Question Generation

Generate topic-based questions with customizable difficulty levels using AI.

### 🎥 Demo

https://github.com/user-attachments/assets/8b68157d-45fd-4e95-8b73-f55217b45d29

---

## ✅ AI Criteria-Based Grading

Evaluate student submissions using instructor-defined grading criteria while generating detailed AI-powered feedback.

### 🎥 Demo

https://github.com/user-attachments/assets/4a5224aa-e8a8-49c7-b272-068c83dfe417

---

## 📈 Student Progress Tracking

Track student learning progress, course completion, quiz performance, and overall achievements through interactive dashboards.

---

## 💬 Discussion Board

Allow students to ask course-related questions and interact with instructors in a collaborative learning environment.

---

## 📊 Instructor Analytics Dashboard

Provide instructors with valuable insights into student engagement, learning outcomes, and course performance.

---

# 🏗️ System Architecture

<p align="center">
    <img src="./System_Arch.png" alt="System Architecture">
</p>

AiLern follows a modern service-oriented architecture where each component has a dedicated responsibility, making the platform scalable, maintainable, and easy to extend.

---

## ⚛️ Frontend (React)

The React application provides the user interface for students, instructors, and administrators.

### Responsibilities

- Authentication
- Course browsing
- Learning materials
- Quiz solving
- Assignment submission
- Student dashboard
- Instructor dashboard
- Administration portal

---

## 🔷 Backend (ASP.NET Core)

The backend serves as the central application layer, exposing REST APIs and implementing the business logic.

### Responsibilities

- Authentication & Authorization
- User Management
- Course Management
- Enrollment
- Quiz Management
- Assignment Management
- Discussion Board
- Analytics
- AI Service Integration
- File Management

---

## 🗄️ SQL Server Database

Stores all persistent application data.

### Stores

- Users
- Roles
- Courses
- Enrollments
- Learning Materials
- Quizzes
- Questions
- Assignments
- Grades
- Discussion Posts
- AI Evaluation Results

---

## ☁️ Object Storage (Wasabi)

Stores uploaded files securely and efficiently.

### Examples

- PDFs
- Images
- Videos
- Course Materials
- Assignment Files

---

## 🚀 Bunny CDN

Delivers static files quickly by caching frequently accessed content closer to users.

### Benefits

- Faster file delivery
- Reduced latency
- Lower backend load
- Better user experience

---

## 🔍 RAG Service (FastAPI)

The Retrieval-Augmented Generation (RAG) service retrieves the most relevant course content and instructor-defined grading criteria before sending the request to the language model.

By providing accurate context, it enables the AI to generate responses that are specific to the course rather than relying solely on general knowledge.

### Responsibilities

- Retrieve relevant course materials
- Retrieve grading rubrics
- Build structured context for AI
- Reduce hallucinations
- Improve AI response accuracy

---

## 🤖 Large Language Model (LLM)

The Large Language Model (LLM) is responsible for understanding prompts, reasoning over the provided context, and generating natural language responses.

Instead of accessing application data directly, the LLM receives structured context prepared by the backend and the RAG service, allowing it to generate accurate, course-specific outputs.

### Responsibilities

- Generate questions from the retrieved course content.
- Produce grading feedback using instructor-defined evaluation criteria.
- Explain answers and educational concepts.
- Summarize educational content.
- Answer course-related questions using the supplied context.
- Generate structured text requested by the backend APIs.

> **Note:** The LLM does not access the database, course files, or application services directly. It only processes the prompt and contextual information provided by the backend and the RAG service.

---

# 🛠️ Technology Stack

| Layer | Technology |
|--------|------------|
| Frontend | React |
| Backend | ASP.NET Core Web API |
| Database | SQL Server |
| Authentication | ASP.NET Core Identity + JWT |
| AI Service | FastAPI |
| Retrieval | RAG |
| Object Storage | Wasabi |
| CDN | Bunny CDN |
| AI Model | Large Language Model (LLM) |

---

# 📦 Project Repositories

## 🔷 Backend

> [Repository Link](https://github.com/MazenElnems/AiLern)

---

## ⚛️ Frontend

> [Repository Link](https://github.com/mfekry-alt/Ailern)

---

## 🤖 RAG Service

> [Repository Link](https://github.com/Omarkhattab146/RAG_Based_AI_Monitor)

