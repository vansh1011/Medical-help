# Medical Help

MediQ is a full stack AI health assistant that brings medical documents, AI guidance and nearby healthcare services into one place. Users upload medical reports as PDFs and ask questions about them in a chat powered by the Google Gemini API, which keeps multi-turn conversation history so follow-up questions stay in context.

Built with React, Node.js, Express and MongoDB. Reports are uploaded through a multer pipeline and stored on Cloudinary. Deployed to production, including fixes for PDF upload buffering issues, MongoDB Atlas DNS failures and Gemini API quota limits.

MediQ is an informational tool and not a substitute for professional medical advice.

---

## Features

- Upload and store medical files and reports
- Files are saved and accessible anytime in the future
- AI integrated via API to assist users with their medical data

---

## Tech Stack

| Part | Technology |
|------|------------|
| Frontend | React, Vite, Axios |
| Backend | Node.js, Express |
| Database | MongoDB Atlas |
| Auth | JWT, bcrypt |
| AI | gemini API |
| Deployment | Vercel + Render |
