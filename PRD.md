# Product Requirements Document (PRD): REPIX — AI-Powered Image Editor SaaS

**Document Version:** 1.0  
**Status:** Draft — Pending Approval  
**Target Release:** MVP (v1.0)  

---

## 1. Project Overview

**REPIX** is a modern, web-based AI-powered Image Editor SaaS platform that enables users to upload, edit, transform, optimize, and download images through an intuitive, responsive interface. Combining traditional image manipulation utilities (resizing, compression, filters, format conversion) with AI-powered background removal, REPIX delivers a streamlined, browser-first workflow comparable in polish to modern SaaS tools like Canva and PhotoRoom.

The platform is built on a fixed, production-oriented MERN + Cloudinary + ClearBackdrop + Razorpay stack, designed for rapid MVP delivery and scalable SaaS operations.

---

## 2. Product Vision

To empower creators, e-commerce sellers, marketers, and everyday users with fast, accessible, and professional-grade image editing and AI background removal directly in the browser—without requiring complex desktop software or steep learning curves.

---

## 3. Problem Statement

1. **Fragmented Workflows:** Users frequently jump between multiple single-purpose websites (one for background removal, another for compression, another for format conversion), leading to wasted time and inconsistent quality.
2. **Heavy Desktop Software:** Tools like Adobe Photoshop are expensive, resource-heavy, and overly complex for routine tasks like resizing product photos or converting WebP to PNG.
3. **Lack of History & Reusability:** Free online utilities rarely save editing history or original assets, forcing users to re-upload and re-process images repeatedly.
4. **Opaque Limits:** Many tools hide usage limits behind sudden paywalls mid-workflow instead of offering transparent, predictable Free and Premium tiers.

---

## 4. Goals and Objectives

### Business Goals
- Launch a production-ready MVP with a clear Free-to-Premium conversion funnel via Razorpay.
- Establish configurable usage limits (credits, file sizes, daily/monthly quotas) to control third-party API costs (ClearBackdrop & Cloudinary).

### Product Objectives
- Enable end-to-end image upload, editing, comparison, and download in under 3 clicks per tool.
- Provide a unified Dashboard tracking recent edits, remaining credits, and subscription status.
- Ensure 100% secure authentication (Google OAuth + JWT) and strict asset ownership enforcement.

### Technical Objectives
- Maintain clean separation of concerns between React frontend (Vercel) and Express/Node.js backend (Render).
- Achieve sub-second UI responsiveness and reliable error/loading state handling for all asynchronous image operations.

---

## 5. Target Audience

- **E-Commerce Sellers & Dropshippers:** Need clean product photos with removed backgrounds, consistent dimensions, and compressed file sizes for marketplaces.
- **Social Media Creators & Marketers:** Need quick aspect-ratio resizing, filters, and format conversions for multi-platform publishing.
- **Web Developers & Designers:** Need fast WebP/PNG/JPG conversions and image compression for web performance optimization.
- **Small Business Owners & Students:** Need an easy, zero-install tool for everyday visual assets.

---

## 6. User Personas

| Persona | Role | Primary Pain Point | Key REPIX Features Used |
| :--- | :--- | :--- | :--- |
| **Aarav (E-Commerce Seller)** | Online Store Owner | Spending hours removing backgrounds and resizing product images for Amazon/Shopify. | AI Background Remover, Image Resizer (presets), Image Compressor. |
| **Maya (Content Creator)** | Social Media Manager | Needing quick visual tweaks and platform-specific dimensions on the go. | Image Filters Editor, Image Resizer, Dashboard History. |
| **Rohan (Frontend Dev)** | Web Developer | Converting client-supplied PNGs/JPGs to lightweight WebP without losing quality. | Image Format Converter, Image Compressor. |

---

## 7. Functional Requirements

### 7.1 User Authentication & Profile
- **FR-AUTH-01:** Users must be able to register and log in using Google OAuth 2.0.
- **FR-AUTH-02:** Upon successful Google OAuth verification, the backend must issue a signed JWT for session management.
- **FR-AUTH-03:** Protected routes on both frontend and backend must reject unauthenticated or expired-token requests.
- **FR-AUTH-04:** Users must be able to view and update basic profile details (display name) and securely log out (clearing client token/session).

