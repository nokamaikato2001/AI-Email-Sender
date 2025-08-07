# AI Email Sender App

This is a full-stack application that allows you to generate professional emails using AI (Groq API) and send them to recipients.

## 🔧 Features
- Input prompt to generate email content using AI.
- Edit the generated email before sending.
- Send emails to one or multiple recipients.

## 🧠 AI Used
- [Groq API](https://console.groq.com/): LLaMA 3 model to generate email content.

## 🚀 How to Run

### Backend (Node.js)
```bash
cd server
npm install
node index.js
```

### Frontend
Just open `client/index.html` in browser or use Live Server extension.

## 🌐 Environment Variables (.env)
```
GROQ_API_KEY=your_groq_api_key_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password_here  # Use App Password for Gmail
```

## 📦 Dependencies
- express
- nodemailer
- axios
- dotenv
- cors

## 📌 Notes
- Gmail may require App Passwords (not regular password) for security.
- Make sure the backend is running on port 5000.

## 📝 License
MIT
