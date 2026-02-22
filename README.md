# Allahabad High Court - Criminal Bail Management System
## Complete System with Authentication & Email Integration

### 📋 System Overview
This is a complete, production-ready Criminal Bail Database Management System with secure login, OTP verification, and integrated email communication features.

---

## 🚀 Getting Started

### Step 1: Open the Login Page
1. Open `login.html` in your web browser
2. This is your starting point for the system

### Step 2: Create an Account (First Time Users)
1. Click **"Create New Account"** button
2. Fill in your details:
   - Full Name (e.g., Rajesh Kumar)
   - Designation (e.g., Section Officer, Senior Clerk)
   - Mobile Number (10 digits)
   - Email (optional, for receiving notifications)
3. Click **"📱 Send OTP"**

### Step 3: Verify OTP
1. A 6-digit OTP will be generated (using only odd numbers: 1, 3, 5, 7, 9)
2. **The OTP is displayed on screen** for testing purposes
3. Enter the 6-digit OTP in the boxes
4. OTP expires in 2 minutes
5. Click "Didn't receive? Resend OTP" if needed
6. Once verified, you'll be redirected to the main system

### Step 4: Login (Returning Users)
1. Enter your registered mobile number
2. Click **"📱 Send OTP"**
3. Enter the 6-digit OTP displayed
4. Access granted!

---

## 🔐 Security Features

### ✅ OTP Authentication
- **6-digit OTP using ONLY odd numbers** (1, 3, 5, 7, 9)
- Example OTPs: 135791, 975311, 531975
- 2-minute expiry timer
- Unlimited resend attempts
- Secure session management

### ✅ User Management
- Each user registered with unique mobile number
- User data stored securely in browser
- Session-based authentication
- Auto-redirect if not logged in
- Secure logout functionality

---

## 📧 Email System Features

### 10 Main Tabs:
1. **📊 Dashboard** - Overview & Statistics
2. **➕ Add Case** - Complete case entry with all fields
3. **🔍 Search** - Advanced search & filtering
4. **📁 File Movement** - Inward/Outward tracking
5. **📨 Notice & Compliance** - Notice and compliance tracking
6. **👥 Officers** - Officer management
7. **✉️ Send Email** - Compose and send emails
8. **📥 Email Inbox** ⭐ NEW - View all sent emails
9. **📋 Daily Report** - Date-wise reports
10. **📈 Reports** - Analytics & exports

---

## 📥 Email Inbox Features

### View All Emails
- See all emails sent from the system
- Read/Unread status with visual indicators
- Date, time, and recipient information
- Case number association
- Email type badges

### Search & Filter
- Search by case number, recipient, or subject
- Filter by email type (hearing reminder, compliance, etc.)
- Filter by date
- Clear filters instantly

### Email Management
- ✅ Mark as Read/Unread
- 🗑️ Delete single or multiple emails
- ☑️ Select all with checkbox
- 👁️ View full email details
- ↩️ Reply to emails
- ➡️ Forward emails

### Email Details View
- From, To, CC fields
- Full subject and date
- Complete email body
- Associated case information
- Applicant details

### Statistics Dashboard
- 📧 Total emails sent
- 📅 Emails sent today
- 📊 Emails sent this week
- Visual stat cards

### Export Features
- 📊 Export all emails to Excel
- Formatted spreadsheet with headers
- Date, time, case, recipients, subject, type, status
- Professional formatting

---

## 📨 Send Email Features

### Email Templates
1. **Hearing Reminder** - Notify about upcoming hearings
2. **Notice Served** - Inform about served notices
3. **Compliance Reminder** - Remind about pending compliance
4. **Case Status Update** - Update on case progress
5. **Affidavit Reminder** - Remind about affidavit filing

### Quick Actions
- ⏰ Send Hearing Reminders (Next 3 Days)
- 📨 Send Compliance Reminders
- 📄 Send Affidavit Reminders

### Email Composition
- Select case from dropdown
- Auto-populate recipient email
- Choose template or write custom
- Add CC recipients
- Preview before sending
- Opens default email client

---

## 📋 Complete Feature List

### Case Management
- ✅ Add cases with priority levels
- ✅ Track notice served status
- ✅ Monitor compliance status
- ✅ Affidavit filing tracking
- ✅ Officer assignments
- ✅ Email for notifications

### Notice & Compliance
- 📨 Notice served: Yes/No/Pending
- 📅 Notice served date
- 📮 Notice mode (Hand, Post, Email, Court)
- ✅ Compliance status tracking
- 📝 Compliance details
- 📊 Statistics dashboard

### Affidavit Management
- 📄 Affidavit filed status
- 📅 Filing date
- 🔢 Count of affidavits
- 📝 Affidavit details

### File Movement
- 📥 Inward tracking
- 📤 Outward tracking
- 👤 Officer assignment
- 📍 Current location tracker
- 📊 Movement history

