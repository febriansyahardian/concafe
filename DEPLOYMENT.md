# Deployment Guide for CONCAFE

## 🚀 Vercel Deployment

### Prerequisites
- GitHub account
- Vercel account (free)
- Node.js 18+ installed locally

### Step 1: Prepare Repository
1. Ensure all files are committed to Git:
```bash
git add .
git commit -m "Prepare for Vercel deployment"
git push origin main
```

### Step 2: Deploy on Vercel
1. Go to [vercel.com](https://vercel.com)
2. Sign in with your GitHub account
3. Click "New Project"
4. Import your CONCAFE repository
5. Vercel will automatically detect the configuration
6. Click "Deploy"

### Step 3: Verify Deployment
- Check that the build completes successfully
- Visit your deployed URL
- Test all functionality (navigation, animations, responsive design)

## 🔧 Troubleshooting

### Common Issues:

**Build Fails:**
- Check that `tailwindcss` is in `dependencies` (not just `devDependencies`)
- Ensure Node.js version is 18+
- Verify `vercel.json` configuration

**CSS Not Loading:**
- Check that `dist/output.css` is generated
- Verify the CSS path in `index.html`
- Ensure build command runs successfully

**Images Not Loading:**
- Check external image URLs (Unsplash)
- Verify image URLs are accessible
- Consider hosting images locally if needed

### Manual Build Test:
```bash
npm install
npm run build
# Check that dist/output.css is created
```

## 📁 Required Files for Deployment

- `index.html` - Main HTML file
- `package.json` - Dependencies and scripts
- `vercel.json` - Vercel configuration
- `src/input.css` - Tailwind source
- `dist/output.css` - Generated CSS (created during build)
- `tailwind.config.js` - Tailwind configuration

## 🌐 Custom Domain (Optional)

1. In Vercel dashboard, go to your project
2. Click "Settings" → "Domains"
3. Add your custom domain
4. Update DNS records as instructed
5. Update `homepage` in `package.json`

## 📊 Performance Optimization

The project is already optimized for:
- Minified CSS in production
- Optimized images from Unsplash
- Efficient animations
- Responsive design
- Fast loading times

## 🔄 Automatic Deployments

Once connected to GitHub:
- Every push to `main` branch triggers automatic deployment
- Preview deployments for pull requests
- Zero-downtime deployments
- Automatic HTTPS

---

**Need Help?** Check the [Vercel Documentation](https://vercel.com/docs) or create an issue in the repository.
