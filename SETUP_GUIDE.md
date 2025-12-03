# 🚀 Complete Setup Guide - Nuit de la Traversée 2026

## Part 1: Create Telegram Bot (10 minutes)

### Step 1: Create Bot
1. Open Telegram
2. Search for **@BotFather**
3. Send: `/newbot`
4. Name: `Nuit de la Traversée Bot`
5. Username: `NuitTraversee2026Bot` (must end in 'bot')
6. **SAVE YOUR BOT TOKEN** (e.g., `1234567890:ABCdefGHI...`)

### Step 2: Get Chat ID
1. Message your bot (send any text)
2. Visit: `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
3. Find `"chat":{"id":` followed by a number
4. **SAVE YOUR CHAT ID** (e.g., `123456789`)

## Part 2: Upload to GitHub (15 minutes)

### Option A: GitHub Website (Easiest)
1. Go to [github.com](https://github.com)
2. Click **"+"** → **"New repository"**
3. Name: `nuit-traversee-2026`
4. Click **"Create repository"**
5. Click **"uploading an existing file"**
6. Drag ALL files from the folder
7. Click **"Commit changes"**

### Option B: Git Command Line
```bash
cd nuit-de-la-traversee-2026
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/nuit-traversee-2026.git
git branch -M main
git push -u origin main
```

## Part 3: Deploy to Vercel (10 minutes)

### Step 1: Import Project
1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. Click **"Add New..."** → **"Project"**
4. Find `nuit-traversee-2026`
5. Click **"Import"**

### Step 2: Add Environment Variables ⚠️ IMPORTANT
**Before clicking Deploy:**

1. Scroll to **"Environment Variables"**
2. Add first variable:
   - Name: `TELEGRAM_BOT_TOKEN`
   - Value: Your bot token
   - Select: All environments
   - Click **"Add"**
3. Add second variable:
   - Name: `TELEGRAM_CHAT_ID`
   - Value: Your chat ID
   - Select: All environments
   - Click **"Add"**

### Step 3: Deploy
1. Click **"Deploy"**
2. Wait 1-2 minutes
3. Click **"Visit"** to see your site

## Part 4: Test (5 minutes)

1. Visit your Vercel URL
2. Fill out the form
3. Submit
4. Check Telegram for notification
5. Verify success message appears

## 🎨 Design Features

Your site now includes:
- ✨ Dramatic blue-to-red gradient sweep
- 🎭 Elegant script "Nuit" typography
- 🌟 Bold "TRAVERSÉE" with gradient
- 🇷🇺 Animated Russian flag
- ⭕ Decorative circular elements
- 💎 Premium frosted glass form
- 📱 Fully responsive design

## 🐛 Troubleshooting

### Telegram not working?
1. Verify bot token in Vercel settings
2. Verify chat ID is correct
3. Make sure you messaged the bot first
4. Check Vercel function logs

### Form not submitting?
1. Check browser console (F12)
2. Verify API endpoint is `/api/register`
3. Check Vercel deployment logs

### Design looks wrong?
1. Clear cache (Ctrl+Shift+R)
2. Check if CSS file loaded
3. Verify all files uploaded correctly

## 📱 Share Your Site

- Create short URL: [bit.ly](https://bitly.com)
- Generate QR code: [qr-code-generator.com](https://www.qr-code-generator.com/)
- Share directly on social media

---

**Que Dieu vous bénisse! 🙏✨**

*Impact Centre Chrétien - Nuit de la Traversée 2026*
