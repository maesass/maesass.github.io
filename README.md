# Time Machine Portfolio

A 3D interactive portfolio website built with Three.js featuring a starfield background and navigable panels.

## Features
- 3D starfield background
- Smooth camera transitions between panels
- Image textures on panels
- Responsive design

## Local Development
```bash
# Start local server
python3 -m http.server 8000

# Open in browser
open http://localhost:8000
```

## Deployment Options

### Netlify (Recommended)
1. Go to [netlify.com](https://netlify.com)
2. Drag the entire project folder to deploy
3. Get instant live URL

### GitHub Pages
1. Create GitHub repository
2. Upload all files
3. Enable Pages in repository settings

### Vercel
1. Go to [vercel.com](https://vercel.com)
2. Upload project folder
3. Get instant deployment

## File Structure
```
├── index.html          # Main HTML file
├── images/
│   ├── MaeSassRoots_converted.jpg  # Portfolio image
│   └── MaeSassRoots.HEIC          # Original HEIC file
└── README.md           # This file
```

## Notes
- Images must be served via HTTP (not file://) due to CORS restrictions
- Original HEIC files converted to JPEG for web compatibility
- Three.js loaded from CDN for easy deployment
