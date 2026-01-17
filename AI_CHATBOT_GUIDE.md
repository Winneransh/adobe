# 🤖 AI Chatbot for Adobe Express Add-on Code Generation

## Overview
This chatbot uses **Gemini 3 Flash Preview** with **Adobe Express MCP Integration** to generate code for creating shapes in Adobe Express documents.

## Features
- 🎨 Natural language shape generation ("draw a blue circle")
- 💾 Automatically saves generated code to `src/code.js`
- 🔧 Integrates with Adobe Express Document SDK
- 🤖 Uses AI to understand and generate shape code

---

## Setup

### 1. Install Python Dependencies

```bash
cd backend
pip install -r requirements.txt
```

This installs:
- `fastapi`, `uvicorn` (for main backend)
- `google-genai` (Gemini AI)
- `mcp` (Model Context Protocol)
- Other dependencies

### 2. Configure API Key

You need to configure your Gemini API key. The code in `backend/chatbot.py` loads it from environment variables or `backend/api_keys.json`:

**Option A: Create `backend/api_keys.json`:**
```json
{
  "gemini_api_key": "YOUR-GEMINI-API-KEY-HERE"
}
```

**Option B: Set environment variable:**
```bash
export GEMINI_API_KEY="YOUR-GEMINI-API-KEY-HERE"
```

Get your API key from: https://makersuite.google.com/app/apikey

---

## How to Use

### 1. Start the Chatbot

```bash
cd backend
python chatbot.py
```

You should see:
```
✅ Connected to Adobe Express MCP server!

📦 Found X MCP tools:
   • tool1
   • tool2
   ...

🤖 Gemini AI ready! (Model: gemini-3-flash-preview)
============================================================
💡 Type your shape request (e.g., 'draw a blue circle')
💡 Generated code will be saved to src/code.js
💡 Type 'quit' or 'exit' to stop
============================================================

👤 You:
```

### 2. Make Shape Requests

Type natural language requests like:

```
👤 You: draw a red circle
```

```
👤 You: create a blue rectangle with green stroke
```

```
👤 You: make a yellow triangle
```

The chatbot will:
1. Use Gemini AI to understand your request
2. Generate the appropriate code with the correct structure
3. Save it to `src/code.js`

### 3. Use in Adobe Express Add-on

1. **Select "Design" mode** in the Content Type dropdown
2. **Type any message** in the input box (not used for chatbot, just to enable the button)
3. **Click the "CREATE" button**
4. The shape from `code.js` will be created on the canvas!

---

## How It Works

### 1. Frontend (index.js)

When you click CREATE with Design mode selected:

```javascript
// Detect Design mode
if (contentType.includes('Design')) {
  // Get sandbox runtime API
  const sandboxProxy = await window.addOnUISdk.app.document.sandbox.runtime.apiProxy;
  
  // Call createShape from code.js
  await sandboxProxy.createShape();
}
```

### 2. Backend Chatbot (chatbot.py)

```python
# User types: "draw a blue circle"
# ↓
# Gemini AI processes with MCP tools
# ↓
# Generates code with EXACT structure:
import addOnSandboxSdk from "add-on-sdk-document-sandbox";
import { editor, colorUtils } from "express-document-sdk";

const { runtime } = addOnSandboxSdk.instance;

function start() {
    const sandboxApi = {
        createShape: () => {
            // AI-generated shape code here
            const ellipse = editor.createEllipse();
            ellipse.rx = 100;
            // ... more shape properties

            const insertionParent = editor.context.insertionParent;
            insertionParent.children.append(ellipse);
        }
    };
    runtime.exposeApi(sandboxApi);
}
start();
# ↓
# Saved to src/code.js
```

### 3. Document Sandbox (code.js)

The generated code:
1. Imports Adobe Express SDKs
2. Exposes a `createShape` API function
3. Creates the requested shape
4. Adds it to the canvas

### 4. Manifest (manifest.json)

The add-on is configured to use the sandbox:

```json
{
  "entryPoints": [
    {
      "type": "panel",
      "main": "index.html",
      "documentSandbox": "code.js",  // ← Links to code.js
      "permissions": {
        "sandbox": ["allow-downloads"]
      }
    }
  ]
}
```

