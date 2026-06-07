# PRD from Cloude

```markdown
# 📦 ERP System — Full Product Requirements Document
## MERN Stack · Cursor Enterprise · AI-Agent Optimized

**Version:** 1.0.0 | **Date:** June 2026 | **Stack:** MongoDB · Express.js · React.js · Node.js

> **AI Agent Instruction:** Every module in this PRD is self-contained. Each includes exact schemas, API contracts, component trees, and atomic tasks. Complete Foundation modules before Transaction modules. Never assume unstated defaults — all values are explicit.

---

## TABLE OF CONTENTS

| # | Module | Priority | Status |
|---|--------|----------|--------|
| 1 | [Executive Summary](#1-executive-summary) | — | — |
| 2 | [System Architecture](#2-system-architecture) | — | — |
| 3 | [Project Structure](#3-project-structure) | — | — |
| 4 | [Global Standards](#4-global-standards) | — | — |
| M01 | [Auth & User Management](#module-01--auth--user-management) | P0 | Foundation |
| M02 | [Company & Configuration](#module-02--company--configuration) | P0 | Foundation |
| M03 | [Customer & Vendor Management](#module-03--customer--vendor-management) | P1 | Master Data |
| M04 | [Product & Inventory](#module-04--product--inventory-management) | P1 | Master Data |
| M05 | [Sales Module](#module-05--sales-module) | P1 | Core |
| M06 | [Purchase Module](#module-06--purchase-module) | P1 | Core |
| M07 | [Payment & Financial](#module-07--payment--financial-module) | P1 | Core |
| M08 | [Tax & Compliance (GST)](#module-08--tax--compliance-gst) | P1 | Core |
| M09 | [Reporting & Analytics](#module-09--reporting--analytics) | P2 | Advanced |
| M10 | [Print & Design Engine](#module-10--print--design-engine) | P2 | Advanced |
| M11 | [Price List](#module-11--price-list) | P2 | Advanced |
| M12 | [Manufacturing (BOM & Job Work)](#module-12--manufacturing-bom--job-work) | P2 | Advanced |
| M13 | [Business Letters](#module-13--business-letters) | P3 | Advanced |
| M14 | [Go Drive (File Management)](#module-14--go-drive-file-management) | P2 | Advanced |
| M15 | [Communication (WhatsApp & Email)](#module-15--communication-whatsapp--email) | P2 | Integration |
| M16 | [Integrations (Tally & Digital Sig.)](#module-16--integrations-tally--digital-signature) | P3 | Integration |
| M17 | [AI Features](#module-17--ai-features) | P1 | AI |
| M18 | [Mobile App (PWA)](#module-18--mobile-app-pwa) | P3 | Mobile |
| — | [Resource Plan](#resource-plan) | — | — |
| — | [Sprint Plan](#sprint-plan) | — | — |
| — | [AI Agent Task Registry](#ai-agent-task-registry) | — | — |
| — | [Appendix](#appendix) | — | — |

---

## 1. EXECUTIVE SUMMARY

### Product Vision
A full-featured, GST-compliant ERP system for Indian small-to-medium businesses. Zero ads, zero third-party branding. Covers the complete business lifecycle: quotation → order → invoice → payment → compliance → reporting.

### Feature Inventory (45 Features from Spec)

| Category | Features |
|----------|----------|
| **No-Brand & Limits** | No Ads/Branding, Max 250 Items/Doc, Max 15,000 Docs/Year |
| **Master Data** | Customer & Product, Advanced Inventory, Price List, Barcode |
| **Sales** | Quotation, Proforma Invoice, Sale Order, Sales Invoice, Delivery Challan, Credit/Debit Note, Export/SEZ Invoices |
| **Purchases** | Purchase Order, Purchase Invoice, Add Purchase Using AI |
| **Financial** | Payment Receipt, Payment Reminder, Daily Income/Expense, Cheque Printing |
| **Tax** | E-Way Bill, E-Invoices, GST Return Filing Reports |
| **Documents** | Business Letters, Document Conversion, Document Duplicate, Bill of Materials |
| **Design/Print** | Invoice Header Design, 15+ Invoice Templates, Thermal Printing, Shipping Label |
| **Data** | Import Customer/Product, Export Data, Reports, Activity Log, Go Drive |
| **Integration** | Tally Integration, Digital Signature, WhatsApp Share, Email Share |
| **Staff** | 10 Staff Accounts (with roles & permissions) |
| **Platform** | Mobile App, Phone & Email Support |
| **AI** | Add Purchase Using AI, Job Work |
| **Custom** | Custom Column & Field |

### Tech Stack

| Layer | Technology | Package/Version |
|-------|-----------|----------------|
| Frontend | React 18 + TypeScript | react@18.3, typescript@5.4 |
| Styling | Tailwind CSS + Shadcn/ui | tailwindcss@3.4 |
| State | Zustand + TanStack Query | zustand@4.5, @tanstack/react-query@5 |
| Backend | Node.js 20 + Express 5 | express@5.0 |
| Database | MongoDB 7 + Mongoose 8 | mongoose@8.0 |
| Auth | JWT (access + refresh) | jsonwebtoken@9.0 |
| File Storage | AWS S3 | @aws-sdk/client-s3@3 |
| PDF Engine | Puppeteer + Handlebars | puppeteer@22, handlebars@4.7 |
| Email | Nodemailer + SendGrid | @sendgrid/mail@8 |
| Queue | Bull (Redis-backed) | bull@4.11 |
| Real-time | Socket.io | socket.io@4.7 |
| Mobile | React Native (Expo) | expo@51 |
| Testing | Vitest (FE) + Jest (BE) + Playwright (E2E) | — |
| Caching | Redis | ioredis@5.3 |

---

## 2. SYSTEM ARCHITECTURE

```
┌──────────────────────────────────────────────────────┐
│                    CLIENT LAYER                       │
│    React Web App (Vite)   │  React Native (Expo)      │
└────────────┬──────────────────────────┬──────────────┘
             │  HTTPS/WSS               │
┌────────────▼──────────────────────────▼──────────────┐
│              API GATEWAY (Express 5)                  │
│  Rate Limiter · JWT Auth · Zod Validation · Logger    │
├───────────────────────────────────────────────────────┤
│                   SERVICE LAYER                        │
│  AuthSvc · InvoiceSvc · InventorySvc · GSTSvc         │
│  PaymentSvc · ReportSvc · PDFSvc · NotificationSvc    │
├──────────────────┬──────────────────────────────────┤
│   MongoDB Atlas  │   Redis (Cache + Bull Queues)      │
│  (Primary Store) │   (Session + Background Jobs)      │
├──────────────────┴──────────────────────────────────┤
│               External Services                        │
│  AWS S3 · SendGrid · WhatsApp API · NIC IRP (GST)    │
│  Tally Gateway · Anthropic API (AI Purchase)          │
└───────────────────────────────────────────────────────┘
```

### Multi-Tenancy Model
- Every MongoDB document carries `companyId: ObjectId`
- All queries MUST filter by `companyId` first
- JWT payload includes `{ userId, companyId, role }`
- Redis keys prefixed: `company:{companyId}:*`

### Document Number Format
```
{PREFIX}/{FINANCIAL_YEAR_SHORT}/{ZERO_PADDED_SEQUENCE}
Examples:
  INV/2526/00001   ← Sales Invoice
  PO/2526/00001    ← Purchase Order
  QT/2526/00001    ← Quotation
  DC/2526/00001    ← Delivery Challan
  CN/2526/00001    ← Credit Note
```

---

## 3. PROJECT STRUCTURE

```
erp-system/
├── apps/
│   └── web/                              # React 18 frontend
│       └── src/
│           ├── assets/                   # Static images, fonts
│           ├── components/
│           │   ├── ui/                   # Shadcn/ui base (Button, Input, Dialog…)
│           │   ├── forms/                # DocumentForm, LineItemsTable, AddressForm
│           │   ├── tables/               # DataTable with sort/filter/pagination
│           │   ├── charts/               # Recharts wrappers
│           │   └── shared/               # Layout, Sidebar, Breadcrumb, TopBar
│           ├── features/                 # Feature slices (co-located pages+components)
│           │   ├── auth/
│           │   ├── customers/
│           │   ├── products/
│           │   ├── inventory/
│           │   ├── sales/                # invoices, quotations, saleOrders, etc.
│           │   ├── purchases/
│           │   ├── payments/
│           │   ├── gst/                  # ewayBill, eInvoice, returns
│           │   ├── reports/
│           │   ├── manufacturing/        # bom, jobWork
│           │   ├── drive/               # Go Drive
│           │   ├── settings/             # company, users, templates, customFields
│           │   └── ai/                   # AI purchase, AI assistant
│           ├── hooks/                    # useInvoiceCalc, useDebounce, usePermission…
│           ├── lib/                      # axios instance, utils, formatters
│           ├── stores/                   # Zustand stores (auth, ui, company)
│           ├── types/                    # Shared TypeScript interfaces
│           ├── App.tsx
│           └── main.tsx
│
├── server/                               # Node.js + Express backend
│   └── src/
│       ├── config/
│       │   ├── database.ts               # Mongoose connection
│       │   ├── redis.ts                  # ioredis connection
│       │   └── env.ts                    # Zod-validated env
│       ├── middleware/
│       │   ├── auth.ts                   # JWT verification
│       │   ├── permissions.ts            # Role/module permission check
│       │   ├── errorHandler.ts           # Global error handler
│       │   ├── rateLimiter.ts            # express-rate-limit config
│       │   ├── validate.ts               # Zod request validator
│       │   └── activityLogger.ts         # Auto-log all mutations
│       ├── models/                       # All Mongoose schemas
│       ├── routes/                       # Express routers (v1)
│       ├── services/                     # Business logic (no DB calls in routes)
│       ├── jobs/                         # Bull queue workers
│       │   ├── emailQueue.ts
│       │   ├── whatsappQueue.ts
│       │   └── reminderQueue.ts
│       ├── utils/
│       │   ├── pdf.ts                    # Puppeteer + Handlebars PDF engine
│       │   ├── gst-calc.ts               # GST calculation helpers
│       │   ├── tally-xml.ts              # Tally XML generator
│       │   ├── number-words.ts           # Amount in words (Indian format)
│       │   ├── barcode.ts                # bwip-js + qrcode generator
│       │   └── sequence.ts               # Document number generator
│       ├── templates/                    # Handlebars HBS templates
│       │   ├── invoices/                 # 15+ invoice templates
│       │   ├── emails/                   # Email HTML templates
│       │   └── labels/                   # Shipping label, cheque
│       └── app.ts
│
├── packages/
│   └── shared/                           # Shared types (FE + BE consume)
│       └── src/types/
│           ├── invoice.types.ts
│           ├── customer.types.ts
│           └── gst.types.ts
│
├── docker-compose.yml
├── .github/workflows/ci.yml
└── README.md
```

---

## 4. GLOBAL STANDARDS

### 4.1 Environment Variables

**server/.env**
```env
# App
NODE_ENV=development
PORT=5000
API_VERSION=v1

# Database
MONGO_URI=mongodb+srv://user:pass@cluster.mongodb.net/erp

# Auth
JWT_ACCESS_SECRET=<64-char-random>
JWT_REFRESH_SECRET=<64-char-random>
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=7d

# Redis
REDIS_URL=redis://localhost:6379

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET=erp-files
AWS_REGION=ap-south-1
AWS_CLOUDFRONT_URL=https://cdn.yourdomain.com

# Email
SENDGRID_API_KEY=
FROM_EMAIL=noreply@yourdomain.com

# WhatsApp (Meta Business API)
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_API_TOKEN=
WHATSAPP_API_VERSION=v19.0

# GST / IRP (E-Invoice)
GSP_USERNAME=
GSP_PASSWORD=
IRP_BASE_URL=https://einvoice1-sandbox.nic.in

# Tally
TALLY_SERVER_URL=http://localhost:9000

# AI
ANTHROPIC_API_KEY=

# Puppeteer
PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser
```

**apps/web/.env.local**
```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
VITE_SOCKET_URL=http://localhost:5000
VITE_APP_NAME=ERP Pro
VITE_ENV=development
```

### 4.2 Standard API Response Envelope

```typescript
// ✅ Success Response
{
  "success": true,
  "data": T,
  "message": "string (optional)",
  "pagination": {              // Only for list endpoints
    "total": 150,
    "page": 1,
    "limit": 20,
    "pages": 8
  }
}

