# 🧭 Oru Trip Pokam
### *"Shall We Go on a Trip?"*

> **Discover Hidden Places. Find Travel Partners. Explore India Together.**

A community-driven travel platform connecting travelers across India. Built entirely with HTML, CSS, and JavaScript — no frameworks, no build tools, deployable on GitHub Pages in minutes.

---

## 🌏 Live Website

🔗 [orutrippokamundo.co.in](https://orutrippokamundo.co.in)

---

## ✨ Features

### 🗺️ Explore Indian States
- All 28 States + 8 Union Territories listed as interactive cards
- Click any state to view and add **Tourist Spots**
- Each spot includes: name, category, location, description, travel info, and photo
- Spot count badge shown on each state card

### 🌟 Hidden Gems
- Community-contributed secret destinations from across India
- Add a gem with: place name, state, category, description, and **photo upload**
- Categories: Nature, Heritage, Adventure, Food, Offbeat, Beach, Mountains

### 🤝 Travel Partners
- Browse traveler profiles looking for companions
- Add your own profile with travel style, destination, bio, and contact info
- **Connect** button to reach out to fellow travelers

### 🗺️ Trip Plans
- Create and browse community trip plans
- Each trip includes: destination, dates, traveler count, description
- **Map / Location link** — paste any Google Maps link
- **Organiser contact info** — phone, email visible on the card
- **"Contact as Travel Partner"** — send a message directly to the trip organiser
- **"I'm Interested"** button for quick expressions of interest
- Open/Closed status for partner slots

### 📸 Travel Stories
- Share travel experiences with **photo uploads from your device**
- Add travel tips alongside your story
- Displayed as beautiful quote cards with author info

### 🔐 User Authentication
- **Sign Up** — create a free account
- **Login** — secure email + password login
- **Forgot Password / Reset** — password reset flow
- Logged-in user shown in navbar with avatar and logout option
- Session persists across page refreshes

### 💾 Data Persistence
- All user-added content saved via **localStorage**
- Survives page refresh and browser restarts
- No backend required

---

## 🚀 Deployment (GitHub Pages)

### Publish the extracted website

1. Extract the ZIP. You should see index.html, the assets folder, the 36 state and union territory JSON files, the combined JSON file, .nojekyll and CNAME together.
2. In GitHub Desktop, clone or open the existing website repository and select its publishing branch. Copy the entire contents of the extracted folder into the repository root. Keep the existing .git directory.
3. Review the changed files, commit the update and click **Push origin**.
4. In the repository on GitHub, open **Settings → Pages**. Choose **Deploy from a branch**, the branch you just pushed (usually main), and **/ (root)**. Save and wait for the Pages deployment to complete.
5. On the live site, open Andhra Pradesh and choose Borra Caves. The card and detail view should show the same cave, with a source link in the detail view.

The ZIP is a transport file. GitHub Pages serves the extracted site files. The included CNAME uses orutrippokamundo.co.in. The GitHub web uploader accepts up to 100 files per batch, so GitHub Desktop is simpler for this photo collection.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [GitHub file upload limits](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

---

## ⚠️ Common Deployment Issues

| Problem | Fix |
|--------|-----|
| 404 File not found | Make sure `index.html` is in the root folder, not inside a subfolder |
| Blank white page | Clear browser cache and hard reload (Ctrl+Shift+R) |
| Wrong file name | File must be named exactly `index.html` (all lowercase) |
| Pages not enabled | Go to Settings → Pages and set source branch to `main` |
| Custom domain not working | DNS changes can take up to 24–48 hours to propagate |

---

## 🛠️ Tech Stack

| Technology | Usage |
|-----------|-------|
| HTML5 | Structure and layout |
| CSS3 | Styling, animations, responsive design |
| Vanilla JavaScript | All interactivity and logic |
| localStorage | Client-side data persistence |
| FileReader API | Photo uploads from device |
| Google Fonts | Fraunces (headings) + Nunito (body) |

---

## 📁 Project Structure

The root contains index.html, the catalogues, CNAME and .nojekyll. The assets folder contains the image files, photo register, credits and offline catalogue. The photo-coverage.csv file lists the photo each spot displays and links to the original source. Extract and upload these files together. No build command is required.

---

## 📱 Responsive Design

- ✅ Mobile-first layout
- ✅ Works on all screen sizes (phone, tablet, desktop)
- ✅ Touch-friendly buttons and modals
- ✅ Hamburger menu on mobile

---

## 🔮 Planned Features

- [ ] Firebase backend for real-time data sync across devices
- [ ] Image hosting via Cloudinary
- [ ] Email notifications for trip partner requests
- [ ] Search and filter destinations
- [ ] User profile pages
- [ ] Rating and review system for destinations

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*© 2026 Oru Trip Pokam Undo — Discover Hidden Places. Find Travel Partners. Explore India Together.*
