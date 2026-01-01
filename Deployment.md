# Deployment Guide

## ⚡ Deploying to Vercel

Vercel is the recommended platform for hosting this application due to its ease of use and seamless integration with Node.js projects.

### ⚠️ Important Note on Data Persistence
This application uses local JSON files (`data/`) to store client information. Vercel is a **serverless platform**, which means the file system is **ephemeral** (temporary). 
- **What this means:** Data saved to `data/clients.json` will be **LOST** when the serverless function restarts (which happens frequently).
- **Solution:** For production usage where data persistence is required, you must modify the `dbClient.js` to use an external database like **MongoDB**, **PostgreSQL**, or **Appwrite**.

### Deployment Steps

1. **Install Vercel CLI (Optional)**
   ```bash
   npm i -g vercel
   ```

2. **Project Setup**
   Ensure your project has the following files (already included):
   - `vercel.json`: Configuration file
   - `api/index.js`: Entry point for Vercel

3. **Deploying**

   **Option A: Via GitHub (Recommended)**
   1. Push your code to a GitHub repository. **Ensure `settings.json` is committed** with your configuration.
      > **Security Note:** If your repo is public, anyone can see your keys in `settings.json`. For public repos, consider using a private fork or switching back to environment variables in the code.
   2. Log in to [Vercel Dashboard](https://vercel.com/dashboard).
   3. Add New Project and import your repository.
   4. Click **Deploy**.

   **Option B: Via CLI**
   Run the deploy command in your project root:
   ```bash
   vercel
   ```

### ⚠️ Important: Read-Only Settings on Vercel
Because Vercel is serverless, the filesystem is **read-only** (or resets frequently).
- You **CAN** change settings in the Web UI, but they **will reset** to the values in your committed `settings.json` whenever the server restarts (which happens often).
- **Permanently updating settings:** You must update your local `settings.json`, commit, and push the changes.

---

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
