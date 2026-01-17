# BrandflowAI 🎨

**BrandflowAI** is an Adobe Express add-on that empowers content creators with AI-powered brand compliance, copyright checking, image generation, and seamless social media integration.

---

## 🚀 Features

### 1. **AI Image Generator** 🖼️
- **What it does**: Generates brand-compliant images based on your prompt using AI
- **How it works**: 
  - Enter your design prompt in the text field
  - Click "CREATE" button
  - AI analyzes past posts (analyze.json) and brand guidelines (PDF)
  - Generates optimized image via Clipdrop API
  - Automatically displays the generated image on your canvas
- **Powered by**: Gemini AI + Clipdrop API

### 2. **Brand Compliance Checker** ✓
- **What it does**: Validates if your design matches your brand guidelines
- **How it works**:
  - Click the "Compliance Check" button (✓ icon)
  - Current canvas is exported as PNG
  - AI analyzes the image against your uploaded brand guidelines
  - Displays compliance status: COMPLIANT / NON-COMPLIANT / NEEDS REVIEW
  - Shows violations, compliant aspects, recommendations, and overall score
- **Powered by**: Google Gemini AI

### 3. **Copyright Checker** ©
- **What it does**: Detects if your image might be copyrighted
- **How it works**:
  - Click the "Copyright Check" button (© icon)
  - Image is uploaded to ImgBB
  - Performs reverse image search via SerpAPI
  - Scans 18+ stock photo/copyright sites (Shutterstock, Getty, Adobe Stock, etc.)
  - AI analyzes findings and provides copyright risk assessment
- **Powered by**: ImgBB + SerpAPI + Gemini AI

### 4. **Brand Image Upload** 📎
- **What it does**: Upload brand reference images or CSV data
- **Supports**: 
  - Image files (JPEG, PNG, GIF, WebP)
  - CSV files (for past posts analysis)
- **Where**: Saves to `uploads/brand_images/` folder
- **Note**: Original filenames are preserved

### 5. **Brand Guidelines Upload** 📄
- **What it does**: Upload your brand style guide
- **Supports**: PDF and text files
- **Where**: Saves to `uploads/` folder
- **Used by**: Compliance checker and AI image generator

### 6. **Analyze Past Posts by AI** 🤖
- **What it does**: Analyzes your past social media posts to identify winning patterns
- **How it works**:
  - Toggle "Analyze past posts by AI" to enable
  - Click "Run Analysis" button
  - Analyzes images and engagement data from CSV
  - Identifies common visual features in high-performing posts
  - Saves insights to `analyze.json`
- **Duration**: ~30 seconds
- **Used by**: AI Image Generator for optimized designs

### 7. **Post to LinkedIn** 💼
- **What it does**: Share your designs directly to LinkedIn
- **How it works**:
  - Click LinkedIn button in header
  - First time: Authenticate with LinkedIn OAuth
  - Enter post text in popup
  - Current canvas exports as PNG and posts to LinkedIn
  - Supports images + text posts
- **Visibility**: Public posts to your network

### 8. **Send to Slack** 💬
- **What it does**: Send messages to your team's Slack channel
- **How it works**:
  - Click Slack button in header
  - Enter your message in popup
  - Message sent directly to configured Slack channel
- **Great for**: Quick team updates and collaboration

### 9. **Send Team Notification (Jira)** 📋
- **What it does**: Create notifications in Jira
- **How it works**:
  - Click Jira button in header
  - Enter notification message in popup
  - Creates issue/notification in your Jira project
- **Great for**: Project management and team coordination

---

## ⚠️ Security Notice

**IMPORTANT**: This project contains API keys and credentials that must be configured by you:

- **DO NOT** commit your API keys to version control
- **DO NOT** share your `config.json` or `jira_config.json` files
- Replace all placeholder values with your own credentials
- Keep all API keys secure and private

Consider using environment variables for production deployments.

---

## 🛠️ Setup & Installation

### Prerequisites
- **Node.js** (v18+)
- **Python** (3.9+)
- **Adobe Express** account with add-on development enabled
- API keys for: Google Gemini, Clipdrop, ImgBB, SerpAPI (see Configuration section)

### Frontend Setup (Adobe Express Add-on)
```bash
npm install
npm run build
npm run start
```

### Backend Setup (FastAPI)
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Important: Secure Your Credentials

Create a `.gitignore` file in the root directory and add:
```
backend/config.json
backend/jira_config.json
backend/__pycache__/
uploads/
*.pyc
.env
node_modules/
dist/
```

This prevents accidentally committing sensitive information to version control.

---

## 📁 Project Structure