### 7.2 Image Upload & Storage
- **FR-UPL-01:** Users can upload images via drag-and-drop or local file picker.
- **FR-UPL-02:** Client and server must validate file type (e.g., `image/jpeg`, `image/png`, `image/webp`) and file size against the user's plan limit.
- **FR-UPL-03:** UI must display an image preview and upload progress indicator.
- **FR-UPL-04:** Uploaded images are stored in Cloudinary, and metadata is persisted in MongoDB.

### 7.3 AI Background Removal
- **FR-BGR-01:** Users can trigger AI background removal on an uploaded image via the ClearBackdrop API.
- **FR-BGR-02:** UI must display loading states, handle API errors gracefully, and show a before-and-after comparison slider/view.
- **FR-BGR-03:** Users can download the processed transparent-background image.
- **FR-BGR-04:** Each successful background removal deducts 1 AI credit from the user's quota.

### 7.4 Image Resizing
- **FR-RSZ-01:** Users can specify custom width and height in pixels.
- **FR-RSZ-02:** Users can toggle "Maintain Aspect Ratio" (lock/unlock proportions).
- **FR-RSZ-03:** Users can select from common preset dimensions (e.g., Instagram Post 1080×1080, YouTube Thumbnail 1280×720, Story 1080×1920).
- **FR-RSZ-04:** Resizing is executed via Cloudinary transformations and saved to processing history.

### 7.5 Image Compression
- **FR-CMP-01:** Users can adjust compression quality (e.g., slider from 10% to 100%).
- **FR-CMP-02:** UI must display original file size vs. compressed file size (and percentage saved).
- **FR-CMP-03:** Users can download the optimized image.

### 7.6 Image Filters Editor
- **FR-FLT-01:** Users can adjust Brightness, Contrast, Saturation, Blur, and Sharpen, and toggle Grayscale (plus other practical Cloudinary-supported effects).
- **FR-FLT-02:** Users can preview filter adjustments and reset to original.
- **FR-FLT-03:** Finalized filtered image is generated via Cloudinary transformations and downloadable.

### 7.7 Image Format Conversion
- **FR-FMT-01:** Users can convert between JPG, PNG, and WebP (JPG→PNG, PNG→JPG, JPG/PNG→WebP, WebP→JPG/PNG).
- **FR-FMT-02:** Users can download the converted image.

### 7.8 User Dashboard
- **FR-DSH-01:** Display personalized welcome section, user profile summary, and current subscription tier.
- **FR-DSH-02:** Display usage statistics (e.g., remaining AI credits, total images processed).
- **FR-DSH-03:** Display recent image processing history with thumbnails, tool used, timestamp, and download/re-edit actions.
- **FR-DSH-04:** Provide quick-access cards to all 5 editing tools.

### 7.9 Payment & Subscription
- **FR-PAY-01:** Users can view Free vs. Premium plans on the Pricing Page.
- **FR-PAY-02:** Users can initiate a Premium upgrade via Razorpay Checkout (Test Mode initially).
- **FR-PAY-03:** Backend must verify Razorpay payment signatures (`razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature`) before activating Premium status.
- **FR-PAY-04:** Users can view their subscription status and transaction history in Profile/Settings.

---

## 8. Non-Functional Requirements

- **Performance:** UI interactions must feel instantaneous (<100ms). Image upload and transformation requests should provide clear progress indicators and complete within typical network/API bounds.
- **Security:** All secret keys (`JWT_SECRET`, `CLOUDINARY_API_SECRET`, `CLEARBACKDROP_API_KEY`, `RAZORPAY_KEY_SECRET`, `GOOGLE_CLIENT_SECRET`) must reside strictly on the backend. Strict CORS, rate limiting, and ownership checks must be enforced.
- **Scalability:** Stateless JWT authentication allows horizontal scaling of the Express backend on Render. Media delivery is offloaded to Cloudinary CDN.
- **Responsiveness:** Desktop-first editing workspace with full mobile/tablet responsiveness.
- **Reliability:** Graceful error handling for third-party API downtime (ClearBackdrop, Cloudinary, Razorpay) without crashing the application or deducting credits on failed operations.

