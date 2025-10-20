# Learn AI Training

A full-stack application for training and fine-tuning AI models with OpenAI, featuring an OAuth-authenticated chat interface.

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Frontend Setup](#frontend-setup)
  - [Backend Setup](#backend-setup)
- [Configuration](#configuration)
  - [Frontend Configuration](#frontend-configuration)
  - [Backend Configuration](#backend-configuration)
- [Running the Application](#running-the-application)
  - [Running Frontend Locally](#running-frontend-locally)
  - [Running Backend Locally](#running-backend-locally)
- [Usage Guide](#usage-guide)
  - [User Authentication](#user-authentication)
  - [Training a Model](#training-a-model)
  - [Using the Chat Interface](#using-the-chat-interface)
- [Deployment](#deployment)
  - [Deploying Frontend to Netlify](#deploying-frontend-to-netlify)
  - [Deploying Backend](#deploying-backend)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Overview

This application consists of two main components:

1. **Frontend**: A Netlify-hosted website with OAuth authentication (login/signup) and a chat interface
2. **Backend**: A set of tools and APIs for training and fine-tuning OpenAI models

The frontend chat application uses the custom-trained models from the backend to provide intelligent responses.

## Architecture

```
┌─────────────────────────────────────────┐
│         Frontend (Netlify)              │
│  ┌────────────────────────────────┐    │
│  │   OAuth Authentication         │    │
│  │   (Login/Signup)               │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │   Chat Interface               │    │
│  │   (User Interactions)          │    │
│  └────────────────────────────────┘    │
└─────────────────┬───────────────────────┘
                  │
                  │ API Calls
                  │
┌─────────────────▼───────────────────────┐
│         Backend Services                │
│  ┌────────────────────────────────┐    │
│  │   Model Training Tools         │    │
│  │   (OpenAI API Integration)     │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │   Fine-tuning Pipeline         │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │   Chat API Endpoint            │    │
│  │   (Uses Trained Models)        │    │
│  └────────────────────────────────┘    │
└─────────────────┬───────────────────────┘
                  │
                  │ API Calls
                  │
┌─────────────────▼───────────────────────┐
│         OpenAI Platform                 │
│  - Model Training                       │
│  - Fine-tuning                          │
│  - Model Inference                      │
└─────────────────────────────────────────┘
```

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn** package manager
- **Python** (v3.8 or higher) for backend
- **pip** for Python package management
- **Git** for version control
- **OpenAI API Key** (obtain from [OpenAI Platform](https://platform.openai.com/))
- **OAuth Provider Account** (e.g., Auth0, Google, GitHub)

## Installation

### Frontend Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd learn-ai-training
   ```
   
   Replace `<repository-url>` with your repository URL.

2. **Navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

3. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   
   # Activate on Windows
   venv\Scripts\activate
   
   # Activate on macOS/Linux
   source venv/bin/activate
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

### Frontend Configuration

1. **Create a `.env` file in the frontend directory:**
   ```bash
   cd frontend
   touch .env
   ```

2. **Add the following environment variables:**
   ```env
   # OAuth Configuration
   REACT_APP_OAUTH_DOMAIN=your-oauth-domain.com
   REACT_APP_OAUTH_CLIENT_ID=your-client-id
   REACT_APP_OAUTH_REDIRECT_URI=http://localhost:3000/callback
   REACT_APP_OAUTH_AUDIENCE=your-api-audience
   
   # Backend API Configuration
   REACT_APP_API_URL=http://localhost:5000
   
   # Optional: For production
   # REACT_APP_API_URL=https://your-backend-api.com
   ```

3. **Configure OAuth Provider:**
   - Go to your OAuth provider dashboard (Auth0, Google Cloud Console, etc.)
   - Create a new application
   - Add `http://localhost:3000/callback` to allowed callback URLs
   - Add `http://localhost:3000` to allowed origins
   - Copy the Client ID and Domain to your `.env` file

### Backend Configuration

1. **Create a `.env` file in the backend directory:**
   ```bash
   cd backend
   touch .env
   ```

2. **Add the following environment variables:**
   ```env
   # OpenAI Configuration
   OPENAI_API_KEY=your-openai-api-key
   OPENAI_ORGANIZATION=your-org-id  # Optional
   
   # Server Configuration
   PORT=5000
   HOST=0.0.0.0
   
   # Database Configuration (if applicable)
   DATABASE_URL=your-database-url
   
   # CORS Configuration
   ALLOWED_ORIGINS=http://localhost:3000,https://your-netlify-app.netlify.app
   
   # Model Configuration
   DEFAULT_MODEL=gpt-3.5-turbo
   FINE_TUNED_MODEL_ID=  # Will be set after training
   ```

3. **Obtain OpenAI API Key:**
   - Visit [OpenAI Platform](https://platform.openai.com/)
   - Sign up or log in
   - Navigate to API Keys section
   - Create a new API key
   - Copy the key to your `.env` file

## Running the Application

### Running Frontend Locally

1. **Navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Start the development server:**
   ```bash
   npm start
   # or
   yarn start
   ```

3. **Access the application:**
   - Open your browser and navigate to `http://localhost:3000`
   - The application should load with the login page

### Running Backend Locally

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Activate virtual environment (if not already activated):**
   ```bash
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Start the backend server:**
   
   Depending on your backend framework, use one of the following commands:
   
   ```bash
   # For Flask applications
   flask run
   # or
   python app.py
   
   # For FastAPI applications
   uvicorn main:app --reload
   
   # For other Python applications
   python server.py  # or your main server file
   ```

4. **Verify the backend is running:**
   - The server should start on `http://localhost:5000`
   - Check the console for confirmation message

## Usage Guide

### User Authentication

1. **Sign Up:**
   - Navigate to `http://localhost:3000`
   - Click on "Sign Up" button
   - Complete the OAuth authentication flow
   - You'll be redirected to the chat interface

2. **Log In:**
   - Click on "Log In" button
   - Enter your credentials through the OAuth provider
   - Upon successful authentication, you'll access the chat interface

### Training a Model

1. **Prepare Training Data:**
   - Create a JSONL file with your training examples
   - Format each line as:
     ```json
     {"prompt": "Your prompt here", "completion": "Expected completion here"}
     ```

2. **Upload Training Data:**
   
   Use the OpenAI CLI or API to upload your training data:
   
   ```bash
   # Using OpenAI CLI
   openai api files.create -f path/to/training_data.jsonl -p fine-tune
   ```
   
   Or use your backend scripts if available:
   ```bash
   cd backend
   python scripts/upload_training_data.py --file path/to/training_data.jsonl
   ```

3. **Start Fine-Tuning:**
   
   ```bash
   # Using OpenAI CLI
   openai api fine_tunes.create -t file-xxxxx -m gpt-3.5-turbo
   ```
   
   Or use your backend scripts if available:
   ```bash
   python scripts/fine_tune_model.py --training-file file-xxxxx --model gpt-3.5-turbo
   ```

4. **Monitor Training Progress:**
   
   ```bash
   # Using OpenAI CLI
   openai api fine_tunes.get -i ftjob-xxxxx
   ```
   
   Or use your backend scripts if available:
   ```bash
   python scripts/check_fine_tune_status.py --job-id ftjob-xxxxx
   ```

5. **Update Configuration:**
   - Once training is complete, copy the fine-tuned model ID
   - Update the `FINE_TUNED_MODEL_ID` in your backend `.env` file
   - Restart the backend server

### Using the Chat Interface

1. **Access the Chat:**
   - After logging in, you'll see the chat interface
   - The interface displays a message input box and chat history

2. **Send Messages:**
   - Type your message in the input box
   - Press Enter or click the Send button
   - The trained model will process your message and respond

3. **Features:**
   - **Message History**: View your conversation history
   - **Model Selection**: Switch between different trained models (if available)
   - **Context Awareness**: The chat maintains conversation context
   - **Real-time Responses**: Get immediate responses from the AI

## Deployment

### Deploying Frontend to Netlify

1. **Prepare for Deployment:**
   ```bash
   cd frontend
   npm run build
   # or
   yarn build
   ```

2. **Deploy using Netlify CLI:**
   ```bash
   npm install -g netlify-cli
   netlify login
   netlify init
   netlify deploy --prod
   ```

3. **Configure Environment Variables in Netlify:**
   - Go to Netlify Dashboard
   - Select your site
   - Navigate to Site settings > Build & deploy > Environment
   - Add all environment variables from your `.env` file
   - Update `REACT_APP_OAUTH_REDIRECT_URI` to your Netlify URL

4. **Update OAuth Provider:**
   - Add your Netlify URL to allowed callback URLs
   - Add your Netlify URL to allowed origins

### Deploying Backend

#### Option 1: Deploy to Heroku

```bash
cd backend
heroku create your-app-name
heroku config:set OPENAI_API_KEY=your-key
heroku config:set ALLOWED_ORIGINS=https://your-netlify-app.netlify.app
git push heroku main
```

#### Option 2: Deploy to AWS Lambda

- Use the Serverless Framework or AWS SAM
- Configure API Gateway for HTTP endpoints
- Set environment variables in Lambda configuration

#### Option 3: Deploy to Google Cloud Run

```bash
gcloud run deploy learn-ai-backend \
  --source . \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

## Troubleshooting

### Common Issues

1. **OAuth Authentication Fails:**
   - Verify OAuth credentials in `.env` file
   - Check that callback URLs are correctly configured
   - Ensure OAuth provider application is active

2. **Backend Connection Errors:**
   - Verify backend server is running
   - Check `REACT_APP_API_URL` in frontend `.env`
   - Ensure CORS is properly configured in backend

3. **OpenAI API Errors:**
   - Verify API key is valid and has sufficient credits
   - Check rate limits on your OpenAI account
   - Ensure model ID is correct (especially for fine-tuned models)

4. **Fine-Tuning Fails:**
   - Validate training data format (JSONL)
   - Ensure sufficient examples (minimum recommended: 50-100)
   - Check OpenAI account has fine-tuning access

5. **Chat Not Responding:**
   - Check browser console for errors
   - Verify backend logs for API errors
   - Ensure user is authenticated
   - Check network tab for failed requests

### Debug Mode

Enable debug logging:

**Frontend:**
```env
REACT_APP_DEBUG=true
```

**Backend:**
```env
DEBUG=true
LOG_LEVEL=DEBUG
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source. Please check the repository for license details.

## Support

For issues, questions, or contributions, please:
- Open an issue on GitHub
- Contact the maintainers
- Check the documentation

---

**Note**: This is a learning project. Ensure you follow OpenAI's usage policies and handle user data securely.