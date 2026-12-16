# Scanny — Mobile Document Scanner & AI Text Studio

![Scanny — AI Document Scanner, Formatter & Digital Signature Studio](screenshots/hero_banner.png)

A clean, mobile-first document scanner, OCR text converter, document formatter, and digital signature studio built with **React 19, TypeScript, Vite, and Tailwind CSS**. Scanny turns paper receipts, invoices, contracts, and notes into clean, searchable, and professionally formatted digital files right in your browser—with offline client-side OCR, optional **Google Gemini Vision AI**, handwritten digital signatures, and one-tap **PDF / Word / Markdown / TXT / JSON** exports.

---

## Description

*Scanny* transforms everyday mobile document scanning into a calm, distraction-free productivity experience. Designed around a crisp pure-white (`#FFFFFF`), soft neutral gray (`#F6F6F6`), and deep teal (`#033236`) palette with high-legibility **Inter** and **Space Grotesk** typography, the app guides users smoothly from a native-style launch splash screen and onboarding flow into a focused mobile workspace. Capture documents with your device camera or photo library, extract editable text using offline **Tesseract.js** OCR or **Gemini Vision AI**, style pages in a Word / Google Docs–style document editor, apply a handwritten digital signature, and export print-ready files directly to your device.

## Problem Being Addressed

- **Cluttered & Distracting Scanner Apps:** Many mobile scanner apps are bloated with ads, paywalls, and noisy interfaces that slow down quick document capture.
- **Static, Uneditable Document Photos:** Simply snapping a photo of a receipt, invoice, or contract leaves text trapped inside an image—making it impossible to search, copy, edit, or reformat.
- **Fragmented Signing & Exporting Workflows:** Users often bounce between separate apps to scan a page, extract text, format a clean document, draw a signature, and export a PDF or Word file.

## Objectives

1. Deliver a calm, mobile-optimized scanning workflow with live device camera capture, drag-and-drop image upload, rotation, and instant document previews.
2. Convert scanned images into accurate, editable text using an **offline-first OCR engine** (`tesseract.js`) with optional **Google Gemini Vision API** enhancement.
3. Provide an all-in-one **Document Formatter & Digital Signature Studio** that lets users style extracted text (or compose blank documents), draw a touch/mouse signature, persist everything in searchable History, and export to **PDF, Word (`.doc`), Plain Text (`.txt`), Markdown (`.md`), and JSON (`.json`)**.

## Target Users

- Students, freelancers, and everyday professionals digitizing receipts, invoices, contracts, IDs, and handwritten or printed notes.
- Mobile-first users looking for a fast, distraction-free web app deployed over **HTTPS** that works seamlessly on both phones and desktop browsers.

## Main Features

- **Launch Splash, Welcome Screen, 3-Step Onboarding & Account Auth (`SplashScreen`, `IntroModal`, `AuthView`):** Animated `#033236` launch screen featuring the custom **scanny** folded-paper emblem, a full-screen Welcome landing page (`GET STARTED` / `I ALREADY HAVE AN ACCOUNT`), a 3-slide interactive introduction with progress bar and `Skip` shortcut, local **Sign In / Sign Up** account management, and instant **Guest Mode**.

| Launch Splash Screen | Welcome Landing | 3-Step Intro | Sign In & Sign Up |
| :---: | :---: | :---: | :---: |
| ![Splash Screen](screenshots/highlights/splash.png) | ![Welcome Screen](screenshots/highlights/welcome.png) | ![Onboarding Intro](screenshots/highlights/onboarding.png) | ![Account Auth](screenshots/highlights/auth.png) |

- **Minimalist Home Dashboard, Live Camera & Quick Create Hub (`DashboardView`, `CameraScannerModal`, `DocumentUploader`, `MobileNavBar`):** Clean `scanny` header with account avatar, real-time document search + category filter button, `#033236` **Quick Capture** hero card, drag-and-drop upload zone, live device camera viewfinder (`getUserMedia` with document framing guides, camera flip, torch toggle, and native mobile fallback), interactive category pills, and a floating dark-teal bottom pill navigation bar paired with a detached **`+` Quick Create** menu (*New Blank Document*, *Scan with Camera*, *Upload Image*).