---

## 9. Features and Modules (MVP vs. Future)

| Module | MVP (v1.0) Scope | Future Enhancements |
| :--- | :--- | :--- |
| **Authentication** | Google OAuth + JWT, Profile view/edit, Logout | Email/Password + Magic Link, 2FA |
| **Upload & Storage** | Drag-and-drop, type/size validation, Cloudinary storage | Batch/multi-image upload, folder organization |
| **AI Background Removal** | ClearBackdrop API, before/after comparison, download | Custom background replacement (solid color/image) |
| **Image Resizer** | Custom W×H, aspect ratio lock, social presets | Smart/AI content-aware cropping |
| **Image Compressor** | Quality slider, original vs. compressed size display | Lossless vs. lossy mode toggle |
| **Image Filters** | Brightness, Contrast, Saturation, Grayscale, Blur, Sharpen | Custom LUTs, presets (Vintage, Warm, Cool) |
| **Format Converter** | JPG, PNG, WebP cross-conversion | AVIF, SVG, TIFF support |
| **Dashboard** | Stats, recent history, quick-access tools | Analytics charts, shared team workspaces |
| **Billing** | Razorpay Test Mode, Free/Premium plans, transaction history | Razorpay Live Mode, recurring auto-debit webhooks, annual plans |

---

## 10. User Journey and Workflows

### Core Editing Workflow
1. **Landing / Auth:** User visits Landing Page → clicks "Get Started" → signs in with Google OAuth → redirected to User Dashboard.
2. **Tool Selection:** User selects a tool (e.g., AI Background Remover) from the sidebar or Dashboard quick-access cards.
3. **Upload:** User drags and drops an image → frontend validates type/size → uploads to backend/Cloudinary → preview renders.
4. **Process:** User configures parameters (or clicks "Remove Background") → loading state displays → backend checks quota, calls ClearBackdrop/Cloudinary, logs history, and returns result URL.
5. **Compare & Download:** User inspects before/after result → clicks "Download" to save the processed image locally.

### Upgrade Workflow
1. User hits Free plan limit (or clicks "Upgrade to Premium") → navigates to Pricing Page.
2. User clicks "Upgrade Now" → backend creates Razorpay Order → Razorpay Checkout modal opens.
3. User completes test payment → frontend sends payment details to backend `/api/payments/verify` → backend verifies HMAC SHA256 signature → updates user's Subscription to `premium` and resets/upgrades quotas → redirects to Payment Success Page.

---

## 11. UI/UX Requirements

### Design Direction
- **Aesthetic:** Minimal, clean, modern SaaS interface inspired by Canva and PhotoRoom.
- **Layout:** Persistent left navigation sidebar (Dashboard, 5 Editing Tools, Pricing, Settings) + top header (User avatar, plan badge, remaining credits) + main workspace canvas.
- **Visual Hierarchy:** Clear primary CTAs, muted secondary controls, generous whitespace, and consistent Tailwind CSS spacing/typography.
- **Interactive States:** Every async action must have explicit **Loading** (skeleton/spinner), **Empty** (helpful illustration + CTA), **Success** (toast/badge), and **Error** (actionable retry message) states.

### Required Application Pages (13 Pages)