// ❌ Error Response
{
  "success": false,
  "error": {
    "code": "INVOICE_NOT_FOUND",   // Snake case enum
    "message": "Human-readable message",
    "details": {}                   // Optional zod errors, etc.
  }
}
```

### 4.3 Universal Schema Fields (Append to every Mongoose schema)

```typescript
// server/src/models/_common.ts
export const commonFields = {
  companyId:  { type: Schema.Types.ObjectId, ref: 'Company', required: true, index: true },
  createdBy:  { type: Schema.Types.ObjectId, ref: 'User' },
  updatedBy:  { type: Schema.Types.ObjectId, ref: 'User' },
  isDeleted:  { type: Boolean, default: false, index: true },
};
// All schemas use: { timestamps: true } for createdAt/updatedAt
```

### 4.4 Pagination Query Standard

All list endpoints accept:
```
GET /api/v1/invoices?page=1&limit=20&search=Amit&sortBy=date&sortOrder=desc&status=unpaid&fromDate=2025-04-01&toDate=2026-03-31
```

### 4.5 GST Calculation Rules

```typescript
// server/src/utils/gst-calc.ts
const GST_RATES = [0, 0.1, 0.25, 1.5, 3, 5, 12, 18, 28]; // Valid rates

interface LineItemTax {
  taxable: number;    // Amount after discount
  cgst: number;       // Intra-state: rate/2
  sgst: number;       // Intra-state: rate/2
  igst: number;       // Inter-state: full rate
  cess: number;       // Additional cess
}

// Supply type determination:
// companyStateCode === customerStateCode → INTRA-STATE (CGST + SGST)
// companyStateCode !== customerStateCode → INTER-STATE (IGST)
// supplyType === 'export' || 'sez' → IGST at 0% (or with refund)
```

### 4.6 Document Limit Guards

```typescript
// server/src/middleware/documentLimits.ts
// Check before creating any transaction document:
// 1. Count docs in current FY for companyId → if >= 15000, block with DOC_LIMIT_REACHED
// 2. Count line items in request → if > 250, block with ITEM_LIMIT_EXCEEDED
// 3. Count staff users → if >= 10 and creating new user, block with STAFF_LIMIT_REACHED
```

---

## MODULE 01 — AUTH & USER MANAGEMENT

**Depends on:** Nothing | **Build Order:** 1st | **Priority:** P0

### Features
- Company + Admin registration flow
- JWT login (access token 15min + refresh token 7d)
- 10 staff accounts per company with role-based access
- Roles: `admin` | `manager` | `staff` | `viewer`
- Granular per-module permissions (override role defaults)
- Password reset via email OTP

### Mongoose Schemas

```typescript
// server/src/models/user.model.ts
const UserSchema = new Schema({
  companyId:    { type: Schema.Types.ObjectId, ref: 'Company', required: true },
  name:         { type: String, required: true, trim: true },
  email:        { type: String, required: true, lowercase: true },
  phone:        { type: String },
  password:     { type: String, required: true, select: false },
  role:         { type: String, enum: ['admin','manager','staff','viewer'], default: 'staff' },
  permissions:  [{
    module:   String,    // 'sales'|'purchases'|'inventory'|'reports'|'settings'…
    actions:  [String]   // ['read','create','update','delete','print','share']
  }],
  avatar:              String,          // S3 URL
  isActive:            { type: Boolean, default: true },
  lastLogin:           Date,
  refreshTokens:       { type: [String], select: false },
  passwordResetToken:  { type: String, select: false },
  passwordResetExpiry: { type: Date, select: false },
  ...commonFields
}, { timestamps: true });

UserSchema.index({ companyId: 1, email: 1 }, { unique: true });
UserSchema.index({ companyId: 1, isActive: 1 });
```

### API Endpoints

| Method | Route | Auth | Body/Params | Description |
|--------|-------|------|-------------|-------------|
| POST | `/api/v1/auth/register` | None | `{companyName, name, email, password, phone}` | Register company + admin |
| POST | `/api/v1/auth/login` | None | `{email, password}` | Login |
| POST | `/api/v1/auth/refresh` | Refresh cookie | — | Get new access token |
| POST | `/api/v1/auth/logout` | Bearer | — | Invalidate refresh token |
| POST | `/api/v1/auth/forgot-password` | None | `{email}` | Send OTP to email |
| POST | `/api/v1/auth/reset-password` | None | `{email, otp, newPassword}` | Reset password |
| GET | `/api/v1/auth/me` | Bearer | — | Get current user |
| GET | `/api/v1/users` | Admin | `?page&limit&search` | List all staff |
| POST | `/api/v1/users` | Admin | `{name, email, phone, password, role, permissions}` | Create staff |
| GET | `/api/v1/users/:id` | Admin/Self | — | Get user |
| PATCH | `/api/v1/users/:id` | Admin/Self | `{name, phone, avatar, role}` | Update user |
| PATCH | `/api/v1/users/:id/permissions` | Admin | `{permissions[]}` | Update permissions |
| DELETE | `/api/v1/users/:id` | Admin | — | Deactivate user |

### Response: POST /auth/login
```json
{
  "success": true,
  "data": {
    "user": { "_id": "...", "name": "Amit", "email": "...", "role": "admin", "companyId": "..." },
    "accessToken": "<jwt>",
    "company": { "_id": "...", "name": "My Company", "gstin": "..." }
  }
}
```

### Zustand Auth Store
```typescript
// apps/web/src/stores/auth.store.ts
interface AuthState {
  user: User | null;
  company: Company | null;
  accessToken: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
  refreshToken: () => Promise<string>;
  updateUser: (data: Partial<User>) => void;
}
```

### Frontend Components
```
features/auth/
├── pages/   LoginPage.tsx · ForgotPasswordPage.tsx · ResetPasswordPage.tsx
├── forms/   LoginForm.tsx · ForgotPasswordForm.tsx
└── guards/  AuthGuard.tsx · PermissionGuard.tsx (wrap routes)

features/settings/users/
├── pages/   UserListPage.tsx · UserFormPage.tsx
└── components/
    ├── UserTable.tsx           # DataTable with role badge
    ├── UserForm.tsx            # Tabs: Basic, Permissions
    ├── PermissionsEditor.tsx   # Module × Action checkbox matrix
    └── RoleBadge.tsx           # Color-coded role chip
```

### AI Agent Tasks
```yaml
TASK-AUTH-01: [BE] Create User schema (user.model.ts) with all fields and indexes
TASK-AUTH-02: [BE] Create auth service: register, login, refresh, logout, forgotPassword, resetPassword
TASK-AUTH-03: [BE] JWT middleware (auth.ts) — verify Bearer token, attach req.user
TASK-AUTH-04: [BE] Permissions middleware — check req.user.permissions against module/action
TASK-AUTH-05: [BE] User CRUD routes with zod validation (max 10 staff guard)
TASK-AUTH-06: [FE] Create axios instance with interceptors (auto-refresh on 401)
TASK-AUTH-07: [FE] Zustand auth store with persist (localStorage accessToken)
TASK-AUTH-08: [FE] LoginPage.tsx with react-hook-form + zod validation
TASK-AUTH-09: [FE] AuthGuard + PermissionGuard HOC for route protection
TASK-AUTH-10: [FE] UserListPage + PermissionsEditor matrix component
TASK-AUTH-11: [TEST] Jest tests for auth service (login, refresh, limits)
```

### Acceptance Criteria
```gherkin
Given a valid email and password
When POST /api/v1/auth/login
Then response includes accessToken (exp 15min) and sets refreshToken cookie (httpOnly, exp 7d)

Given a company already having 10 active staff
When admin POSTs to /api/v1/users
Then API returns 403 { error: { code: "STAFF_LIMIT_REACHED" } }

Given a user with role "viewer"
When they send DELETE to any resource
Then API returns 403 { error: { code: "INSUFFICIENT_PERMISSIONS" } }
```

---

## MODULE 02 — COMPANY & CONFIGURATION

**Depends on:** M01 | **Priority:** P0

### Features
- Company profile: name, GSTIN, address, logo, bank accounts, digital signature
- Financial year settings (April start)
- Document number sequence management
- Tax defaults
- Subscription limits tracking (15,000 docs/year, 10 staff)

### Mongoose Schema

```typescript
// server/src/models/company.model.ts
const CompanySchema = new Schema({
  name:         { type: String, required: true },
  displayName:  String,
  gstin:        { type: String, match: /^[0-9]{2}[A-Z]{5}[0-9]{4}[A-Z]{1}[1-9A-Z]{1}Z[0-9A-Z]{1}$/ },
  pan:          String,
  address: {
    line1: String, line2: String, city: String,
    state: String, stateCode: Number, pincode: String,
    country: { type: String, default: 'India' }
  },
  contact: { phone: String, mobile: String, email: String, website: String },
  logo:         String,           // S3 URL
  signature:    String,           // S3 URL (scanned DSC image)
  bankAccounts: [{
    bankName: String, accountNumber: String, ifscCode: String,
    branchName: String,
    accountType: { type: String, enum: ['current','savings'] },
    isDefault:  Boolean
  }],
  financialYear: {
    startMonth: { type: Number, default: 4 },
    current:    String              // e.g., '2025-26'
  },
  sequences: {
    invoice:          { prefix: { type: String, default: 'INV' }, next: { type: Number, default: 1 } },
    purchase:         { prefix: { type: String, default: 'PUR' }, next: { type: Number, default: 1 } },
    quotation:        { prefix: { type: String, default: 'QT'  }, next: { type: Number, default: 1 } },
    saleOrder:        { prefix: { type: String, default: 'SO'  }, next: { type: Number, default: 1 } },
    purchaseOrder:    { prefix: { type: String, default: 'PO'  }, next: { type: Number, default: 1 } },
    deliveryChallan:  { prefix: { type: String, default: 'DC'  }, next: { type: Number, default: 1 } },
    creditNote:       { prefix: { type: String, default: 'CN'  }, next: { type: Number, default: 1 } },
    debitNote:        { prefix: { type: String, default: 'DN'  }, next: { type: Number, default: 1 } },
    proformaInvoice:  { prefix: { type: String, default: 'PI'  }, next: { type: Number, default: 1 } },
    receipt:          { prefix: { type: String, default: 'REC' }, next: { type: Number, default: 1 } },
    jobWork:          { prefix: { type: String, default: 'JW'  }, next: { type: Number, default: 1 } },
  },
  defaultTaxRate: { type: Number, default: 18 },
  currency:       { type: String, default: 'INR' },
  dateFormat:     { type: String, default: 'DD/MM/YYYY' },
  subscription: {
    plan:                   String,
    validTill:              Date,
    maxDocumentsPerYear:    { type: Number, default: 15000 },
    maxStaffAccounts:       { type: Number, default: 10 },
    currentYearDocCount:    { type: Number, default: 0 }
  }
}, { timestamps: true });
```

### Sequence Generator Utility
```typescript
// server/src/utils/sequence.ts
// CRITICAL: Use findOneAndUpdate with $inc to avoid race conditions
async function getNextSequenceNumber(
  companyId: string,
  sequenceKey: keyof Company['sequences']
): Promise<string> {
  const company = await Company.findOneAndUpdate(
    { _id: companyId },
    { $inc: { [`sequences.${sequenceKey}.next`]: 1 } },
    { new: false }  // Get OLD value (before increment)
  );
  const seq = company.sequences[sequenceKey];
  const fy = getCurrentFinancialYearShort();   // '2526'
  const padded = String(seq.next).padStart(5, '0');
  return `${seq.prefix}/${fy}/${padded}`;
}
```

### Custom Field Schema
```typescript
// server/src/models/customField.model.ts
const CustomFieldSchema = new Schema({
  module:       { type: String, enum: ['invoice','purchase','quotation','customer','product'], required: true },
  fieldName:    { type: String, required: true },     // Internal key
  fieldLabel:   { type: String, required: true },     // Display label
  fieldType:    { type: String, enum: ['text','number','date','select','checkbox','textarea'] },
  options:      [String],                             // For 'select' type
  isRequired:   { type: Boolean, default: false },
  defaultValue: Schema.Types.Mixed,
  position:     Number,                               // Sort order
  isActive:     { type: Boolean, default: true },
  ...commonFields
}, { timestamps: true });
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/company` | Get company profile |
| PATCH | `/api/v1/company` | Update profile |
| POST | `/api/v1/company/logo` | Upload logo (multipart) |
| POST | `/api/v1/company/signature` | Upload signature image |
| GET | `/api/v1/company/sequences` | Get all sequences |
| PATCH | `/api/v1/company/sequences` | Reset/update sequences |
| GET | `/api/v1/custom-fields?module=invoice` | List custom fields |
| POST | `/api/v1/custom-fields` | Create custom field |
| PATCH | `/api/v1/custom-fields/:id` | Update field |
| DELETE | `/api/v1/custom-fields/:id` | Delete field |
| PATCH | `/api/v1/custom-fields/reorder` | Reorder fields (array of IDs) |

### AI Agent Tasks
```yaml
TASK-COMP-01: [BE] Company schema + CompanyService (get, update, upload logo to S3)
TASK-COMP-02: [BE] Sequence number generator utility (atomic $inc)
TASK-COMP-03: [BE] CustomField model + CRUD endpoints
TASK-COMP-04: [BE] Financial year helper functions (getCurrentFY, getYearRange)
TASK-COMP-05: [FE] CompanySettingsPage (tabs: Profile, Bank Accounts, Sequences, GST)
TASK-COMP-06: [FE] LogoUpload + SignatureUpload components (drag-drop + crop)
TASK-COMP-07: [FE] CustomFieldsManager (drag-to-reorder with @dnd-kit/sortable)
```

---

## MODULE 03 — CUSTOMER & VENDOR MANAGEMENT

**Depends on:** M01, M02 | **Priority:** P1

### Features
- Customer master + Vendor master (same collection, `type` field discriminates)
- Multiple shipping addresses per customer
- GSTIN-based auto-populate (optional: GST API lookup)
- Opening balance entry
- Credit limit & credit days
- Bulk import via CSV/Excel (xlsx package)
- Excel export
- Customer ledger (all transactions aggregated)

### Mongoose Schema

```typescript
// server/src/models/customer.model.ts
const AddressSchema = new Schema({
  label: String, line1: String, line2: String, city: String,
  state: String, stateCode: Number, pincode: String, country: { type: String, default: 'India' }
}, { _id: true });

