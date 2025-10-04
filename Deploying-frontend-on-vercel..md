# Frontend Deployment Guide - Vercel

This guide provides step-by-step instructions for deploying the **MobileByteLabs Translator** frontend to Vercel.

## Project Overview

The MobileByteLabs Translator frontend is a React TypeScript application built with:
- **React 19.1.0** with TypeScript

## Prerequisites

Before deploying to Vercel, ensure you have:

1. **Vercel Account**: Sign up at [vercel.com](https://vercel.com)
2. **GitHub Repository**: Your code should be pushed to a GitHub repository
3. **Backend API**: Ensure your backend is deployed and accessible (e.g., on Render, Railway, or another platform)
4. **Environment Variables**: Know your production API URL

## Deployment Methods

### Method 1: Deploy via Vercel Dashboard (Recommended)

#### Step 1: Connect Your Repository

1. Log in to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Click **"New Project"**
3. Import your GitHub repository containing the MobileByteLabs Translator
4. Select the repository and click **"Import"**

#### Step 2: Configure Project Settings

1. **Framework Preset**: Vercel should automatically detect "Create React App"
2. **Root Directory**: Set to `frontend` (since the React app is in the frontend folder)
3. **Build and Output Settings**:
   - **Build Command**: `npm run build`
   - **Output Directory**: `build`
   - **Install Command**: `npm install`

#### Step 3: Set Environment Variables

In the Vercel project settings, add the following environment variables:

```env
REACT_APP_API_URL=https://your-backend-api-url.com/api
```

**Important**: Replace `https://your-backend-api-url.com/api` with your actual backend API URL.

#### Step 4: Deploy

1. Click **"Deploy"**
2. Vercel will build and deploy your application
3. You'll receive a live URL once deployment is complete

### Method 2: Deploy via Vercel CLI

#### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

#### Step 2: Login to Vercel

```bash
vercel login
```

#### Step 3: Navigate to Frontend Directory

```bash
cd frontend
```

#### Step 4: Deploy

```bash
# For production deployment
vercel --prod

# Follow the prompts to configure your project
```

#### Step 5: Set Environment Variables

```bash
# Add environment variables
vercel env add REACT_APP_API_URL production
# Enter your backend API URL when prompted
```

## Build Configuration

The frontend uses the standard Create React App build configuration:

### Package.json Scripts

```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
```

### Build Output

- **Build Directory**: `build/`
- **Static Assets**: Automatically optimized and hashed
- **Index File**: `build/index.html`

## Environment Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `REACT_APP_API_URL` | Backend API base URL | `https://api.yourdomain.com/api` |

### Local vs Production

- **Local Development**: `http://localhost:3001/api`
- **Production**: Your deployed backend URL (e.g., `https://your-app.render.com/api`)

## Custom Domain (Optional)

### Adding a Custom Domain

1. Go to your project in Vercel Dashboard
2. Navigate to **Settings** → **Domains**
3. Add your custom domain
4. Configure DNS records as instructed by Vercel

### SSL Certificate

Vercel automatically provides SSL certificates for all domains.

## Backend Integration

### GitHub OAuth Configuration

Update your GitHub OAuth app settings:

1. Go to [GitHub Developer Settings](https://github.com/settings/developers)
2. Edit your OAuth app
3. Update **Homepage URL**: `https://your-app.vercel.app`
4. Update **Authorization callback URL**: `https://your-app.vercel.app/auth/callback`

## Monitoring and Analytics

### Vercel Analytics

Enable Vercel Analytics for performance insights:

1. Go to your project dashboard
2. Navigate to **Analytics** tab
3. Enable Web Analytics

### Error Monitoring

Consider integrating error monitoring services:
- **Sentry**: For error tracking
- **LogRocket**: For session replay
- **Vercel Speed Insights**: For Core Web Vitals

## Troubleshooting

### Common Issues

#### 1. Build Failures

```bash
# Check build logs in Vercel dashboard
# Common fixes:
npm run build  # Test build locally first
```

#### 2. Environment Variables Not Working

- Ensure variables start with `REACT_APP_`
- Restart deployment after adding variables
- Check Vercel project settings

#### 3. API Connection Issues

- Verify `REACT_APP_API_URL` is correct
- Check backend CORS configuration
- Ensure backend is accessible from Vercel

#### 4. Routing Issues (404 on Refresh)

Vercel automatically handles SPA routing for Create React App, but if you encounter issues:

Create `vercel.json` in the frontend directory:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### Debugging

#### Local Build Testing

```bash
cd frontend
npm run build
npm install -g serve
serve -s build
```

#### Check Environment Variables

```bash
# In your React app
console.log('API URL:', process.env.REACT_APP_API_URL);
```

## Security Considerations

### Environment Variables

- Never commit `.env` files to version control
- Use Vercel's environment variable management
- Prefix frontend variables with `REACT_APP_`

### HTTPS

- Vercel enforces HTTPS by default
- Update API calls to use HTTPS endpoints
- Configure secure cookies in backend

## Deployment Checklist

- [ ] Backend API deployed and accessible
- [ ] GitHub OAuth app configured with production URLs
- [ ] Environment variables set in Vercel
- [ ] Build command and output directory configured
- [ ] Custom domain added (if applicable)
- [ ] CORS configured in backend for production domain
- [ ] Test deployment thoroughly

## Continuous Deployment

Vercel automatically deploys when you push to your connected Git repository:

- **Production**: Deploys from `main` or `master` branch
- **Preview**: Creates preview deployments for pull requests
- **Development**: Optionally deploy from development branches

## Support and Resources

- **Vercel Documentation**: [vercel.com/docs](https://vercel.com/docs)
- **Create React App Deployment**: [create-react-app.dev/docs/deployment](https://create-react-app.dev/docs/deployment)
- **React Router with Vercel**: [vercel.com/guides/deploying-react-with-vercel](https://vercel.com/guides/deploying-react-with-vercel)

---

**MobileByteLabs String Translator**.