| Home Dashboard | Quick Create (`+`) Menu |
| :---: | :---: |
| ![Home Dashboard](screenshots/highlights/home_dashboard.png) | ![Quick Create Menu](screenshots/highlights/quick_create.png) |

- **AI OCR Scanning, Word/Docs Formatter & Digital Signature Studio (`ScanningOverlay`, `ScanResultView`, `DocumentEditorModal`, `SignaturePad`):** Animated scanning progress overlay, dual OCR text extraction (offline Tesseract.js + optional Gemini Vision), automatic key-field detection (totals, dates, reference numbers), editable text results, a dedicated **Word / Google Docs–style Document Editor** (font family, font size, bold/italic/underline, alignment, paper themes, live A4 preview), and an interactive high-DPI **Digital Signature Pad** (`Clear` & `Apply`, ink colors, stroke weights) that embeds your signature at the bottom of the document.

| Word / Docs Formatter & Live Preview |
| :---: |
| ![Document Editor](screenshots/highlights/document_editor.png) |

- **Searchable History Archive, Multi-Format Export & Grouped Settings (`HistoryView`, `ExportDialog`, `SettingsView`):** Full-text OCR search across saved scans and formatted documents, category filter pills, one-tap **Save as PDF** (real client-side vector PDF via `jsPDF` with embedded digital signatures and page numbers), multi-format **Export Dialog** (`.pdf`, `.doc`, `.txt`, `.md`, `.json`), and a clean native-style Settings screen organized into **Account**, **Preferences**, **Data Management** (JSON backup export/import & restore), and a dedicated **Log Out** action.

| Searchable History & PDF Export | Grouped Settings & Data Management |
| :---: | :---: |
| ![History Archive](screenshots/highlights/history.png) | ![Settings Screen](screenshots/highlights/settings.png) |

## Technologies Used

Built with **React 19, TypeScript, and Vite**:

- **Core Framework & Styling:** `react`, `react-dom`, `typescript`, `vite`, `tailwindcss`, `autoprefixer`, `postcss`, `lucide-react`, `clsx`, `tailwind-merge`.
- **AI & Client-Side OCR:** `tesseract.js` (in-browser Web Worker OCR engine) and optional **Google Gemini 1.5 Flash Vision API** integration.
- **Document & File Generation:** `jspdf` (client-side vector PDF generation with multi-page wrapping and embedded PNG signatures), HTML-to-Word `.doc` export, and Blob-based `.txt` / `.md` / `.json` downloads.
- **Device Hardware & Canvas:** WebRTC `navigator.mediaDevices.getUserMedia` (live camera stream + torch/facingMode controls) and high-DPI HTML5 `<canvas>` (touch & mouse handwritten signature pad).
- **Persistence & Deployment:** Client-side `localStorage` & `sessionStorage` services with JSON backup export/import, deployed live over HTTPS on **Vercel** with automatic GitHub CI/CD.

## Architecture & Engineering Highlights

- **Dual-Mode AI & Offline OCR Pipeline (`src/services/aiScannerService.ts`):** Uses Google Gemini Vision when an API key is configured (via Settings or `VITE_GEMINI_API_KEY`) and seamlessly falls back to in-browser `tesseract.js` OCR with regex-based entity extraction for totals, dates, and reference numbers.
- **Client-Side Vector PDF & Multi-Format Export (`src/utils/exportUtils.ts`):** Generates print-ready A4 PDFs with automatic line wrapping, multi-page footers, and embedded handwritten signature images alongside `.doc`, `.txt`, `.md`, and `.json` exporters.
- **High-DPI Touch & Mouse Signature Engine (`src/components/document/SignaturePad.tsx`):** Scales the `<canvas>` backing store by `window.devicePixelRatio` for crisp signatures on retina mobile displays while preventing background scroll during touch drawing.
- **Session-Aware Local Auth & Persistence (`src/services/authService.ts`, `src/services/storageService.ts`):** Persists registered local accounts and saved documents in `localStorage`, while isolating Guest sessions to `sessionStorage` so fresh tabs cleanly present the launch splash and Welcome screen.
- **Mobile-First Responsive Shell (`App.tsx`, `MobileNavBar.tsx`, `AppHeader.tsx`):** Renders edge-to-edge on mobile devices with safe-area padding while framing desktop previews in a centered `max-w-md` mobile column.

