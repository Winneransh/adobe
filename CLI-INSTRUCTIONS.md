# Using Adobe Express CLI

## Option 1: Direct Loading (Recommended for Simple Add-ons)

1. Open https://new.express.adobe.com/
2. Click Add-ons (🧩) → "Add your add-on" (at bottom)
3. Select the folder: `c:\Users\rupes\Downloads\add on`
4. Your add-on loads instantly!

## Option 2: CLI Development Server (For Complex Projects)

The Adobe CLI is useful for:
- Auto-reload on file changes
- Advanced debugging
- Build processes
- TypeScript compilation

### To use CLI later:

1. **Create a proper CLI project:**
   ```bash
   npx @adobe/create-ccweb-add-on my-addon
   ```

2. **Choose a template:**
   - Select "javascript" for basic projects
   - Or "javascript-with-document-sandbox" for document manipulation

3. **Start development:**
   ```bash
   cd my-addon
   npm start
   ```

## Current Project Status

Your current add-on is CLI-ready but doesn't require a build process since it uses:
- Plain HTML/CSS/JavaScript
- CDN-based Spectrum Web Components
- Direct SDK import from Adobe's CDN

**This is perfect for learning and simple add-ons!**

## Next Steps

### To add build tools later:
1. Add webpack configuration
2. Install Spectrum WC packages locally: `npm install @spectrum-web-components/button @spectrum-web-components/theme`
3. Use the CLI templates as reference

### To add document manipulation:
1. Create `src/sandbox/code.js`
2. Add to manifest.json:
   ```json
   "documentSandbox": "sandbox/code.js"
   ```
3. Implement communication between UI and sandbox

## Resources

- [CLI Documentation](https://developer.adobe.com/express/add-ons/docs/guides/getting_started/local_development/dev_tooling/)
- [Project Templates](https://developer.adobe.com/express/add-ons/docs/guides/getting_started/addon-project-anatomy/)
- [Code Samples](https://github.com/AdobeDocs/express-add-on-samples)
