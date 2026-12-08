<h1 align="center">✂️ ChunkIt: Frontend</h1>

<p align="center">
  <strong>Split any long video into perfect 1-minute chunks and download them as a single ZIP.</strong><br/>
  Drag, drop, done. Great for Reels, Shorts, WhatsApp Status and Stories.
</p>

<p align="center">
  <a href="https://chunkit-front.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-chunkit--front.vercel.app-black?style=for-the-badge&logo=vercel" alt="Live demo" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-38BDF8?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer%20Motion-0055FF?logo=framer&logoColor=white" alt="Framer Motion" />
</p>

---

This is the **web app** for ChunkIt. The video processing happens on the API: **[chunkit-backend](https://github.com/harry0x/chunkit-backend)**.

## ✨ Features

### 🎬 For everyone
- **Drag-and-drop upload** for videos up to **1 GB** (`.mp4`, `.mov`, `.mkv`, `.avi`, `.webm`)
- **Live progress** for both the upload and the FFmpeg processing
- **One-click ZIP download** with all the 1-minute chunks
- **Google reCAPTCHA** check to keep bots away
- **Light and dark theme**, smooth Framer Motion animations, fully responsive

### 👤 Accounts & plans
- Register, login, **forgot password with email OTP** and reset password
- **Profile page** to update name and password
- **Pricing page** with monthly, half-yearly and yearly plans, paid through **Razorpay**

### 🛡️ Admin panel (`/admin`)
- **Users:** list, edit, activate/deactivate and delete users
- **Plans:** change plan prices and features
- Protected with role-based routes (`PrivateRoute`, `AdminRoute`)

## 🔄 How it works

```
 Pick a video ─▶ Upload (progress bar) ─▶ Backend splits it with FFmpeg ─▶ Poll status ─▶ Download ZIP
```

1. `DropZone` sends the file to `POST /api/upload` and gets a `jobId`.
2. `ProcessingView` polls `GET /api/status/:jobId` until the job is `done`.
3. `DownloadReady` streams the ZIP from `GET /api/download/:jobId`.

## 🛠 Tech Stack

| Part | Used |
|---|---|
| Framework | React 19 + Vite 8 + TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui components, Base UI |
| Animations | Framer Motion |
| Routing | React Router |
| API | Axios with a JWT auth context |
| Payments | Razorpay Checkout |
| Bot protection | Google reCAPTCHA |
| Icons & toasts | Lucide React, Sonner |
| Linting | Oxlint |
| Hosting | Vercel |

## 📁 Project Structure

```
src/
├── pages/
│   ├── Landing.tsx          # Upload page (main tool)
│   ├── Pricing.tsx          # Plans + Razorpay checkout
│   ├── Profile.tsx          # Account settings
│   ├── auth/                # Login, Register, Forgot / Reset password
│   └── admin/               # Admin layout, Users list, Manage plans
├── components/
│   ├── DropZone.tsx         # Drag-and-drop upload
│   ├── UploadProgress.tsx   # Upload progress bar
│   ├── ProcessingView.tsx   # FFmpeg progress
│   ├── DownloadReady.tsx    # ZIP download
│   ├── CaptchaGate.tsx      # reCAPTCHA check
│   └── ui/                  # shadcn/ui components
├── context/AuthContext.tsx  # Login state and JWT
├── theme/ThemeContext.tsx   # Light / dark theme
├── lib/api.ts               # Axios instance and API calls
└── AppRoutes.tsx            # Public, private and admin routes
```

## 🚀 Run Locally

**Requirements:** Node.js 18+ and the [backend](https://github.com/harry0x/chunkit-backend) running.

```bash
git clone https://github.com/harry0x/chunkit-front.git
cd chunkit-front
npm install
cp .env.example .env
npm run dev
```

Open http://localhost:5173

### Environment variables

| Variable | What it is |
|---|---|
| `VITE_API_URL` | Backend API URL, e.g. `http://localhost:5000/api` |
| `VITE_RAZORPAY_KEY_ID` | Razorpay public key (for the pricing page) |
| `VITE_RECAPTCHA_SITE_KEY` | Google reCAPTCHA site key |

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint with Oxlint |

## 👤 Author

**Hari Krishan** ([@harry0x](https://github.com/harry0x)), Full-Stack Developer

## 📄 License

MIT
