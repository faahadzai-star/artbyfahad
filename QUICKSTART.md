# ⚡ Quick Start - Get Running in 5 Minutes

The absolute fastest way to see your portfolio in action.

## 🚀 Super Quick Setup

### 1. Install Dependencies (1 min)
```bash
cd fahad-portfolio
npm install
```

### 2. Create .env.local (1 min)
Copy this into a new file called `.env.local`:

```env
NODE_ENV=development
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# Use this free MongoDB for testing (temporary)
MONGODB_URI=mongodb+srv://demo:demo123@cluster0.mongodb.net/portfolio-demo

# Temporary JWT secret (change in production!)
JWT_SECRET=temporary-secret-key-change-this-in-production-min-32-chars
JWT_EXPIRE=7d

# Skip Cloudinary for now (optional)
CLOUDINARY_CLOUD_NAME=demo
CLOUDINARY_API_KEY=demo
CLOUDINARY_API_SECRET=demo

# Skip email for now (optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=demo@example.com
SMTP_PASS=demo
FROM_EMAIL=noreply@demo.com
ADMIN_EMAIL=admin@demo.com

# Contact info
NEXT_PUBLIC_WHATSAPP_NUMBER=+1234567890
NEXT_PUBLIC_CALENDLY_URL=https://calendly.com
NEXT_PUBLIC_EMAIL=hello@demo.com
```

### 3. Run Development Server (30 sec)
```bash
npm run dev
```

### 4. View Your Site! (30 sec)
Open: http://localhost:3000

---

## 🎯 What You'll See

✅ **Homepage** with all sections
✅ **Hero** with animations
✅ **About** section
✅ **Services** cards
✅ **Portfolio** gallery (empty until you add projects)
✅ **Contact** form

---

## 🔐 Access Admin Dashboard

### Create Admin Account

**Option 1: Using Browser Console**

1. Open http://localhost:3000
2. Open browser console (F12)
3. Paste this code:

```javascript
fetch('http://localhost:3000/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'admin@demo.com',
    password: 'Admin123!',
    name: 'Admin User'
  })
})
.then(r => r.json())
.then(d => console.log(d));
```

**Option 2: Using curl**

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@demo.com","password":"Admin123!","name":"Admin User"}'
```

### Login to Dashboard

1. Go to: http://localhost:3000/admin/login
2. Email: `admin@demo.com`
3. Password: `Admin123!`
4. Click Login

---

## ✨ Add Your First Project

1. Go to Admin Dashboard
2. Click "Projects" in sidebar
3. Click "Add New Project"
4. Fill in:
   - Title: "My First Project"
   - Category: "UI/UX"
   - Short Description: "A cool project"
   - Full Description: "This is my first project..."
   - Year: 2024
   - Status: "published"
5. Save
6. View on homepage!

---

## 🎨 Customize Content

### Update Hero Section
Edit: `src/components/sections/Hero.jsx`

```jsx
// Change the headline
<h1>I Design. I Build. I Create.</h1>

// Change subheading
<p>Your custom tagline here</p>
```

### Update About Section
Edit: `src/components/sections/About.jsx`

```jsx
// Change bio
<p>Your bio text here...</p>

// Update skills
const skills = [
  { name: 'Your Skill', icon: YourIcon },
  // Add more...
];
```

### Update Services
Edit: `src/components/sections/Services.jsx`

```jsx
const services = [
  {
    title: 'Your Service',
    description: 'Your description',
    // ...
  }
];
```

---

## 🔧 Common Quick Fixes

### Port 3000 Already in Use?
```bash
# Kill the process
npx kill-port 3000

# Or use different port
npm run dev -- -p 3001
```

### Can't Connect to Database?
The demo MongoDB might be full. Get your own free one:

1. Go to https://mongodb.com/cloud/atlas
2. Sign up (free)
3. Create cluster (M0 Free)
4. Get connection string
5. Update `MONGODB_URI` in `.env.local`

### Images Not Uploading?
You need Cloudinary:

1. Sign up at https://cloudinary.com (free)
2. Get credentials from dashboard
3. Update in `.env.local`:
```env
CLOUDINARY_CLOUD_NAME=your-name
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret
```

### Emails Not Sending?
For testing, emails are optional. To enable:

1. Use Gmail with App Password
2. Update SMTP settings in `.env.local`
3. See SETUP.md for detailed instructions

---

## 📱 Test on Mobile

### Using Your Phone

1. Find your computer's IP:
```bash
# macOS/Linux
ifconfig | grep "inet "

# Windows
ipconfig
```

2. On your phone, visit:
```
http://YOUR_IP:3000
```

Example: `http://192.168.1.100:3000`

---

## 🚀 Ready for Production?

When you're ready to deploy:

1. **Setup Real Services**
   - MongoDB Atlas (free)
   - Cloudinary (free)
   - Gmail SMTP (free)

2. **Deploy to Vercel**
   - Push to GitHub
   - Import to Vercel
   - Add environment variables
   - Deploy!

See **DEPLOYMENT.md** for complete instructions.

---

## 🎯 Quick Tips

### Keyboard Shortcuts
- `Ctrl/Cmd + K` - Quick search (if implemented)
- `Ctrl/Cmd + /` - Toggle sidebar
- `Esc` - Close modals

### Development Tips
- Changes auto-reload (hot reload)
- Check terminal for errors
- Check browser console for frontend errors
- Use React DevTools for debugging

### Content Tips
- Add 3-5 projects minimum
- Get 2-3 testimonials
- Use high-quality images
- Write clear descriptions
- Include live links

---

## 📚 Next Steps

1. ✅ **You're running locally!**
2. 📝 **Add content** via admin dashboard
3. 🎨 **Customize** colors and text
4. 🚀 **Deploy** to production
5. 📢 **Share** with the world!

---

## 🆘 Need Help?

- **Setup Issues:** See SETUP.md
- **Deployment:** See DEPLOYMENT.md
- **Features:** See FEATURES.md
- **Full Docs:** See README.md

---

## 🎉 You're All Set!

Your portfolio is running! Now:

1. Explore the homepage
2. Login to admin dashboard
3. Add your projects
4. Customize the content
5. Deploy when ready

**Have fun building your portfolio!** 🚀✨

---

**Time to Get Running:** ~5 minutes
**Time to Customize:** ~30 minutes
**Time to Deploy:** ~20 minutes

**Total Time to Live Portfolio:** ~1 hour! 🎯