| # | Page | Purpose & Key Components |
| :--- | :--- | :--- |
| 1 | **Landing Page** | Hero section, feature showcase, before/after demo, pricing preview, CTA to Login. |
| 2 | **Login / Auth Page** | Clean centered card with "Continue with Google" OAuth button and branding. |
| 3 | **User Dashboard** | Welcome banner, usage stats (credits, edits), quick-access tool cards, recent history grid. |
| 4 | **AI Background Remover** | Upload zone, "Remove Background" CTA, before/after comparison slider, download button. |
| 5 | **Image Resizer** | Upload zone, W/H inputs, aspect-ratio lock toggle, preset dimension buttons, live preview, download. |
| 6 | **Image Compressor** | Upload zone, quality slider (10–100%), original vs. compressed size comparison, download. |
| 7 | **Image Filters Editor** | Upload zone, sliders (Brightness, Contrast, Saturation, Blur, Sharpen), Grayscale toggle, reset, download. |
| 8 | **Image Format Converter** | Upload zone, target format selector (JPG, PNG, WebP), convert CTA, download. |
| 9 | **Pricing Page** | Free vs. Premium comparison table, feature checklist, "Upgrade" / "Current Plan" CTA. |
| 10 | **User Profile / Settings** | Profile info, current subscription status, usage limits, Razorpay transaction history table. |
| 11 | **Payment Success Page** | Confirmation checkmark, plan activation summary, CTA to return to Dashboard. |
| 12 | **Payment Failure Page** | Clear error message, reason (if available), "Try Again" and "Back to Pricing" CTAs. |
| 13 | **404 Not Found Page** | Clean error illustration/message with "Go Home" / "Back to Dashboard" CTA. |

---

## 12. Technology Stack (Mandatory)

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React.js, Tailwind CSS | Component-based SPA, responsive utility-first styling |
| **Backend** | Node.js, Express.js | RESTful API server, business logic, middleware |
| **Database** | MongoDB Atlas (Mongoose) | Cloud NoSQL database for users, images, history, billing |
| **Authentication** | Google OAuth 2.0, JWT | Social login and stateless API authentication |
| **Image Storage** | Cloudinary | Persistent cloud storage and CDN delivery |
| **AI Background Removal** | ClearBackdrop API | Third-party AI background removal service |
| **Image Processing** | Cloudinary Transformations | Resizing, compression, filters, format conversion |
| **Payments** | Razorpay (Test Mode) | Order creation, checkout modal, signature verification |
| **Deployment** | Vercel (FE), Render (BE) | Managed cloud hosting for frontend and backend |

---

## 13. System Architecture

### High-Level Architecture

```mermaid
flowchart LR
    User["User Browser (React + Tailwind)"] -->|HTTPS / JWT| FE["Vercel (Frontend SPA)"]
    User -->|REST API + JWT| BE["Render (Node.js + Express)"]
    BE -->|Mongoose| DB[("MongoDB Atlas")]
    BE -->|Upload & Transform| CLD["Cloudinary"]
    BE -->|BG Removal| CB["ClearBackdrop API"]
    BE -->|Orders & Verify| RZP["Razorpay API"]
```

### Authentication Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as React Frontend
    participant BE as Express Backend
    participant G as Google OAuth

    U->>FE: Click "Continue with Google"
    FE->>G: Redirect / OAuth Consent
    G-->>FE: Return Auth Code / ID Token
    FE->>BE: POST /api/auth/google (token/code)
    BE->>G: Verify Google Token
    G-->>BE: User Profile (email, name, avatar)
    BE->>BE: Find or Create User in MongoDB
    BE-->>FE: Return Signed JWT + User Data
    FE->>FE: Store JWT & Redirect to Dashboard
