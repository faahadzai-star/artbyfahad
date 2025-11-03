# Deployment Guide

## Prerequisites
- Node.js 18+ installed
- Git installed
- Vercel account (free tier works)

## Quick Deploy to Vercel

### Option 1: Deploy via Vercel CLI (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   cd fahad-portfolio
   vercel
   ```

4. **Follow the prompts:**
   - Set up and deploy? Yes
   - Which scope? Select your account
   - Link to existing project? No
   - Project name? fahad-portfolio (or your choice)
   - Directory? ./
   - Override settings? No

5. **Deploy to Production**
   ```bash
   vercel --prod
   ```

### Option 2: Deploy via Vercel Dashboard

1. **Push to GitHub**
   ```bash
   cd fahad-portfolio
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

2. **Import to Vercel**
   - Go to https://vercel.com
   - Click "Add New Project"
   - Import your GitHub repository
   - Configure:
     - Framework Preset: Next.js
     - Root Directory: ./
     - Build Command: `npm run build`
     - Output Directory: .next
   - Add Environment Variables:
     - `JWT_SECRET`: (generate a secure random string)
   - Click "Deploy"

## Environment Variables

Set these in Vercel Dashboard (Settings > Environment Variables):

```
JWT_SECRET=your-secure-random-string-here
NODE_ENV=production
```

## Post-Deployment Steps

1. **Add Images**
   - Upload `logo.png` to `/public/` folder
   - Upload `profile.jpg` to `/public/` folder
   - Commit and push changes

2. **Test Admin Login**
   - Visit: `https://your-domain.vercel.app/admin/login`
   - Email: admin@artbyfahad.com
   - Password: Admin123!

3. **Add Your Projects**
   - Login to admin dashboard
   - Go to Projects section
   - Add your portfolio projects with images

4. **Custom Domain (Optional)**
   - Go to Vercel Dashboard > Settings > Domains
   - Add your custom domain
   - Update DNS records as instructed

## File Storage Note

Your portfolio uses JSON file storage in the `/data` folder. This works on Vercel but:
- Files are ephemeral (reset on each deployment)
- For production, consider using:
  - Vercel KV (Redis)
  - MongoDB Atlas (free tier)
  - Supabase (free tier)

## Build Locally (Test Before Deploy)

```bash
npm run build
npm start
```

Visit http://localhost:3000 to test production build.

## Troubleshooting

### Build Fails
- Check Node.js version (18+)
- Run `npm install` to ensure all dependencies
- Check for TypeScript/ESLint errors

### Images Not Loading
- Ensure images are in `/public/` folder
- Check file names match exactly (case-sensitive)
- Clear browser cache

### Admin Login Issues
- Run `node scripts/create-admin.js` before deploying
- Check JWT_SECRET is set in environment variables

## Support

For issues, check:
- Vercel deployment logs
- Browser console for errors
- Network tab for API failures

## Success! 🎉

Your portfolio is now live at: `https://your-project.vercel.app`

Share it with the world!
