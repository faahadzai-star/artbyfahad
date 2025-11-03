# Fahad's Portfolio Website

A modern, full-stack portfolio website built with Next.js, featuring an admin dashboard for easy content management.

## 🚀 Features

- **Modern Design** - Clean, professional UI with smooth animations
- **Admin Dashboard** - Full CRUD operations for projects, testimonials, and inquiries
- **Image Upload** - Upload and manage project images
- **Contact Form** - Integrated contact form with inquiry management
- **WhatsApp Integration** - Direct WhatsApp contact button
- **Responsive** - Works perfectly on all devices
- **Fast & Optimized** - Built with Next.js for optimal performance

## 📋 Prerequisites

- Node.js 18 or higher
- npm or yarn

## 🛠️ Installation

1. **Clone or navigate to the project**
   ```bash
   cd fahad-portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   - Copy `.env.local` (already configured)
   - For production, update `.env.production`

4. **Create admin account**
   ```bash
   node scripts/create-admin.js
   ```

5. **Add your images**
   - Save your logo as `public/logo.png`
   - Save your profile photo as `public/profile.jpg`

## 🏃 Running Locally

**Development mode:**
```bash
npm run dev
```
Visit: http://localhost:3000

**Production build:**
```bash
npm run build
npm start
```

## 🔐 Admin Access

- **URL:** http://localhost:3000/admin/login
- **Email:** admin@artbyfahad.com
- **Password:** Admin123!

## 📦 Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

**Quick Deploy to Vercel:**
```bash
npm install -g vercel
vercel
```

## 📁 Project Structure

```
fahad-portfolio/
├── src/
│   ├── components/      # React components
│   │   ├── admin/      # Admin dashboard components
│   │   ├── layout/     # Layout components (Header, Footer)
│   │   ├── sections/   # Homepage sections
│   │   └── ui/         # Reusable UI components
│   ├── pages/          # Next.js pages
│   │   ├── admin/      # Admin pages
│   │   ├── api/        # API routes
│   │   └── index.jsx   # Homepage
│   ├── lib/            # Utility functions
│   └── styles/         # Global styles
├── public/             # Static files
│   └── uploads/        # Uploaded images
├── data/               # JSON data storage
└── scripts/            # Utility scripts
```

## 🎨 Customization

### Update Colors
Edit `tailwind.config.js`:
```js
colors: {
  primary: '#FDB913',  // Your brand color
  dark: '#0A0A0A',
  // ...
}
```

### Update Content
1. Login to admin dashboard
2. Add/edit projects, testimonials
3. Manage inquiries

### Update Contact Info
Edit `src/components/sections/Contact.jsx` and `src/components/layout/Layout.jsx`

## 🔧 Tech Stack

- **Framework:** Next.js 14
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **Icons:** React Icons
- **Forms:** React Hook Form
- **HTTP Client:** Axios
- **Authentication:** JWT
- **Storage:** JSON files (can be upgraded to database)

## 📝 Admin Features

- ✅ Dashboard with statistics
- ✅ Project management (CRUD)
- ✅ Image upload for projects
- ✅ Testimonial management
- ✅ Inquiry management
- ✅ Settings configuration

## 🌐 Live Demo

After deployment, your site will be live at:
- Vercel: `https://your-project.vercel.app`
- Custom domain: Configure in Vercel settings

## 📞 Contact

- **WhatsApp:** +92 345 0771297
- **Email:** admin@artbyfahad.com
- **Instagram:** @artbyfahadx

## 📄 License

Private - All rights reserved

---

Built with ❤️ by Fahad
