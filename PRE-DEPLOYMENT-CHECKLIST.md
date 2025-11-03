# Pre-Deployment Checklist ✅

## Before Deploying

### 1. Images
- [ ] Add `logo.png` to `/public/` folder
- [ ] Add `profile.jpg` to `/public/` folder
- [ ] Test images load correctly locally

### 2. Admin Account
- [ ] Run `node scripts/create-admin.js`
- [ ] Test login at http://localhost:3000/admin/login
- [ ] Verify admin dashboard works

### 3. Content
- [ ] Add at least 3-5 projects via admin dashboard
- [ ] Upload project images
- [ ] Add testimonials (optional)
- [ ] Test contact form

### 4. Configuration
- [ ] Update `.env.production` with secure JWT_SECRET
- [ ] Verify WhatsApp number is correct (03450771297)
- [ ] Check email address in Contact section

### 5. Testing
- [ ] Run `npm run build` successfully
- [ ] Test production build with `npm start`
- [ ] Check all pages load correctly
- [ ] Test mobile responsiveness
- [ ] Verify all links work

### 6. Git Setup (if deploying via GitHub)
```bash
git init
git add .
git commit -m "Initial commit - Portfolio ready for deployment"
```

## Deployment Options

### Option A: Vercel (Recommended - Free)
1. Install Vercel CLI: `npm install -g vercel`
2. Login: `vercel login`
3. Deploy: `vercel`
4. Production: `vercel --prod`

### Option B: Netlify
1. Build: `npm run build`
2. Deploy `/out` folder to Netlify

### Option C: Traditional Hosting
1. Build: `npm run build`
2. Upload files to server
3. Run: `npm start` with PM2 or similar

## Post-Deployment

- [ ] Visit your live site
- [ ] Test admin login on production
- [ ] Add real projects and content
- [ ] Share your portfolio link!

## Important Notes

⚠️ **Data Storage:** Currently using JSON files. For production with multiple admins, consider upgrading to:
- MongoDB Atlas (free tier)
- Supabase (free tier)
- Vercel KV (Redis)

🔒 **Security:** Change the default admin password after first login!

📱 **Mobile:** Test on real mobile devices, not just browser dev tools

🎨 **Images:** Optimize images before uploading (use TinyPNG or similar)

## Need Help?

Check:
1. Build logs for errors
2. Browser console for JavaScript errors
3. Network tab for API failures
4. DEPLOYMENT.md for detailed instructions

---

Good luck with your deployment! 🚀
