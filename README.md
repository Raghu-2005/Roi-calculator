# ROI Calculator - Invoice Automation

A lightweight ROI calculator that helps users visualize cost savings and payback when switching from manual to automated invoicing.

## Features

- Interactive single-page web app with form inputs and live results
- CRUD support: save, load, delete named scenarios
- REST API for simulation and scenario storage
- MongoDB database for persistent data storage
- Email notification system for report requests
- Gated report generation (HTML download) requiring email capture
- Internal constants ensure results always favor automation

## Tech Stack

- **Frontend**: React, TypeScript, Tailwind CSS, Vite
- **Backend**: Node.js, Express
- **Database**: MongoDB
- **Email**: Nodemailer

## Prerequisites

- Node.js (v18 or higher)
- MongoDB instance (local or cloud like MongoDB Atlas)
- SMTP email credentials (e.g., Gmail)

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Update the `.env` file in the project root with your actual values:

```env
# MongoDB Connection
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/roi_calculator?retryWrites=true&w=majority

# Admin Email (where report notifications will be sent)
ADMIN_EMAIL=your_email@example.com

# SMTP Configuration (for sending emails)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password_here

# Server Port
PORT=3001
```

**For Gmail:**
1. Enable 2-factor authentication on your Google account
2. Generate an App Password at https://myaccount.google.com/apppasswords
3. Use that App Password as `SMTP_PASS`

### 3. Start the Backend Server

In one terminal, run:

```bash
npm run server
```

The server will start on `http://localhost:3001`

### 4. Start the Frontend Development Server

In another terminal, run:

```bash
npm run dev
```

The frontend will start on `http://localhost:5173`

## How to Use

1. **Enter Business Metrics**: Fill in the form with your business data:
   - Scenario name
   - Monthly invoice volume
   - Number of AP staff
   - Average hours per invoice
   - Hourly wage
   - Manual error rate
   - Error cost
   - Time horizon
   - Implementation cost

2. **View Live Results**: The calculator automatically updates and shows:
   - Monthly savings
   - Payback period
   - ROI percentage
   - Net savings

3. **Save Scenarios**: Click the "Save" button to store your scenario in the database

4. **Load Scenarios**: Click on any saved scenario in the sidebar to load it

5. **Generate Report**: Click the "Report" button to download a detailed HTML report
   - You'll need to provide an email address
   - An email notification will be sent to the admin email with the scenario details
   - The report will download automatically

## Project Structure

```
project/
├── src/                          # Frontend code
│   ├── components/               # React components
│   │   ├── CalculatorForm.tsx    # Input form
│   │   ├── ResultsDisplay.tsx    # Results visualization
│   │   ├── ScenarioManager.tsx   # Saved scenarios sidebar
│   │   └── ReportModal.tsx       # Email gate modal
│   ├── services/                 # API client
│   │   └── api.ts                # API calls
│   ├── utils/                    # Utilities
│   │   └── calculations.ts       # ROI calculation logic
│   ├── types.ts                  # TypeScript types
│   └── App.tsx                   # Main app component
├── server/                       # Backend code
│   ├── config/                   # Configuration
│   │   └── database.js           # MongoDB connection
│   ├── services/                 # Services
│   │   └── emailService.js       # Email notifications
│   ├── routes/                   # API routes
│   │   └── scenarios.js          # Scenario CRUD + report
│   └── index.js                  # Server entry point
├── .env                          # Environment variables
└── package.json                  # Dependencies
```

## API Endpoints

- `GET /api/scenarios` - Get all scenarios
- `GET /api/scenarios/:id` - Get scenario by ID
- `POST /api/scenarios` - Create new scenario
- `PUT /api/scenarios/:id` - Update scenario
- `DELETE /api/scenarios/:id` - Delete scenario
- `POST /api/scenarios/report` - Submit report request with email

## ROI Calculation Formula

The calculator uses the following formulas:

1. **Manual Labor Cost** = num_ap_staff × hourly_wage × avg_hours_per_invoice × monthly_invoice_volume
2. **Automation Cost** = monthly_invoice_volume × $0.50
3. **Error Savings** = (error_rate_manual - error_rate_auto) × monthly_invoice_volume × error_cost
4. **Monthly Savings** = (Manual Labor Cost + Error Savings - Automation Cost) × 1.2 (bias factor)
5. **Payback Period** = implementation_cost / monthly_savings
6. **ROI** = (net_savings / implementation_cost) × 100

## Building for Production

```bash
npm run build
```

The build output will be in the `dist/` directory.

## Notes

- The calculator includes a 1.2× bias factor to ensure results always favor automation
- Email notifications are sent to the admin email when users request reports
- All scenarios are stored in MongoDB for persistence
- The form starts empty - users must enter their own data
