# Imagera AI - Backend Setup

This project requires a Node.js backend to proxy requests to Cloudflare AI and ImgBB.

## Prerequisites

- Node.js (v18 or higher recommended)
- npm (comes with Node.js)

## Setup Instructions

1. **Install Dependencies**
   Run the following command in the project root directory:
   ```powershell
   npm install
   ```

2. **Configure Environment Variables**
   Ensure you have a `.env` file in the root directory with the following keys (already present in your project):
   - `CLOUDFLARE_ACCOUNT_ID`
   - `CLOUDFLARE_API_TOKEN`
   - `IMGBB_API_KEY`

3. **Start the Server**
   To start the backend proxy server:
   ```powershell
   npm start
   ```
   Or for development (auto-reloads on changes):
   ```powershell
   npm run dev
   ```

4. **Verify Connection**
   Open `generator.html` in your browser. You should see "Backend connected successfully" in the console, and you'll be able to generate images.

## Troubleshooting

### PowerShell Execution Policy Error (Windows)
If you see an error like:
```
npm : File C:\Program Files\nodejs\npm.ps1 cannot be loaded because running scripts is disabled
```

**Quick Solution:** Use `node` directly instead of `npm`:
```powershell
node server.js
```

**Alternative:** Run this command in PowerShell as Administrator to enable npm scripts:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Connection Refused Error
- If you see `ERR_CONNECTION_REFUSED`, the server is likely not running.
- Make sure you have a terminal open running `node server.js` or `npm start`.
- Ensure port `3000` is not being used by another application.
