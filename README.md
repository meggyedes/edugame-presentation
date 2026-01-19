# Milo van Zee - Presentation

An educational biology game presentation for children aged 9-12.

## 🚀 Netlify Deployment Instructions

### Option 1: Deploy via Netlify Dashboard (Recommended)

1. Go to [Netlify](https://www.netlify.com/) and sign in
2. Click "Add new site" → "Import an existing project"
3. Choose "Deploy with GitHub"
4. Select the repository: `meggyedes/edugame-presentation`
5. Configure build settings:
   - **Build command:** Leave empty (no build needed)
   - **Publish directory:** `.` (current directory)
6. Click "Deploy site"

Your presentation will be live at: `https://[your-site-name].netlify.app`

### Option 2: Deploy via Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

## 📱 Responsive Design

The presentation now includes:
- ✅ Compact design for smaller screens
- ✅ Mobile and tablet optimized layouts
- ✅ Responsive font sizes using clamp()
- ✅ Improved spacing and padding
- ✅ Better navigation on touch devices

## 🎯 Features

- 13 interactive slides
- Keyboard navigation (← →)
- Progress bar and slide counter
- Smooth animations
- Fully responsive design

## 🔧 Files Included

- `index.html` - Main presentation file (Netlify entry point)
- `presentation.html` - Original presentation file
- `netlify.toml` - Netlify configuration
- `_redirects` - Netlify redirect rules
- `Class_diagram.svg` - Class diagram image

## 📖 Usage

- **Next slide:** Press `→` or `Space` or click "Next →"
- **Previous slide:** Press `←` or click "← Previous"
- **Direct navigation:** Use the slide counter to track progress

## 🎨 Customization

To modify the presentation:
1. Edit `index.html` or `presentation.html`
2. Commit and push changes to GitHub
3. Netlify will automatically redeploy

## 📝 Notes

- The presentation is optimized for desktop, tablet, and mobile devices
- All slides are responsive and will adapt to screen size
- Images should be placed in the same directory as the HTML file

