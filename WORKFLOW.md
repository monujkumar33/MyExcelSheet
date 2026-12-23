# MyExcelSheet — Complete Workflow Guide
**Developed by Monuj Kumar**

## 1. End-to-End App Workflow
1. **User Sign-In / Registration**
   - Users open `index.html` and see the **MyExcelSheet** Sign In / Create Account screen.
   - Accounts use User ID + Password hashed with SHA-256 and store workbooks separately per User ID in `localStorage`.
   - Click **Continue as Guest** to jump straight into the sheet without creating an account.
2. **Spreadsheet Work**
   - Edit cells, apply formulas (40+ Excel functions), conditional formatting, sorting, filtering, data validation, and drag-to-fill.
   - Use **Insert → Pivot Table** for live summaries and **Insert → Insert Chart** for live charts.
   - Switch between sheets (`Outstanding`, `Broker Summary`, or any imported workbook).
3. **Save & Save As**
   - **Save (`Ctrl+S`)**: Saves immediately to the signed-in user's local storage and broadcasts changes to other open tabs via `BroadcastChannel`.
   - **Save As (`Ctrl+Shift+S`)**: Downloads the workbook as `.xlsx`, `.csv`, `.json`, or a formatted `.html` snapshot.
4. **Google Drive & OneDrive Cloud Save**
   - Click **Cloud** in the top bar.
   - Save your `.xlsx` directly for **Google Drive** or **Microsoft OneDrive** and open the cloud portal in one click.
   - Optional: Paste your own **Google OAuth Client ID** or **Microsoft Entra (Azure AD) Client ID** to store them for future direct API upload integration when hosted on your HTTPS origin.
5. **Online Data Synchronizing**
   - Cross-tab sync runs automatically in the same browser.
   - For multi-device cloud sync, enter an HTTPS JSON REST endpoint (e.g., Supabase, Firebase Realtime DB, or your own API) plus an optional Bearer token, then click **Push Now** / **Pull Latest** or enable **Auto-sync on every save**.
6. **GitHub Pages Auto-Deploy Workflow**
   - Upload this entire unzipped folder (including `.github/workflows/deploy.yml`) to a GitHub repository.
   - Enable **Settings → Pages → Source: GitHub Actions**.
   - Every push to `main` automatically deploys **MyExcelSheet** over HTTPS.

## 2. Mobile Installation (Android & iPhone)
- **Android (Chrome):** Open the hosted HTTPS URL → Menu (`⋮`) → **Add to Home screen / Install app**.
- **iPhone (Safari):** Open the hosted HTTPS URL → **Share** → **Add to Home Screen**.

## 3. Production Security Note
For public multi-user deployments, replace local browser authentication (`localStorage`) with a backend auth provider (such as Supabase Auth or Firebase Auth) and store user workbooks in a protected database behind HTTPS.