const CustomerSchema = new Schema({
  type:         { type: String, enum: ['customer','vendor','both'], required: true },
  name:         { type: String, required: true, trim: true },
  displayName:  String,
  gstin:        String,
  pan:          String,
  billingAddress:    AddressSchema,
  shippingAddresses: [AddressSchema],
  contact: {
    phone: String, mobile: String, email: String,
    website: String, contactPerson: String
  },
  financials: {
    openingBalance:       { type: Number, default: 0 },
    openingBalanceType:   { type: String, enum: ['debit','credit'], default: 'debit' },
    creditLimit:          { type: Number, default: 0 },
    creditDays:           { type: Number, default: 30 },
    currentBalance:       { type: Number, default: 0 }   // Recalculated via aggregation
  },
  gstInfo: {
    isGSTRegistered: Boolean,
    placeOfSupply:   String,
    stateCode:       Number
  },
  bankDetails: { bankName: String, accountNumber: String, ifscCode: String },
  customFields: Schema.Types.Mixed,   // Populated from CustomField schema
  tags:     [String],
  notes:    String,
  isActive: { type: Boolean, default: true },
  ...commonFields
}, { timestamps: true });

CustomerSchema.index({ companyId: 1, name: 'text', gstin: 'text', 'contact.phone': 'text' });
CustomerSchema.index({ companyId: 1, type: 1, isActive: 1 });
```

### Import CSV Format
```
Required: name, type (customer|vendor|both)
Optional: gstin, pan, phone, email, city, state, stateCode, pincode,
          creditLimit, creditDays, openingBalance, openingBalanceType
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/customers?type=customer&search=Amit&page=1&limit=20` | List |
| POST | `/api/v1/customers` | Create |
| GET | `/api/v1/customers/:id` | Detail |
| PATCH | `/api/v1/customers/:id` | Update |
| DELETE | `/api/v1/customers/:id` | Soft delete |
| GET | `/api/v1/customers/:id/ledger` | Transaction ledger (aggregated) |
| GET | `/api/v1/customers/:id/outstanding` | Outstanding amount |
| POST | `/api/v1/customers/import` | Bulk import (multipart/form-data CSV/Excel) |
| GET | `/api/v1/customers/export` | Export to Excel |
| GET | `/api/v1/vendors` | List vendors (shorthand for type=vendor) |

### AI Agent Tasks
```yaml
TASK-CUST-01: [BE] Customer schema + CustomerService (CRUD, balance recalculation)
TASK-CUST-02: [BE] Customer ledger aggregation (join Invoice, Payment, Purchase collections)
TASK-CUST-03: [BE] CSV/Excel import using multer + xlsx (validate, dedup, bulk insert)
TASK-CUST-04: [BE] Excel export using exceljs (styled header, auto-column width)
TASK-CUST-05: [FE] CustomerListPage — DataTable with search, type filter, balance column
TASK-CUST-06: [FE] CustomerFormPage — Tabs: Basic, Addresses, Financial, Bank, Notes
TASK-CUST-07: [FE] CustomerLedger — timeline of all transactions with running balance
TASK-CUST-08: [FE] ImportModal — CSV upload → preview table → error rows highlighted red → confirm
```

---

## MODULE 04 — PRODUCT & INVENTORY MANAGEMENT

**Depends on:** M01, M02 | **Priority:** P1

### Features
- Product/service/raw material master with HSN code
- Category hierarchy (parent → child)
- Multi-warehouse stock tracking
- Opening stock entry
- Stock adjustment (add/remove with reason)
- Low stock alerts
- Barcode generation (CODE128, QR) — print ready
- Import/export products via Excel

### Mongoose Schemas

```typescript
// server/src/models/product.model.ts
const ProductSchema = new Schema({
  name:         { type: String, required: true, trim: true },
  sku:          String,
  barcode:      String,
  hsnCode:      String,    // HSN (goods) or SAC (services)
  category:     { type: Schema.Types.ObjectId, ref: 'Category' },
  unit:         { type: String, enum: ['pcs','kg','gm','lt','ml','mtr','cm','box','dozen','pair','set','hr','day','month'] },
  type:         { type: String, enum: ['product','service','raw_material','finished_good'], default: 'product' },
  description:  String,
  images:       [String],   // S3 URLs
  pricing: {
    purchaseRate: Number,
    sellingRate:  Number,
    mrp:          Number,
    taxType:      { type: String, enum: ['inclusive','exclusive'], default: 'exclusive' },
    taxRate:      { type: Number, enum: [0,0.1,0.25,1.5,3,5,12,18,28], default: 18 }
  },
  stock: {
    openingStock:    { type: Number, default: 0 },
    currentStock:    { type: Number, default: 0 },  // Updated on every transaction
    minStockLevel:   Number,
    maxStockLevel:   Number,
    reorderPoint:    Number
  },
  isInventoryTracked: { type: Boolean, default: true },
  customFields:       Schema.Types.Mixed,
  isActive:           { type: Boolean, default: true },
  ...commonFields
}, { timestamps: true });

ProductSchema.index({ companyId: 1, name: 'text', sku: 'text', barcode: 'text', hsnCode: 'text' });
```

```typescript
// server/src/models/inventoryTx.model.ts  (Inventory Transaction Log)
const InventoryTxSchema = new Schema({
  productId:     { type: Schema.Types.ObjectId, ref: 'Product', required: true },
  warehouseId:   { type: Schema.Types.ObjectId, ref: 'Warehouse' },
  txType:        { type: String, enum: ['purchase','sale','adjustment','transfer','return','opening'], required: true },
  quantity:      { type: Number, required: true },  // +ve = in, -ve = out
  rate:          Number,
  referenceId:   Schema.Types.ObjectId,
  referenceType: String,   // 'Invoice'|'Purchase'|'Adjustment'
  referenceNo:   String,
  notes:         String,
  balanceAfter:  Number,   // Stock balance after this transaction
  ...commonFields
}, { timestamps: true });
```

### Barcode Generation
```typescript
// server/src/utils/barcode.ts
import bwipjs from 'bwip-js';
import QRCode from 'qrcode';

// Generate CODE128 barcode → PNG buffer → upload to S3
async function generateBarcode(text: string): Promise<string> { /* ... */ }

// Generate QR code → PNG buffer → upload to S3
async function generateQRCode(data: string): Promise<string> { /* ... */ }
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/products` | List products (paginated) |
| POST | `/api/v1/products` | Create product |
| GET | `/api/v1/products/:id` | Get product |
| PATCH | `/api/v1/products/:id` | Update product |
| DELETE | `/api/v1/products/:id` | Soft delete |
| GET | `/api/v1/products/:id/stock-history` | Inventory transactions |
| POST | `/api/v1/products/:id/barcode` | Generate barcode/QR |
| POST | `/api/v1/products/import` | Bulk import |
| GET | `/api/v1/products/export` | Export to Excel |
| GET | `/api/v1/inventory` | Stock list (all products with current stock) |
| POST | `/api/v1/inventory/adjust` | Manual stock adjustment |
| GET | `/api/v1/inventory/low-stock` | Products below minStockLevel |
| GET | `/api/v1/categories` | List categories |
| POST | `/api/v1/categories` | Create category |
| PATCH | `/api/v1/categories/:id` | Update |
| DELETE | `/api/v1/categories/:id` | Delete |

### AI Agent Tasks
```yaml
TASK-PROD-01: [BE] Product, Category, Warehouse, InventoryTx schemas
TASK-PROD-02: [BE] ProductService — CRUD + stock updates (atomic $inc on Product.stock.currentStock)
TASK-PROD-03: [BE] Barcode generation endpoint (bwip-js + qrcode → S3)
TASK-PROD-04: [BE] Low stock alert — runs via Bull cron job daily
TASK-PROD-05: [BE] Product import/export (xlsx package)
TASK-PROD-06: [FE] ProductListPage — DataTable with stock level progress bars
TASK-PROD-07: [FE] ProductFormPage — Tabs: Basic, Pricing, Stock, Images
TASK-PROD-08: [FE] InventoryDashboard — stock table + adjustment form modal
TASK-PROD-09: [FE] BarcodeModal — display barcode/QR + browser print
```

---

## MODULE 05 — SALES MODULE

**Depends on:** M03, M04 | **Priority:** P1

### Features (8 document types)
- Quotation → (convert) → Sale Order → (convert) → Sales Invoice
- Proforma Invoice
- Delivery Challan
- Credit Note / Debit Note
- Export Invoice / SEZ Invoice
- All documents: duplicate, PDF download, send via email/WhatsApp
- Max 250 line items per document

### Core Shared Schema — Line Item

```typescript
// Embedded in every sales/purchase document
const LineItemSchema = new Schema({
  productId:    Schema.Types.ObjectId,  // Ref (optional, service items may not have)
  productName:  { type: String, required: true },  // Snapshot
  description:  String,
  hsnCode:      String,
  unit:         String,
  quantity:     { type: Number, required: true, min: 0.001 },
  rate:         { type: Number, required: true },
  discount:     { type: Number, default: 0 },
  discountType: { type: String, enum: ['percent','amount'], default: 'percent' },
  taxRate:      { type: Number, default: 0 },
  taxBreakup:   { cgst: Number, sgst: Number, igst: Number, cess: { type: Number, default: 0 } },
  amount:       Number,       // rate × qty − discount
  taxAmount:    Number,
  totalAmount:  Number,       // amount + taxAmount
  customFields: Schema.Types.Mixed
}, { _id: true });
```

### Core Sales Document Schema

```typescript
// server/src/models/invoice.model.ts (master sales document schema)
const InvoiceSchema = new Schema({
  invoiceNumber:  { type: String, unique: true },
  invoiceType:    { type: String, enum: ['tax','proforma','export','sez','bill_of_supply'], default: 'tax' },
  date:           { type: Date, required: true },
  dueDate:        Date,
  customerId:     { type: Schema.Types.ObjectId, ref: 'Customer', required: true },
  customerSnapshot: { name: String, gstin: String, address: Object }, // Snapshot at creation
  billingAddress:   Object,
  shippingAddress:  Object,
  placeOfSupply:    String,
  supplyType:       { type: String, enum: ['intraState','interState','export','sez'] },
  items:            {
    type: [LineItemSchema],
    validate: { validator: (v) => v.length <= 250, message: 'Max 250 line items allowed' }
  },
  totals: {
    subtotal: Number, totalDiscount: Number, totalTaxable: Number,
    cgst: Number, sgst: Number, igst: Number, cess: Number,
    totalTax: Number, roundOff: Number, grandTotal: Number
  },
  amountInWords:    String,    // "Rupees Forty-Five Thousand Five Hundred Only"
  paymentStatus:    { type: String, enum: ['unpaid','partial','paid'], default: 'unpaid' },
  paidAmount:       { type: Number, default: 0 },
  balanceDue:       Number,
  sourceQuotationId:  Schema.Types.ObjectId,
  sourceSaleOrderId:  Schema.Types.ObjectId,
  templateId:         { type: String, default: 'template-1' },
  notes:              String,
  termsConditions:    String,
  shippingDetails: {
    transporterName: String, vehicleNumber: String, lrNumber: String, dispatchDate: Date
  },
  eInvoice: {
    irn: String, ackNumber: String, ackDate: Date, qrCode: String,
    status: { type: String, enum: ['pending','generated','cancelled'], default: 'pending' }
  },
  eWayBillNumber:   String,
  customFields:     Schema.Types.Mixed,
  status:           { type: String, enum: ['draft','confirmed','cancelled'], default: 'draft' },
  ...commonFields
}, { timestamps: true });

