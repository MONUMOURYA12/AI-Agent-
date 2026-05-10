# AI Cost Auditor - MERN Stack

A full-stack MERN (MongoDB, Express, React, Node.js) application that analyzes AI tool spending and provides optimization recommendations.

## Stack

- **Frontend**: React 19 + Vite + Tailwind CSS + React Router
- **Backend**: Express.js + Node.js
- **Database**: MongoDB + Mongoose
- **Language**: TypeScript

## Project Structure

```
ai-spend-audit/
├── server/                 # Express backend
│   ├── index.ts           # Server entry point
│   ├── models/            # MongoDB Mongoose schemas
│   └── routes/            # API routes
├── src/                   # React frontend
│   ├── App.tsx            # Main app component
│   ├── main.tsx           # Entry point
│   ├── pages/             # Page components
│   ├── components/        # React components
│   ├── lib/               # Utilities (auditEngine, pricing, etc)
│   └── globals.css        # Tailwind styles
├── lib/                   # Shared types and logic
├── vite.config.ts         # Vite configuration
├── tsconfig.json          # TypeScript configuration
└── package.json           # Dependencies
```

## Setup Instructions

### Prerequisites

- Node.js 16+ and npm
- MongoDB running locally or a MongoDB Atlas URI

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

Create a `.env` file in the root directory:

```env
MONGODB_URI=mongodb://localhost:27017/ai-spend-audit
PORT=5000
NODE_ENV=development
VITE_API_URL=http://localhost:5000
```

### 3. Start Development Servers

Run both frontend and backend simultaneously:

```bash
npm run dev
```

This starts:
- **Frontend**: http://localhost:3000 (Vite dev server)
- **Backend**: http://localhost:5000 (Express server)

### Individual Commands

- `npm run client:dev` - Start React frontend only
- `npm run server:dev` - Start Express backend only
- `npm run build` - Build both frontend and backend
- `npm run build:client` - Build React frontend
- `npm run build:server` - Compile TypeScript backend
- `npm start` - Start production server (requires build first)

## API Endpoints

### Audit Routes

- `POST /api/audit` - Run a new audit
  ```json
  {
    "tools": [
      {
        "toolId": "cursor",
        "planId": "pro",
        "currentMonthlySpend": 20,
        "numberOfSeats": 1,
        "useCase": "coding"
      }
    ],
    "teamSize": 5,
    "useCase": "mixed"
  }
  ```

- `GET /api/audit/:id` - Retrieve audit results

### Lead Routes

- `POST /api/leads` - Capture lead email
  ```json
  {
    "email": "user@example.com",
    "name": "John Doe",
    "company": "ACME Corp",
    "auditResultId": "audit_xxx"
  }
  ```

## Features

- ✅ Support for 8 AI tools (Cursor, Copilot, Claude, ChatGPT, Gemini, Windsurf, APIs)
- ✅ Real-time cost analysis with hardcoded audit logic
- ✅ Shareable audit reports with unique URLs
- ✅ Lead capture form (after showing value)
- ✅ MongoDB persistence for audits and leads
- ✅ Responsive Tailwind CSS design
- ✅ TypeScript throughout

## Architecture

### Frontend (React + Vite)
- Single-page application with client-side routing
- Components: SpendForm, AuditResults, LeadCapture
- State management with hooks and localStorage
- Vite dev server with proxy to backend API

### Backend (Express + Node.js)
- RESTful API routes
- Mongoose ODM for MongoDB
- Middleware: CORS, JSON parsing
- Environment-based configuration

### Database (MongoDB)
- `audits` collection - Stores audit results and recommendations
- `leads` collection - Stores captured lead information

## Development Workflow

1. **Frontend Development**: Edit files in `src/` - changes hot-reload via Vite
2. **Backend Development**: Edit files in `server/` - auto-restart via tsx watch
3. **API Calls**: Frontend proxied to `http://localhost:5000` via Vite config
4. **Database**: MongoDB must be running on configured URI

## Build & Deployment

```bash
# Build both frontend and backend
npm run build

# Output:
# - dist/client/    (React bundle)
# - dist/server/    (Compiled Node.js)

# Start production server
npm start
```

## Testing

```bash
npm test              # Run tests
npm run test:watch    # Watch mode
npm run test:coverage # Coverage report
```

## Key Files

- [server/index.ts](server/index.ts) - Express server setup
- [server/models/Audit.ts](server/models/Audit.ts) - Audit MongoDB schema
- [server/routes/audit.ts](server/routes/audit.ts) - Audit API endpoints
- [src/App.tsx](src/App.tsx) - React Router setup
- [src/pages/Home.tsx](src/pages/Home.tsx) - Main audit page
- [src/lib/auditEngine.ts](src/lib/auditEngine.ts) - Core audit logic

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running: `mongod`
- Check `MONGODB_URI` in `.env`
- For MongoDB Atlas: use full connection string with credentials

### Port Already in Use
- Frontend: Change in `vite.config.ts` → `server.port`
- Backend: Change `PORT` in `.env`

### API Calls Failing
- Ensure backend is running (`npm run server:dev`)
- Check proxy config in `vite.config.ts`
- Verify `VITE_API_URL` in `.env`

## Next Steps

1. Configure MongoDB connection
2. Run `npm install`
3. Run `npm run dev`
4. Open http://localhost:3000
5. Test audit flow
6. Deploy to production (Vercel/Railway for frontend, Railway/Heroku for backend)
