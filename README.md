# 💝 Valentine's Day Special Website

A beautiful, romantic single-page website created to celebrate Valentine's Day! This interactive website features animations, games, and heartfelt messages.

## ✨ Features

### 🎨 Interactive Elements
- **Animated Floating Hearts** - Beautiful hearts floating across the screen
- **"Will You Be My Valentine?" Section** - Interactive YES/NO buttons with confetti celebration
- **Evasive NO Button** - The NO button playfully moves away when you try to hover over it!

### 📸 Content Sections
- **Memories Gallery** - Showcase your favorite photos together (6 image placeholders)
- **Love Letter** - Romantic message with typewriter animation effect
- **10 Reasons Why I Love You** - Animated cards revealing heartfelt reasons
- **Love Quiz** - 3 fun questions to test how well you know each other
- **Countdown Timer** - Live countdown to the next Valentine's Day
- **Surprise Section** - Hidden surprise message waiting to be discovered
- **Background Music Toggle** - Play/pause romantic background music

### 🎯 Technical Highlights
- ✅ **Single HTML File** - Everything in one file (HTML + CSS + JavaScript)
- ✅ **No External Dependencies** - No frameworks, no CDN, works offline
- ✅ **Mobile Responsive** - Looks great on all devices
- ✅ **Pure CSS Animations** - Smooth, performant animations
- ✅ **GitHub Pages Ready** - Optimized for static hosting

## 🚀 Live Demo

Once deployed to GitHub Pages, your site will be available at:
```
https://[your-username].github.io/[repository-name]/
```

## 📦 Deployment to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right and select **New repository**
3. Name your repository (e.g., `valentine-day-2026`)
4. Choose **Public** (required for free GitHub Pages)
5. Click **Create repository**

### Step 2: Push Your Code
Run these commands in your project directory:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit your changes
git commit -m "💝 Initial commit - Valentine's Day website"

# Add your GitHub repository as remote (replace with your URL)
git remote add origin https://github.com/[your-username]/[repository-name].git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** tab
3. Click **Pages** in the left sidebar
4. Under **Source**, select **main** branch
5. Click **Save**
6. Wait a few minutes, then visit your live site!

## 🎨 Customization Guide

### Adding Your Own Photos
Replace the emoji placeholders in the gallery section with your own images:

1. Add your images to the project folder (e.g., `photo1.jpg`, `photo2.jpg`)
2. In `index.html`, find the gallery section and replace:
```html
<div class="gallery-item">💑</div>
```
with:
```html
<div class="gallery-item">
    <img src="photo1.jpg" alt="Our memory" style="width:100%; height:100%; object-fit:cover;">
</div>
```

### Customizing the Love Letter
Edit the text in the `typeWriter()` function around line 650 in the `<script>` section.

### Changing the Reasons
Modify the 10 reason cards in the "Reasons Section" (around line 250 in the HTML).

### Adding Background Music
1. Add your music file (e.g., `romantic-song.mp3`) to the project
2. Add this before the closing `</body>` tag:
```html
<audio id="bgMusic" loop>
    <source src="romantic-song.mp3" type="audio/mpeg">
</audio>
```
3. Update the `toggleMusic()` function to control the audio element

## 🎭 Browser Compatibility

Works perfectly on:
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 💖 Made With Love

This website was crafted with pure HTML, CSS, and JavaScript - no frameworks needed! Perfect for expressing your love on Valentine's Day or any special occasion.

---

**Happy Valentine's Day! 💕**
