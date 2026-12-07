# Indian RealEstate — Property Valuation & Market Analysis Platform









A full-stack Indian real estate platform for **property discovery, automated Comparative Market Analysis (CMA) valuation, market trend visualization, and role-based property & lead management**. Built with React 19, Vite 7, Tailwind CSS 4, Node.js, Express, and MongoDB—backed by a 10.7 MB Indian real estate dataset.

**Live Demo:** [propval-market-analyzer.netlify.app](https://propval-market-analyzer.netlify.app/)

---

## Key Features

### Valuation & Market Intelligence
- **Automated Property Valuation Engine:** Computes estimated property values using a Comparative Market Analysis (CMA) and heuristic pricing model over approved MongoDB listings—factoring in locality and city price-per-sqft benchmarks (with a ₹5,000/sqft fallback) plus adjustment multipliers for property type, age, furnishing, and floor.
- **Market Analysis Dashboard:** Interactive city- and locality-level trend charts powered by **Recharts**.
- **Side-by-Side Property Comparison:** Compare multiple properties across price, price/sqft, area, configuration, status, and amenities.
- **PDF Valuation Reports:** Export structured property valuation summaries directly to PDF using **jsPDF**.
- **Interactive EMI Calculator:** Real-time home loan EMI, total interest, and amortization breakdown.

### Marketplace & Role-Based Workflows
- **Multi-Criteria Search & Filters:** Filter properties by city, locality, property type (`Apartment`, `Villa`, `Plot`, `Independent House`, `Commercial`, `Studio`, `Penthouse`), status (`Ready to Move`, `Under Construction`, `New Launch`, `Resale`), furnishing, and budget.
- **Role-Based Dashboards:**
  - **Buyer (`/buyer/*`):** Save favorite listings, submit property inquiries, track leads, and access personalized recommendations.
  - **Seller (`/seller/*`):** Create and manage property listings, upload property images via **ImageKit + Multer**, and respond to incoming buyer leads.
  - **Admin (`/admin/*`):** Approve/moderate property listings, manage users, and oversee platform activity.
- **Standalone Demo Mode:** Includes built-in mock property data (`frontend/src/data/properties.js`) so the frontend can run and be previewed even without a live backend connection.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 7 (`vite-plugin-singlefile`), Tailwind CSS 4, React Router v7, Framer Motion 12, Recharts 3, jsPDF 4, Lucide React, React Hot Toast |
| **Backend** | Node.js (ESM), Express 4, Mongoose 8, JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, `helmet`, `express-rate-limit`, `cookie-parser`, `cors` |
| **Data & Media** | MongoDB / MongoDB Atlas, `csv-parse` (10.7 MB `Indian_Real_Estate_Clean_Data.csv`), ImageKit + Multer, Nodemailer |
| **Deployment** | Netlify (Frontend) · Render (Backend API) |

---

## Project Structure

```text
Propert-Valuation_and_Market-Analysis-Tool/
├── backend/
│   ├── config/              # MongoDB connection (db.js) & ImageKit config
│   ├── controllers/         # Auth, Property, Valuation/AI, Lead, Inquiry, Upload logic
│   ├── data/                # Indian_Real_Estate_Clean_Data.csv (10.7 MB dataset)
│   ├── middleware/          # JWT auth, RBAC role guards, error handling
│   ├── models/              # Mongoose schemas: User, Property, Lead, Inquiry
│   ├── routes/              # Express API routers (/auth, /properties, /ai, /leads, /upload)
│   ├── scripts/seed.js      # CSV parser & MongoDB database seeder
│   ├── server.js            # Express app entry point, CORS, security headers, health check
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── api/             # REST client & backend health check (index.js)
│   │   ├── components/      # Navbar, Footer, PropertyCard, SearchFilters, EMICalculator
│   │   ├── context/         # AuthContext & PropertyContext global state
│   │   ├── data/            # Standalone demo fallback dataset (properties.js)
│   │   ├── hooks/           # Custom auth hook (useAuth.jsx)
│   │   ├── pages/           # Home, Properties, PropertyDetails, Valuation, MarketAnalysis,
│   │   │                    # Compare, Login, Register, Buyer/Seller/Admin Dashboards
│   │   └── App.jsx          # Route definitions & role-based wrappers
│   ├── vite.config.js
│   └── package.json
├── LICENSE
└── README.md
```

---

## API Endpoints Reference

Base URL (Local): `http://localhost:5000/api` · Health Check: `GET /api/health`

| Module | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | `/api/auth/*` | Public / Auth | User registration, login, JWT issuance, profile |
| **Properties** | `/api/properties/*` | Public / Seller / Admin | Browse, filter, create, update, approve listings |
| **Valuation & Analytics** | `POST /api/ai/valuation` | Public | CMA & heuristic property valuation calculation |
| **Valuation & Analytics** | `GET /api/ai/market-analysis` | Public | City and locality market statistics & trends |
| **Valuation & Analytics** | `POST /api/ai/price-prediction` | Public | Projected property price estimation |
| **Valuation & Analytics** | `POST /api/ai/compare` | Public | Multi-property comparative breakdown |
| **Valuation & Analytics** | `POST /api/ai/recommendations` | Authenticated | Personalized property suggestions |
| **Leads** | `/api/leads/*` | Authenticated | Buyer-to-seller lead creation & tracking |
| **Uploads** | `/api/upload/*` | Authenticated | Property image upload via Multer & ImageKit |

---

## Getting Started (Local Setup)

### Prerequisites
- **Node.js** v18 or higher
- **MongoDB** (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas)) — *required only for Full-Stack Mode*

### Option 1: Frontend Only (Quick Demo Mode)

```bash
git clone https://github.com/mohitshinde123/Propert-Valuation_and_Market-Analysis-Tool.git
cd Propert-Valuation_and_Market-Analysis-Tool/frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. The app falls back to built-in demo data if no backend is running.

### Option 2: Full-Stack Mode (Frontend + Backend + MongoDB)

#### 1. Configure & Start Backend
```bash
cd backend
npm install
```

Create a `backend/.env` file:
```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
CLIENT_URL=http://localhost:5173

# Optional: Image Uploads (ImageKit)
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint

# Optional: Email Notifications (Nodemailer SMTP)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
```

Seed the database with the Indian Real Estate dataset and launch the server:
```bash
npm run seed
npm run dev
```

#### 2. Configure & Start Frontend
```bash
cd ../frontend
npm install
```

Create a `frontend/.env` file:
```env
VITE_API_URL=http://localhost:5000/api
```

Start the Vite dev server:
```bash
npm run dev
```

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](https://www.google.com/search?q=./LICENSE) file for details.

## Author

**Mohit Shinde** — [@mohitshinde123](https://github.com/mohitshinde123)
