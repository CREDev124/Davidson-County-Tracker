# Nashville Development Tracker

Live map of Nashville Metro Planning Commission development cases, pulled from the official ArcGIS FeatureServer.

## Why GitHub Deploy?

Nashville's ArcGIS server (`maps.nashville.gov`) does not include CORS headers, which means browsers block direct API calls from other websites. This project includes a **Netlify serverless function** that acts as a proxy — it fetches the data server-side where CORS doesn't apply, then passes it to your browser.

**Netlify's drag-and-drop deploy does NOT support serverless functions.** You must deploy via GitHub for the function to work.

## Deploy Instructions (5 minutes)

### Step 1: Create a GitHub account (skip if you have one)
- Go to [github.com](https://github.com) and sign up (free)

### Step 2: Create a new repository
- Click the **+** button (top right) → **New repository**
- Name: `nashville-tracker`
- Set to **Public**
- Check **"Add a README file"**
- Click **Create repository**

### Step 3: Upload the project files
- In your new repo, click **Add file** → **Upload files**
- Drag ALL of these files/folders into the upload area:
  ```
  netlify.toml
  public/
    index.html
  netlify/
    functions/
      nashville-data.mjs
  ```
  **Important:** You need to preserve the folder structure. GitHub's upload UI handles this if you drag the folders.
  
  Alternatively, click into each folder path and upload files one at a time:
  1. Upload `netlify.toml` to the root
  2. Create folder `public/` and upload `index.html` inside it
  3. Create folder `netlify/functions/` and upload `nashville-data.mjs` inside it

### Step 4: Connect to Netlify
- Go to [app.netlify.com](https://app.netlify.com) and sign up/log in (use "Sign up with GitHub")
- Click **Add new site** → **Import an existing project**
- Choose **GitHub**
- Authorize Netlify to access your GitHub
- Select your `nashville-tracker` repository
- Leave all build settings as defaults (Netlify will auto-detect `netlify.toml`)
- Click **Deploy site**

### Step 5: Done!
- Netlify will build and deploy in about 30 seconds
- You'll get a URL like `https://random-name-123.netlify.app`
- The tracker should load with live data from Nashville's ArcGIS server

## Project Structure

```
netlify.toml              ← Tells Netlify where files and functions are
public/
  index.html              ← The tracker app (HTML + CSS + JS, single file)
netlify/
  functions/
    nashville-data.mjs    ← Serverless proxy that fetches ArcGIS data
```

## How It Works

1. Browser loads `index.html`
2. JavaScript calls `/api/nashville-data` (same-origin, no CORS issue)
3. Netlify routes this to the serverless function `nashville-data.mjs`
4. The function fetches from `maps.nashville.gov` server-side (no CORS)
5. Data is returned to the browser as JSON
6. Cases are displayed on the map and in the sidebar