```
add-on/
├── src/                      # Frontend (Adobe Express Add-on)
│   ├── index.html           # Main UI
│   ├── index.js             # Frontend logic
│   ├── styles.css           # Styling
│   ├── manifest.json        # Add-on configuration
│   └── logo.jpg             # BrandflowAI logo
│
├── backend/                  # Backend (FastAPI)
│   ├── main.py              # Main API routes
│   ├── compliance.py        # Brand compliance & copyright
│   ├── image_generator.py   # AI image generation
│   ├── chatbot.py           # Gemini AI chatbot (deprecated)
│   ├── config.json          # LinkedIn credentials
│   ├── jira_config.json     # Jira credentials
│   └── requirements.txt     # Python dependencies
│
├── uploads/                  # File storage
│   ├── brand_images/        # Brand reference images & CSVs
│   ├── generated_images/    # AI-generated images
│   └── *.png, *.pdf         # Brand guidelines & exports
│
└── README.md                # This file
```

---

## 🔑 Configuration

**⚠️ SECURITY: The following files contain API keys and secrets. You MUST replace all placeholder values with your own credentials:**

| File | What to Configure |
|------|------------------|
| `backend/config.json` | LinkedIn API credentials |
| `backend/jira_config.json` | Jira API credentials |
| `backend/main.py` | Google Gemini AI key, Slack token |
| `backend/compliance.py` | Google Gemini AI key, ImgBB key, SerpAPI key |
| `backend/image_generator.py` | Clipdrop API key |

### 1. **LinkedIn Setup**
Edit `backend/config.json`:
```json
{
  "client_id": "YOUR_LINKEDIN_CLIENT_ID",
  "client_secret": "YOUR_LINKEDIN_CLIENT_SECRET",
  "redirect_uri": "http://localhost:8000/auth/callback",
  "access_token": ""
}
```

Get your LinkedIn credentials from: https://www.linkedin.com/developers/apps
- Create a new app
- Add OAuth 2.0 redirect URL: `http://localhost:8000/auth/callback`
- Required scopes: `openid`, `profile`, `email`, `w_member_social`
- Copy Client ID and Client Secret

### 2. **Slack Setup**
Edit `backend/main.py` and replace these hardcoded values:
```python
SLACK_TOKEN = "xoxb-YOUR-SLACK-BOT-TOKEN"
SLACK_CHANNEL = "YOUR-CHANNEL-ID"
```

Get your Slack Bot Token from: https://api.slack.com/apps
- Create a Slack App
- Enable Bot Token Scopes: `chat:write`, `channels:read`
- Install to workspace and copy the Bot User OAuth Token

### 3. **Jira Setup**
Edit `backend/jira_config.json`:
```json
{
  "jira_url": "https://your-domain.atlassian.net",
  "jira_email": "your-email@example.com",
  "jira_api_token": "YOUR_JIRA_API_TOKEN",
  "jira_project_key": "YOUR_PROJECT_KEY"
}
```

Get your Jira credentials:
- **Jira URL**: Your Atlassian domain (e.g., `https://yourcompany.atlassian.net`)
- **Email**: Your Jira account email
- **API Token**: Generate at https://id.atlassian.com/manage-profile/security/api-tokens
- **Project Key**: Found in your Jira project settings (e.g., `PROJ`, `DEV`, etc.)

### 4. **API Keys Setup**

You need to configure the following API keys in the backend code:

#### Google Gemini AI
Edit `backend/main.py` and `backend/compliance.py`:
```python
API_KEY = "YOUR_GOOGLE_GEMINI_API_KEY"
```
Get your key from: https://ai.google.dev/

#### Clipdrop API
Edit `backend/image_generator.py`:
```python
CLIPDROP_API_KEY = "YOUR_CLIPDROP_API_KEY"
```
Get your key from: https://clipdrop.co/apis

#### ImgBB API
Edit `backend/compliance.py`:
```python
"key": "YOUR_IMGBB_API_KEY"
```
Get your key from: https://api.imgbb.com/

#### SerpAPI
Edit `backend/compliance.py`:
```python
"api_key": "YOUR_SERPAPI_KEY"
```
Get your key from: https://serpapi.com/

---

## 📊 CSV Format for Past Posts Analysis

Create a CSV file (`posts.csv`) with the following format:

```csv
image,likes
image1.jpg,1500
image2.png,3000
image3.jpg,500
```

- **image**: Filename of the image (must exist in `uploads/brand_images/`)
- **likes**: Number of likes/engagement

Upload this CSV via the "Brand Image" button.

---

## 🎨 Usage Workflow

