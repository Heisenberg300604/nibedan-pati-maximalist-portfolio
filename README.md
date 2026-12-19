# Nibedan Pati - Portfolio Website

A personal **alternative, maximalist portfolio** website showcasing projects, experience, and skills in full-stack and mobile development.

> **Note:** This is an alternative version of my main portfolio at [nibedanpati.com](https://nibedanpati.com). This portfolio emphasizes a comprehensive, maximalist approach to showcasing all my work and projects.

## 🚀 Projects (23 Total)

**Web Applications (16)**
- PustakHub - Cross-platform book marketplace
- Taply - Digital business card platform with QR codes
- Linkhouse — Link-in-Bio Platform
- PrepPilot — Study Workspace for Aspirants
- LockIn — Commitment-Based Habit Tracker
- SyncD — Real-Time Collaborative Music Listening
- OffScript — Speaking Practice Platform
- CodeSprint — Typing Practice for Developers
- Recap — AI Study Companion
- BudgetMap — Expense Tracker
- Signal-X — AI Traffic Management
- Flox — Social Media Platform
- Zap-URL — URL Shortening Service
- EchoChat — Real-time Communication
- Athleto — Empowering Athletes
- Travello — Gamified Tourism

**Additional Projects**
- Eventix — Event Booking Platform
- JetIntel — Aviation Intelligence
- Double Agent — Browser Spy Shooter (Game)
- Bharat Rail Simulator — Indian Railways in 3D (Game)
- TimeScope — Browser Screen-Time Extension
- create-expo-starter — NPM Package
- ProtoSearch — Search Engine

## 📁 Project Structure

```
nibedan-pati-maximalist-portfolio/
├── index.html              # Main portfolio page
├── assets/                 # Images and static files
│   └── projects/          # Project thumbnails
├── css/                   # Stylesheets
├── js/                    # JavaScript files
├── README.md              # This file
├── .gitignore             # Git ignore rules
├── wrangler.toml          # Cloudflare Pages config
└── .github/workflows/     # GitHub Actions workflows
```

## 🛠️ Setup Instructions

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/Heisenberg300604/nibedan-pati-maximalist-portfolio.git
   cd nibedan-pati-maximalist-portfolio
   ```

2. **Start a local server** (Python)
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`

3. **Or use Node.js server**
   ```bash
   npm install -g http-server
   http-server
   ```

## 🚀 Deployment to Cloudflare Pages

### Option 1: Using GitHub Integration (Recommended)

1. **Create a GitHub repository**
   - Go to [GitHub](https://github.com/new)
   - Create a new repo: `nibedan-pati-maximalist-portfolio`
   - Choose public

2. **Push code to GitHub**
   ```bash
   git remote add origin https://github.com/Heisenberg300604/nibedan-pati-maximalist-portfolio.git
   git branch -M main
   git add .
   git commit -m "Initial maximalist portfolio commit"
   git push -u origin main
   ```

3. **Connect to Cloudflare Pages**
   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com)
   - Select "Pages" → "Create a project"
   - Connect your GitHub account
   - Select `nibedan-pati-maximalist-portfolio` repo
   - Build settings:
     - **Framework preset:** None
     - **Build command:** (leave empty - static site)
     - **Build output directory:** `/` (root)
   - Click "Save and Deploy"

4. **Custom Domain** (Optional)
   - In Cloudflare Pages settings, add your custom domain
   - Update your domain's nameservers to Cloudflare (if needed)

### Option 2: Direct Upload with Wrangler

If you prefer using Wrangler CLI:

1. **Install Wrangler**
   ```bash
   npm install -g wrangler
   ```

2. **Login to Cloudflare**
   ```bash
   wrangler login
   ```

3. **Deploy**
   ```bash
   wrangler pages deploy . --project-name=nibedan-pati-maximalist-portfolio
   ```

## 📝 Adding Your Project Images

1. Add project images to `assets/projects/`
2. Update `index.html` to reference these images
3. Add project descriptions and details
4. Commit and push changes

Example:
```html
<div class="project-card">
  <img src="assets/projects/pustakhub.webp" alt="PustakHub">
  <h3>PustakHub</h3>
  <p>500+ downloads. Cross-platform book marketplace...</p>
</div>
```

## 🔗 Important Links

- **Portfolio:** https://nibedanpati.com
- **GitHub:** https://github.com/Heisenberg300604
- **LinkedIn:** https://www.linkedin.com/in/nibedan-pati-2139b3277/
- **Email:** nibedanpati@gmail.com

## 📄 License

This project is personal portfolio website and is provided as-is.

## 🤝 Contact

For inquiries or collaboration, feel free to reach out:
- Email: nibedanpati@gmail.com
- LinkedIn: Nibedan Pati

---

**Last Updated:** December 19, 2026