```

### Image Processing & Payment Workflows
- **Image Processing:** Frontend uploads image → Backend validates file & user quota → Uploads original to Cloudinary → Applies Cloudinary transformation (or calls ClearBackdrop API for BG removal) → Saves record in `Images` & `ImageProcessingHistory` → Returns processed URL to Frontend.
- **Razorpay Payment:** Frontend requests order → Backend calls Razorpay `orders.create` → Frontend opens Razorpay Checkout → On success, Frontend sends `razorpay_order_id`, `razorpay_payment_id`, `razorpay_signature` to Backend → Backend verifies HMAC SHA256 signature → Updates `Payments` and `Subscriptions` in MongoDB.

---

## 14. Database Schema (MongoDB Atlas)

### 14.1 `Users`
- `_id`: ObjectId (PK)
- `googleId`: String (required, unique, indexed)
- `email`: String (required, unique, indexed)
- `name`: String (required)
- `avatar`: String (URL)
- `plan`: String (`"free"` | `"premium"`, default `"free"`)
- `aiCreditsUsed`: Number (default `0`)
- `monthlyEditsUsed`: Number (default `0`)
- `createdAt`, `updatedAt`: Date

### 14.2 `Images`
- `_id`: ObjectId (PK)
- `userId`: ObjectId (ref: `Users`, required, indexed)
- `originalUrl`: String (required, Cloudinary URL)
- `publicId`: String (required, Cloudinary public_id)
- `fileName`: String
- `mimeType`: String (`image/jpeg`, `image/png`, `image/webp`)
- `sizeBytes`: Number
- `width`: Number
- `height`: Number
- `createdAt`: Date

### 14.3 `ImageProcessingHistory`
- `_id`: ObjectId (PK)
- `userId`: ObjectId (ref: `Users`, required, indexed)
- `imageId`: ObjectId (ref: `Images`, required)
- `operationType`: String (`"bg_remove"` | `"resize"` | `"compress"` | `"filter"` | `"convert"`, required)
- `parameters`: Mixed/Object (e.g., `{ width: 1080, height: 1080 }`, `{ quality: 75 }`)
- `processedUrl`: String (required)
- `processedSizeBytes`: Number (optional)
- `status`: String (`"success"` | `"failed"`, default `"success"`)
- `createdAt`: Date (indexed descending for recent history)

### 14.4 `Subscriptions`
- `_id`: ObjectId (PK)
- `userId`: ObjectId (ref: `Users`, required, unique, indexed)
- `plan`: String (`"free"` | `"premium"`, required)
- `status`: String (`"active"` | `"expired"` | `"cancelled"`, default `"active"`)
- `startDate`: Date
- `endDate`: Date (nullable for Free plan)
- `updatedAt`: Date

### 14.5 `Payments`
- `_id`: ObjectId (PK)
- `userId`: ObjectId (ref: `Users`, required, indexed)
- `razorpayOrderId`: String (required, unique)
- `razorpayPaymentId`: String (nullable until paid)
- `razorpaySignature`: String (nullable until paid)
- `amount`: Number (in paise, e.g., `49900` for ₹499)
- `currency`: String (default `"INR"`)
- `status`: String (`"created"` | `"paid"` | `"failed"`, default `"created"`)
- `createdAt`, `updatedAt`: Date

**Ownership & Access Rules:** Every query on `Images`, `ImageProcessingHistory`, `Subscriptions`, and `Payments` must filter by `userId: req.user.id` derived from the verified JWT.

---

## 15. API Documentation (REST)

All protected routes require `Authorization: Bearer <JWT>`.

### Authentication & Profile
| Method | Route | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/google` | Verify Google token, login/register user, return JWT | Public |
| `POST` | `/api/auth/logout` | Acknowledge logout (client clears token) | Protected |
| `GET` | `/api/user/profile` | Get user profile, plan, and usage stats | Protected |
| `PUT` | `/api/user/profile` | Update user display name | Protected |

### Image Upload & History
| Method | Route | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/images/upload` | Validate & upload image to Cloudinary, save metadata | Protected |
| `GET` | `/api/images/history` | Get paginated list of user's processed images | Protected |
| `DELETE` | `/api/images/:id` | Delete image record (ownership verified) | Protected |

### Image Processing Tools
| Method | Route | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/process/remove-bg` | Call ClearBackdrop API, deduct 1 AI credit, log history | Protected |
| `POST` | `/api/process/resize` | Resize via Cloudinary (`width`, `height`, `maintainAspect`) | Protected |
| `POST` | `/api/process/compress` | Compress via Cloudinary (`quality`) & return size info | Protected |
| `POST` | `/api/process/filter` | Apply Cloudinary filters (`brightness`, `contrast`, `saturation`, `grayscale`, `blur`, `sharpen`) | Protected |
| `POST` | `/api/process/convert` | Convert format (`targetFormat`: `jpg`, `png`, `webp`) | Protected |

