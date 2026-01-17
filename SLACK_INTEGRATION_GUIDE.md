# Slack Integration Guide

## Overview

Send messages directly to your Slack workspace from the Content Publisher add-on!

## Features

- 📨 **One-click messaging** - Click Slack button in header
- 💬 **Clean popup** - Simple message input dialog
- ⚡ **Instant delivery** - Messages sent directly to your Slack channel
- ✅ **Success notifications** - Confirmation when message is sent

## Setup

### 1. Slack Credentials Configuration

You need to configure your Slack credentials. Choose one of the following methods:

#### Option A: Using Config File (Recommended for Development)

Create `backend/slack_config.json`:

```json
{
  "slack_token": "xoxb-YOUR-BOT-TOKEN-HERE",
  "slack_channel": "YOUR-CHANNEL-ID-HERE"
}
```

**How to get these values:**
1. Go to https://api.slack.com/apps
2. Create a new app or select existing one
3. Go to "OAuth & Permissions" → Copy the "Bot User OAuth Token" (starts with `xoxb-`)
4. Go to your Slack workspace, right-click the channel → "View channel details" → Copy the Channel ID

#### Option B: Using Environment Variables (Recommended for Production)

```bash
export SLACK_TOKEN="xoxb-YOUR-BOT-TOKEN-HERE"
export SLACK_CHANNEL="YOUR-CHANNEL-ID-HERE"
```

**IMPORTANT**: Add `slack_config.json` to your `.gitignore` file to avoid committing secrets!

### 2. Install Dependencies

```bash
cd backend
pip install httpx
```

### 3. Restart Backend

```bash
python main.py
```

## Usage

### From Add-on:

1. **Click Slack button** (purple icon with Slack logo) in the header
2. **Type your message** in the popup
3. **Click "Send to Slack"**
4. **Done!** Message delivered to your Slack channel

### Example Messages:

- ✅ "New design ready for review!"
- ✅ "Just completed the summer sale campaign"
- ✅ "Need feedback on the latest post"
- ✅ "Campaign live! 🚀"

## UI Elements

### Slack Button Location:
```
Header (top right)
├── LinkedIn Button (blue)
├── Slack Button (purple) ← NEW!
├── Menu Button
└── Close Button
```

### Popup:
```
┌─────────────────────────────────┐
│ 📨 Send Message to Slack     × │
├─────────────────────────────────┤
│                                 │
│  ┌───────────────────────────┐ │
│  │ Type your message here... │ │
│  │                           │ │
│  │                           │ │
│  └───────────────────────────┘ │
│                                 │
├─────────────────────────────────┤
│          [Cancel] [Send] ←──────┤
└─────────────────────────────────┘
```

## API Endpoint

### `POST /api/slack/send`

**Request:**
```json
{
  "message": "Your message here"
}
```

**Response (Success):**
```json
{
  "status": "success",
  "message": "Message sent to Slack successfully!",
  "slack_response": {
    "ok": true,
    "channel": "C0A8QA4DPR9",
    "ts": "1234567890.123456"
  }
}
```

**Response (Error):**
```json
{
  "detail": "Slack API error: invalid_auth"
}
```

## Files Modified

### Backend:

1. **`backend/main.py`**:
   - Added `httpx` import
   - Added `SlackMessageRequest` model
   - Added `/api/slack/send` endpoint
   - Slack credentials hardcoded

2. **`backend/requirements.txt`**:
   - Added `httpx`

### Frontend:

1. **`src/index.html`**:
   - Added Slack button in header
   - Added Slack popup overlay

2. **`src/styles.css`**:
   - `.slack-btn` - Purple button styling
   - `.popup-overlay` - Popup overlay styles
   - `.popup-content` - Popup content styles
   - `.slack-message-input` - Message input styles

3. **`src/index.js`**:
   - Slack button click handler
   - Popup open/close logic
   - Message send functionality
   - API call to `/api/slack/send`

## Button Styling

```css
.slack-btn {
    background: #4A154B;  /* Slack purple */
    color: white;
}

.slack-btn:hover {
    background: #611f69;  /* Darker purple */
}
```

## Error Handling

### Common Errors:

1. **"invalid_auth"**
   - Slack token is invalid or expired
   - Check token in `backend/main.py`

2. **"channel_not_found"**
   - Channel ID is incorrect
   - Verify `SLACK_CHANNEL` in `backend/main.py`

3. **"Error connecting to Slack"**
   - Network issue
   - Check internet connection
   - Verify Slack API is accessible

## Testing

### Test with curl:

```bash
curl -X POST "http://localhost:8000/api/slack/send" \
  -H "Content-Type: application/json" \
  -d '{"message": "Test message from API"}'
```

### Expected Response:

```json
{
  "status": "success",
  "message": "Message sent to Slack successfully!"
}
```

## Security Notes

- ⚠️ **Slack token is hardcoded** - For production, use environment variables
- ⚠️ **No authentication** - Anyone with access to add-on can send messages
- ⚠️ **Channel is fixed** - All messages go to same channel

## Future Enhancements

- [ ] Dynamic channel selection
- [ ] File attachments
- [ ] Rich message formatting (blocks, embeds)
- [ ] Message threading
- [ ] User mentions (@username)
- [ ] Emoji support
- [ ] Message templates

## Slack Workspace Info

Configure your Slack workspace details in `backend/slack_config.json`:
- **Workspace**: Your Slack workspace name
- **Channel ID**: Find in Slack channel details
- **Bot Token**: Get from https://api.slack.com/apps (starts with `xoxb-`)

## Tips

- **Keep messages concise** - Short messages are easier to read
- **Use emojis** - Make messages more engaging 🎉
- **Be specific** - Include context in your messages
- **Test first** - Send a test message before going live

## Troubleshooting

### Message not appearing in Slack?

1. Check backend logs for errors
2. Verify token has `chat:write` permission
3. Confirm bot is added to the channel
4. Check channel ID is correct

### Popup not showing?

1. Check browser console for errors
2. Verify `slackPopup` element exists
3. Check z-index isn't being overridden

### Button not clickable?

1. Check button is not disabled
2. Verify no overlapping elements
3. Check CSS for `pointer-events: none`

## Support

If you encounter issues:
1. Check backend logs
2. Check browser console
3. Verify Slack token permissions
4. Test API endpoint directly with curl
