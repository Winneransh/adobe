# 🔗 LinkedIn Integration Guide

## ✅ What I Built:

A complete LinkedIn posting system that:
1. Checks if user is authenticated
2. Shows LinkedIn post popup
3. Exports canvas as PNG
4. Posts to LinkedIn with text + image

## 📁 Files Modified:

1. **`backend/main.py`** - Added all LinkedIn routes (YOUR exact code!)
2. **`backend/config.json`** - Stores LinkedIn credentials and access token
3. **`src/index.html`** - Added LinkedIn button in header
4. **`src/index.js`** - Added LinkedIn post popup and logic
5. **`src/styles.css`** - Added LinkedIn button styling

## 🚀 Setup Instructions:

### 1. Configure LinkedIn App

1. Go to [LinkedIn Developers](https://www.linkedin.com/developers/)
2. Create a new app
3. Get your **Client ID** and **Client Secret**
4. Add redirect URL: `http://localhost:8000/callback`
5. Request scopes: `openid`, `profile`, `email`, `w_member_social`

### 2. Update config.json

Edit `backend/config.json`:

```json
{
  "client_id": "YOUR_LINKEDIN_CLIENT_ID_HERE",
  "client_secret": "YOUR_LINKEDIN_CLIENT_SECRET_HERE",
  "redirect_uri": "http://localhost:8000/callback"
}
```

### 3. Start Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

## 🎯 How It Works:

### Complete Flow:

```
User clicks LinkedIn button (in header)
        ↓
Check auth status (/status endpoint)
        ↓
If NOT logged in:
  → Show warning
  → Open /auth/login in new window
  → User logs in with LinkedIn
  → Redirected to /callback
  → Access token saved to config.json
  → User closes window and tries again
        ↓
If logged in:
  → Show post popup
  → User enters text
  → User clicks "Post to LinkedIn"
  → Export canvas as PNG
  → Send to /post endpoint
  → Posted to LinkedIn! ✅
```

### Step-by-Step:

1. **Click LinkedIn Button** (blue button in header)

2. **First Time - Not Authenticated:**
   - Warning notification appears
   - Login window opens automatically
   - Complete LinkedIn OAuth
   - Window shows success
   - Close window
   - Click LinkedIn button again

3. **After Authentication:**
   - Popup appears: "Post to LinkedIn"
   - Shows: "Logged in as [Your Name]"
   - Text area for post content
   - Image section shows "Current canvas will be exported"
   - Click "Post to LinkedIn"

4. **What Happens:**
   - ✅ Exports canvas as PNG
   - ✅ Creates FormData with text + image
   - ✅ Posts to LinkedIn `/post` endpoint
   - ✅ LinkedIn API uploads image
   - ✅ LinkedIn API creates post
   - ✅ Success notification appears
   - ✅ Popup closes

## 📡 API Endpoints:

### Authentication:

```
GET /auth/login
→ Redirects to LinkedIn OAuth

GET /callback
→ Receives OAuth code, gets access token, saves to config.json

GET /status
→ Returns: { authenticated: true/false, user: {...} }
```

### Posting:

```
POST /post
Body: FormData
  - text: string (post content)
  - image: file (PNG from canvas)

→ Returns: { success: true, message: "Posted to LinkedIn!", post_id: "..." }
```

## 🎨 UI Elements:

### LinkedIn Button (Header):
- **Location:** Top-right of header
- **Color:** LinkedIn blue (#0077B5)
- **Icon:** LinkedIn logo
- **Hover:** Darker blue + lift effect

### Post Popup:
```
┌─────────────────────────────────┐
│ 🔗 Post to LinkedIn             │
│ Logged in as John Doe           │
├─────────────────────────────────┤
│                                 │
│ Post Text:                      │
│ ┌─────────────────────────────┐ │
│ │ What do you want to talk    │ │
│ │ about?                      │ │
│ └─────────────────────────────┘ │
│                                 │
│ Image:                          │
│ ┌─────────────────────────────┐ │
│ │ 📸 Current canvas will be   │ │
│ │    exported as image        │ │
│ └─────────────────────────────┘ │
│                                 │
│ [  Cancel  ] [ Post to LinkedIn ]│
└─────────────────────────────────┘
```

## 🔐 Authentication Check:

The system checks `config.json` for `access_token`:

```json
{
  "client_id": "...",
  "client_secret": "...",
  "redirect_uri": "http://localhost:8000/callback",
  "access_token": "AQV..."  ← This is added after login
}
```

**If `access_token` exists:**
- ✅ User is logged in
- ✅ Show post popup

**If `access_token` doesn't exist:**
- ⚠️ User not logged in
- ⚠️ Show warning + open login window

## 📝 Code Structure:

### Backend Routes (main.py):

```python
# Authentication
/auth/login        → Start OAuth flow
/callback          → Handle OAuth callback
/auth/callback     → Alternative callback route
/status            → Check if authenticated

# Posting
/post              → Post to LinkedIn (text + image)
```

### Frontend Functions (index.js):

```javascript
// Check auth and show popup
linkedinBtn.addEventListener('click', async () => {
  // Check /status
  // If not auth → show warning + open login
  // If auth → showLinkedInPostPopup()
});

// Post popup
function showLinkedInPostPopup(user) {
  // Show popup with text field
  // On submit:
  //   1. Export canvas as PNG
  //   2. Create FormData
  //   3. POST to /post
  //   4. Show success
}
```

## 🎬 Testing:

### Test Authentication:

1. Click LinkedIn button
2. Should see: "⚠️ Please login to LinkedIn first"
3. Login window opens
4. Complete OAuth
5. Window shows success
6. Close window

### Test Posting:

1. Click LinkedIn button (after login)
2. Popup appears
3. Enter text: "Check out my design!"
4. Click "Post to LinkedIn"
5. Watch notifications:
   - "📥 Exporting canvas..."
   - "📤 Posting to LinkedIn..."
   - "✅ Posted to LinkedIn successfully!"
6. Check your LinkedIn profile!

## 🚨 Troubleshooting:

**"Not authenticated" error:**
- Run `/auth/login`
- Complete OAuth flow
- Check `config.json` has `access_token`

**"Export not allowed":**
- Document might be under review
- Try creating a new document

**"LinkedIn API error":**
- Check access token is valid
- Check LinkedIn app credentials
- Check scopes are configured

**Backend not starting:**
```bash
pip install requests
```

## 🔧 config.json Structure:

### Before Login:
```json
{
  "client_id": "78abc123",
  "client_secret": "xyz789...",
  "redirect_uri": "http://localhost:8000/callback"
}
```

### After Login:
```json
{
  "client_id": "78abc123",
  "client_secret": "xyz789...",
  "redirect_uri": "http://localhost:8000/callback",
  "access_token": "AQVkIj1nBw..."  ← Added automatically!
}
```

## 📊 Console Output:

### Successful Post:

```
LinkedIn button clicked
✅ User authenticated: John Doe
📥 Exporting canvas...
✅ PNG Rendition created
📤 Posting to LinkedIn...
✅ Posted to LinkedIn: {success: true, ...}
```

### Not Authenticated:

```
LinkedIn button clicked
⚠️ User not authenticated
🔐 Login window opened
```

## 🎉 Features:

✅ **Auth check** - Automatically checks if logged in
✅ **Auto login** - Opens login window if needed
✅ **Canvas export** - Exports current design as PNG
✅ **LinkedIn post** - Posts with text + image
✅ **User info** - Shows who's logged in
✅ **Error handling** - Graceful error messages
✅ **Clean UI** - Professional popup design

## 🎯 You're All Set!

1. Update `config.json` with your LinkedIn app credentials
2. Start backend: `uvicorn main:app --reload --port 8000`
3. Load add-on in Adobe Express
4. Click the LinkedIn button
5. Login if needed
6. Post your designs to LinkedIn! 🚀

The LinkedIn button is in the **top-right header** - blue with LinkedIn logo!
