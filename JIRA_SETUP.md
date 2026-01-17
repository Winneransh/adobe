# Jira Integration Setup

## Quick Setup

1. **Edit `backend/jira_config.json`** with your Jira credentials:

```json
{
  "jira_url": "https://your-company.atlassian.net",
  "jira_email": "your-email@company.com",
  "jira_api_token": "YOUR_API_TOKEN_HERE",
  "jira_project_key": "PROJ"
}
```

2. **Get your Jira API Token**:
   - Go to: https://id.atlassian.com/manage-profile/security/api-tokens
   - Click "Create API token"
   - Copy the token
   - Paste it into `jira_api_token` in config file

3. **Find your Project Key**:
   - Go to your Jira project
   - Look at the URL: `https://yourcompany.atlassian.net/browse/PROJ-123`
   - The project key is `PROJ` (the part before the dash)

4. **Restart backend**:
```bash
cd backend
python main.py
```

5. **Test**:
   - Click the blue Jira button in the add-on
   - Type a message
   - Click "Notify Team"
   - A new issue will be created in your Jira project!

## What it does

- Creates a new **Task** in your Jira project
- Summary: "Team Notification: [your message]"
- Description: Full message text
- Returns the issue key (e.g., PROJ-123)
- Shows link to the created issue

## Example Response

```json
{
  "status": "success",
  "message": "Jira issue created: PROJ-123",
  "notification": {
    "text": "Design ready for review!",
    "timestamp": "2026-01-17T07:00:00",
    "jira_issue_key": "PROJ-123",
    "jira_url": "https://yourcompany.atlassian.net/browse/PROJ-123"
  }
}
```

## Troubleshooting

### "401 Unauthorized"
- Check your email and API token are correct
- Make sure the API token hasn't expired

### "404 Not Found"
- Verify your Jira URL is correct
- Check the project key exists and you have access

### "400 Bad Request"
- Check the project allows creating "Task" issue types
- Try changing issue type in `backend/main.py` (line where it says `"issuetype": {"name": "Task"}`)

## Change Issue Type

Edit `backend/main.py`, find:
```python
"issuetype": {
    "name": "Task"  # Change to: Story, Bug, Epic, etc.
}
```

## Add Custom Fields

You can add custom fields to the issue. Edit the `payload` in `backend/main.py`:

```python
"fields": {
    "project": {"key": JIRA_PROJECT_KEY},
    "summary": f"Team Notification: {request.text[:100]}",
    "description": {...},
    "issuetype": {"name": "Task"},
    "priority": {"name": "High"},  # Add priority
    "labels": ["notification", "team"]  # Add labels
}
```

## Security Note

⚠️ **Never commit `jira_config.json` with real credentials to version control!**

Add to `.gitignore`:
```
backend/jira_config.json
```