InvoiceSchema.index({ companyId: 1, date: -1 });
InvoiceSchema.index({ companyId: 1, customerId: 1 });
InvoiceSchema.index({ companyId: 1, paymentStatus: 1 });
InvoiceSchema.index({ companyId: 1, invoiceNumber: 1 }, { unique: true });
```

### GST Calculation Implementation

```typescript
// server/src/utils/gst-calc.ts
export function calculateDocumentTotals(
  items: LineItemInput[],
  supplyType: 'intraState' | 'interState' | 'export' | 'sez'
): DocumentTotals {
  let subtotal = 0, totalDiscount = 0, cgst = 0, sgst = 0, igst = 0;
  const isInterState = supplyType !== 'intraState';

  for (const item of items) {
    const gross       = item.quantity * item.rate;
    const discAmt     = item.discountType === 'percent' ? gross * item.discount / 100 : item.discount;
    const taxable     = gross - discAmt;
    const itemTax     = taxable * item.taxRate / 100;

    item.amount       = taxable;
    item.taxAmount    = itemTax;
    item.totalAmount  = taxable + itemTax;

    if (isInterState) {
      item.taxBreakup = { cgst: 0, sgst: 0, igst: itemTax, cess: 0 };
      igst += itemTax;
    } else {
      const half = itemTax / 2;
      item.taxBreakup = { cgst: half, sgst: half, igst: 0, cess: 0 };
      cgst += half; sgst += half;
    }

    subtotal       += taxable;
    totalDiscount  += discAmt;
  }

  const totalTax    = cgst + sgst + igst;
  const rawTotal    = subtotal + totalTax;
  const roundOff    = Math.round(rawTotal) - rawTotal;
  const grandTotal  = Math.round(rawTotal);

  return { subtotal, totalDiscount, totalTaxable: subtotal, cgst, sgst, igst,
           cess: 0, totalTax, roundOff, grandTotal };
}
```

### API Endpoints — All Sales Documents

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/quotations` | List quotations |
| POST | `/api/v1/quotations` | Create |
| GET | `/api/v1/quotations/:id` | Get |
| PATCH | `/api/v1/quotations/:id` | Update (only draft) |
| DELETE | `/api/v1/quotations/:id` | Cancel |
| POST | `/api/v1/quotations/:id/convert-to-order` | Convert → Sale Order |
| POST | `/api/v1/quotations/:id/convert-to-invoice` | Convert → Invoice |
| GET | `/api/v1/quotations/:id/pdf` | Download PDF |
| POST | `/api/v1/quotations/:id/send` | Send email/WhatsApp |
| POST | `/api/v1/quotations/:id/duplicate` | Duplicate document |
| GET | `/api/v1/sale-orders` | List sale orders |
| POST | `/api/v1/sale-orders` | Create |
| POST | `/api/v1/sale-orders/:id/convert-to-invoice` | Convert → Invoice |
| GET | `/api/v1/invoices` | List invoices |
| POST | `/api/v1/invoices` | Create (triggers inventory deduction) |
| PATCH | `/api/v1/invoices/:id` | Update (draft only) |
| POST | `/api/v1/invoices/:id/cancel` | Cancel (restores inventory) |
| GET | `/api/v1/invoices/:id/pdf` | PDF (cached S3) |
| POST | `/api/v1/invoices/:id/duplicate` | Duplicate |
| POST | `/api/v1/invoices/:id/send` | Send |
| GET | `/api/v1/proforma-invoices` | List |
| POST | `/api/v1/proforma-invoices` | Create |
| POST | `/api/v1/proforma-invoices/:id/convert` | → Invoice |
| GET | `/api/v1/delivery-challans` | List |
| POST | `/api/v1/delivery-challans` | Create |
| GET | `/api/v1/credit-notes` | List |
| POST | `/api/v1/credit-notes` | Create |
| GET | `/api/v1/debit-notes` | List |
| POST | `/api/v1/debit-notes` | Create |

### Frontend Components Tree

```
features/sales/
├── pages/
│   ├── InvoiceListPage.tsx        # Shared DataTable list page
│   ├── InvoiceFormPage.tsx        # Full invoice create/edit
│   ├── QuotationFormPage.tsx      # Extends InvoiceFormPage
│   ├── SaleOrderFormPage.tsx
│   ├── ProformaFormPage.tsx
│   ├── DeliveryChallanFormPage.tsx
│   ├── CreditNoteFormPage.tsx
│   └── DebitNoteFormPage.tsx
├── components/
│   ├── DocumentHeader.tsx         # Customer selector + dates + doc number
│   ├── LineItemsTable.tsx         # Editable table — heart of the form
│   │   ├── ProductSearchCell.tsx  # Combobox with typeahead
│   │   ├── QtyRateCell.tsx
│   │   ├── DiscountCell.tsx
│   │   ├── TaxCell.tsx
│   │   └── ActionCell.tsx
│   ├── TaxSummaryPanel.tsx        # CGST/SGST/IGST/Total display
│   ├── DocumentFooter.tsx         # Notes, T&C, bank details, amount in words
│   ├── AddressSelector.tsx        # Billing + shipping address picker
│   ├── DocumentActions.tsx        # Save, Print, Send, Convert, Duplicate buttons
│   ├── SendDocumentModal.tsx      # Email / WhatsApp send dialog
│   ├── DocumentListTable.tsx      # Reusable list table for all doc types
│   └── StatusBadge.tsx
```

### AI Agent Tasks
```yaml
TASK-SALES-01: [BE] Quotation, SaleOrder, Invoice schemas (use Invoice as base, extend for each)
TASK-SALES-02: [BE] ProformaInvoice, DeliveryChallan, CreditNote, DebitNote schemas
TASK-SALES-03: [BE] calculateDocumentTotals utility + amountInWords utility
TASK-SALES-04: [BE] InvoiceService: create (+ inventory deduct) / cancel (+ inventory restore)
TASK-SALES-05: [BE] Document conversion service (Quotation → SaleOrder → Invoice)
TASK-SALES-06: [BE] Document duplicate service (copy all fields, new number, reset status)
TASK-SALES-07: [BE] PDF generation: Puppeteer renders template → cache PDF to S3
TASK-SALES-08: [BE] All sales API routes with limit guards (250 items, 15k docs)
TASK-SALES-09: [FE] LineItemsTable (editable, product search, auto-calc on change)
TASK-SALES-10: [FE] TaxSummaryPanel (live updates as items change)
TASK-SALES-11: [FE] InvoiceFormPage (assembles all components, handles save/submit)
TASK-SALES-12: [FE] QuotationFormPage, SaleOrderFormPage (extend InvoiceFormPage)
TASK-SALES-13: [FE] DocumentListPage (reusable, configured per document type)
TASK-SALES-14: [FE] SendDocumentModal (email fields + WhatsApp preview)
TASK-SALES-15: [TEST] Unit tests for calculateDocumentTotals (intra/inter/export cases)
```

---

## MODULE 06 — PURCHASE MODULE

**Depends on:** M03, M04 | **Priority:** P1

### Features
- Purchase Order → Purchase Invoice (Bill) workflow
- Purchase return / debit note to vendor
- AI-powered purchase entry (scan bill photo → extract data)

### Schema

```typescript
// server/src/models/purchase.model.ts
// Same structure as Invoice — just different field names
const PurchaseSchema = new Schema({
  purchaseNumber:  { type: String, unique: true },
  purchaseType:    { type: String, enum: ['bill','order'], default: 'bill' },
  vendorId:        { type: Schema.Types.ObjectId, ref: 'Customer', required: true },
  vendorSnapshot:  Object,
  date:            Date,
  billDate:        Date,             // Vendor's bill date
  billNumber:      String,           // Vendor's own bill number
  dueDate:         Date,
  items:           [LineItemSchema], // Same as sales
  totals:          Object,           // Same structure
  paymentStatus:   { type: String, enum: ['unpaid','partial','paid'], default: 'unpaid' },
  paidAmount:      { type: Number, default: 0 },
  purchaseOrderId: Schema.Types.ObjectId,
  aiParsed:        Boolean,          // Flagged if created via AI scan
  sourceImageUrl:  String,           // S3 URL of scanned bill
  ...commonFields
}, { timestamps: true });
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/purchases` | List purchases |
| POST | `/api/v1/purchases` | Create (triggers inventory addition) |
| GET | `/api/v1/purchases/:id` | Get |
| PATCH | `/api/v1/purchases/:id` | Update (draft only) |
| DELETE | `/api/v1/purchases/:id` | Cancel |
| GET | `/api/v1/purchases/:id/pdf` | PDF |
| POST | `/api/v1/purchases/ai-parse` | Upload bill image → extract structured data |
| GET | `/api/v1/purchase-orders` | List POs |
| POST | `/api/v1/purchase-orders` | Create PO |
| POST | `/api/v1/purchase-orders/:id/convert` | PO → Purchase Bill |

### AI Bill Parse Endpoint

```typescript
// POST /api/v1/purchases/ai-parse
// Request: multipart/form-data { image: File }
// 1. Upload image to S3 temporarily
// 2. Call Anthropic API (claude-3-5-sonnet) with base64 image
// 3. Extract: vendorName, billDate, billNumber, items[], totals
// 4. Return structured data (NOT saved yet — user reviews first)

const systemPrompt = `You are a bill data extractor. Extract information from this purchase bill/invoice image.
Return ONLY valid JSON with this exact structure:
{
  "vendorName": "string",
  "billDate": "DD/MM/YYYY",
  "billNumber": "string",
  "items": [{"name":"string","quantity":0,"unit":"string","rate":0,"taxRate":0,"amount":0}],
  "subtotal": 0,
  "totalTax": 0,
  "grandTotal": 0,
  "notes": "string"
}
If any field is unclear, use null. Return only JSON, no explanation.`;
```

### AI Agent Tasks
```yaml
TASK-PURCH-01: [BE] Purchase, PurchaseOrder schemas + PurchaseService
TASK-PURCH-02: [BE] AI bill parse endpoint (multer → S3 → Anthropic vision → JSON)
TASK-PURCH-03: [BE] PO to Purchase conversion service
TASK-PURCH-04: [BE] Inventory update on purchase create/cancel (mirror of InvoiceService)
TASK-PURCH-05: [FE] PurchaseFormPage (clone of InvoiceFormPage, vendor-oriented)
TASK-PURCH-06: [FE] AIPurchaseModal — upload → loading → preview parsed data → edit → save
TASK-PURCH-07: [FE] PurchaseListPage + PurchaseOrderListPage
```

---

## MODULE 07 — PAYMENT & FINANCIAL MODULE

**Depends on:** M05, M06 | **Priority:** P1

### Features
- Record payment receipts from customers (with invoice allocation)
- Record payment to vendors
- Send payment reminders (email + WhatsApp)
- Daily income/expense tracker
- Cheque printing (bank cheque layout)

### Schemas

```typescript
// server/src/models/paymentReceipt.model.ts
const PaymentReceiptSchema = new Schema({
  receiptNumber:   String,
  date:            Date,
  partyId:         { type: Schema.Types.ObjectId, ref: 'Customer', required: true },
  partyType:       { type: String, enum: ['customer','vendor'] },
  amount:          { type: Number, required: true },
  paymentMode:     { type: String, enum: ['cash','cheque','bank_transfer','upi','card','other'] },
  chequeDetails:   { number: String, date: Date, bankName: String, branchName: String },
  upiTransactionId: String,
  bankReferenceNo:  String,
  allocations: [{              // Which invoices this payment covers
    documentId:       Schema.Types.ObjectId,
    documentType:     String,  // 'Invoice' | 'Purchase'
    documentNumber:   String,
    amountAllocated:  Number
  }],
  unallocatedAmount: Number,   // Advance payment
  notes:             String,
  ...commonFields
}, { timestamps: true });
```

```typescript
// server/src/models/incomeExpense.model.ts
const IncomeExpenseSchema = new Schema({
  date:            { type: Date, required: true },
  type:            { type: String, enum: ['income','expense'], required: true },
  category:        String,        // e.g., 'Sales', 'Rent', 'Utilities', 'Salary'
  description:     String,
  amount:          { type: Number, required: true },
  paymentMode:     String,
  referenceNumber: String,
  attachment:      String,        // S3 URL
  ...commonFields
}, { timestamps: true });
```

