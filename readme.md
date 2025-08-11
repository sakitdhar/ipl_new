# IPL Win Predictor

A machine learning application that predicts the probability of winning for IPL cricket teams based on current match conditions.

## Features

- Predict winning probability for IPL teams
- Real-time match condition analysis
- User-friendly Streamlit interface
- Support for all major IPL teams and venues

## Local Development

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the application:
```bash
streamlit run app.py
```

## Railway Deployment

This application is configured for deployment on Railway. Follow these steps to deploy:

### Prerequisites
- Railway account (sign up at [railway.app](https://railway.app))
- GitHub account with your code repository

### Deployment Steps

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Add Railway deployment configuration"
   git push origin main
   ```

2. **Deploy on Railway**
   - Go to [railway.app](https://railway.app) and sign in
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose your repository
   - Railway will automatically detect the configuration and deploy

3. **Environment Variables**
   - Railway will automatically set the `PORT` environment variable
   - No additional configuration needed

### Files for Railway Deployment

- `Procfile`: Specifies how to run the application
- `railway.json`: Railway-specific configuration
- `runtime.txt`: Python version specification
- `.streamlit/config.toml`: Streamlit configuration for production
- `requirements.txt`: Python dependencies

### Deployment Configuration

The application is configured to:
- Run on the port provided by Railway (`$PORT`)
- Bind to all interfaces (`0.0.0.0`)
- Run in headless mode for production
- Disable CORS for security
- Disable usage statistics collection

## Usage

1. Select the batting team
2. Select the bowling team
3. Choose the city/venue
4. Enter the target score
5. Enter current score, wickets, and overs
6. Click "Predict Probability" to see winning chances
   

## Model Information

The application uses a pre-trained machine learning model (`pipe.pkl`) that analyzes:
- Team performance
- Venue statistics
- Current match conditions
- Required run rate
- Current run rate

## Support

For deployment issues, check:
- Railway logs in the dashboard
- Ensure all files are committed to GitHub
- Verify Python version compatibility