### Creating Brand-Compliant Content:
1. **Upload brand guidelines** (PDF) via Brand Guidelines button
2. **Upload past posts CSV + images** via Brand Image button
3. **Enable "Analyze past posts by AI"** toggle
4. **Click "Run Analysis"** (wait 30 seconds)
5. **Enter your design prompt** in the text field
6. **Click "CREATE"** - AI generates optimized image
7. **Check compliance** with Compliance Checker
8. **Check copyright** with Copyright Checker
9. **Post to LinkedIn** or share via Slack/Jira

---

## 🔌 API Endpoints

### Compliance & Copyright
- `POST /api/compliance/compliance-check` - Check brand compliance
- `POST /api/compliance/copyright-check` - Check copyright
- `POST /api/compliance/brand-image` - Upload brand image/CSV
- `POST /api/compliance/brand-guidelines` - Upload brand guidelines

### Image Generation
- `POST /api/generate-image` - Generate AI image from prompt

### Social Media
- `GET /auth/login` - Start LinkedIn OAuth
- `GET /auth/callback` - LinkedIn OAuth callback
- `POST /post` - Post to LinkedIn
- `POST /api/slack/send` - Send Slack message
- `POST /notify` - Send Jira notification

### Analysis
- `POST /api/analyze-past-posts` - Analyze past posts (fake 30s delay)

---

## 🧪 Testing

### Test LinkedIn Connection
```bash
curl http://localhost:8000/status
```

### Test Jira Connection
```bash
curl http://localhost:8000/test-jira
```

---

## 📝 Documentation Files

- `AI_IMAGE_GENERATOR_GUIDE.md` - Detailed AI image generator documentation
- `COMPLIANCE_SYSTEM_GUIDE.md` - Brand compliance system guide
- `COPYRIGHT_SYSTEM_GUIDE.md` - Copyright checker guide
- `LINKEDIN_INTEGRATION_GUIDE.md` - LinkedIn integration setup
- `SLACK_INTEGRATION_GUIDE.md` - Slack integration setup
- `JIRA_SETUP.md` - Jira setup instructions
- `QUICK_START.md` - Quick start guide
- `UPLOAD_SYSTEM_GUIDE.md` - File upload system guide

---

## 🚨 Important Notes

### Brand Guidelines
- The compliance checker uses a **lenient approach**
- Focuses on core brand identity (logo, colors, mood)
- Only flags serious violations
- Creative variations are encouraged

### Copyright Checker
- Scans 18+ major stock photo sites
- AI analyzes findings and assesses risk
- **Not legal advice** - always verify manually

### File Storage
- All uploads saved to `uploads/` folder
- Generated images in `uploads/generated_images/`
- Brand images in `uploads/brand_images/`
- Original filenames preserved

### LinkedIn Posts
- Posts are PUBLIC by default
- Requires valid OAuth token in `config.json`
- Automatically exports canvas as PNG

---

## 🐛 Troubleshooting

### "Localhost refused to connect"
- Ensure backend is running on port 8000
- Check firewall settings
- Allow popups in browser

### "Analysis failed"
- Check `analyze.json` exists in root folder
- Verify CSV format is correct
- Ensure images exist in `uploads/brand_images/`

### "LinkedIn authentication failed"
- Verify credentials in `config.json`
- Check redirect URI matches LinkedIn app settings
- Visit `/auth/login` to re-authenticate

### "Image upload 400 Bad Request"
- Check file type (JPEG, PNG, GIF, WebP for images)
- Check file type (CSV for data)
- Verify file size < 50MB

---

## 🎯 Tech Stack

### Frontend
- Adobe Express Add-on SDK
- Vanilla HTML/CSS/JavaScript
- Adobe Express Document SDK

### Backend
- FastAPI (Python)
- Google Gemini AI (2.0 Flash)
- Clipdrop API (Image Generation)
- ImgBB API (Image Hosting)
- SerpAPI (Reverse Image Search)
- LinkedIn API (OAuth 2.0)
- Slack API
- Jira API
- PyMuPDF (PDF parsing)
- Pandas (CSV processing)

---

## 📄 License & Security

This project is for demonstration purposes. 

**⚠️ CRITICAL SECURITY REMINDERS**:
- All API keys and credentials should be kept secure and not shared publicly
- Never commit files containing real API keys to GitHub or any public repository
- Add `config.json`, `jira_config.json`, and any files with secrets to `.gitignore`
- Use environment variables for production environments
- Rotate your API keys if they are accidentally exposed
- Each user/developer must obtain and configure their own API keys

---

## 🤝 Support

For issues or questions:
- Check the documentation files in the root directory
- Review the inline code comments
- Contact your team administrator

---

## 🎉 Credits

**BrandflowAI** - Empowering creators with AI-powered brand compliance and content generation.

Built with ❤️ using Adobe Express Add-on SDK and cutting-edge AI technologies.
