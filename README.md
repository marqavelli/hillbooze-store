# HILLBOOZE Liquor Store (`Hillbooze.co.ke`) — Render Deployment Package

This folder is **100% ready to upload to GitHub and deploy on Render** as a Free Static Site.

## Folder Structure
```
hillbooze-render-deploy/
├── index.html              # Complete responsive website (84 Kenyan drinks, WhatsApp checkout, 3% discount)
├── images/                 # Drop your own stock bottle photos here (.jpg or .png)
│   └── DROP_PHOTOS_HERE.txt
├── photo-filenames.csv     # Checklist of exact filenames for all 84 drinks
└── README.md               # This deployment guide
```

## How Custom Bottle Photos Work (Zero Coding Needed!)
`index.html` is already wired to check `images/<drink-slug>.jpg` (or `.png`) **first** for every drink:
- **If you upload a photo** (e.g., `images/johnnie-walker-black-label.jpg`), Render immediately serves your real store photo to every visitor.
- **If you haven't uploaded a photo for a drink yet**, the site automatically falls back to a real online bottle photograph so your store always looks complete from Day 1.

## Step-by-Step: Deploy to Render for Free ($0/month)
1. **Unzip** this folder on your computer.
2. *(Optional)* Add any bottle photos you already have into the `images/` folder using the filenames in `photo-filenames.csv`.
3. Create a new repository on **GitHub** (e.g., `hillbooze-store`) and upload all files (`index.html`, the `images/` folder, etc.) to the root of the repository.
4. Go to [Render.com](https://render.com) → Click **+ New** → **Static Site**.
5. Connect your `hillbooze-store` GitHub repository.
6. Set:
   - **Build Command:** *(leave completely blank)*
   - **Publish Directory:** `.`
7. Click **Deploy Static Site**. Your live site will be online in ~15 seconds!
8. *(Optional)* Connect `hillbooze.co.ke` under **Settings → Custom Domains** in Render.
