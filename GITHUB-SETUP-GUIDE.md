# BaseVac Production Dashboard - GitHub Pages Setup Guide

## 🎯 What You're Getting

A professional web application that:
- ✅ Processes your Excel production data
- ✅ Generates 5 different report types
- ✅ Tracks overtime and efficiency
- ✅ Stores your logo and settings
- ✅ Completely free to host on GitHub
- ✅ Accessible from any device with a browser

---

## 📋 Step-by-Step Setup (15 minutes)

### Step 1: Create a GitHub Account (if you don't have one)

1. Go to https://github.com
2. Click "Sign up" in the top right
3. Enter your email, create a password, and choose a username
4. Verify your email address
5. **Done!** ✓

---

### Step 2: Create a New Repository

1. Once logged in, click the **"+"** button in the top right corner
2. Select **"New repository"**
3. Fill in the details:
   - **Repository name:** `basevac-dashboard` (or any name you prefer)
   - **Description:** "BaseVac Production Performance Dashboard"
   - **Public** or **Private:** Choose **Public** (required for free GitHub Pages)
   - ✅ Check **"Add a README file"**
4. Click **"Create repository"**
5. **Done!** ✓

---

### Step 3: Upload Your Dashboard File

1. On your new repository page, click **"Add file"** → **"Upload files"**
2. Drag and drop the file: **`basevac-dashboard.html`**
   - (This is the file I created for you)
3. Scroll down and click **"Commit changes"**
4. **Done!** ✓

---

### Step 4: Enable GitHub Pages

1. In your repository, click **"Settings"** (top menu)
2. Scroll down and click **"Pages"** in the left sidebar
3. Under **"Source"**, select:
   - Branch: **main**
   - Folder: **/ (root)**
4. Click **"Save"**
5. Wait 1-2 minutes for GitHub to build your site
6. **Done!** ✓

---

### Step 5: Access Your Dashboard

After 1-2 minutes, refresh the Pages settings page. You'll see:

```
Your site is live at https://YOUR-USERNAME.github.io/basevac-dashboard/basevac-dashboard.html
```

**Click that link** - that's your permanent dashboard URL! 🎉

**Bookmark this URL** - you'll use it every week.

---

## 🚀 How to Use Your Dashboard

### First Time Setup:

1. **Upload Your Logo**
   - Click "Click to Upload Logo" at the top
   - Select your BaseVac logo image
   - It will be saved automatically

2. **Set Labor Rate**
   - Default is $22/hour
   - Change it if needed
   - Saved automatically

3. **Select Date Range**
   - Choose your reporting period
   - Default is current week (Monday-Friday)

---

### Weekly Workflow:

**Every week, follow these steps:**

1. **Open your dashboard URL** (the one you bookmarked)

2. **Upload File 1: Weekly Planner**
   - Click the left upload box
   - Select your File 1 Excel file
   - Wait for ✓ confirmation

3. **Upload File 2: Production Report**
   - Click the right upload box
   - Select your File 2 Excel file
   - Wait for ✓ confirmation

4. **Click "Generate Reports"**
   - All 5 reports will be generated instantly

5. **Review Each Report:**
   - **Overview** - Quick summary of the week
   - **Scheduled vs Produced** - What was planned vs what was done
   - **Individual Performance** - Each team member's scorecard
   - **Team Productivity** - Combined team metrics
   - **Overtime Analysis** - Where overtime is being used

6. **Export or Print:**
   - Use your browser's Print function (Ctrl+P or Cmd+P)
   - Select "Save as PDF"
   - Save to SharePoint for permanent records

---

## 📊 Excel File Requirements

### File 2 Must Have These Columns:

**IMPORTANT:** Update your File 2 template to include:

| Column Name | What It Contains | Who Fills It |
|------------|------------------|--------------|
| Date | Work date | Production Lead |
| Week Start | Monday of that week | Production Lead |
| Member | Team member name | Production Lead |
| Product | Product category (HD, BVA, etc.) | Production Lead |
| Task Name | Name of task completed | Production Lead |
| Planned Qty | How many units were scheduled | Production Lead |
| Completed Qty | How many units were actually done | Production Lead |
| Extra Qty | Units beyond planned (optional) | Production Lead |
| **Standard Hours** | **How long task SHOULD take** | **Auto-calculated from File 1** |
| **Actual Hours** | **How long worker actually spent** | **Production Lead enters this** |
| Reason for Variance | Why there was a difference (optional) | Production Lead |
| Notes | Any additional comments (optional) | Production Lead |

