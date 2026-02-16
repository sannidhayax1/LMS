# Vercel Deployment Guide for MERN LMS

## Prerequisites
1. GitHub account
2. Vercel account (sign up at vercel.com)
3. MongoDB Atlas database (for production)
4. Cloudinary account (for media uploads)
5. Payment gateway account (Razorpay or alternative)

## Step 1: Prepare Your Repository

1. Make sure all changes are committed to Git
2. Push your code to GitHub:
   ```bash
   git add .
   git commit -m "Prepare for Vercel deployment"
   git push origin main
   ```

## Step 2: Environment Variables

You'll need to set up the following environment variables in Vercel:

### Server Environment Variables:
- `MONGO_URI` - Your MongoDB connection string (from MongoDB Atlas)
- `JWT_SECRET` - Secret key for JWT tokens
- `CLOUDINARY_CLOUD_NAME` - Your Cloudinary cloud name
- `CLOUDINARY_API_KEY` - Your Cloudinary API key
- `CLOUDINARY_API_SECRET` - Your Cloudinary API secret
- `RAZORPAY_KEY_ID` - Your payment gateway key (if using Razorpay)
- `RAZORPAY_KEY_SECRET` - Your payment gateway secret
- `NODE_ENV` - Set to `production`

### Client Environment Variables:
- `VITE_API_URL` - Your backend API URL (will be your Vercel domain + /api)

## Step 3: Deploy to Vercel

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. Go to [vercel.com](https://vercel.com) and log in
2. Click "Add New Project"
3. Import your GitHub repository
4. Configure the project:
   - **Framework Preset**: Other
   - **Root Directory**: Leave as `.` (root)
   - **Build Command**: Leave default or empty
   - **Output Directory**: Leave default
5. Add all environment variables in the "Environment Variables" section
6. Click "Deploy"

### Option 2: Deploy via Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Login to Vercel:
   ```bash
   vercel login
   ```

3. Deploy from the project root:
   ```bash
   vercel
   ```

4. Follow the prompts and add environment variables when asked

## Step 4: Configure Client Environment Variable

After deployment:

1. Go to your Vercel project dashboard
2. Note your deployment URL (e.g., `https://your-project.vercel.app`)
3. Go to Settings → Environment Variables
4. Add `VITE_API_URL` with value: `https://your-project.vercel.app/api`
5. Redeploy the project for changes to take effect

## Step 5: Set Up MongoDB Atlas

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster (free tier available)
3. Create a database user
4. Whitelist all IP addresses (0.0.0.0/0) for Vercel serverless functions
5. Get your connection string and add it to Vercel environment variables

## Step 6: Configure Cloudinary

1. Sign up at [Cloudinary](https://cloudinary.com/)
2. Get your credentials from the dashboard
3. Add them to Vercel environment variables

## Troubleshooting

### Common Issues:

1. **API Routes not working**
   - Make sure environment variables are set correctly
   - Check Vercel function logs in the dashboard

2. **Database connection errors**
   - Verify MongoDB Atlas allows connections from 0.0.0.0/0
   - Check MONGO_URI format is correct

3. **File uploads not working**
   - Ensure Cloudinary credentials are correct
   - Note: Vercel has a 4.5MB request body limit

4. **Build failures**
   - Check the build logs in Vercel dashboard
   - Ensure all dependencies are in package.json

## Post-Deployment

1. Test all features thoroughly
2. Set up custom domain (optional)
3. Enable automatic deployments from GitHub
4. Monitor using Vercel Analytics

## Important Notes

- Vercel serverless functions have a 10-second execution limit (Hobby plan)
- File uploads are limited to 4.5MB
- Consider using Cloudinary for all media storage
- The `/uploads` directory won't persist on Vercel (use cloud storage)

## Support

For issues specific to:
- Vercel: Check [Vercel Documentation](https://vercel.com/docs)
- MongoDB: Check [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- Cloudinary: Check [Cloudinary Documentation](https://cloudinary.com/documentation)
