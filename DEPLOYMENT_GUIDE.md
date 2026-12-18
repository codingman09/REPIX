# REPIX — Production Deployment Guide

**Important:** Do not switch Razorpay to Live Mode or deploy without explicit approval.

---

## 1. Frontend Deployment (Vercel)
- **Root Directory:** `client`
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- **Environment Variables:**
  - `VITE_API_BASE_URL=https://<your-render-backend>.onrender.com/api/v1`

---

## 2. Backend Deployment (Render)
- **Root Directory:** `backend`
- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Health Check Path:** `/api/v1/health`
- **Environment Variables:**
  - `PORT=5000`
  - `NODE_ENV=production`
  - `MONGODB_URI`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`
  - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`
  - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
  - `CLEARBACKDROP_API_KEY`
  - `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` (Test Mode initially)
  - `CLIENT_URL=https://<your-vercel-frontend>.vercel.app`
