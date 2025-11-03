# Quick Setup Guide

Follow these steps to get your portfolio running locally in 10 minutes.

## Step 1: Install Dependencies (2 min)

```bash
cd fahad-portfolio
npm install
```

## Step 2: Setup MongoDB (3 min)

### Option A: MongoDB Atlas (Cloud - Recommended)
1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up for free account
3. Create a cluster (M0 Free tier)
4. Create database user:
   - Username: `portfolio_admin`
   - Password: Generate strong password
5. Whitelist IP: `0.0.0.0/0` (Allow from anywhere)
6. Get connection string from "Connect" button
7. Replace `<password>` with your password

### Option B: Local MongoDB
```bash
# Install MongoDB locally
# macOS
brew install mongodb-community

# Windows
# Download from mongodb.com/try/download/community

# Start MongoDB
mongod
```

Connection string: `mongodb://localhost:27017/portfolio`

## Step 3: Setup Cloudinary (2 min)

1. Go to https://cloudinary.com
2. Sign up for free account
3. Go to Dashboard
4. Copy:
   - Cloud Name
   - API Key
   - API Secret

## Step 4: Setup Email (2 min)

### Gmail SMTP (Easiest)
1. Go to Google Account → Security
2. Enable 2-Factor Authentication
3. Generate App Password:
   - Select app: Mail
   - Select device: Other
   - Copy generated password

## Step 5: Create .env.local (1 min)

Create `.env.local` file in root directory:

```env
NODE_ENV=development
NEXT_PUBLIC_API_URL=http://localhost:3000/api

MONGODB_URI=mongodb+srv://portfolio_admin:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/portfolio

JWT_SECRET=my-super-secret-jwt-key-change-this-in-production-32-chars
JWT_EXPIRE=7d

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
FROM_EMAIL=noreply@yourdomain.com
ADMIN_EMAIL=your-email@gmail.com

NEXT_PUBLIC_WHATSAPP_NUMBER=+1234567890
NEXT_PUBLIC_CALENDLY_URL=https://calendly.com/yourname
NEXT_PUBLIC_EMAIL=hello@yourdomain.com
```

## Step 6: Run Development Server

```bash
npm run dev
```

Visit: http://localhost:3000

## Step 7: Create Admin Account

### Using Postman or curl:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "SecurePassword123!",
    "name": "Fahad Nawaz"
  }'
```

### Or use Postman:
- Method: POST
- URL: http://localhost:3000/api/auth/register
- Body (JSON):
```json
{
  "email": "admin@example.com",
  "password": "SecurePassword123!",
  "name": "Fahad Nawaz"
}
```

## Step 8: Login to Admin Dashboard

1. Visit: http://localhost:3000/admin/login
2. Enter your credentials
3. Start adding content!

## ✅ You're Ready!

Your portfolio is now running locally. Next steps:

1. **Add Projects**: Go to Admin → Projects → Add New
2. **Add Testimonials**: Admin → Testimonials
3. **Test Contact Form**: Submit a test inquiry
4. **Customize Content**: Edit components in `src/components/sections/`

## 🚀 Deploy to Production

When ready to go live, see [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions.

## 🆘 Common Issues

### Port 3000 already in use
```bash
# Kill process on port 3000
# macOS/Linux
lsof -ti:3000 | xargs kill -9

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### MongoDB connection error
- Check connection string format
- Verify IP whitelist includes your IP
- Test connection with MongoDB Compass

### Module not found errors
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

## 📚 Resources

- [Next.js Docs](https://nextjs.org/docs)
- [MongoDB Atlas Docs](https://docs.atlas.mongodb.com/)
- [Cloudinary Docs](https://cloudinary.com/documentation)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

## 💡 Tips

1. **Use MongoDB Compass** to view your database visually
2. **Test API endpoints** with Postman before frontend integration
3. **Check browser console** for frontend errors
4. **Check terminal** for backend errors
5. **Use React DevTools** for component debugging

Happy coding! 🎉
