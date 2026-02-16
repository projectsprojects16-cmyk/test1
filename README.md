# STPL Complaint Management System (PWA) - Fixed Version

Service Tyre Private Limited - Complete Complaint Management System with Google Drive Integration.

## 🚀 What's Fixed in This Version

### 1. Service Worker Path Fixed
- **Before:** `/service-worker.js` (absolute path - caused issues on GitHub Pages)
- **After:** `service-worker.js` (relative path - works everywhere)

### 2. Service Worker Registration Added to All Pages
- All HTML files now have service worker registration
- Pages: index.html, login.html, dashboard.html, Administration.html, signup-approvals.html, hostel.html, hostel_export.html, inventory.html, inventory_export.html, new-complaint.html, Submitted-complaints.html

### 3. Manifest.json Improved
- Added `id` field for PWA
- Added multiple icon sizes (192x192, 512x512)
- Better PWA compatibility

### 4. Service Worker Cache Strategy Improved
- API calls: Network-first strategy (for real-time data)
- Static files: Cache-first strategy (for offline support)
- Better offline fallback handling

## 📁 File Structure

```
STPL_PWA_Fixed/
├── index.html              # Signup page
├── login.html              # Login page
├── dashboard.html          # Main dashboard
├── Administration.html     # Administration menu
├── signup-approvals.html   # Manager approval page
├── hostel.html             # Hostel registration form
├── hostel_export.html      # Hostel export (PDF/CSV)
├── inventory.html          # Inventory entry form
├── inventory_export.html   # Inventory export (PDF/CSV)
├── new-complaint.html      # Submit new complaint
├── Submitted-complaints.html # View all complaints
├── manifest.json           # PWA manifest (FIXED)
├── service-worker.js       # Service worker (IMPROVED)
├── logo.png                # App logo
└── README.md               # This file
```

## 🌐 How to Deploy on GitHub Pages

### Step 1: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `stpl-pwa`
3. Make it Public
4. Click "Create repository"

### Step 2: Upload Files
1. Click "uploading an existing file"
2. Drag and drop all files from `STPL_PWA_Fixed` folder
3. Click "Commit changes"

### Step 3: Enable GitHub Pages
1. Go to repository Settings
2. Scroll down to "Pages" section (left sidebar)
3. Source: Select "Deploy from a branch"
4. Branch: Select "main" and "/ (root)"
5. Click "Save"
6. Wait 2-5 minutes for deployment
7. Your URL will be: `https://yourusername.github.io/stpl-pwa/`

## 🔧 Google Apps Script Setup (Important!)

### Step 1: Create Google Apps Script
1. Go to https://script.google.com
2. Create new project
3. Copy the code from your backend script
4. Deploy as Web App:
   - Click "Deploy" → "New deployment"
   - Type: Web App
   - Execute as: Me
   - Who has access: Anyone
   - Click "Deploy"
5. Copy the Web App URL

### Step 2: Update API URL in All Files
**Replace this URL in ALL HTML files:**
```javascript
const API_URL = 'https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec';
```

**Files to update:**
- index.html (line ~551)
- login.html (line ~518)
- dashboard.html (if API calls exist)
- Administration.html (if API calls exist)
- signup-approvals.html (line ~710)
- hostel.html (line ~808)
- inventory.html (line ~703)
- new-complaint.html (line ~744)
- Submitted-complaints.html (line ~750)

## 🧪 Testing Checklist

### Local Testing
```bash
# Using Python
python -m http.server 8000
# Open: http://localhost:8000
```

### Browser Console Check
1. Open website in Chrome
2. Press `F12` (Developer Tools)
3. Go to Console tab
4. Check for:
   - ✅ "ServiceWorker registration successful"
   - ✅ "[Service Worker] Installing..."
   - ✅ "[Service Worker] Caching static assets"

### Service Worker Check
1. Go to Application tab (in DevTools)
2. Click "Service Workers" (left sidebar)
3. Check:
   - ✅ Status: "activated and is running"
   - ✅ Source: `service-worker.js`

### Manifest Check
1. Go to Application tab
2. Click "Manifest" (left sidebar)
3. Check:
   - ✅ Name shows correctly
   - ✅ Icons are displayed
   - ✅ Theme colors are correct

### Offline Mode Test
1. Open the website
2. Turn on Airplane Mode (or go offline)
3. Refresh the page
4. ✅ Website should still work (cached version)

### Install as App Test
**Desktop:**
1. Look for "Install STPL CMS" icon in address bar
2. Click and install
3. App should appear on desktop

**Mobile:**
1. Open in Chrome (Android) or Safari (iOS)
2. Chrome: Menu → "Add to Home Screen"
3. Safari: Share → "Add to Home Screen"
4. App icon should appear on home screen

## 🔑 Default Manager Account

**Employee ID:** `4190123`
**Password:** `adminadmin`
**Role:** Manager

## 📱 Features

### User Management
- Signup with Manager approval workflow
- Role-based access control (Manager, Admin, Employee)
- Secure login with password protection
- First-time password setup

### Modules

#### 1. Hostel Accommodation
- Employee hostel registration
- CNIC & Employee Card picture capture via camera
- Pictures automatically uploaded to Google Drive
- Join/Leave date tracking
- PDF export with pictures
- CSV export (data only)

#### 2. Inventory Management
- Item inventory tracking
- Installation video recording
- Videos automatically uploaded to Google Drive
- Reference number based search
- PDF export with video
- CSV export (data only)

#### 3. Complaints System
- Submit new complaints
- Video evidence attachment (uploads to Google Drive)
- Status tracking (Pending, Approved, Rejected, Withdraw)
- Role-based status management
- View all submitted complaints

## 📊 Google Drive Integration

### Automatic Folder Creation
On first use, the system creates these folders in your Google Drive:
```
STPL_CMS_Data/
├── Hostel_CNIC_Pictures/
├── Hostel_Employee_Cards/
├── Inventory_Installation_Videos/
└── Complaint_Evidence_Videos/
```

### How It Works
1. **User submits form** with pictures/videos
2. **Data is sent to Google Apps Script**
3. **Text data** is saved to Google Sheets
4. **Images/Videos** are uploaded to Google Drive
5. **Drive file URLs** are saved in the Sheet
6. **All data is accessible** from anywhere

## 🐛 Troubleshooting

### Issue: Service Worker Not Registering
**Solution:**
1. Check if `service-worker.js` is in same folder as `index.html`
2. Open Console (F12) and check for errors
3. Clear browser cache and reload

### Issue: Camera Not Working
**Solution:**
1. Website must be on HTTPS (GitHub Pages provides this)
2. Allow camera permission when prompted
3. Use Chrome or Safari (best support)

### Issue: API Calls Failing
**Solution:**
1. Check if API_URL is correct in all files
2. Google Apps Script must be deployed as Web App
3. Web App must have "Anyone" access

### Issue: Data Not Saving to Google Drive
**Solution:**
1. Check Google Apps Script logs (View → Logs)
2. Ensure Drive API is enabled in script
3. Check folder permissions in Google Drive

## 📝 Important Notes

1. **HTTPS Required:** Camera and PWA features require HTTPS (GitHub Pages provides this)
2. **Browser Support:** Best on Chrome, Edge, Safari
3. **Cache Clear:** After updates, clear browser cache or use Incognito mode
4. **API URL:** Must be updated in ALL HTML files before deployment

## 📧 Support

For issues or questions:
1. Check browser console for errors
2. Verify all files are uploaded correctly
3. Ensure Google Apps Script is properly deployed

---

**© 2026 STPL - Service Tyre Private Limited. All Rights Reserved.**
