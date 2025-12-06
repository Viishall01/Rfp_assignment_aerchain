# RFP AI - Smart Proposal Management System

A modern web application that automates the RFP (Request for Proposal) creation and management process using AI. Built with React, Node.js, and Google Gemini AI.

## What Does It Do?

This app helps businesses create and manage RFPs more efficiently. You can:

- Generate professional RFPs from simple text descriptions using AI
- Send proposals to multiple vendors via email automatically
- Track responses and manage vendor communications in one place
- Award contracts and close proposals with a few clicks

## Tech Stack

**Frontend:**

- React 19 + TypeScript
- Vite (for fast builds)
- TailwindCSS (styling)
- Lucide React (icons)

**Backend:**

- Node.js + Express
- MongoDB (database)
- Google Gemini AI (text generation)
- Nodemailer (email sending)
- ImapFlow (email reading)

## Getting Started

### Prerequisites

Make sure you have these installed:

- Node.js (v18 or higher)
- MongoDB (running locally or use MongoDB Atlas)
- Gmail account (for email functionality)

### Installation

1. **Clone the repository**

```bash
git clone <your-repo-url>
cd rfp-ai
```

2. **Setup Backend**

```bash
cd backend
npm install
```

Create a `.env` file in the backend folder:

```env
MONGODB_URI=mongodb://localhost:27017/rfp-ai
GEMINI_API_KEY=your_gemini_api_key_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
IMAP_HOST=imap.gmail.com
IMAP_PORT=993
```

3. **Setup Frontend**

```bash
cd ../frontend
npm install
```

### Running the App

**Start Backend** (from backend folder):

```bash
npm run dev
```

Backend runs on `http://localhost:5000`

**Start Frontend** (from frontend folder):

```bash
npm run dev
```

Frontend runs on `http://localhost:5173`

## Features

### 1. Create RFP

- Write a simple description or paste text
- AI generates a complete RFP with all required fields
- Edit and customize as needed
- Add vendor emails to send proposals

### 2. My RFPs Dashboard

- View all your RFPs in one place
- Filter by status (Pending, Awarded, Closed)
- Track statistics and metrics
- Manage vendor responses

### 3. Inbox

- See all vendor replies automatically
- Award RFPs directly from email responses
- Close proposals when done

## Project Structure

```
rfp-ai/
├── backend/
│   ├── src/
│   │   ├── server.ts          # Main server file
│   │   ├── email.ts            # Email handling
│   │   ├── aiConfig/
│   │   │   └── ai.ts           # Gemini AI setup
│   │   ├── models/
│   │   │   └── model.ts        # MongoDB schemas
│   │   └── routes/
│   │       ├── rfpRoutes.ts    # RFP endpoints
│   │       └── textToRfp.ts    # AI generation
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── pages/
    │   │   ├── CreateRPF.tsx   # RFP creation page
    │   │   ├── MyRFPs.tsx      # Dashboard
    │   │   └── Inbox.tsx       # Email inbox
    │   ├── components/
    │   │   └── RFP/            # Reusable components
    │   ├── services/
    │   │   └── rfp.service.ts  # API calls
    │   └── types/
    │       └── rfp.types.ts    # TypeScript types
    └── package.json
```

## API Endpoints

- `POST /api/generate-rfp` - Generate RFP using AI
- `POST /api/rfps` - Create new RFP
- `GET /api/rfps` - Get all RFPs
- `GET /api/rfps/stats/summary` - Get statistics
- `PATCH /api/rfps/:id/status` - Update RFP status
- `POST /api/send-rfp-email` - Send RFP to vendors
- `GET /api/check-inbox` - Fetch email responses

## Environment Variables

See the Installation section above for required environment variables. You'll need:

- MongoDB connection string
- Google Gemini API key (get from Google AI Studio)
- Gmail credentials (use App Password for security)

## Notes

- Make sure MongoDB is running before starting the backend
- For Gmail, you need to enable "App Passwords" in your Google account settings
- The AI generation requires a valid Gemini API key

## Future Improvements

- Real-time notifications for vendor responses
- Advanced analytics and reporting
- Support for multiple email providers
- Document attachment handling
- Contract templates library

## License

MIT

---

Built with ❤️ for simplifying RFP management
