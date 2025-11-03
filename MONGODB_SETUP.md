# 🗄️ MongoDB Setup Guide - Fix "Server Error"

## ⚠️ Current Issue

You're seeing "Server error" because MongoDB is not connected. Let's fix this!

---

## 🚀 Quick Fix (5 minutes)

### Option 1: MongoDB Atlas (Free Cloud Database) - RECOMMENDED

#### Step 1: Create Free Account
1. Go to: https://www.mongodb.com/cloud/atlas/register
2. Sign up with email (it's FREE!)
3. Verify your email

#### Step 2: Create Cluster
1. Click "Build a Database"
2. Choose **FREE** tier (M0)
3. Select cloud provider (AWS recommended)
4. Choose region closest to you
5. Click "Create Cluster" (takes 3-5 minutes)

#### Step 3: Create Database User
1. Click "Database Access" in left sidebar
2. Click "Add New Database User"
3. Choose "Password" authentication
4. Username: `artbyfahad`
5. Click "Autogenerate Secure Password" (SAVE THIS!)
6. Database User Privileges: "Atlas admin"
7. Click "Add User"

#### Step 4: Allow Network Access
1. Click "Network Access" in left sidebar
2. Click "Add IP Address"
3. Click "Allow Access from Anywhere"
4. Click "Confirm"

#### Step 5: Get Connection String
1. Click "Database" in left sidebar
2. Click "Connect" button on your cluster
3. Choose "Connect your application"
4. Copy the connection string
5. It looks like: `mongodb+srv://artbyfahad:<password>@cluster0.xxxxx.mongodb.net/`

#### Step 6: Update .env.local
1. Open `fahad-portfolio/.env.local`
2. Find the line: `MONGODB_URI=...`
3. Replace with your connection string
4. Replace `<password>` with the password you saved
5. Add database name at the end: `/artbyfahad`

**Example:**
```env
MONGODB_URI=mongodb+srv://artbyfahad:YourPassword123@cluster0.abc123.mongodb.net/artbyfahad
```

#### Step 7: Restart Server
```bash
# Stop the server (Ctrl + C)
# Start again
npm run dev
```

#### Step 8: Try Login Again
1. Go to: http://localhost:3000/admin/login
2. Email: `admin@artbyfahad.com`
3. Password: `Admin123!`
4. Should work now! ✅

---

### Option 2: Local MongoDB (Advanced)

If you want to run MongoDB locally:

#### Windows:
1. Download: https://www.mongodb.com/try/download/community
2. Install MongoDB Community Server
3. Start MongoDB service
4. Update .env.local:
```env
MONGODB_URI=mongodb://localhost:27017/artbyfahad
```

#### Mac (with Homebrew):
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

#### Linux:
```bash
sudo apt-get install mongodb
sudo systemctl start mongodb
```

---

## 🔧 Troubleshooting

### Error: "querySrv ENOTFOUND"
**Solution:** Your MongoDB connection string is wrong or MongoDB Atlas isn't set up.
- Follow Option 1 above
- Make sure you replaced `<password>` with actual password
- Check IP whitelist includes 0.0.0.0/0

### Error: "Authentication failed"
**Solution:** Wrong database username or password
- Check your MongoDB Atlas user credentials
- Make sure password doesn't have special characters that need encoding
- Try creating a new database user

### Error: "Connection timeout"
**Solution:** Network access not configured
- Go to MongoDB Atlas → Network Access
- Add IP: 0.0.0.0/0 (allow all)
- Wait 2-3 minutes for changes to apply

### Still not working?
1. Check your internet connection
2. Make sure MongoDB Atlas cluster is running (green status)
3. Verify connection string format
4. Try creating a new cluster

---

## ✅ Verify It's Working

After setup, you should see:
1. No "Server error" on login
2. Can create admin account
3. Can login successfully
4. Dashboard loads properly

---

## 🎯 Quick Test

Run this to create admin account:
```bash
node scripts/create-admin.js
```

If you see "Admin account created successfully" - MongoDB is working! ✅

If you see errors - MongoDB is not connected ❌

---

## 💡 Pro Tips

### For MongoDB Atlas:
- Free tier is enough for portfolio
- Cluster never expires
- 512MB storage (plenty for portfolio)
- Automatic backups included

### Connection String Format:
```
mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/DATABASE_NAME
```

**Parts:**
- `USERNAME`: Your database user (e.g., artbyfahad)
- `PASSWORD`: The password you set
- `CLUSTER`: Your cluster address (e.g., cluster0.abc123)
- `DATABASE_NAME`: Your database name (e.g., artbyfahad)

### Security:
- Never commit .env.local to git
- Use strong passwords
- Limit IP access in production
- Rotate passwords regularly

---

## 🚀 After MongoDB is Connected

You can:
1. ✅ Login to admin dashboard
2. ✅ Add projects
3. ✅ Add testimonials
4. ✅ Manage inquiries
5. ✅ Update settings

---

## 📞 Need Help?

### Common Questions:

**Q: Is MongoDB Atlas really free?**
A: Yes! M0 tier is free forever.

**Q: Do I need a credit card?**
A: No! Free tier doesn't require payment info.

**Q: How much storage do I get?**
A: 512MB - enough for thousands of projects.

**Q: Can I upgrade later?**
A: Yes, easily upgrade if you need more.

---

## 🎉 You're Almost There!

Just follow Option 1 above (5 minutes) and your portfolio will be fully functional!

**MongoDB Atlas is the easiest and recommended solution.** ✨

---

**Need help?** The MongoDB Atlas interface is very user-friendly. Just follow the steps! 🚀