### Cheque Print Layout
```
Paper: Standard banker's cheque (8.5" × 3.66") — portrait
Fields (mm-precise positions via Puppeteer):
  Payee Name      → top-left area (x:25, y:28)
  Date            → top-right (x:180, y:20), format: DD / MM / YYYY
  Amount Words    → middle (x:25, y:45)
  Amount Numbers  → right box (x:165, y:42)
  Rupee symbol ₹  → before amount number
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/payments` | List receipts |
| POST | `/api/v1/payments` | Record payment (auto-update invoice status) |
| GET | `/api/v1/payments/:id` | Get receipt |
| GET | `/api/v1/payments/:id/pdf` | Receipt PDF |
| POST | `/api/v1/payments/:id/cheque` | Generate cheque print PDF |
| POST | `/api/v1/payment-reminders/send` | Send reminders for specified invoices |
| POST | `/api/v1/payment-reminders/schedule` | Schedule automatic reminders |
| GET | `/api/v1/income-expense` | List entries |
| POST | `/api/v1/income-expense` | Create entry |
| PATCH | `/api/v1/income-expense/:id` | Update |
| DELETE | `/api/v1/income-expense/:id` | Delete |
| GET | `/api/v1/income-expense/summary` | Totals by period |

### AI Agent Tasks
```yaml
TASK-PAY-01: [BE] PaymentReceipt schema + PaymentService (create + allocate to invoices)
TASK-PAY-02: [BE] Auto-update invoice paymentStatus (unpaid→partial→paid) on payment create
TASK-PAY-03: [BE] IncomeExpense CRUD endpoints
TASK-PAY-04: [BE] Cheque PDF generator (Puppeteer with mm-precise positioning)
TASK-PAY-05: [BE] Payment reminder: Bull job checks overdue invoices daily → sends email/WA
TASK-PAY-06: [FE] PaymentReceiptForm (amount, mode, invoice allocation multi-select)
TASK-PAY-07: [FE] IncomeExpensePage (daily list + category chart via recharts)
TASK-PAY-08: [FE] ChequePrintDialog (cheque preview + print button)
TASK-PAY-09: [FE] PaymentReminderPage (outstanding invoices table + bulk send)
```

---

## MODULE 08 — TAX & COMPLIANCE (GST)

**Depends on:** M05, M06 | **Priority:** P1

### Features
- E-Invoice (IRN generation via NIC IRP)
- E-Way Bill generation and management
- GSTR-1 report (B2B, B2CL, B2CS, HSN summary, Export)
- GSTR-3B summary
- Export invoices (supply type: export/SEZ)
- All reports exportable as JSON (for GST portal upload) + Excel

### E-Invoice Fields (added to Invoice model)
```typescript
eInvoice: {
  irn:           String,   // 64-char hash — Invoice Reference Number
  ackNumber:     String,
  ackDate:       Date,
  signedQRCode:  String,   // Base64 image embedded in PDF
  signedInvoice: String,   // Full signed JSON from IRP
  status:        { type: String, enum: ['not_applicable','pending','generated','cancelled'] },
  cancelReason:  String,
  cancelDate:    Date
}
```

### E-Way Bill Schema
```typescript
// server/src/models/ewayBill.model.ts
const EWayBillSchema = new Schema({
  ewbNumber:        String,
  invoiceId:        Schema.Types.ObjectId,
  invoiceNumber:    String,
  generatedAt:      Date,
  validTill:        Date,
  distance:         Number,           // km
  transporterGstin: String,
  vehicleNumber:    String,
  transportMode:    { type: String, enum: ['road','rail','air','ship'] },
  vehicleType:      { type: String, enum: ['regular','over_dimensional'] },
  subType:          { type: String, enum: ['supply','export','job_work','sez','recipient','others'] },
  fromGstin:        String,
  fromTradeName:    String,
  fromAddress:      Object,
  toGstin:          String,
  toTradeName:      String,
  toAddress:        Object,
  totalValue:       Number,
  cgst: Number, sgst: Number, igst: Number,
  status:           { type: String, enum: ['active','cancelled','expired'], default: 'active' },
  cancelReason:     String,
  ...commonFields
}, { timestamps: true });
```

### GSTR-1 Aggregation Query Pattern
```typescript
// B2B section: GST-registered customers, grouped by GSTIN
const b2bData = await Invoice.aggregate([
  { $match: { companyId, date: { $gte: start, $lte: end },
               'customerSnapshot.gstin': { $exists: true, $ne: null },
               isDeleted: false, status: 'confirmed' } },
  { $unwind: '$items' },
  { $group: {
    _id: { gstin: '$customerSnapshot.gstin', taxRate: '$items.taxRate', pos: '$placeOfSupply' },
    invoiceCount: { $sum: 1 },
    taxableValue: { $sum: '$items.amount' },
    igst: { $sum: '$items.taxBreakup.igst' },
    cgst: { $sum: '$items.taxBreakup.cgst' },
    sgst: { $sum: '$items.taxBreakup.sgst' },
  }}
]);
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/v1/e-invoices/:invoiceId/generate` | Generate IRN via IRP API |
| POST | `/api/v1/e-invoices/:invoiceId/cancel` | Cancel e-invoice |
| GET | `/api/v1/e-invoices/:invoiceId/qr` | Get signed QR image |
| POST | `/api/v1/eway-bills` | Generate e-way bill |
| GET | `/api/v1/eway-bills` | List |
| GET | `/api/v1/eway-bills/:id` | Get |
| POST | `/api/v1/eway-bills/:id/cancel` | Cancel |
| POST | `/api/v1/eway-bills/:id/extend` | Extend validity |
| GET | `/api/v1/gst/gstr1?month=4&year=2026` | GSTR-1 data |
| GET | `/api/v1/gst/gstr1/export?format=json` | Export GSTR-1 (NIC JSON format) |
| GET | `/api/v1/gst/gstr1/export?format=excel` | Export GSTR-1 (Excel) |
| GET | `/api/v1/gst/gstr3b?month=4&year=2026` | GSTR-3B summary |
| GET | `/api/v1/gst/gstr2a` | Purchase comparison data |

### AI Agent Tasks
```yaml
TASK-GST-01: [BE] EWayBill schema + service (create, cancel, extend)
TASK-GST-02: [BE] E-Invoice service (IRN generation, integrate NIC sandbox API)
TASK-GST-03: [BE] GSTR-1 aggregation service (B2B, B2CL, B2CS, HSN, EXP sections)
TASK-GST-04: [BE] GSTR-3B aggregation service (tax payable computation)
TASK-GST-05: [BE] GSTR-1 JSON export (NIC upload format)
TASK-GST-06: [BE] GSTR-1 Excel export (exceljs, multiple sheets)
TASK-GST-07: [FE] GSTReturnsPage (tabs: GSTR-1 | GSTR-3B | E-Invoice | E-Way Bill)
TASK-GST-08: [FE] GSTR-1 section tables (B2B, B2CS, HSN) with period selector
TASK-GST-09: [FE] EWayBillForm (distance, transporter, vehicle details)
TASK-GST-10: [FE] E-Invoice panel inside InvoiceFormPage (IRN status + generate button)
```

---

## MODULE 09 — REPORTING & ANALYTICS

**Depends on:** M05, M06, M07 | **Priority:** P2

### Features
- Dashboard with KPIs and charts
- Sales / Purchase report (period, customer, product filters)
- Outstanding receivables / payables
- Profit & Loss (basic)
- Stock valuation report
- Customer/Vendor ledger report
- Payment collection report
- Activity log (audit trail — all user actions)

### Dashboard KPI Data Shape
```typescript
interface DashboardData {
  kpis: {
    todaySales:       number;
    todayCollections: number;
    monthSales:       number;
    monthPurchases:   number;
    totalReceivable:  number;
    totalPayable:     number;
    lowStockCount:    number;
  };
  charts: {
    monthlySales:     { month: string; sales: number; purchases: number }[];
    topCustomers:     { name: string; total: number }[];
    topProducts:      { name: string; qty: number; revenue: number }[];
    paymentModeBreak: { mode: string; amount: number }[];
  };
  alerts: {
    overdueInvoices:  Invoice[];
    lowStockItems:    Product[];
    upcomingDueDate:  Invoice[];
  };
}
```

### Activity Log Schema
```typescript
// server/src/models/activityLog.model.ts
const ActivityLogSchema = new Schema({
  userId:         { type: Schema.Types.ObjectId, ref: 'User', required: true },
  userName:       String,
  action:         { type: String, enum: ['CREATED','UPDATED','DELETED','CANCELLED','PRINTED','SENT','CONVERTED','IMPORTED','EXPORTED','LOGIN','LOGOUT'] },
  module:         String,     // 'invoice'|'customer'|'product'…
  resourceId:     Schema.Types.ObjectId,
  resourceNumber: String,     // e.g., 'INV/2526/00001'
  description:    String,     // Human-readable
  changes:        Schema.Types.Mixed,  // { before: {}, after: {} }
  ipAddress:      String,
  ...commonFields
}, { timestamps: true, capped: { size: 100000000, max: 500000 } }); // Capped collection
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/dashboard` | Dashboard KPIs + charts |
| GET | `/api/v1/reports/sales?from=&to=&customerId=&groupBy=month` | Sales report |
| GET | `/api/v1/reports/purchases?from=&to=&vendorId=` | Purchase report |
| GET | `/api/v1/reports/outstanding?type=receivable` | Outstanding |
| GET | `/api/v1/reports/profit-loss?from=&to=` | P&L summary |
| GET | `/api/v1/reports/stock` | Stock valuation |
| GET | `/api/v1/reports/ledger/:customerId?from=&to=` | Customer ledger |
| GET | `/api/v1/reports/payments?from=&to=` | Payment collection |
| GET | `/api/v1/reports/:type/export?format=excel` | Export any report |
| GET | `/api/v1/activity-log?module=&userId=&page=1` | Audit trail |

### AI Agent Tasks
```yaml
TASK-REP-01: [BE] Dashboard aggregation service (MongoDB $facet for parallel KPIs)
TASK-REP-02: [BE] Sales report aggregation (group by period/customer/product)
TASK-REP-03: [BE] Outstanding report (unpaid invoices aged: 0-30, 31-60, 61-90, 90+ days)
TASK-REP-04: [BE] Stock valuation report (currentStock × purchaseRate)
TASK-REP-05: [BE] Activity Log middleware (attached to all mutation routes)
TASK-REP-06: [BE] All report Excel exports (exceljs)
TASK-REP-07: [FE] DashboardPage (KPI cards + recharts bar/line/pie charts)
TASK-REP-08: [FE] SalesReportPage (date filter + customer filter + export button)
TASK-REP-09: [FE] OutstandingPage (aging analysis table)
TASK-REP-10: [FE] ActivityLogPage (filterable table, action icons)
```

---

## MODULE 10 — PRINT & DESIGN ENGINE

**Depends on:** M05 | **Priority:** P2

### Features
- 15+ invoice templates (Handlebars + Puppeteer)
- Custom invoice header image upload
- Color theme per template
- A4 + A5 + Thermal (80mm / 58mm) paper sizes
- Shipping label generation
- Document conversion (e.g., Invoice → Delivery Challan format)
- Document duplicate

### Template Architecture
```typescript
// server/src/models/invoiceTemplate.model.ts
const InvoiceTemplateSchema = new Schema({
  templateId:     { type: String, required: true },  // 'template-1' to 'template-15'
  name:           String,                             // 'Modern Blue'
  isSystem:       { type: Boolean, default: true },
  settings: {
    primaryColor:       { type: String, default: '#1a56db' },
    secondaryColor:     String,
    fontFamily:         String,
    headerImage:        String,         // S3 URL (per company override)
    showLogo:           { type: Boolean, default: true },
    showSignature:      { type: Boolean, default: true },
    showBankDetails:    { type: Boolean, default: true },
    showTerms:          { type: Boolean, default: true },
    showQRCode:         { type: Boolean, default: false },
    paperSize:          { type: String, enum: ['A4','A5','thermal_80mm','thermal_58mm'], default: 'A4' }
  },
  isDefault:      Boolean,
  ...commonFields
}, { timestamps: true });
```

### 15 Template Categories
```
template-01: Modern (clean, left-aligned, accent header bar)
template-02: Classic (traditional, centered header, bordered table)
template-03: Minimal (no frills, typography-focused)
template-04: Bold (dark header, high-contrast)
template-05: Colorful (branded primary color, rounded elements)
template-06: Professional (gray tones, corporate feel)
template-07: Elegant (serif font, thin lines, luxury feel)
template-08: Compact (space-efficient, smaller font, more items per page)
template-09: Modern-2 (two-column header layout)
template-10: GST-Optimized (explicit HSN/SAC column, all tax columns)
template-11: Export (FOR EXPORT ONLY watermark, LUT details)
template-12: Proforma (PROFORMA INVOICE header, validity date prominent)
template-13: Thermal-80 (80mm wide, POS-style, monochrome)
template-14: Thermal-58 (58mm wide, ultra-compact)
template-15: Custom (user-uploadable CSS/HTML — advanced)
```

