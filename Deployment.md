# Deployment Guide

## ⚡ Deploying to Vercel

Vercel is the recommended platform for hosting this application due to its ease of use and seamless integration with Node.js projects.

### ⚠️ Important Note on Data Persistence
This application uses local JSON files (`data/`) to store client information. Vercel is a **serverless platform**, which means the file system is **ephemeral** (temporary). 
- **What this means:** Data saved to `data/clients.json` will be **LOST** when the serverless function restarts (which happens frequently).
- **Solution:** For production usage where data persistence is required, you must modify the `dbClient.js` to use an external database like **MongoDB**, **PostgreSQL**, or **Appwrite**.

### Deployment Steps

1. **Install Vercel CLI (Optional)**
   If you want to deploy from command line:
   ```bash
   npm i -g vercel
   ```

2. **Project Setup**
   Ensure your project has the following files (already included):
   - `vercel.json`: Configuration file
   - `api/index.js`: Entry point for Vercel

3. **Deploying**

   **Option A: Via GitHub (Recommended)**
   1. Push your code to a GitHub repository.
   2. Log in to [Vercel Dashboard](https://vercel.com/dashboard).
   3. Click **"Add New..."** -> **"Project"**.
   4. Import your repository.
   5. In **Environment Variables**, add:
      - `GEMINI_API_KEY`: Your key
      - `SERPAPI_KEY`: Your key
      - `SMTP_USER`: Your email
      - `SMTP_PASS`: Your app password
      - *Add all other sensitive settings here*
   6. Click **Deploy**.

   **Option B: Via CLI**
   Run the deploy command in your project root:
   ```bash
   vercel
   ```
   Follow the prompts to link and deploy your project.

### Configuration on Vercel
Since `settings.json` is gitignored, you should use **Environment Variables** for secrets. 

You may need to update `src/config.js` to prioritize environment variables over `settings.json` if you haven't already, or ensure `settings.json` is generated during build (not recommended for secrets).

**Recommended env variables:**
- `GEMINI_API_KEY`
- `SERPAPI_KEY`
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`

---

## ☁️ Other Deployment Options

### VPS (DigitalOcean, Linode) - **Best for Data Persistence**
Since this app uses a local database (`data/clients.json`), the best hosting option is a VPS where the filesystem is persistent.

1. **Provision a Server** (Ubuntu 20.04+).
2. **Install Node.js**.
3. **Clone Repo** and **Install Dependencies**.
4. **Use PM2** to keep the app running:
   ```bash
   npm install -g pm2
   pm2 start src/server.js --name "client-flow"
   pm2 save
   ```