---

## Code Structure Rules

The chatbot **MUST** follow these immutable rules:

### ✅ NEVER CHANGE:
1. Import statements (lines 1-2)
2. `const { runtime } = addOnSandboxSdk.instance;` (line 4)
3. `function start()` - function name
4. `const sandboxApi = {` - variable name
5. `createShape: () => {` - function name
6. Last two lines in createShape:
   ```javascript
   const insertionParent = editor.context.insertionParent;
   insertionParent.children.append(SHAPE_VARIABLE);
   ```
7. `runtime.exposeApi(sandboxApi);` - before end of start()
8. `start();` - final line

### ✅ CAN CHANGE:
- Shape creation code between `createShape: () => {` and the `insertionParent` lines
- Shape properties (colors, sizes, positions, strokes, fills)
- Shape types (ellipse, rectangle, path, text, etc.)

---

## Example Requests & Generated Code

### Example 1: "draw a circle"

```javascript
const ellipse = editor.createEllipse();
ellipse.rx = 100;
ellipse.ry = 100;
ellipse.translation = { x: 200, y: 200 };
const fillColor = colorUtils.fromHex("#A38AF0");
ellipse.fill = editor.makeColorFill(fillColor);
```

### Example 2: "draw a red rectangle"

```javascript
const rect = editor.createRectangle();
rect.width = 200;
rect.height = 150;
rect.translation = { x: 100, y: 100 };
const fillColor = colorUtils.fromHex("#FF0000");
rect.fill = editor.makeColorFill(fillColor);
```

### Example 3: "create a triangle"

```javascript
const triangle = editor.createPath();
triangle.setPathData("M 100 0 L 200 200 L 0 200 Z");
triangle.translation = { x: 100, y: 100 };
triangle.fill = editor.makeColorFill(colorUtils.fromHex("#FFD700"));
```

---

## Troubleshooting

### "Sandbox API not available"
- Make sure `code.js` exists in the `src` folder
- Check that `manifest.json` has `"documentSandbox": "code.js"`
- Verify the add-on is running in Adobe Express

### "Adobe SDK not ready yet"
- Wait a few seconds for the SDK to initialize
- Check the SDK status indicator in the bottom-right corner
- Look for "✓ SDK Ready" in the console

### Chatbot won't start
- Install dependencies: `pip install -r requirements.txt`
- Check that you have Node.js installed (for MCP server)
- Verify internet connection (for Gemini API)

### Generated code doesn't work
- The chatbot maintains strict structure rules
- If code is malformed, report the issue
- You can manually edit `src/code.js` if needed

---

## Tips

1. **Be specific** in your requests:
   - ❌ "make a shape"
   - ✅ "draw a blue circle"

2. **Use colors**:
   - "red rectangle"
   - "blue circle with green border"

3. **Specify sizes** (optional):
   - "large square"
   - "small triangle"

4. **Test incrementally**:
   - Generate code with chatbot
   - Test in add-on
   - Iterate if needed

---

## File Locations

- **Chatbot**: `backend/chatbot.py`
- **Generated Code**: `src/code.js`
- **Frontend Logic**: `src/index.js` (CREATE button handler)
- **Manifest**: `src/manifest.json` (sandbox configuration)

---

## Architecture Diagram

```
User Types Request
       ↓
┌──────────────────┐
│  chatbot.py      │
│  (Gemini AI)     │
└────────┬─────────┘
         ↓
   Generates Code
         ↓
┌──────────────────┐
│  src/code.js     │
│  (Sandbox)       │
└────────┬─────────┘
         ↓
    exposeApi()
         ↓
┌──────────────────┐
│  index.js        │
│  (UI Layer)      │
└────────┬─────────┘
         ↓
  User Clicks CREATE
         ↓
  sandboxProxy.createShape()
         ↓
┌──────────────────┐
│  Adobe Express   │
│  Canvas          │
└──────────────────┘
    Shape Appears!
```

---

## Next Steps

1. Start the chatbot: `python backend/chatbot.py`
2. Generate some shapes with natural language
3. Test in Adobe Express add-on
4. Customize the system prompt if needed (advanced)

Enjoy creating shapes with AI! 🎨✨