### Shipping Label Template
```html
<!-- 4" × 6" label (101.6mm × 152.4mm) -->
FROM: {{company.name}} | {{company.address}} | {{company.phone}}
TO:   {{customer.name}} | {{shippingAddress}} | Pincode: {{pincode}}
Invoice: {{invoiceNumber}} | Date: {{date}}
{{barcode_image}}  (CODE128 of invoice number)
```

### API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/v1/templates` | List all 15 templates |
| GET | `/api/v1/templates/:id/preview` | Render preview with sample data |
| PATCH | `/api/v1/templates/:id/settings` | Update company template settings |
| POST | `/api/v1/templates/header-image` | Upload header image |
| GET | `/api/v1/invoices/:id/thermal-print` | Generate thermal PDF |
| GET | `/api/v1/invoices/:id/shipping-label` | Generate shipping label PDF |

### AI Agent Tasks
```yaml
TASK-PRINT-01: [BE] Create 15 Handlebars HBS templates (invoice layout variants)
TASK-PRINT-02: [BE] PDF generation service: compile HBS → Puppeteer → buffer → S3 cache
TASK-PRINT-03: [BE] Thermal print service (80mm/58mm paper size in Puppeteer)
TASK-PRINT-04: [BE] Shipping label PDF generator (4×6 inches)
TASK-PRINT-05: [BE] Template settings API (save company overrides)
TASK-PRINT-06: [FE] TemplateSelector (15 visual thumbnail cards with preview modal)
TASK-PRINT-07: [FE] InvoiceHeaderDesignPage (header image upload + color picker + font picker)
TASK-PRINT-08: [FE] ThermalPrintDialog (select 80mm/58mm + print button)
```

---

## MODULE 11 — PRICE LIST

**Depends on:** M03, M04 | **Priority:** P2

### Mongoose Schema
```typescript
// server/src/models/priceList.model.ts
const PriceListSchema = new Schema({
  name:         { type: String, required: true },   // 'Retail', 'Wholesale', 'Export'
  description:  String,
  type:         { type: String, enum: ['flat_discount','percent_discount','custom_price'] },
  flatDiscount: Number,
  percentDiscount: Number,
  items: [{
    productId:    Schema.Types.ObjectId,
    customPrice:  Number,
    discount:     Number
  }],
  assignedTo:   [{ type: Schema.Types.ObjectId, ref: 'Customer' }],
  validFrom:    Date,
  validTill:    Date,
  isDefault:    Boolean,
  ...commonFields
}, { timestamps: true });
```

### Price Resolution Logic
```typescript
// When customer is selected on invoice form, apply their price list:
// 1. Check if customer has assigned price list
// 2. If yes, use priceList.items[productId].customPrice || applyDiscount(product.pricing.sellingRate)
// 3. If no price list, use product.pricing.sellingRate
```

### AI Agent Tasks
```yaml
TASK-PRICE-01: [BE] PriceList schema + CRUD service
TASK-PRICE-02: [BE] Price resolution utility (used by InvoiceService)
TASK-PRICE-03: [FE] PriceListFormPage (product assignment table with custom price input)
TASK-PRICE-04: [FE] Auto-apply price list when customer selected on InvoiceFormPage
```

---

## MODULE 12 — MANUFACTURING (BOM & JOB WORK)

**Depends on:** M04 | **Priority:** P2

### Schemas
```typescript
// server/src/models/bom.model.ts
const BOMSchema = new Schema({
  finishedProductId:   { type: Schema.Types.ObjectId, ref: 'Product', required: true },
  finishedProductName: String,
  outputQuantity:      { type: Number, default: 1 },
  components: [{
    productId:        Schema.Types.ObjectId,
    productName:      String,
    quantity:         Number,
    unit:             String,
    wastagePercent:   { type: Number, default: 0 }
  }],
  labourCost:   Number,
  overheadCost: Number,
  notes:        String,
  ...commonFields
}, { timestamps: true });
```

```typescript
// server/src/models/jobWork.model.ts
const JobWorkSchema = new Schema({
  jobWorkNumber:  String,
  date:           Date,
  vendorId:       { type: Schema.Types.ObjectId, ref: 'Customer' },  // Job worker
  description:    String,
  status:         { type: String, enum: ['open','in_progress','completed','cancelled'], default: 'open' },
  materialsSent: [{
    productId:     Schema.Types.ObjectId,
    productName:   String,
    quantity:      Number,
    challanNumber: String
  }],
  materialsReceived: [{
    productId:     Schema.Types.ObjectId,
    productName:   String,
    quantity:      Number,
    challanNumber: String
  }],
  finishedGoods: [{
    productId:   Schema.Types.ObjectId,
    productName: String,
    quantity:    Number
  }],
  charges:       Number,
  expectedDate:  Date,
  completedDate: Date,
  ...commonFields
}, { timestamps: true });
```

### AI Agent Tasks
```yaml
TASK-MFG-01: [BE] BOM schema + CRUD + production entry (consume components → produce finished)
TASK-MFG-02: [BE] JobWork schema + CRUD + status transitions
TASK-MFG-03: [FE] BOMFormPage (finished product + components table with wastage)
TASK-MFG-04: [FE] JobWorkFormPage (materials sent/received with challan links)
TASK-MFG-05: [FE] Production entry modal (select BOM → qty → confirm → update stock)
```

---

## MODULE 13 — BUSINESS LETTERS

**Depends on:** M02 | **Priority:** P3

### Schema + Tasks
```typescript
const BusinessLetterSchema = new Schema({
  letterNumber: String,
  date:         Date,
  to:           { name: String, designation: String, company: String, address: String },
  subject:      String,
  body:         String,    // Tiptap HTML rich text
  closing:      String,
  templateType: { type: String, enum: ['formal','informal','notice','circular'], default: 'formal' },
  ...commonFields
}, { timestamps: true });
```

### AI Agent Tasks
```yaml
TASK-LETTER-01: [BE] BusinessLetter schema + CRUD + PDF with company letterhead
TASK-LETTER-02: [FE] BusinessLetterFormPage (Tiptap rich text editor, recipient fields)
TASK-LETTER-03: [FE] BusinessLetterListPage (list + print button)
```

---

## MODULE 14 — GO DRIVE (FILE MANAGEMENT)

**Depends on:** M01 | **Priority:** P2

### Schema
```typescript
// server/src/models/driveFile.model.ts
const DriveFileSchema = new Schema({
  name:     { type: String, required: true },
  type:     { type: String, enum: ['file','folder'], required: true },
  mimeType: String,
  size:     Number,
  s3Key:    String,
  s3Url:    String,
  parentId: { type: Schema.Types.ObjectId, ref: 'DriveFile', default: null },
  path:     String,    // '/2026/Invoices/'
  linkedTo: { entityType: String, entityId: Schema.Types.ObjectId },  // Link to invoice/customer
  isShared: { type: Boolean, default: false },
  ...commonFields
}, { timestamps: true });
```

### API Endpoints
```
GET  /api/v1/drive?parentId=         List files/folders
POST /api/v1/drive/folder            Create folder
POST /api/v1/drive/upload            Upload file (multer → S3)
GET  /api/v1/drive/:id/download      Download file (presigned URL)
DELETE /api/v1/drive/:id             Delete
PATCH  /api/v1/drive/:id/move        Move to folder
```

### AI Agent Tasks
```yaml
TASK-DRIVE-01: [BE] DriveFile schema + S3 upload/download service
TASK-DRIVE-02: [BE] Drive API routes (folder CRUD, file upload, presigned download)
TASK-DRIVE-03: [FE] GoDrivePage (folder tree sidebar + file grid/list view)
TASK-DRIVE-04: [FE] FilePreviewModal (PDF.js for PDF, img tag for images)
TASK-DRIVE-05: [FE] DragDrop upload area (react-dropzone)
```

---

## MODULE 15 — COMMUNICATION (WHATSAPP & EMAIL)

**Depends on:** M05 | **Priority:** P2

### WhatsApp Integration (Meta Business API)
```typescript
// server/src/utils/whatsapp.ts
async function sendDocumentWhatsApp(phone: string, pdfBuffer: Buffer, filename: string, caption: string) {
  // Step 1: Upload media to WhatsApp
  const mediaId = await uploadWhatsAppMedia(pdfBuffer, 'application/pdf');
  // Step 2: Send document message
  await axios.post(`https://graph.facebook.com/${WA_VERSION}/${WA_PHONE_ID}/messages`, {
    messaging_product: 'whatsapp',
    to: phone.replace(/\D/g, ''),
    type: 'document',
    document: { id: mediaId, filename, caption }
  }, { headers: { Authorization: `Bearer ${WA_API_TOKEN}` } });
}
```

### Email Templates
```
server/src/templates/emails/
├── invoice-email.html     # "Please find attached invoice {{invoiceNumber}}"
├── payment-reminder.html  # "Invoice {{number}} of ₹{{amount}} is overdue by {{days}} days"
├── quotation-email.html
└── receipt-email.html
```

### Bulk Reminder Logic (Bull Queue)
```typescript
// jobs/reminderQueue.ts
// Runs daily at 9 AM IST
// Finds all invoices: paymentStatus !== 'paid', dueDate < today
// Groups by customer, sends one WhatsApp/email per customer
// Records action in ActivityLog
```

### AI Agent Tasks
```yaml
TASK-COMM-01: [BE] Email service (Nodemailer + SendGrid) with HTML templates
TASK-COMM-02: [BE] WhatsApp document send utility (Meta Business API)
TASK-COMM-03: [BE] Payment reminder Bull job (daily cron, overdue invoice finder)
TASK-COMM-04: [FE] SendDocumentModal (toggle: Email/WhatsApp, edit message, preview)
TASK-COMM-05: [FE] PaymentReminderPage (overdue invoice table + bulk send)
```

---

## MODULE 16 — INTEGRATIONS (TALLY & DIGITAL SIGNATURE)

**Depends on:** M05, M06 | **Priority:** P3

### Tally XML Export
```typescript
// server/src/utils/tally-xml.ts
// Tally uses XML over HTTP at localhost:9000 (Tally Gateway)
// Generate TallyPrime-compatible XML for: Sales Vouchers, Purchase Vouchers, Ledgers

function invoiceToTallyXML(invoice: Invoice, company: Company): string {
  return `<?xml version="1.0" encoding="utf-8"?>
<ENVELOPE>
  <HEADER><TALLYREQUEST>Import Data</TALLYREQUEST></HEADER>
  <BODY><IMPORTDATA>
    <REQUESTDESC><REPORTNAME>Vouchers</REPORTNAME></REQUESTDESC>
    <REQUESTDATA><TALLYMESSAGE>
      <VOUCHER VCHTYPE="Sales" ACTION="Create">
        <DATE>${format(invoice.date, 'yyyyMMdd')}</DATE>
        <VOUCHERNUMBER>${invoice.invoiceNumber}</VOUCHERNUMBER>
        <PARTYLEDGERNAME>${invoice.customerSnapshot.name}</PARTYLEDGERNAME>
        <ALLLEDGERENTRIES.LIST>
          <LEDGERNAME>Sales</LEDGERNAME>
          <AMOUNT>-${invoice.totals.grandTotal}</AMOUNT>
        </ALLLEDGERENTRIES.LIST>
      </VOUCHER>
    </TALLYMESSAGE></REQUESTDATA>
  </IMPORTDATA></BODY>
</ENVELOPE>`;
}
```

### Digital Signature
```typescript
// Two approaches:
// 1. Signature Image: Company uploads scanned signature PNG → embedded in PDF
//    (Already handled in Company.signature field)
// 2. Canvas Signature: User draws signature on canvas → save as PNG
//    (For staff who want to sign digitally on device)
```

### AI Agent Tasks
```yaml
TASK-INT-01: [BE] Tally XML generator for sales + purchase vouchers
TASK-INT-02: [BE] Tally sync endpoint (POST to Tally Gateway, parse response)
TASK-INT-03: [FE] TallyIntegrationPage (server URL config + sync button + status)
TASK-INT-04: [FE] SignaturePad component (react-signature-canvas + upload)
TASK-INT-05: [BE] GSTR returns download in JSON (ready for GST portal upload)
```

---

## MODULE 17 — AI FEATURES

**Depends on:** M06 | **Priority:** P1

### AI Purchase Entry (Add Purchase Using AI)
- User uploads bill photo (mobile camera or file)
- Backend sends to Anthropic claude-3-5-sonnet with vision
- Extracts: vendor, date, bill number, line items, totals
- User reviews/edits parsed data in form
- Saves as purchase bill (with `aiParsed: true` flag)

### AI Implementation
```typescript
// server/src/services/ai.service.ts
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

