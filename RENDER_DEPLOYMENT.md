# Deploying to Render

This guide will help you deploy your Resume Shortlisting AI application to Render.

## Prerequisites

1. **GitHub Account**: Push your code to a GitHub repository
2. **Render Account**: Sign up at [render.com](https://render.com)
3. **Environment Variables**: Prepare all required API keys and database URLs

## Step 1: Push Your Code to GitHub

1. Initialize/update your git repository:
   ```bash
   git add .
   git commit -m "Prepare for Render deployment"
   git push origin main
   ```

2. Make sure your `.gitignore` file is properly configured (already created)

## Step 2: Prepare Environment Variables

You'll need the following environment variables on Render:

| Variable | Description |
|----------|-------------|
| `MONGO_URI` | MongoDB connection string (from MongoDB Atlas) |
| `RAPIDAPI_KEY` | API key for resume parser |
| `RESUME_MATCHER_API_KEY` | API key for resume matcher |
| `SKILLS_PARSER_API_KEY` | API key for skills parser |
| `RESUME_MATCHER_HOST` | Resume matcher API host (default: resume-matcher-api.p.rapidapi.com) |
| `SKILLS_PARSER_HOST` | Skills parser API host (default: skills-parser1.p.rapidapi.com) |

## Step 3: Create a Web Service on Render

1. Go to [dashboard.render.com](https://dashboard.render.com)
2. Click **+ New** and select **Web Service**
3. Connect your GitHub repository
4. Fill in the configuration:
   - **Name**: `resume-shortlisting-ai` (or your preferred name)
   - **Environment**: `Python 3`
   - **Region**: Choose closest to your users
   - **Branch**: `main` (or your default branch)
   - **Build Command**: `pip install -r requirements.txt && npm install`
   - **Start Command**: `gunicorn app:app`

## Step 4: Set Environment Variables

1. In your Render service settings, scroll to **Environment**
2. Add all the variables from Step 2
3. Click **Save Changes**

## Step 5: Deploy

1. Render will automatically start building and deploying
2. Once deployment is complete, you'll receive a URL: `https://your-app-name.onrender.com`
3. Monitor the logs in the Render dashboard to check for any errors

## Step 6: Database Setup

If using MongoDB Atlas:
1. Create a MongoDB Atlas cluster
2. Create a database user
3. Get the connection string
4. Set `MONGO_URI` as an environment variable on Render

## Troubleshooting

### Build Fails
- Check that `requirements.txt` and `package.json` are in the root directory
- Verify all environment variables are set correctly
- Check the build logs in Render dashboard

### Application Crashes
- View live logs in the Render dashboard
- Ensure `MONGO_URI` and API keys are correct
- Check that your MongoDB cluster allows connections from Render's IP (use 0.0.0.0/0 for testing)

### Slow Deployment
- Free tier services spin down after 15 minutes of inactivity
- Consider upgrading to a paid plan for production

## Additional Notes

- **File Storage**: Render services have ephemeral storage. The `uploads/` folder will not persist between deployments. Consider using cloud storage (AWS S3, Azure Blob) for production.
- **Cost**: Render offers free tier but with limitations. Check their pricing for your needs.
- **SSL**: Render provides automatic SSL/HTTPS

## Maintenance

After deployment:
1. Monitor application logs regularly
2. Set up health checks if available
3. Consider automatic deployments on git push
4. Track API usage to stay within rate limits

---

For more information, visit [Render Documentation](https://render.com/docs)
