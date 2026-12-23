# 🚀 Netlify Deployment Guide

This project is configured for **Netlify** deployment with automatic SPA redirects, build hooks, and standalone client-side fallbacks.

---

## ⚡ Method 1: Instant Drag & Drop (Fastest — 15 Seconds)

No Git or terminal required:

1. Open **[https://app.netlify.com/drop](https://app.netlify.com/drop)** in your web browser.
2. Sign in or create a free Netlify account.
3. Open your file explorer to this project folder:
   ```
   c:\Users\BANU PRAKASH\OneDrive\Desktop\Ai amulence\client\dist
   ```
4. **Drag and drop the `dist` folder** directly into the upload area on Netlify.
5. Your live Smart Ambulance site will be online instantly with a free `https://<site-name>.netlify.app` URL!

---

## 🐙 Method 2: Deploy from GitHub (Automatic Continuous Deployment)

If your project is pushed to GitHub or GitLab:

1. Go to **[Netlify Dashboard](https://app.netlify.com)** and click **"Add new site"** -> **"Import an existing project"**.
2. Select your repository: `Ai amulence`.
3. Netlify will **automatically detect the `netlify.toml` file**:
   - **Base directory:** `client`
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
4. *(Optional)* If you have your Express backend deployed on Render or Railway, add an environment variable in Netlify:
   - `VITE_API_URL` = `https://your-backend.onrender.com/api`
   *(If left blank, the app runs with built-in client decision engine & telemetry).*
5. Click **"Deploy site"**. Netlify will build and publish your site automatically.

---

## 💻 Method 3: Deploy via Netlify CLI

Run the following commands from your terminal:

```powershell
# 1. Install or run Netlify CLI
npx netlify login

# 2. Deploy the built production bundle directly
npx netlify deploy --prod --dir="client/dist"
```

---

## 📁 Netlify Configuration Files Created

| File | Purpose |
| :--- | :--- |
| **[`netlify.toml`](file:///c:/Users/BANU%20PRAKASH/OneDrive/Desktop/Ai%20amulence/netlify.toml)** | Root Netlify configuration specifying `base="client"`, `publish="dist"`, and HTTP headers. |
| **[`client/netlify.toml`](file:///c:/Users/BANU%20PRAKASH/OneDrive/Desktop/Ai%20amulence/client/netlify.toml)** | Client subfolder Netlify configuration for direct directory deployment. |
| **[`client/public/_redirects`](file:///c:/Users/BANU%20PRAKASH/OneDrive/Desktop/Ai%20amulence/client/public/_redirects)** | Guarantees SPA routing (`/* /index.html 200`) so refreshing on any route does not produce a 404. |
| **[`client/src/data/mockData.ts`](file:///c:/Users/BANU%20PRAKASH/OneDrive/Desktop/Ai%20amulence/client/src/data/mockData.ts)** | Standalone clinical dataset ensuring all dashboard features work seamlessly on Netlify. |