export async function parsePurchaseBill(imageBase64: string, mimeType: string) {
  const response = await client.messages.create({
    model: 'claude-3-5-sonnet-20241022',
    max_tokens: 2048,
    messages: [{
      role: 'user',
      content: [{
        type: 'image',
        source: { type: 'base64', media_type: mimeType as any, data: imageBase64 }
      }, {
        type: 'text',
        text: `Extract ALL data from this purchase bill/invoice. Return ONLY valid JSON:
{
  "vendorName": "string",
  "vendorGstin": "string or null",
  "billDate": "DD/MM/YYYY",
  "billNumber": "string",
  "items": [
    {"name":"string","description":"string","quantity":0,"unit":"string","rate":0,"taxRate":0,"amount":0}
  ],
  "subtotal": 0,
  "discountAmount": 0,
  "cgst": 0,
  "sgst": 0,
  "igst": 0,
  "grandTotal": 0,
  "notes": "string or null"
}
If any field is unclear or missing, use null. Return ONLY the JSON object, nothing else.`
      }]
    }]
  });

  const text = response.content[0].type === 'text' ? response.content[0].text : '';
  return JSON.parse(text.trim());
}
```

### AI Agent Tasks
```yaml
TASK-AI-01: [BE] AI service (parsePurchaseBill using Anthropic SDK)
TASK-AI-02: [BE] AI parse endpoint: POST /api/v1/purchases/ai-parse (multer → parse → return JSON)
TASK-AI-03: [FE] AIPurchaseButton in Purchase list page
TASK-AI-04: [FE] AIPurchaseModal: Step 1 Upload → Step 2 Loading → Step 3 Review & Edit → Step 4 Save
TASK-AI-05: [FE] Image preview in Step 1, side-by-side with form in Step 3
```

---

## MODULE 18 — MOBILE APP (PWA)

**Depends on:** All core modules | **Priority:** P3

### PWA Configuration
```typescript
// apps/web/vite.config.ts
import { VitePWA } from 'vite-plugin-pwa';