### Subscriptions & Payments (Razorpay)
| Method | Route | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/subscription/status` | Get current subscription & configurable plan limits | Protected |
| `POST` | `/api/payments/create-order` | Create Razorpay order for Premium plan | Protected |
| `POST` | `/api/payments/verify` | Verify Razorpay signature, activate Premium | Protected |
| `GET` | `/api/payments/history` | List user's past transactions | Protected |

**Standard Error Format:** `{ "success": false, "message": "Human-readable error", "code": "ERROR_CODE" }` with appropriate HTTP status codes (`400`, `401`, `403`, `404`, `429`, `500`).

---

## 16. Authentication and Security

1. **Zero Secret Exposure:** All API keys and secrets remain strictly in Render backend environment variables.
2. **JWT Validation Middleware:** Verifies signature and expiration on every protected endpoint; attaches `req.user`.
3. **Input & File Validation:** Enforce MIME type allowlist (`image/jpeg`, `image/png`, `image/webp`) and max file size via `multer` before uploading to Cloudinary.
4. **Ownership Checks:** Backend verifies `resource.userId.toString() === req.user.id` before any read/delete/process operation.
5. **Payment Signature Verification:** Use Node `crypto` HMAC-SHA256 with `RAZORPAY_KEY_SECRET` to verify `razorpay_order_id + "|" + razorpay_payment_id` against `razorpay_signature`.
6. **Rate Limiting & CORS:** Apply `express-rate-limit` on auth and processing routes; configure `cors` to allow only `CLIENT_URL`.

---

## 17. Subscription and Payment Model

All limits below are defined as **configurable business rules** in backend configuration (e.g., `config/plans.js`) rather than hardcoded in route logic:

| Feature / Limit | Free Plan | Premium Plan (Configurable) |
| :--- | :--- | :--- |
| **Price** | ₹0 / month | ₹499 / month (Test Mode) |
| **AI Background Removal Credits** | 5 credits / month | 100 credits / month |
| **Standard Image Edits** (Resize, Compress, Filter, Convert) | 25 edits / month | Unlimited |
| **Max Upload File Size** | 5 MB | 20 MB |
| **Processing History Retention** | Last 10 edits | Unlimited |

---

## 18. Third-Party Integrations

1. **Cloudinary:** Used for persistent image storage and URL-based/SDK-based transformations (resize, quality compression, filters, format conversion).
   - *Verification Note:* Exact transformation parameter syntax for specific filters (e.g., sharpen strength, blur radius) should be verified against the official Cloudinary Node.js SDK documentation during implementation.
2. **ClearBackdrop API:** Used exclusively for AI background removal.
   - *Verification Note:* Exact request payload format (multipart form-data vs. image URL), response format (binary buffer vs. base64 vs. URL), and rate-limit headers must be verified against the official ClearBackdrop API documentation before coding Phase 6.
3. **Razorpay (Test Mode):** Used for order creation and payment verification.

---

## 19. Environment Variables

### Frontend (`.env` / Vercel)
- `VITE_API_BASE_URL` — Backend API base URL (e.g., `https://repix-api.onrender.com/api`)

### Backend (`.env` / Render)
- `PORT` — Server port (e.g., `5000`)
- `MONGODB_URI` — MongoDB Atlas connection string
- `JWT_SECRET` — Secret key for signing JWTs
- `GOOGLE_CLIENT_ID` — Google OAuth 2.0 Client ID
- `GOOGLE_CLIENT_SECRET` — Google OAuth 2.0 Client Secret
- `CLOUDINARY_CLOUD_NAME` — Cloudinary cloud name
- `CLOUDINARY_API_KEY` — Cloudinary API key
- `CLOUDINARY_API_SECRET` — Cloudinary API secret
- `CLEARBACKDROP_API_KEY` — ClearBackdrop API key
- `RAZORPAY_KEY_ID` — Razorpay Test Key ID
- `RAZORPAY_KEY_SECRET` — Razorpay Test Key Secret
- `CLIENT_URL` — Frontend origin URL for CORS (e.g., `https://repix.vercel.app`)

*(Never commit `.env` files or actual credentials to version control.)*

---

## 20. Deployment Strategy

