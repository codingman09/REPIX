# Implementation Plan: REPIX — AI-Powered Image Editor SaaS

**Document Version:** 2.0  
**Status:** Draft — Pending Approval  
**Primary Sources of Truth:**
- **Product Requirements:** [PRD.md](file:///c:/Users/MANAV/OneDrive/Desktop/REPIX/PRD.md)
- **Visual & UI Design System:** [repix_design_system.md](file:///c:/Users/MANAV/OneDrive/Desktop/REPIX/design-preference/stitch_ai_image_editor_saas/repix_design_system.md)
- **Stitch HTML References:** `design-preference/stitch_ai_image_editor_saas/`

---

## 1. Project Overview

**REPIX** is an AI-powered Image Editor SaaS platform where users can upload, edit, transform, optimize, and download images through a modern, studio-grade web interface. Development is strictly structured into **three sequential stages**:
1. **Stage 1: Planning** (Architecture, design mapping, and this `implementation_plan.md`).
2. **Stage 2: Frontend Development** (React.js + Tailwind CSS, built against Google Stitch designs using mock data and typed API service interfaces; must be completed and reviewed before Stage 3).
3. **Stage 3: Backend Development** (Node.js + Express.js + MongoDB Atlas, implementing real REST APIs, Cloudinary, ClearBackdrop, Razorpay, and AI integrations).

---

## 2. Technology Stack (Mandatory)

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React.js (Vite), Tailwind CSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB Atlas (Mongoose) |
| **Authentication** | Google OAuth 2.0, JWT |
| **Image Storage & Processing** | Cloudinary |
| **AI Background Removal** | ClearBackdrop API |
| **Payments** | Razorpay (Test Mode) |
| **Deployment** | Vercel (Frontend), Render (Backend) |

---

## 3. System Architecture

```mermaid
flowchart TB
    subgraph Client["Stage 2: Frontend (Vercel - React + Tailwind)"]
        UI["Stitch-Aligned Pages & Components"]
        AuthCtx["AuthContext (JWT)"]
        ApiSvc["API Service Interfaces (Mock -> Live)"]
    end

    subgraph Server["Stage 3: Backend (Render - Node.js + Express)"]
        MW["Middleware (JWT Auth, Multer, RateLimit, CORS)"]
        Routes["Express REST Routes"]
        Ctrls["Controllers & Validators"]
        Svcs["External API Services"]
    end

    subgraph External["External Services & Data"]
        DB[("MongoDB Atlas")]
        CLD["Cloudinary CDN & Transformations"]
        CB["ClearBackdrop API"]
        RZP["Razorpay API"]
        GOOG["Google OAuth 2.0"]
    end

    UI --> AuthCtx --> ApiSvc
    ApiSvc -->|HTTPS + Bearer JWT| MW
    MW --> Routes --> Ctrls --> Svcs
    Ctrls --> DB
    Svcs --> CLD
    Svcs --> CB
    Svcs --> RZP
    Ctrls --> GOOG
```

---

## 4. Proposed Folder Structure

```text
REPIX/
├── PRD.md
├── implementation_plan.md
├── design-preference/                 # Untouched Google Stitch reference files
│   └── stitch_ai_image_editor_saas/
├── frontend/                          # Stage 2: React + Vite + Tailwind CSS
│   ├── public/
│   ├── src/
│   │   ├── assets/                    # Copied Stitch images & SVGs
│   │   ├── components/
│   │   │   ├── common/                # Button, Input, Card, Modal, Toast, Dropzone
│   │   │   ├── layout/                # StudioLayout, PublicLayout, AuthLayout, Sidebar, Topbar
│   │   │   └── tools/                 # BeforeAfterSlider, CanvasEditor, FormatCard
│   │   ├── context/                   # AuthContext, ToastContext
│   │   ├── hooks/                     # useUpload, useCredits
│   │   ├── mocks/                     # Mock data for Stage 2 frontend-first development
│   │   ├── pages/                     # All 13+ application pages
│   │   ├── services/                  # api.js, authService.js, imageService.js, paymentService.js
│   │   ├── utils/                     # formatBytes.js, validators.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── tailwind.config.js             # REPIX Studio Design System tokens
│   └── package.json
└── backend/                           # Stage 3: Node.js + Express + MongoDB
    ├── src/
    │   ├── config/                    # db.js, cloudinary.js, razorpay.js, plans.js
    │   ├── controllers/               # authController, imageController, processController, paymentController
    │   ├── middleware/                # authMiddleware, uploadMiddleware, rateLimiter, errorHandler
    │   ├── models/                    # User.js, Image.js, ProcessingHistory.js, Subscription.js, Payment.js
    │   ├── routes/                    # authRoutes, imageRoutes, processRoutes, paymentRoutes, userRoutes
    │   ├── services/                  # cloudinaryService, clearBackdropService, aiService, razorpayService
    │   ├── utils/                     # ApiError.js, asyncHandler.js
    │   └── app.js
    ├── server.js
    └── package.json
```

---

## 5. Design-to-Frontend Mapping

Visual tokens are governed by [repix_design_system.md](file:///c:/Users/MANAV/OneDrive/Desktop/REPIX/design-preference/stitch_ai_image_editor_saas/repix_design_system.md) (Dark sidebar `#131114`, neutral canvas `#F9F9FA`/`#FFFFFF`, Crimson primary `#96092C`/`#B82942`, Slate Teal `#146875`, Plus Jakarta Sans / Instrument Sans / Source Code Pro).

| Application Screen | Stitch Reference Folder | Status |
| :--- | :--- | :--- |
| Landing Page | `repix_landing_page` | **Available** |
| Sign In Page | `repix_sign_in_sign_up` | **Available** |
| Create Account Page | `repix_create_account_sign_up` | **Available** |
| User Dashboard | `repix_user_dashboard` | **Available** |
| AI Background Remover | `repix_ai_background_remover` | **Available** |
| Image Resizer | `repix_image_resizer` | **Available** |
| Universal Image Converter | `repix_universal_image_converter` | **Available** |
| Social Media Design Studio | `repix_social_media_design_studio` | **Available** |
| Pricing Page | `repix_pricing` | **Available** |
| Image Compressor | *None* | **Missing** — Reuse `StudioLayout` + quality slider |
| Image Filters Editor | *None* | **Missing** — Reuse `StudioLayout` + filter sliders |
| AI Object Remover | *None* | **Missing** — Reuse `StudioLayout` + brush/eraser canvas |
| AI Image Enhancer & Upscaler | *None* | **Missing** — Reuse BG Remover comparison + 2x/4x toggle |
| AI Background Generator | *None* | **Missing** — Reuse `StudioLayout` + prompt & variation grid |
| User Profile / Settings | *None* | **Missing** — Reuse `StudioLayout` + profile & billing table |
| Payment Success / Failure / 404 | *None* | **Missing** — Reuse centered `AuthLayout` card |

---

## 6. Stage 2: Frontend Development Roadmap (React.js + Tailwind CSS)

> **Rule:** Frontend must be completed and reviewed using mock data and defined API service interfaces **before** starting Stage 3 (Backend).

| Phase | Scope | Key Deliverables |
| :--- | :--- | :--- |
| **FE-1: Setup & Design System** | Vite + React + Tailwind CSS | `tailwind.config.js` with Stitch tokens, fonts, `StudioLayout`, `PublicLayout`, `AuthLayout`, reusable `Button`, `Card`, `Dropzone`, `Toast`. |
| **FE-2: Public & Auth UI** | Landing, Sign In, Sign Up, Pricing | Pixel-faithful Stitch pages, `AuthContext` (mock JWT), `ProtectedRoute` guard. |
| **FE-3: Dashboard & Settings** | User Dashboard, Profile/Settings, Payment Success/Failure, 404 | Usage stats, credit counters, recent history grid, subscription & transaction tables (mocked). |
| **FE-4: Core Editing Tools** | BG Remover, Resizer, Compressor, Filters, Standard Converter | Before/after slider, dimension presets, quality slider, filter controls, mock processing states. |
| **FE-5: Universal Image Converter** | iLovePDF-inspired image converter | Category tabs, tool cards, multi-file drag-and-drop (≤100 MB/file validation), batch download UI. |
| **FE-6: Advanced AI & Studio UI** | AI Object Remover, Enhancer, BG Generator, Social Media Studio | Brush/eraser canvas with undo/redo, 2x/4x upscale UI, prompt/style selector, social canvas with text overlays & export. |
| **FE-7: Frontend Review & QA** | Responsive & state audit | Desktop/tablet/mobile responsiveness, loading/empty/error states, API service interface readiness. |

---

## 7. Stage 3: Backend Development Roadmap (Node.js + Express.js + MongoDB Atlas)

> **Rule:** Starts only after Stage 2 (Frontend) is approved. Replaces frontend mocks with live REST endpoints.

| Phase | Scope | Key Deliverables |
| :--- | :--- | :--- |
| **BE-1: Core Server & DB** | Express app, MongoDB Atlas, Middleware | Mongoose connection, 5 models, `errorHandler`, `rateLimiter`, `cors` (`CLIENT_URL`). |
| **BE-2: Auth & User Management** | Google OAuth 2.0 + JWT | `/api/auth/google`, `/api/auth/logout`, `/api/user/profile`, `authMiddleware`. |
| **BE-3: Upload & History** | Multer + Cloudinary | `/api/images/upload`, `/api/images/history` (paginated), `/api/images/:id` (ownership-checked). |
| **BE-4: Core Processing APIs** | ClearBackdrop + Cloudinary | `/api/process/remove-bg`, `resize`, `compress`, `filter`, `convert` + credit/usage tracking. |
| **BE-5: Universal Converter API** | Multi-file & format conversion | Batch conversion endpoint supporting JPG, PNG, WebP, AVIF, GIF, BMP, TIFF, HEIC/HEIF (≤100 MB/file). |
| **BE-6: Advanced AI Integrations** | Object Removal, Upscaler, BG Gen | *Pending API research* — integrate verified AI providers/Cloudinary add-ons. |
| **BE-7: Razorpay & Subscriptions** | Free, Pro, Premium plans | `/api/payments/create-order`, `/api/payments/verify` (HMAC-SHA256), `/api/subscription/status`. |

---

## 8. Database Architecture (MongoDB Atlas)

- **`Users`**: `googleId` (unique), `email` (unique), `name`, `avatar`, `plan` (`free` | `pro` | `premium`), `aiCreditsRemaining`, `monthlyEditsUsed`, `timestamps`.
- **`Images`**: `userId` (indexed), `originalUrl`, `publicId`, `fileName`, `mimeType`, `sizeBytes`, `width`, `height`, `createdAt`.
- **`ImageProcessingHistory`**: `userId` (indexed), `imageId`, `operationType`, `parameters`, `processedUrl`, `processedSizeBytes`, `status`, `createdAt`.
- **`Subscriptions`**: `userId` (unique), `plan`, `status`, `startDate`, `endDate`.
- **`Payments`**: `userId` (indexed), `razorpayOrderId` (unique), `razorpayPaymentId`, `razorpaySignature`, `amount`, `currency`, `planPurchased`, `status`, `createdAt`.

---

## 9. API Development Roadmap (Contracts)

- **Auth & User:** `POST /api/auth/google`, `POST /api/auth/logout`, `GET /api/user/profile`, `PUT /api/user/profile`
- **Images:** `POST /api/images/upload`, `GET /api/images/history`, `DELETE /api/images/:id`
- **Processing:** `POST /api/process/remove-bg`, `POST /api/process/resize`, `POST /api/process/compress`, `POST /api/process/filter`, `POST /api/process/convert`, `POST /api/process/universal-convert`
- **Advanced AI (Stage 3, BE-6):** `POST /api/process/object-remove`, `POST /api/process/enhance`, `POST /api/process/generate-bg`
- **Billing:** `GET /api/subscription/status`, `POST /api/payments/create-order`, `POST /api/payments/verify`, `GET /api/payments/history`

---

## 10. Third-Party Integrations & Pending Research

- **Verified:** Google OAuth 2.0, MongoDB Atlas, Cloudinary (storage, resize, compress, filters, standard formats), ClearBackdrop API (background removal only), Razorpay (Test Mode).
- **Pending Technical Research:**
  1. **Cloudinary HEIC/HEIF:** Verify exact input/output transformation support for HEIC/HEIF in Cloudinary's current tier.
  2. **ClearBackdrop API:** Verify exact multipart/URL request & response format before BE-4.
  3. **Advanced AI (BE-6):** ClearBackdrop does *not* provide object removal, 2x/4x upscaling, or text-to-background generation. Separate AI providers (e.g., Clipdrop, Stability AI, Replicate, or Cloudinary AI add-ons) must be researched and approved before BE-6.

---

## 11. Security Requirements

- All secrets (`JWT_SECRET`, `CLOUDINARY_API_SECRET`, `CLEARBACKDROP_API_KEY`, `RAZORPAY_KEY_SECRET`, `GOOGLE_CLIENT_SECRET`) reside strictly on the backend.
- JWT middleware + strict `userId` ownership checks on all image, history, and payment routes.
- `multer` MIME-type allowlist and file size enforcement (5 MB Free, 20 MB Premium, 100 MB Universal Converter).
- Server-side Razorpay HMAC-SHA256 signature verification.
- `express-rate-limit` and strict `CLIENT_URL` CORS.

---

## 12. Testing Strategy

- **Stage 2 (Frontend):** Component rendering, mock state transitions, form/file-size validation, responsive checks (1440px, 768px, 375px).
- **Stage 3 (Backend & E2E):** Auth/JWT 401s, cross-user 403s, Cloudinary/ClearBackdrop integration, 100 MB Universal Converter limits, Razorpay Test Mode checkout & signature verification.

---

## 13. Deployment Strategy

- **Frontend (Vercel):** Deploy `frontend/` with `VITE_API_BASE_URL` and `vercel.json` SPA rewrite.
- **Backend (Render):** Deploy `backend/` with all environment variables and `CLIENT_URL` set to Vercel URL.
- **Database (MongoDB Atlas):** Production cluster with network access and least-privilege user.

---

## 14. Development Priorities

- **P0 (MVP Core):** Auth, Upload/Cloudinary, Core 5 Tools, Dashboard, Razorpay Free/Pro/Premium.
- **P1 (Important):** Universal Image Format Converter (≤100 MB/file), Profile/Settings.
- **P2 (Advanced):** AI Object Remover, AI Image Enhancer/Upscaler, AI Background Generator, Social Media Design Studio.

---

## 15. Phase-Wise Acceptance Criteria

- **Stage 2 Complete:** All 13+ pages match Stitch designs / `repix_design_system.md`, work seamlessly with mock data, and pass responsive & UX state reviews.
- **Stage 3 Complete:** All REST endpoints live, unauthorized/cross-user access blocked (`401`/`403`), Razorpay Test Mode upgrades plans server-side, and Vercel + Render deployments are live.