**Key Change:** Replace the old "Estimated Min/Unit" columns with:
- **Standard Hours** (calculated: Standard time × Completed Qty)
- **Actual Hours** (manually entered by production lead)

---

## 🔧 Troubleshooting

### Problem: "Your site is not published yet"
**Solution:** Wait 2-3 minutes after enabling Pages, then refresh

### Problem: "File not found" or 404 error
**Solution:** Make sure the URL ends with `/basevac-dashboard.html`

### Problem: Reports not generating
**Solution:** 
1. Make sure both Excel files are uploaded (you'll see ✓ marks)
2. Check that File 2 has "Standard Hours" and "Actual Hours" columns
3. Try refreshing the page and uploading again

### Problem: Logo not saving
**Solution:** 
1. Use PNG, JPG, or SVG format
2. File should be under 2MB
3. Try a different browser (Chrome works best)

### Problem: Date range not working
**Solution:** Make sure your Excel "Date" column has actual dates, not text

---

## 💡 Pro Tips

### Tip 1: Bookmark Your Dashboard
Save the GitHub Pages URL to your browser favorites for quick access

### Tip 2: Weekly Routine
Every Friday:
1. Upload both Excel files
2. Generate all 5 reports
3. Print/save the key reports to PDF
4. Upload PDFs to SharePoint for permanent records

### Tip 3: Share with Adam
Send Adam the dashboard URL - he can access it anytime from any device

### Tip 4: Update the App
If you need changes to the app:
1. I'll create an updated HTML file
2. You upload it to GitHub (same process as Step 3)
3. GitHub Pages updates automatically in 1-2 minutes

### Tip 5: Data Privacy
- All data processing happens in YOUR browser
- Nothing is uploaded to any server
- Your Excel data never leaves your computer
- GitHub only hosts the HTML/code, not your data

---

## 📱 Mobile Access

Your dashboard works on phones and tablets too!

1. Open the GitHub Pages URL on your phone
2. Upload files from your phone/tablet
3. View reports on the go

---

## 🔄 How to Update the Dashboard Later

If you need new features or changes:

1. I'll create an updated HTML file
2. Go to your GitHub repository
3. Click on `basevac-dashboard.html`
4. Click the **pencil icon** (Edit)
5. Delete all content
6. Paste the new code
7. Click **"Commit changes"**
8. Wait 1-2 minutes - your dashboard is updated!

---

## 📞 Quick Reference

**Your Dashboard URL Format:**
```
https://YOUR-USERNAME.github.io/REPOSITORY-NAME/basevac-dashboard.html
```

**Example:**
```
https://kdesai.github.io/basevac-dashboard/basevac-dashboard.html
```

---

## ✅ Success Checklist

Before you finish, make sure:

- [ ] GitHub account created
- [ ] Repository created with name `basevac-dashboard`
- [ ] HTML file uploaded to repository
- [ ] GitHub Pages enabled
- [ ] Dashboard URL works when you visit it
- [ ] URL bookmarked for future use
- [ ] Logo uploaded and saved
- [ ] Labor rate set to $22/hour (or your preferred rate)
- [ ] Test run with sample Excel files successful

---

## 🎯 Next Steps

1. **Update your File 2 Excel template** with "Standard Hours" and "Actual Hours" columns
2. **Test the dashboard** with real data from this week
3. **Share the URL** with Adam
4. **Set up your weekly routine** (every Friday, upload files and generate reports)

---

## 📧 Need Help?

If you run into any issues:
1. Double-check each step in this guide
2. Try a different browser (Chrome recommended)
3. Make sure your Excel files have the correct column names
4. Contact me for support - I can update the app or help troubleshoot

---

**Congratulations! Your production dashboard is now live and ready to use!** 🎉

---

**Created for BaseVac Dental**  
Dashboard Version: 1.0  
Last Updated: February 2026