- **Frontend (Vercel):** Connect GitHub repository, set root directory to `frontend` (or `/client`), configure `VITE_API_BASE_URL`, enable automatic deployments on `main` branch. Configure `vercel.json` for SPA client-side routing fallback (`/*` → `/index.html`).
- **Backend (Render):** Deploy as a Web Service connected to GitHub, set root directory to `backend` (or `/server`), configure all 12 backend environment variables, set `CLIENT_URL` to the Vercel production URL for strict CORS.
- **Database (MongoDB Atlas):** Configure network access allowlist (or Render outbound IPs) and database user with least-privilege read/write access.
- **Storage (Cloudinary):** Configure upload presets/folders (e.g., `repix/originals`, `repix/processed`).

---

## 21. Development Roadmap

| Phase | Name | Key Deliverables | Dependencies |
| :--- | :--- | :--- | :--- |
| **1** | Planning & Architecture | Approved `PRD.md`, repo structure, API contracts | None |
| **2** | Frontend Setup & UI | React + Tailwind setup, 13 page shells, sidebar/layout, upload UI | Phase 1 |
| **3** | Backend & Database Setup | Express server, MongoDB Atlas connection, Mongoose schemas | Phase 1 |
| **4** | Authentication | Google OAuth + JWT middleware, protected routes, Profile API | Phase 2, 3 |
| **5** | Image Upload & Cloudinary | Multer validation, Cloudinary upload endpoint, preview & progress | Phase 3, 4 |
| **6** | AI Background Removal | ClearBackdrop API integration, credit deduction, before/after UI | Phase 5 |
| **7** | Image Editing Tools | Resizer, Compressor, Filters, Format Converter endpoints & UI | Phase 5 |
| **8** | Dashboard & History | Usage stats, recent history grid, download/delete actions | Phase 6, 7 |
| **9** | Subscription & Razorpay | Pricing page, Razorpay order/verify endpoints, Success/Failure pages | Phase 4, 8 |
| **10** | Testing & Deployment | End-to-end testing, security audit, Vercel & Render deployment | Phase 9 |

---

## 22. Testing Strategy

- **Authentication Testing:** Verify Google OAuth flow, JWT expiration handling, and 401 responses on unauthenticated requests.
- **API & Security Testing:** Test input validation, file size/type rejection, rate limiting, CORS headers, and cross-user asset access prevention (403).
- **Image Upload & Processing Testing:** Verify JPG, PNG, and WebP uploads; test each tool (BG removal, resize, compress, filters, convert) and confirm accurate history logging and credit deduction.
- **Payment Testing:** Use Razorpay Test Mode cards/UPI to verify order creation, signature validation, plan upgrade, and failure handling.
- **Responsive UI Testing:** Test all 13 pages across desktop (1440px), tablet (768px), and mobile (375px) viewports.

---

## 23. Acceptance Criteria

- Users can sign in with Google OAuth and access a protected Dashboard.
- Users can upload images with drag-and-drop and see real-time validation and progress.
- All 5 editing tools (AI Background Removal, Resizer, Compressor, Filters, Format Converter) produce downloadable results and log to history.
- Free plan limits are enforced, and upgrading via Razorpay Test Mode unlocks Premium limits after backend signature verification.
- Zero secret keys are exposed in frontend bundles or network responses.
- Application is live on Vercel (Frontend) and Render (Backend) with MongoDB Atlas and Cloudinary connected.

---

## 24. Risks and Limitations

- **Third-Party API Quotas & Downtime:** ClearBackdrop or Cloudinary outages/rate limits could temporarily block processing; mitigated by graceful error handling and not deducting credits on failed requests.
- **Render Cold Starts:** Free-tier Render instances spin down after inactivity, causing initial request latency (~30s).
- **ClearBackdrop API Verification:** Exact endpoint structure and response format must be verified against official docs prior to Phase 6.

---

## 25. Future Enhancements

- Batch image processing (upload and edit multiple images simultaneously).
- AI-powered background replacement (custom colors, gradients, or stock scenes).
- Custom user presets and saved filter templates.
- Razorpay Live Mode with recurring subscription webhooks.
- Team workspaces and shared asset libraries.
