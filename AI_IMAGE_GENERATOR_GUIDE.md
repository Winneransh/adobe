# AI Image Generator Guide

## Overview

The AI Image Generator creates social media designs based on:
- Past post analysis (`analyze.json`)
- Brand guidelines (PDF)
- User's text request

## How It Works

### Text Mode Flow:

1. **User selects "📝 Text" content type**
2. **User types request**: "Create a summer sale announcement"
3. **Clicks CREATE button**
4. **Backend processes**:
   - Loads `uploads/analyze.json` (from past posts analysis)
   - Loads `uploads/brand_guidelines_*.pdf`
   - Extracts high-performing features (colors, styles, composition)
   - Uses Gemini AI to create optimized prompt
   - Calls Clipdrop API to generate image
   - Saves to `uploads/generated_images/generated_TIMESTAMP.png`
5. **Frontend loads generated image to canvas**

## Requirements

### Before Using:

1. ✅ **Run "Analyze past posts by AI"**
   - Toggle ON "🤖 Analyze past posts by AI"
   - Upload CSV with past posts data
   - Upload corresponding images
   - Click "Run Analysis"
   - Wait for `uploads/analyze.json` to be created

2. ✅ **Upload Brand Guidelines**
   - Click "Brand Guidelines" button
   - Upload your PDF with brand guidelines

### APIs Used:

1. **Gemini AI** - Prompt optimization
   - API Key: Configured in `backend/image_generator.py`

2. **Clipdrop** - Image generation
   - API Key: Configured in `backend/image_generator.py`

## Usage

### Frontend:

1. Select **"📝 Text"** from Content Type dropdown
2. Type your request:
   - ✅ "Create a vibrant summer sale post"
   - ✅ "Design an announcement for our new product"
   - ✅ "Make a motivational quote post"
3. Click **CREATE**
4. Wait for image generation (30-60 seconds)
5. Image appears on canvas automatically!

### What Happens Behind the Scenes:

```
User Request: "Create a summer sale post"
    ↓
AI analyzes past posts → Finds: bright colors, bold text, happy mood
    ↓
AI reads brand guidelines → Finds: primary color #FF6B35, modern style
    ↓
Gemini creates optimized prompt:
"Vibrant summer sale announcement, bright orange and yellow gradients,
modern minimalist design, bold composition, energetic mood, professional
product photography, NO TEXT"
    ↓
Clipdrop generates image
    ↓
Image saved to uploads/generated_images/
    ↓
Frontend loads to canvas
```

## Backend Files

### `backend/image_generator.py`
- Main image generation logic
- Gemini AI prompt optimization
- Clipdrop API integration
- PDF text extraction
- Analysis JSON parsing

### `backend/main.py`
- Route: `POST /api/generate-image`
- Serves generated images via `/uploads/generated_images/`

## Frontend Files

### `src/index.js`
- Text mode CREATE button handler
- Calls `/api/generate-image`
- `loadImageToCanvas()` function to display image

## File Structure

```
uploads/
├── analyze.json              ← Required: Past posts analysis
├── brand_guidelines_*.pdf    ← Required: Brand guidelines
├── brand_images/             ← Your uploaded past post images
│   ├── post1.jpg
│   ├── post2.jpg
│   └── data.csv
└── generated_images/         ← AI-generated images
    ├── generated_20260117_063000.png
    └── generated_20260117_063100.png
```

## API Endpoint

### `POST /api/generate-image`

**Request:**
```bash
curl -X POST "http://localhost:8000/api/generate-image" \
     -F "user_request=Create a summer sale post"
```

**Response:**
```json
{
  "success": true,
  "message": "Design generated successfully!",
  "image_filename": "generated_20260117_063000.png",
  "image_path": "/uploads/generated_images/generated_20260117_063000.png",
  "generated_prompt": "Vibrant summer sale announcement...",
  "design_summary": {
    "visual_styles": ["modern", "minimalist", "bold"],
    "color_palette": ["bright orange", "yellow", "white"],
    "emotion_mood": ["energetic", "happy", "excited"]
  }
}
```

## Error Handling

### Common Errors:

1. **"analyze.json not found"**
   - Run "Analyze past posts by AI" first
   - Make sure it completed successfully

2. **"No brand guidelines PDF found"**
   - Upload brand guidelines using Brand Guidelines button

3. **"Image generation failed"**
   - Check Clipdrop API key
   - Check internet connection
   - Try again (API might be rate limited)

## Tips

- **Be specific in requests**: "Create a post about..." works better than just "Create a post"
- **Use descriptive language**: "vibrant", "professional", "minimalist" help AI understand
- **Reference your brand**: "Create a post for our new product launch"
- **Generated images are text-free**: Add text in Adobe Express after generation

## Example Requests

✅ **Good requests:**
- "Create a vibrant announcement post for our summer sale"
- "Design a professional product launch image"
- "Make a motivational quote background"
- "Create an exciting event promotion visual"

❌ **Bad requests:**
- "Make something" (too vague)
- "Post" (not descriptive)
- "" (empty)

## Technical Details

- **Image Size**: Default from Clipdrop API (usually 1024x1024)
- **Format**: PNG
- **Generation Time**: 30-60 seconds
- **Storage**: `uploads/generated_images/`
- **Cleanup**: Manual (old files remain)

## Future Enhancements

- [ ] Image size customization
- [ ] Style presets
- [ ] Batch generation
- [ ] Image editing before adding to canvas
- [ ] Save favorite prompts