VitePWA({
  registerType: 'autoUpdate',
  workbox: {
    globPatterns: ['**/*.{js,css,html,ico,png,svg}'],
    runtimeCaching: [
      { urlPattern: /\/api\/v1\/dashboard/, handler: 'StaleWhileRevalidate' },
      { urlPattern: /\/api\/v1\/customers/, handler: 'NetworkFirst' }
    ]
  },
  manifest: {
    name: 'ERP Pro',
    short_name: 'ERP',
    theme_color: '#1a56db',
    icons: [{ src: '/icon-192.png', sizes: '192x192', type: 'image/png' }]
  }
})
```

### AI Agent Tasks
```yaml
TASK-MOB-01: [FE] Configure vite-plugin-pwa with service worker + offline caching
TASK-MOB-02: [FE] Responsive layouts for all core pages (mobile breakpoints)
TASK-MOB-03: [FE] Mobile navigation (bottom tab bar on mobile, sidebar on desktop)
TASK-MOB-04: [FE] Camera capture for AI bill scanning (MediaDevices API)
TASK-MOB-05: [FE] Push notifications setup (Web Push API + service worker)
```

---

## RESOURCE PLAN

### Team

| Role | Count | Key Responsibilities |
|------|-------|---------------------|
| Tech Lead / Architect | 1 | System design, CI/CD, code review, GST/IRP integrations |
| Senior Full Stack Dev | 2 | Sales, Purchase, Inventory, Payment modules |
| Mid Full Stack Dev | 1 | Reports, Drive, Manufacturing, Letters |
| Frontend Dev | 1 | UI components, print engine, 15 templates |
| QA Engineer | 1 | Test plans, regression, UAT |
| DevOps (part-time) | 0.5 | AWS, Docker, monitoring |

**Total:** ~5.5 FTEs

### Monthly Infrastructure Cost

| Service | Purpose | Est. Cost |
|---------|---------|----------|
| AWS EC2 (t3.medium × 2) | App servers | $70 |
| AWS S3 + CloudFront | File storage + CDN | $30 |
| MongoDB Atlas M10 | Database | $57 |
| Redis (ElastiCache t3.small) | Cache + queues | $25 |
| SendGrid Essentials | Email delivery | $20 |
| WhatsApp Business API | WA messaging | $50-150 |
| **Cursor Enterprise (6 seats)** | AI-assisted development | $240 |
| Misc (monitoring, DNS) | — | $20 |
| **Total Dev Phase** | | **~$510/mo** |

---

## SPRINT PLAN

### Phase 1 — Foundation (Weeks 1–6)

| Sprint | Weeks | Deliverables |
|--------|-------|-------------|
| S01 | 1–2 | Monorepo setup, Express app, MongoDB+Redis config, Auth module (M01), Company settings (M02) |
| S02 | 3–4 | Customer & Vendor module (M03), Product & Category module (M04) |
| S03 | 5–6 | Inventory tracking + barcode (M04 cont.), Import/Export, Low stock alerts |

**Phase 1 Milestone:** Login → manage customers + products → basic stock tracking

### Phase 2 — Core Transactions (Weeks 7–18)

| Sprint | Weeks | Deliverables |
|--------|-------|-------------|
| S04 | 7–8 | Quotation + Sale Order (M05 partial) |
| S05 | 9–10 | Sales Invoice + Proforma Invoice + PDF engine (M05, M10 partial) |
| S06 | 11–12 | Delivery Challan + Credit/Debit Note (M05 cont.) |
| S07 | 13–14 | Purchase Order + Purchase Bill + AI parsing (M06, M17) |
| S08 | 15–16 | Payment Receipt + Income/Expense + Cheque Print (M07) |
| S09 | 17–18 | E-Invoice + E-Way Bill + GSTR-1 (M08) |

**Phase 2 Milestone:** Full sales + purchase + payment cycle working end-to-end with GST compliance

### Phase 3 — Advanced Features (Weeks 19–28)

| Sprint | Weeks | Deliverables |
|--------|-------|-------------|
| S10 | 19–20 | Dashboard + Reports + Activity Log (M09) |
| S11 | 21–22 | 15 invoice templates + thermal print + shipping label (M10) |
| S12 | 23–24 | Price List + BOM + Job Work (M11, M12) |
| S13 | 25–26 | Business Letters + Tally Integration + Digital Signature (M13, M16) |
| S14 | 27–28 | Go Drive + Custom Fields (M14, in M02) |

### Phase 4 — Integration & Polish (Weeks 29–34)

| Sprint | Weeks | Deliverables |
|--------|-------|-------------|
| S15 | 29–30 | WhatsApp + Email communication (M15) |
| S16 | 31–32 | PWA + mobile responsive (M18) |
| S17 | 33–34 | Performance optimization, caching, S3 CDN, error monitoring |

### Phase 5 — QA & Launch (Weeks 35–40)

| Sprint | Weeks | Deliverables |
|--------|-------|-------------|
| S18 | 35–36 | Full regression testing, E2E Playwright suite |
| S19 | 37–38 | UAT with real users, bug fixes |
| S20 | 39–40 | Production deployment, monitoring, documentation, go-live |

### Timeline Summary

| Phase | Duration | Cumulative |
|-------|----------|------------|
| Foundation | 6 weeks | 6 weeks |
| Core Transactions | 12 weeks | 18 weeks |
| Advanced Features | 10 weeks | 28 weeks |
| Integration & Polish | 6 weeks | 34 weeks |
| QA & Launch | 6 weeks | **40 weeks** |

> **Traditional timeline: ~10 months**
> **With Cursor Enterprise (AI-assisted): ~6–7 months** (~35% faster — boilerplate, CRUD, tests)

---

## AI AGENT TASK REGISTRY

> **AI Agent Instructions:**
> - Complete tasks in order within each phase
> - Each task is completable in a single Cursor session (1–4 hours)
> - File paths are explicit — create files exactly where specified
> - Schemas, APIs, and components above are the spec — implement them exactly
> - Run tests after each module before moving to next

### Foundation Tasks (F-series)
```
F-001 [BE] server/src/config/database.ts — Mongoose connect with retry logic
F-002 [BE] server/src/config/redis.ts — ioredis connection + health check
F-003 [BE] server/src/config/env.ts — Zod-validated env schema
F-004 [BE] server/src/middleware/auth.ts — JWT verify middleware
F-005 [BE] server/src/middleware/permissions.ts — Module+action permission check
F-006 [BE] server/src/middleware/errorHandler.ts — Global error handler (standard envelope)
F-007 [BE] server/src/middleware/activityLogger.ts — Auto-log all POST/PATCH/DELETE
F-008 [BE] server/src/middleware/documentLimits.ts — 250 items + 15k docs guard
F-009 [BE] server/src/utils/sequence.ts — Atomic document number generator
F-010 [BE] server/src/utils/gst-calc.ts — calculateDocumentTotals + calculateItemTax
F-011 [BE] server/src/utils/number-words.ts — Amount to Indian English words
F-012 [BE] server/src/utils/financial-year.ts — getCurrentFY, getYearRange
F-013 [FE] apps/web/ — Initialize Vite + React18 + TS + Tailwind + Shadcn
F-014 [FE] apps/web/src/lib/axios.ts — Axios instance + request/response interceptors
F-015 [FE] apps/web/src/stores/auth.store.ts — Zustand auth store + persistence
F-016 [FE] apps/web/src/components/shared/ — Layout, Sidebar, TopBar, Breadcrumb
F-017 [OPS] docker-compose.yml — MongoDB, Redis, server, web services
F-018 [OPS] .github/workflows/ci.yml — Lint + test on PR
```

### Auth & Company Tasks (A-series)
```
A-001 [BE] server/src/models/user.model.ts
A-002 [BE] server/src/models/company.model.ts
A-003 [BE] server/src/models/customField.model.ts
A-004 [BE] server/src/services/auth.service.ts
A-005 [BE] server/src/services/user.service.ts
A-006 [BE] server/src/services/company.service.ts (with S3 logo upload)
A-007 [BE] server/src/routes/auth.routes.ts
A-008 [BE] server/src/routes/user.routes.ts
A-009 [BE] server/src/routes/company.routes.ts
A-010 [BE] server/src/routes/customField.routes.ts
A-011 [FE] features/auth/pages/LoginPage.tsx
A-012 [FE] features/auth/pages/ForgotPasswordPage.tsx
A-013 [FE] features/settings/users/pages/UserListPage.tsx
A-014 [FE] features/settings/users/components/PermissionsEditor.tsx
A-015 [FE] features/settings/company/pages/CompanySettingsPage.tsx
A-016 [FE] features/settings/customFields/pages/CustomFieldsManager.tsx
```

### Master Data Tasks (M-series)
```
M-001 [BE] server/src/models/customer.model.ts
M-002 [BE] server/src/services/customer.service.ts (CRUD + ledger aggregation)
M-003 [BE] server/src/services/import.service.ts (CSV/Excel → bulk insert with validation)
M-004 [BE] server/src/routes/customer.routes.ts
M-005 [BE] server/src/models/product.model.ts
M-006 [BE] server/src/models/inventoryTx.model.ts
M-007 [BE] server/src/models/category.model.ts
M-008 [BE] server/src/models/warehouse.model.ts
M-009 [BE] server/src/services/product.service.ts (CRUD + atomic stock updates)
M-010 [BE] server/src/services/inventory.service.ts (adjustment, history)
M-011 [BE] server/src/utils/barcode.ts (bwip-js + qrcode → S3)
M-012 [BE] server/src/routes/product.routes.ts
M-013 [BE] server/src/routes/inventory.routes.ts
M-014 [FE] features/customers/pages/CustomerListPage.tsx
M-015 [FE] features/customers/pages/CustomerFormPage.tsx (tabs)
M-016 [FE] features/customers/components/CustomerLedger.tsx
M-017 [FE] features/customers/components/ImportModal.tsx
M-018 [FE] features/products/pages/ProductListPage.tsx
M-019 [FE] features/products/pages/ProductFormPage.tsx
M-020 [FE] features/inventory/pages/InventoryDashboard.tsx
M-021 [FE] features/products/components/BarcodeModal.tsx
```

### Sales Tasks (S-series)
```
S-001 [BE] server/src/models/quotation.model.ts
S-002 [BE] server/src/models/saleOrder.model.ts
S-003 [BE] server/src/models/invoice.model.ts (master sales doc)
S-004 [BE] server/src/models/proformaInvoice.model.ts
S-005 [BE] server/src/models/deliveryChallan.model.ts
S-006 [BE] server/src/models/creditNote.model.ts
S-007 [BE] server/src/models/debitNote.model.ts
S-008 [BE] server/src/services/invoice.service.ts (create+inventory deduct, cancel+restore)
S-009 [BE] server/src/services/document.service.ts (convert, duplicate, PDF)
S-010 [BE] server/src/utils/pdf.ts (Puppeteer + Handlebars engine)
S-011 [BE] server/src/templates/invoices/ (create all 15 HBS template files)
S-012 [BE] server/src/routes/quotation.routes.ts
S-013 [BE] server/src/routes/saleOrder.routes.ts
S-014 [BE] server/src/routes/invoice.routes.ts
S-015 [BE] server/src/routes/deliveryChallan.routes.ts (+ credit/debit note routes)
S-016 [FE] features/sales/components/LineItemsTable.tsx
S-017 [FE] features/sales/components/TaxSummaryPanel.tsx
S-018 [FE] features/sales/components/DocumentHeader.tsx
S-019 [FE] features/sales/components/DocumentFooter.tsx
S-020 [FE] features/sales/pages/InvoiceFormPage.tsx (main form)
S-021 [FE] features/sales/pages/QuotationFormPage.tsx
S-022 [FE] features/sales/pages/SaleOrderFormPage.tsx
S-023 [FE] features/sales/pages/DocumentListPage.tsx (reusable for all types)
S-024 [FE] features/sales/components/SendDocumentModal.tsx
S-025 [FE] features/sales/components/DocumentActions.tsx
```

### Purchase Tasks (P-series)
```
P-001 [BE] server/src/models/purchase.model.ts
P-002 [BE] server/src/models/purchaseOrder.model.ts
P-003 [BE] server/src/services/purchase.service.ts
P-004 [BE] server/src/services/ai.service.ts (Anthropic vision parse)
P-005 [BE] server/src/routes/purchase.routes.ts
P-006 [FE] features/purchases/pages/PurchaseFormPage.tsx
P-007 [FE] features/purchases/components/AIPurchaseModal.tsx (4-step wizard)
P-008 [FE] features/purchases/pages/PurchaseListPage.tsx
```

### Financial Tasks (FIN-series)
```
FIN-001 [BE] server/src/models/paymentReceipt.model.ts
FIN-002 [BE] server/src/models/incomeExpense.model.ts
FIN-003 [BE] server/src/services/payment.service.ts (receipt + invoice auto-update)
FIN-004 [BE] server/src/utils/cheque-print.ts (Puppeteer cheque PDF)
FIN-005 [BE] server/src/jobs/reminderQueue.ts (Bull daily job)
FIN-006 [BE] server/src/routes/payment.routes.ts
FIN-007 [FE] features/payments/pages/PaymentReceiptForm.tsx
FIN-008 [FE] features/payments/pages/IncomeExpensePage.tsx
FIN-009 [FE] features/payments/components/ChequePrintDialog.tsx
FIN-010 [FE] features/payments/pages/PaymentReminderPage.tsx
```

### GST Tasks (G-series)
```
G-001 [BE] server/src/models/ewayBill.model.ts
G-002 [BE] server/src/services/ewayBill.service.ts
G-003 [BE] server/src/services/eInvoice.service.ts (IRP API integration)
G-004 [BE] server/src/services/gstr1.service.ts (aggregation queries)
G-005 [BE] server/src/services/gstr3b.service.ts
G-006 [BE] server/src/services/gstExport.service.ts (JSON + Excel)
G-007 [BE] server/src/routes/gst.routes.ts
G-008 [FE] features/gst/pages/GSTReturnsPage.tsx
G-009 [FE] features/gst/pages/EWayBillFormPage.tsx
G-010 [FE] features/gst/components/EInvoicePanel.tsx
```

### Reports Tasks (R-series)
```
R-001 [BE] server/src/services/dashboard.service.ts ($facet parallel aggregations)
R-002 [BE] server/src/services/report.service.ts (sales, purchase, outstanding, stock)
R-003 [BE] server/src/models/activityLog.model.ts (capped collection)
R-004 [BE] server/src/services/report-export.service.ts (exceljs)
R-005 [BE] server/src/routes/report.routes.ts
R-006 [FE] features/reports/pages/DashboardPage.tsx
R-007 [FE] features/reports/pages/SalesReportPage.tsx
R-008 [FE] features/reports/pages/OutstandingPage.tsx
R-009 [FE] features/reports/pages/StockReportPage.tsx
R-010 [FE] features/reports/pages/ActivityLogPage.tsx
```

### Advanced Module Tasks (ADV-series)
```
ADV-001 [BE] server/src/models/priceList.model.ts + service + routes
ADV-002 [BE] server/src/models/bom.model.ts + service + routes
ADV-003 [BE] server/src/models/jobWork.model.ts + service + routes
ADV-004 [BE] server/src/models/businessLetter.model.ts + service + routes
ADV-005 [BE] server/src/utils/tally-xml.ts + tally.routes.ts
ADV-006 [BE] server/src/models/driveFile.model.ts + S3 upload service + routes
ADV-007 [BE] server/src/utils/email.ts (Nodemailer + SendGrid + HTML templates)
ADV-008 [BE] server/src/utils/whatsapp.ts (Meta Business API)
ADV-009 [BE] server/src/models/invoiceTemplate.model.ts + settings routes
ADV-010 [BE] server/src/utils/shipping-label.ts (Puppeteer 4×6 label)
ADV-011 [FE] features/manufacturing/pages/BOMFormPage.tsx
ADV-012 [FE] features/manufacturing/pages/JobWorkFormPage.tsx
ADV-013 [FE] features/settings/templates/TemplateSelector.tsx (15 visual cards)
ADV-014 [FE] features/settings/templates/InvoiceHeaderDesignPage.tsx
ADV-015 [FE] features/drive/pages/GoDrivePage.tsx (folder tree + file grid)
ADV-016 [FE] features/settings/integrations/TallyIntegrationPage.tsx
ADV-017 [FE] components/shared/SignaturePad.tsx (react-signature-canvas)
ADV-018 [FE] features/letters/pages/BusinessLetterFormPage.tsx
```

### Testing Tasks (T-series)
```
T-001 [TEST] Jest: auth.service.test.ts
T-002 [TEST] Jest: gst-calc.test.ts (intraState, interState, export cases)
T-003 [TEST] Jest: invoice.service.test.ts (create, cancel, inventory restore)
T-004 [TEST] Jest: payment.service.test.ts (allocation, status update)
T-005 [TEST] Jest: sequence.test.ts (race condition test with parallel calls)
T-006 [TEST] Vitest: LineItemsTable.test.tsx (add/remove/calc)
T-007 [TEST] Playwright: E2E — full invoice creation workflow
T-008 [TEST] Playwright: E2E — purchase + payment + outstanding report
T-009 [TEST] Playwright: E2E — customer import + export
T-010 [TEST] Performance: k6 load test on invoice list API
```

---

## APPENDIX

### A. NPM Package List

**Backend (server/package.json)**
```json
{
  "dependencies": {
    "express": "^5.0.1",
    "mongoose": "^8.4",
    "zod": "^3.23",
    "jsonwebtoken": "^9.0",
    "bcryptjs": "^2.4",
    "nodemailer": "^6.9",
    "@sendgrid/mail": "^8.1",
    "multer": "^1.4",
    "@aws-sdk/client-s3": "^3.600",
    "@aws-sdk/s3-request-presigner": "^3.600",
    "puppeteer": "^22.12",
    "handlebars": "^4.7",
    "bull": "^4.11",
    "ioredis": "^5.3",
    "socket.io": "^4.7",
    "exceljs": "^4.4",
    "xlsx": "^0.18",
    "bwip-js": "^3.5",
    "qrcode": "^1.5",
    "axios": "^1.7",
    "@anthropic-ai/sdk": "^0.24",
    "winston": "^3.13",
    "morgan": "^1.10",
    "helmet": "^7.1",
    "express-rate-limit": "^7.3",
    "cors": "^2.8",
    "dotenv": "^16.4",
    "date-fns": "^3.6",
    "node-cron": "^3.0"
  }
}
```

**Frontend (apps/web/package.json)**
```json
{
  "dependencies": {
    "react": "^18.3",
    "react-dom": "^18.3",
    "react-router-dom": "^6.24",
    "zustand": "^4.5",
    "@tanstack/react-query": "^5.50",
    "axios": "^1.7",
    "react-hook-form": "^7.52",
    "zod": "^3.23",
    "@hookform/resolvers": "^3.9",
    "recharts": "^2.12",
    "lucide-react": "^0.400",
    "@tiptap/react": "^2.4",
    "@tiptap/starter-kit": "^2.4",
    "react-pdf": "^7.7",
    "react-to-print": "^2.15",
    "react-dropzone": "^14.2",
    "react-signature-canvas": "^1.0",
    "@dnd-kit/core": "^6.1",
    "@dnd-kit/sortable": "^8.0",
    "date-fns": "^3.6",
    "vite-plugin-pwa": "^0.20"
  }
}
```

### B. Error Code Registry

| Code | HTTP Status | Trigger |
|------|------------|---------|
| `AUTH_INVALID_CREDENTIALS` | 401 | Wrong email or password |
| `AUTH_TOKEN_EXPIRED` | 401 | Access token past expiry |
| `AUTH_TOKEN_INVALID` | 401 | Malformed or invalid JWT |
| `INSUFFICIENT_PERMISSIONS` | 403 | Role/permission not allowed |
| `STAFF_LIMIT_REACHED` | 403 | Already 10 active staff users |
| `DOC_LIMIT_REACHED` | 403 | 15,000 documents/year cap hit |
| `ITEM_LIMIT_EXCEEDED` | 422 | More than 250 line items |
| `RESOURCE_NOT_FOUND` | 404 | Document/entity doesn't exist |
| `DUPLICATE_ENTRY` | 409 | Unique constraint violation |
| `GST_INVALID_GSTIN` | 422 | GSTIN format validation failed |
| `INVOICE_ALREADY_CANCELLED` | 409 | Attempt to modify cancelled doc |
| `PAYMENT_EXCEEDS_BALANCE` | 422 | Payment > invoice outstanding |
| `IMPORT_VALIDATION_FAILED` | 422 | CSV rows have errors |
| `S3_UPLOAD_FAILED` | 500 | File upload to AWS S3 failed |
| `PDF_GENERATION_FAILED` | 500 | Puppeteer render failed |
| `AI_PARSE_FAILED` | 502 | Anthropic API returned error |
| `TALLY_CONNECTION_FAILED` | 502 | Cannot reach Tally Gateway |
| `IRP_API_ERROR` | 502 | IRP/NIC API returned error |

### C. Indian State Codes (for GST)

```typescript
export const INDIAN_STATES = {
  1: 'Jammu & Kashmir', 2: 'Himachal Pradesh', 3: 'Punjab', 4: 'Chandigarh',
  5: 'Uttarakhand', 6: 'Haryana', 7: 'Delhi', 8: 'Rajasthan', 9: 'Uttar Pradesh',
  10: 'Bihar', 11: 'Sikkim', 12: 'Arunachal Pradesh', 13: 'Nagaland',
  14: 'Manipur', 15: 'Mizoram', 16: 'Tripura', 17: 'Meghalaya', 18: 'Assam',
  19: 'West Bengal', 20: 'Jharkhand', 21: 'Odisha', 22: 'Chattisgarh',
  23: 'Madhya Pradesh', 24: 'Gujarat', 25: 'Daman & Diu', 26: 'Dadar & Nagar Haveli',
  27: 'Maharashtra', 28: 'Andhra Pradesh (old)', 29: 'Karnataka', 30: 'Goa',
  31: 'Lakshadweep', 32: 'Kerala', 33: 'Tamil Nadu', 34: 'Puducherry',
  35: 'Andaman & Nicobar', 36: 'Telangana', 37: 'Andhra Pradesh', 38: 'Ladakh'
};
```

### D. HSN Code Lookup (Common Items)

```
HSN 8471 → Computers (18%)
HSN 8523 → USB drives, SSDs (18%)
HSN 6109 → T-shirts (12%)
HSN 0901 → Coffee (5%)
HSN 2106 → Food preparations (18%)
SAC 9983 → IT services (18%)
SAC 9954 → Construction services (12%)
SAC 9971 → Financial services (18%)
```

---

*ERP System PRD v1.0 — MERN Stack — AI-Agent Optimized*
*45 features · 18 modules · ~130 atomic tasks · 6–10 months timeline*
*Optimized for Cursor Enterprise implementation*
```