### Reports & Analytics
- 📋 Daily date fixed reports
- 📈 Statistical summaries
- 📊 Excel exports
- 🖨️ Print functionality
- 📅 Date range filtering

---

## 💾 Data Storage

All data is stored securely in your browser using localStorage:
- **User Accounts** - Encrypted user data
- **Cases** - All case information
- **File Movements** - Movement history
- **Officers** - Officer database
- **Email Log** - Complete email history

### Data Persistence
- Data remains even after closing browser
- No internet required
- No external server needed
- Complete privacy

---

## 🎯 Typical Workflow

### Morning Routine
1. **Login** with mobile OTP
2. Check **Dashboard** for overview
3. Review **Email Inbox** for communications
4. Check **Upcoming Hearings**

### Daily Tasks
1. **Add new cases** as they arrive
2. **Record file movements** (inward/outward)
3. **Update compliance status**
4. **Send hearing reminders** for next 3 days
5. **Update affidavit status**

### Before Court
1. Generate **Daily Report** for hearing date
2. **Export to Excel** for printing
3. Check **Notice status** for all cases
4. Verify **Compliance** requirements

### End of Day
1. Update all **case statuses**
2. Record all **file movements**
3. Send **compliance reminders**
4. **Export reports** for records

---

## 📊 Excel Export Features

### Available Exports
1. **All Cases** - Complete case list
2. **Notice & Compliance** - Tracking report
3. **File Movements** - Movement register
4. **Daily Reports** - Cause list format
5. **Email Log** - Communication history
6. **Statistical Reports** - Analytics data

### Export Format
- Professional headers
- Properly formatted columns
- Date and time stamps
- Ready for printing
- Easy to share

---

## 🔧 System Requirements

### Browser Compatibility
- ✅ Google Chrome (Recommended)
- ✅ Microsoft Edge
- ✅ Firefox
- ✅ Safari

### No Installation Required
- Just open HTML files
- No software to install
- No configuration needed
- Works offline

---

## 🆘 Common Issues & Solutions

### Issue: OTP not working
**Solution**: OTP is displayed on screen for testing. Copy the 6-digit number shown.

### Issue: Can't login
**Solution**: Ensure you've created an account first. Use the same mobile number.

### Issue: Email not sending
**Solution**: System uses mailto: links. Ensure you have a default email client configured (Outlook, Gmail app, etc.)

### Issue: Data disappeared
**Solution**: Don't clear browser cache/localStorage. Data is stored locally.

### Issue: Can't see email inbox
**Solution**: Click on the "📥 Email Inbox" tab after logging in.

---

## 🎓 User Roles

### Default Officers (Pre-loaded)
1. **Rajesh Kumar** - Section Officer (9876543210)
2. **Priya Sharma** - Senior Clerk (9876543211)
3. **Amit Singh** - Junior Clerk (9876543212)

You can add more officers from the **👥 Officers** tab.

---

## 🔐 Security Best Practices

1. **Logout** when leaving workstation
2. **Don't share** OTPs with anyone
3. **Keep browser updated** for security
4. **Regular backups** of data (export to Excel)
5. **Use strong passwords** for email client

---

## 📞 Support & Training

### For New Users
1. Start with **Dashboard** to familiarize
2. Practice **adding a test case**
3. Try **sending a test email**
4. Generate a **sample report**

### For Administrators
- Manage officers from **Officers** tab
- Monitor workload distribution
- Export regular backups
- Review email communications

---

## 🎉 Key Benefits

✅ **No Internet Required** - Works completely offline
✅ **No Server Needed** - Everything runs in browser
✅ **Secure** - OTP-based authentication
✅ **Fast** - Instant loading and searching
✅ **Complete** - All features in one system
✅ **Easy** - Intuitive interface
✅ **Professional** - Court-ready reports
✅ **Free** - No licensing or subscription

---

## 📝 Important Notes

1. **OTP Testing**: For testing, OTP is shown on screen. In production, this would be sent via SMS.
2. **Email Integration**: Uses system email client. Configure Outlook/Gmail for best experience.
3. **Data Backup**: Regularly export data to Excel for backup.
4. **Browser Storage**: Don't clear browser data to preserve records.

---

## 🚀 Quick Start Guide

**5 Steps to Get Started:**

1. Open `login.html` → Create Account
2. Enter OTP (shown on screen)
3. Add your first case
4. Record a file movement
5. Send a test email

**That's it! You're ready to use the system!**

---

## 📧 Contact & Feedback

For any issues, suggestions, or training:
- Contact your IT department
- Or system administrator

---

**System Version**: 3.0 (Complete with Authentication & Email Inbox)
**Last Updated**: February 2026
**Developed For**: Allahabad High Court, Criminal Bail Section

---

**🏛️ Jai Hind! ⚖️**