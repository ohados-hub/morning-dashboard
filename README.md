# Morning Dashboard — Setup Guide

## What You Need

- A Google account
- Google Chrome
- A Google Cloud project (free)

---

## Step 1 — Create a Google Cloud Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Click the project dropdown (top left) → **New Project**
3. Name it anything (e.g. `morning-dashboard`) → **Create**

---

## Step 2 — Enable the APIs

1. In the left sidebar go to **APIs & Services → Library**
2. Search for **Google Calendar API** → click it → **Enable**
3. Search for **Gmail API** → click it → **Enable**

---

## Step 3 — Configure the OAuth Consent Screen

1. Go to **APIs & Services → OAuth consent screen**
2. Choose **External** → **Create**
3. Fill in:
   - App name: `Morning Dashboard`
   - User support email: your email
   - Developer contact: your email
4. Click **Save and Continue** through the remaining steps (no need to add scopes manually here)
5. On the **Test users** step, add your own Google email address
6. Click **Save and Continue** → **Back to Dashboard**

---

## Step 4 — Create OAuth Credentials

1. Go to **APIs & Services → Credentials**
2. Click **+ Create Credentials → OAuth client ID**
3. Application type: **Web application**
4. Name: `Morning Dashboard`
5. Under **Authorized JavaScript origins**, click **Add URI** and add:
   ```
   http://localhost
   ```
   Also add (covers various local setups):
   ```
   http://localhost:8080
   http://127.0.0.1
   http://127.0.0.1:8080
   ```
   If you use VS Code Live Server or similar, add its origin too (e.g. `http://127.0.0.1:5500`)
6. Click **Create**
7. Copy the **Client ID** shown in the dialog

---

## Step 5 — Add Your Client ID to the Dashboard

Open `dashboard.html` and find this line near the top of the `<script>` section:

```js
const GOOGLE_CLIENT_ID = "YOUR_CLIENT_ID_HERE";
```

Replace `YOUR_CLIENT_ID_HERE` with your copied Client ID. It looks like:

```
123456789-abcdefghijklmnop.apps.googleusercontent.com
```

---

## Step 6 — Run Locally

The file must be served over HTTP (not opened as `file://`) for Google OAuth to work.

**Easiest option — Python (built-in on most systems):**

```bash
# In the project folder:
python -m http.server 8080
```

Then open: [http://localhost:8080/dashboard.html](http://localhost:8080/dashboard.html)

**VS Code option:**
Install the **Live Server** extension → right-click `dashboard.html` → **Open with Live Server**

---

## Daily Use

- Open the URL in Chrome each morning
- The **Set your priorities** modal appears automatically if you haven't set today's priorities
- Click **Connect Google** once — your token is stored in localStorage and reused until it expires
- The Gmail panel shows unread + important emails from the last 24 hours
- Open Loops persist until you manually clear them

---

## Troubleshooting

| Issue | Fix |
|---|---|
| "Not authorized" on OAuth | Make sure your email is added as a Test User in the consent screen |
| Blank calendar / gmail panels | Check that both APIs are enabled in your Cloud project |
| OAuth popup blocked | Allow popups for localhost in Chrome settings |
| Token expired | Click the auth button again to re-authenticate |
