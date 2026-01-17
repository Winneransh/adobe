# Upload System Guide - Content Publisher Add-on

## 📁 System Overview

This add-on features a complete file upload and export system that saves all files to the `uploads/` folder.

## 🚀 Quick Start

### 1. Start the Backend Server

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The server will be available at `http://localhost:8000`

### 2. Load the Add-on in Adobe Express

Follow Adobe Express add-on development instructions to load the add-on from the `src/` folder.

## 🎯 Features

### 1. **✓ Compliance Checker** (Export Canvas as PNG)
- **What it does**: Exports the current Adobe Express canvas as PNG
- **Process**:
  1. Checks if Adobe SDK is ready
  2. Verifies export permissions
  3. Creates PNG rendition of current page
  4. Downloads PNG to user's device
  5. Automatically uploads PNG to backend `uploads/` folder
- **File naming**: `compliance_check_YYYYMMDD_HHMMSS.png`

### 2. **📎 Brand Image** (Upload Image Files)
- **What it does**: Allows users to upload brand image files
- **Accepted formats**: All image formats (PNG, JPG, SVG, etc.)
- **Process**:
  1. User clicks button → File picker opens
  2. User selects image file
  3. File is uploaded to backend
  4. Saved in `uploads/` folder with timestamp
- **File naming**: `brand_image_YYYYMMDD_HHMMSS.[ext]`

### 3. **+ Brand Guidelines** (Upload Document Files)
- **What it does**: Allows users to upload brand guideline documents
- **Accepted formats**: PDF, DOC, DOCX, TXT
- **Process**:
  1. User clicks button → File picker opens
  2. User selects document file
  3. File is uploaded to backend
  4. Saved in `uploads/` folder with timestamp
- **File naming**: `brand_guidelines_YYYYMMDD_HHMMSS.[ext]`

### 4. **© Copyrighter** (Coming Soon)
- Placeholder for copyright checking functionality

## 📡 API Endpoints

### Health Check
```
GET http://localhost:8000/api/health
```

### Upload Brand Image
```
POST http://localhost:8000/api/upload/brand-image
Content-Type: multipart/form-data
Body: file (image file)
```

### Upload Brand Guidelines
```
POST http://localhost:8000/api/upload/brand-guidelines
Content-Type: multipart/form-data
Body: file (document file)
```

### Save Compliance Export PNG
```
POST http://localhost:8000/api/upload/compliance-export
Content-Type: multipart/form-data
Body: file (PNG blob)
```

### List All Uploads
```
GET http://localhost:8000/api/uploads/list
```

## 🎨 User Experience Flow

### Brand Image Upload Flow:
1. User clicks "📎 Brand Image" button
2. File picker opens (filtered to images only)
3. User selects image
4. Button shows processing animation (pulse effect)
5. File uploads to backend
6. Success notification appears
7. File saved as `brand_image_[timestamp].[ext]`

### Brand Guidelines Upload Flow:
1. User clicks "+ Brand Guidelines" button
2. File picker opens (filtered to PDF, DOC, DOCX, TXT)
3. User selects document
4. Button shows processing animation
5. File uploads to backend
6. Success notification appears
7. File saved as `brand_guidelines_[timestamp].[ext]`

### Compliance Check Flow:
1. User clicks "✓ Compliance Checker" button
2. SDK status is verified
3. Export permissions are checked
4. PNG rendition is created from canvas
5. PNG downloads to user's device
6. PNG is also uploaded to backend
7. Success notification appears
8. File saved as `compliance_check_[timestamp].png`

## 🔧 Technical Details

### Frontend (src/index.js)
- Uses native browser File API for file selection
- FormData for multipart/form-data uploads
- Fetch API for HTTP requests
- Visual feedback with processing states
- Notification system for user feedback

### Backend (backend/main.py)
- FastAPI framework
- File upload handling with UploadFile
- Automatic file naming with timestamps
- CORS enabled for local development
- Path-based file storage in `../uploads/`

### File Storage (uploads/)
- All files stored with timestamps
- Prevents file overwrites
- .gitignore configured to exclude uploaded files
- README.md documents the folder structure

## 🎭 Visual Indicators

### SDK Status Badge (Bottom-Right Corner)
- 🟠 **"⏳ SDK Loading..."** - SDK is initializing
- 🟢 **"✓ SDK Ready"** - SDK ready, features available
- 🔴 **"✗ SDK Error"** - SDK failed to load

### Button States
- **Normal**: White background, purple border
- **Hover**: Purple tint, lift animation
- **Processing**: Pulsing icon, disabled state
- **Active**: Purple border highlight

### Notifications (Top-Center)
- 🔵 **Info**: Purple background
- 🟢 **Success**: Green background
- 🟠 **Warning**: Orange background
- 🔴 **Error**: Red background

## 🛠️ Troubleshooting

### Backend not receiving files?
- Ensure backend server is running on port 8000
- Check CORS settings in `backend/main.py`
- Verify uploads folder exists and has write permissions

### Adobe SDK not ready?
- Wait for green "✓ SDK Ready" badge
- Check browser console for SDK errors
- Ensure add-on is loaded properly in Adobe Express

### File uploads failing?
- Check network tab in browser dev tools
- Verify backend URL is correct (localhost:8000)
- Check backend logs for errors
- Ensure `python-multipart` is installed

## 📝 Notes

- Files are named with timestamps to prevent overwrites
- Backend runs on port 8000 by default
- All uploads are logged in the console
- File size limits can be configured in backend
- Export permissions are checked for collaborative workflows

## 🔒 Security Considerations

- Currently configured for local development only
- CORS allows all origins (change for production)
- No authentication implemented
- File upload size limits should be added for production
- File type validation is basic (improve for production)

## 🚧 Future Enhancements

- [ ] Add file size limits
- [ ] Implement file type validation
- [ ] Add thumbnail generation for images
- [ ] Create file management UI
- [ ] Add authentication
- [ ] Implement file deletion
- [ ] Add download endpoints
- [ ] Create file preview functionality
