# AI Invoice Generator

A full-stack MERN invoice management app with AI-assisted invoice creation, payment reminder generation, and dashboard insights. Users can register, manage their business profile, create invoices, track payment status, and use Google Gemini to extract invoice details from plain text.

## Features

- User registration and login with JWT authentication
- Protected dashboard and invoice pages
- Create, view, update, and delete invoices
- Automatic subtotal, tax, and total calculations
- Business profile management
- AI invoice parsing from pasted text
- AI-generated payment reminder emails
- AI dashboard insights based on invoice data
- Responsive React UI built with Vite and Tailwind CSS

## Tech Stack

**Frontend**

- React 19
- Vite
- Tailwind CSS
- React Router
- Axios
- Lucide React
- React Hot Toast

**Backend**

- Node.js
- Express
- MongoDB with Mongoose
- JWT authentication
- bcryptjs password hashing
- Google GenAI SDK
- dotenv
- CORS

## Project Structure

```text
.
|-- backend/
|   |-- config/
|   |   `-- db.js
|   |-- controllers/
|   |   |-- aiController.js
|   |   |-- authController.js
|   |   `-- invoiceController.js
|   |-- middlewares/
|   |   `-- authMiddleware.js
|   |-- models/
|   |   |-- Invoice.js
|   |   `-- User.js
|   |-- routes/
|   |   |-- aiRoutes.js
|   |   |-- authRoutes.js
|   |   `-- invoiceRoutes.js
|   |-- .env.example
|   |-- package.json
|   `-- server.js
|-- frontend/
|   `-- invoice-generator/
|       |-- public/
|       |   `-- vite.svg
|       |-- src/
|       |   |-- assets/
|       |   |   |-- hero-img.png
|       |   |   `-- react.svg
|       |   |-- components/
|       |   |   |-- auth/
|       |   |   |   `-- ProtectedRoute.jsx
|       |   |   |-- invoices/
|       |   |   |   |-- CreateWithAIModal.jsx
|       |   |   |   `-- ReminderModal.jsx
|       |   |   |-- landing/
|       |   |   |   |-- Faqs.jsx
|       |   |   |   |-- Features.jsx
|       |   |   |   |-- Footer.jsx
|       |   |   |   |-- Header.jsx
|       |   |   |   |-- Hero.jsx
|       |   |   |   `-- Testimonials.jsx
|       |   |   |-- layout/
|       |   |   |   |-- DashboardLayout.jsx
|       |   |   |   `-- ProfileDropdown.jsx
|       |   |   |-- ui/
|       |   |   |   |-- Button.jsx
|       |   |   |   |-- InputField.jsx
|       |   |   |   |-- SelectField.jsx
|       |   |   |   `-- TextareaField.jsx
|       |   |   `-- AIInsightsCard.jsx
|       |   |-- context/
|       |   |   `-- AuthContext.jsx
|       |   |-- pages/
|       |   |   |-- Auth/
|       |   |   |   |-- Login.jsx
|       |   |   |   `-- SignUp.jsx
|       |   |   |-- Dashboard/
|       |   |   |   `-- Dashboard.jsx
|       |   |   |-- Invoices/
|       |   |   |   |-- AllInvoices.jsx
|       |   |   |   |-- CreateInvoice.jsx
|       |   |   |   `-- InvoiceDetail.jsx
|       |   |   |-- LandingPage/
|       |   |   |   `-- LandingPage.jsx
|       |   |   `-- Profile/
|       |   |       `-- ProfilePage.jsx
|       |   |-- utils/
|       |   |   |-- apiPaths.js
|       |   |   |-- axiosInstance.js
|       |   |   |-- data.js
|       |   |   `-- helper.js
|       |   |-- App.jsx
|       |   |-- index.css
|       |   `-- main.jsx
|       |-- eslint.config.js
|       |-- index.html
|       |-- package.json
|       |-- README.md
|       `-- vite.config.js
`-- README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB connection string
- Google Gemini API key

### Backend Setup

```bash
cd backend
npm install
```

Create or update `backend/.env`:

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend server:

```bash
npm run dev
```

The API will run on `http://localhost:8000` when `PORT=8000` is set.

### Frontend Setup

```bash
cd frontend/invoice-generator
npm install
npm run dev
```

The frontend will run on the URL printed by Vite, usually `http://localhost:5173`.

> Note: The frontend API base URL is currently set in `frontend/invoice-generator/src/utils/apiPaths.js` as `http://localhost:8000`. Keep the backend on port `8000` or update `BASE_URL` there.

## Available Scripts

### Backend

```bash
npm run dev
```

Runs the Express server with Nodemon.

```bash
npm start
```

Runs the Express server with Node.

### Frontend

```bash
npm run dev
```

Starts the Vite development server.

```bash
npm run build
```

Creates a production build.

```bash
npm run preview
```

Previews the production build locally.

```bash
npm run lint
```

Runs ESLint on the frontend source.

## API Routes

### Auth Routes

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Register a new user | Public |
| POST | `/api/auth/login` | Login and receive a JWT | Public |
| GET | `/api/auth/me` | Get logged-in user profile | Private |
| PUT | `/api/auth/me` | Update logged-in user profile | Private |

### Invoice Routes

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| POST | `/api/invoices` | Create an invoice | Private |
| GET | `/api/invoices` | Get all invoices for the user | Private |
| GET | `/api/invoices/:id` | Get one invoice by ID | Private |
| PUT | `/api/invoices/:id` | Update an invoice | Private |
| DELETE | `/api/invoices/:id` | Delete an invoice | Private |

### AI Routes

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| POST | `/api/ai/parse-text` | Parse invoice details from plain text | Private |
| POST | `/api/ai/generate-reminder` | Generate a payment reminder email | Private |
| GET | `/api/ai/dashboard-summary` | Generate dashboard insights | Private |

Private routes require an authorization header:

```http
Authorization: Bearer your_jwt_token
```

## Data Models

### User

- `name`
- `email`
- `password`
- `businessName`
- `address`
- `phone`

### Invoice

- `user`
- `invoiceNumber`
- `invoiceDate`
- `dueDate`
- `billFrom`
- `billTo`
- `items`
- `notes`
- `paymentTerms`
- `status`
- `subtotal`
- `taxTotal`
- `total`

## Notes

- Backend environment variables are loaded with `dotenv`.
- Passwords are hashed before saving with `bcryptjs`.
- Invoice routes are protected with JWT middleware.
- AI features require a valid `GEMINI_API_KEY`.
- `node_modules` and package lock files are intentionally excluded from the structure above for readability.