## Instructions for Running the App

Requires **Node.js 18+** and **npm**.

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Locally (with Live Hot Reload)
```bash
npm run dev
```
Open `http://localhost:5173/` in your browser or VS Code **Simple Browser** (`Ctrl+Shift+P` → *Simple Browser: Show*).

To preview on a mobile phone over the same Wi-Fi network:
```bash
npm run dev -- --host
```

### 3. Build for Production
```bash
npm run build
```

### 4. Optional: Enable Google Gemini Vision AI
Scanny works completely offline out of the box using `tesseract.js`. To enable cloud AI vision transcription:
- Open **Settings → Account → AI Vision Engine** inside the app and paste your Gemini API key, **or**
- Add `VITE_GEMINI_API_KEY=your_api_key` to a `.env` file (or your Vercel Environment Variables).

### 5. Deploy Live on Vercel
1. Connect your GitHub repository to [vercel.com](https://vercel.com).
2. Vercel auto-detects **Vite** (`npm run build` → `dist`).
3. Click **Deploy** to get a live HTTPS URL (required for live camera access on mobile browsers). Every push to `main` automatically redeploys the app.

## Project Structure

```text
index.html                  App HTML shell, Inter & Space Grotesk fonts, favicon & PWA meta
package.json                Dependencies and Vite / TypeScript scripts
tailwind.config.js          Custom #033236 brand & neutral surface design tokens
vite.config.ts              Vite + React plugin configuration
public/
  scanny-logo.jpg           Scanny folded-paper 'S' squircle logo & favicon
screenshots/
  hero_banner.png           README 3-phone iPhone 15 hero showcase
  highlights/               Individual iPhone 15 framed feature screenshots
src/
  App.tsx                   Root shell, splash/welcome/auth flow, tab routing & blank doc modal
  main.tsx                  React 19 entry point
  index.css                 Tailwind layers, safe-area helpers & scanner/splash animations
  components/
    auth/                   AuthView.tsx (Sign In, Sign Up, Guest Mode)
    dashboard/              DashboardView.tsx (Search, Quick Capture, Stats, Recent Scans)
    document/               DocumentEditorModal.tsx, SignaturePad.tsx, ExportDialog.tsx
    history/                HistoryView.tsx (OCR search, filters, reader modal, exports)
    layout/                 AppHeader.tsx, MobileNavBar.tsx (Pill nav + '+' Quick Create menu)
    onboarding/             SplashScreen.tsx, IntroModal.tsx (Welcome + 3-step intro slides)
    scanner/                CameraScannerModal.tsx, DocumentUploader.tsx,
                            DocumentPreviewArea.tsx, ScanningOverlay.tsx, ScanResultView.tsx
    settings/               SettingsView.tsx (Account, Preferences, Data Management, Log Out)
  services/
    aiScannerService.ts     Tesseract.js offline OCR & Google Gemini Vision API scanner
    authService.ts          Local authentication, guest session & onboarding persistence
    storageService.ts       Saved document CRUD & API key storage
  types/
    index.ts                Core TypeScript interfaces for scans, docs, formatting & auth
  utils/
    exportUtils.ts          jsPDF generator & Word / TXT / Markdown / JSON exporters
    fileUtils.ts            File size formatting & image dimension detection
```

## Known Limitations & Future Improvements

- **Local-Only Persistence:** Saved documents and accounts are currently stored in browser `localStorage` (~5–10 MB per device) rather than synced to a remote cloud database.
- **Browser Camera Requirement:** Live `getUserMedia` camera capture requires `localhost` or a live **HTTPS** deployment (such as Vercel); non-HTTPS LAN IPs fall back gracefully to the native mobile file/camera picker.
- **Planned Enhancements:** Cloud database & cross-device sync via Supabase, multi-page batch PDF scanning, automatic perspective deskew/edge-cropping, and installable PWA service worker caching.
