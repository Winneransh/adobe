# 🚀 Quick Start - AI Compliance Check System

## ✅ What I Fixed:

Your compliance system now uses **YOUR Gemini AI logic** with the exact system prompt you provided!

## 📦 Installation

### 1. Install Backend Dependencies

```bash
cd backend
pip install -r requirements.txt
```

This installs:
- `fastapi` - Web framework
- `uvicorn` - Server
- `python-multipart` - File uploads
- `google-genai` - Gemini AI
- `PyPDF2` - PDF reading
- `Pillow` - Image processing

### 2. Start Backend Server

```bash
cd backend
uvicorn main:app --reload --port 8000
```

## 🎯 How It Works Now:

### Step 1: Upload Brand Guidelines
1. Click **"+ Brand Guidelines"** button
2. Select your brand guideline file (.txt, .pdf, .doc, .docx)
3. File saves to `uploads/brand_guidelines_YYYYMMDD_HHMMSS.[ext]`

### Step 2: Run Compliance Check
1. Create your design in Adobe Express
2. Click **"✓ Compliance Checker"** button
3. **What happens:**
   - ✅ PNG exports from canvas
   - ✅ Saves to `uploads/compliance_check_YYYYMMDD_HHMMSS.png`
   - ✅ Finds brand guidelines in uploads folder
   - ✅ Loads brand guidelines (txt or PDF)
   - ✅ Sends image + guidelines to Gemini AI
   - ✅ AI analyzes with YOUR system prompt
   - ✅ Returns COMPLIANT or NON-COMPLIANT

### Step 3: View Results
- **Popup appears** with:
  - ✅ **COMPLIANT** (green) or ❌ **NON-COMPLIANT** (red)
  - Full AI analysis with violations, compliant aspects, recommendations
  - Overall score
  - File details

## 🧠 AI Compliance Logic (YOUR SYSTEM):

```
1. Loads brand guidelines from uploads folder
2. Analyzes image against guidelines using Gemini 2.0
3. Uses YOUR system prompt:
   - Be LENIENT for brand identity matches
   - Focus on OVERALL brand impression
   - Mark COMPLIANT if brand represented correctly
   - Only mark NON-COMPLIANT for serious violations
4. Returns structured response:
   - COMPLIANCE STATUS
   - VIOLATIONS FOUND
   - COMPLIANT ASPECTS
   - RECOMMENDATIONS
   - OVERALL SCORE
   - SUMMARY
```

## 📁 Files in `uploads/` Folder:

```
uploads/
├── brand_guidelines_20260117_004800.pdf    ← Your guidelines
├── brand_image_20260117_004830.png         ← Brand images
└── compliance_check_20260117_004900.png    ← Export to check
```

## 🎬 Complete Flow:

```
User → Click Compliance → Export PNG → Save to uploads
                              ↓
                    Find brand_guidelines_* in uploads
                              ↓
                    Load guidelines (PDF/TXT)
                              ↓
                    Send to Gemini AI with YOUR prompt
                              ↓
                    AI analyzes: COMPLIANT or NON-COMPLIANT
                              ↓
                    Show popup with results ✅/❌
```

## 🔥 API Endpoint:

```
POST http://localhost:8000/api/compliance/compliance-check
```

**Request:** PNG image file

**Response:**
```json
{
  "success": true,
  "compliance": {
    "status": "passed" or "failed",
    "message": "✅ COMPLIANT - Image meets brand guidelines",
    "emoji": "✅",
    "compliant": true,
    "ai_analysis": "Full AI analysis text...",
    "status_line": "COMPLIANCE STATUS: COMPLIANT",
    "details": {
      "filename": "compliance_check_20260117_004900.png",
      "size_mb": 1.23,
      "resolution": "1920x1080",
      "guideline_used": "brand_guidelines_20260117_004800.pdf"
    }
  }
}
```

## ⚠️ Important Notes:

1. **Upload brand guidelines FIRST** before running compliance check
2. The system finds the **most recent** `brand_guidelines_*` file
3. Supports **PDF and TXT** guideline files
4. Gemini AI uses **YOUR exact system prompt**
5. Results show in a **beautiful popup** (green=pass, red=fail)

## 🎉 Test It:

1. Start backend: `uvicorn main:app --reload --port 8000`
2. Load add-on in Adobe Express
3. Upload brand guidelines
4. Create a design
5. Click compliance checker
6. See AI analysis popup!

## 🐛 Troubleshooting:

**"No brand guidelines found"**
- Upload guidelines first using Brand Guidelines button

**"Failed to load brand guidelines"**
- Check file is .txt or .pdf
- Check file is not corrupted

**"API Key error"**
- Gemini API key is hardcoded in compliance.py
- Replace with your own if needed

## 🎯 You're All Set!

The system now uses YOUR Gemini AI compliance logic exactly as you specified! 🚀
