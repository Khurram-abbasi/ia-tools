[Deployment_Guide.md](https://github.com/user-attachments/files/27048223/Deployment_Guide.md)
# IIA Audit Sampling Tool — Deployment Guide
## Internal Audit Department · v2.0

---

## WHAT'S IN THIS PACKAGE

```
ia-tools-addin/
├── IIA_Audit_Sampling_Tool.html   ← Standalone browser app (Option 1)
├── manifest.xml                    ← Excel Add-in manifest (Option 2)
├── src/
│   └── taskpane.html               ← Excel Add-in taskpane UI
└── DEPLOYMENT_GUIDE.md            ← This file
```

---

## OPTION 1 — STANDALONE BROWSER APP
### Simplest. No install. Works today.

**How to use:**
1. Double-click `IIA_Audit_Sampling_Tool.html`
2. It opens in your default browser (Chrome, Edge, Firefox)
3. Click "Upload File" to load your Excel or CSV data
4. Select sampling methods, configure parameters, run, export

**Distribution:**
- Copy `IIA_Audit_Sampling_Tool.html` to a shared network drive
- All auditors double-click to open — nothing to install
- Works completely offline (except Google Fonts, which gracefully degrade)

**Protect it:**
- The HTML file is a single self-contained file
- IT can set the file as read-only on the network share
- For full code protection, IT can minify and obfuscate the JS using tools like Terser

---

## OPTION 2 — EXCEL ADD-IN WITH "IA TOOLS" RIBBON
### Professional. Reads your active sheet. Writes results back to Excel.

This option creates a permanent **"IA Tools"** tab in the Excel ribbon with:
- **Audit Sampling** group → full Sampling Tool button
- **Quick Sample** group → instant Random Sample / Top 25 buttons
- **Help** group → User Guide button

### STEP 1: Host the Files on a Web Server

The add-in taskpane is a web page that must be hosted on HTTPS.

**Option A: SharePoint / OneDrive (Recommended for corporate)**
1. Upload the entire `ia-tools-addin/src/` folder to SharePoint
2. Get the direct URL to `taskpane.html`
   - Example: `https://yourcompany.sharepoint.com/sites/IA/iatools/src/taskpane.html`

**Option B: IIS / Internal Web Server**
1. Copy `src/` folder to your web server's root directory
2. Enable HTTPS (required by Office JS)
3. Your URL will be: `https://your-intranet-server/ia-tools/src/taskpane.html`

**Option C: For Testing Only — localhost with HTTPS**
1. Install Node.js from https://nodejs.org
2. Run these commands:
   ```
   npm install -g http-server
   cd ia-tools-addin
   http-server --ssl --port 3000
   ```
3. Taskpane URL will be: `https://localhost:3000/src/taskpane.html`

### STEP 2: Update the Manifest

Open `manifest.xml` and replace ALL instances of:
```
https://YOUR-SERVER
```
with your actual server URL, e.g.:
```
https://yourcompany.sharepoint.com/sites/IA/iatools
```

Also replace the icon URLs with real PNG icons (16×16, 32×32, 80×80 pixels).
You can use any blue/gold square icon representing "IA" or use Office-style icons.

### STEP 3: Sideload / Deploy the Add-in

**Method A: Network Share (Recommended for Internal Distribution)**

This is the easiest corporate deployment — no App Store, no IT request needed.

1. Create a shared network folder, e.g.: `\\server\IATools\`
2. Copy `manifest.xml` into that folder
3. In Excel:
   - File → Options → Trust Center → Trust Center Settings
   - Trusted Add-in Catalogs → Add the network path → Check "Show in Menu"
   - Click OK, restart Excel
4. Insert → Get Add-ins → My Organization → "IA Sampling Tool" → Add

All users who have access to `\\server\IATools\` can install it this way.

**Method B: Centralized Deployment via Microsoft 365 Admin Center**

For IT-managed deployment across the whole organization:

1. Go to Microsoft 365 Admin Center → Settings → Integrated Apps
2. Upload Manifest → select `manifest.xml`
3. Choose which users/groups get the add-in (e.g., "Internal Audit" security group)
4. Users see it automatically in Excel within 24 hours — no action needed

**Method C: Individual Sideload (for testing)**

1. In Excel: Insert → Get Add-ins → My Add-ins → Upload My Add-in
2. Browse to `manifest.xml` → Upload
3. The "IA Tools" tab appears immediately

### STEP 4: Verify It Works

After installation:
1. Open any Excel workbook with transaction data (headers in Row 1)
2. Look for the **"IA Tools"** tab in the ribbon
3. Click **"Sampling Tool"** — the taskpane opens on the right
4. Click **"Load from Active Excel Sheet"**
5. Select methods, configure parameters, run sampling
6. Click **"Write to Sheet"** — a new sheet "IA_Sample" is created with your results

---

## PROTECTING THE CODE

### Browser App (Option 1)
```bash
# Install Node.js, then:
npm install -g terser
terser IIA_Audit_Sampling_Tool.html --compress --mangle -o IIA_Audit_Sampling_Tool.min.html
```
This makes the code unreadable while keeping full functionality.

### Add-in (Option 2)
The taskpane HTML is hosted on your server — users never see or download the source.
Standard web server access controls (SharePoint permissions, IIS auth) protect it.

---

## ICONS (Required for Manifest)

Create three PNG icons for the ribbon:
- `assets/icon-16.png`  — 16×16 px
- `assets/icon-32.png`  — 32×32 px
- `assets/icon-80.png`  — 80×80 px

Suggested design: Dark navy square with gold "IA" text, matching the tool's branding.
Free tools: Canva, Figma, or Windows Paint.

---

## SYSTEM REQUIREMENTS

| Component        | Requirement                              |
|------------------|------------------------------------------|
| Browser App      | Any modern browser (Chrome/Edge/Firefox) |
| Excel Add-in     | Excel 2016+ or Microsoft 365            |
| Office JS API    | ExcelApi 1.1+                           |
| Hosting          | HTTPS required for add-in               |
| Network Access   | Required for SheetJS CDN (export)        |

---

## TROUBLESHOOTING

| Issue                          | Solution                                                |
|--------------------------------|---------------------------------------------------------|
| Add-in tab not visible         | Restart Excel after sideloading                        |
| "Cannot load add-in" error     | Check that the manifest URL uses HTTPS                 |
| Taskpane shows blank page      | Verify the server URL in manifest.xml is correct       |
| Export not working             | Ensure internet access for cdnjs.cloudflare.com        |
| Data not loading from sheet    | Ensure headers are in Row 1, no blank rows above data  |
| Excel 2013 not supported       | Add-in requires Excel 2016+ or Microsoft 365           |

---

## SUPPORT & VERSIONING

- Version: 2.0.0
- Standard: IIA IPPF Standard 2320 – Analysis and Evaluation
- Tool: IIA Audit Sampling Tool — Internal Audit Department
- For technical issues: Contact your IT department with this guide

---

*This tool is for internal audit use only. Results should be reviewed by the engagement supervisor before inclusion in working papers.*
