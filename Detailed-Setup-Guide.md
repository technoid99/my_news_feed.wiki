# 🚀 Detailed Setup Instructions

### 1. Make Your Own Copy

- Click the green **"Use this template"** button at the top of this page.
- Choose **"Create a new repository"**.
- Give your repository a name (e.g., `my_news_feed`).
- Click **Create repository**.

✅ You now have your own personal copy!

---

### 2. Enable GitHub Pages

- In your new repository, go to **Settings**.
- Click **Pages**. (left menu)
- Under **"Build and deployment Source"**, select:
  - **Github Actions**
- Click **Save**.

✅ After a few seconds, GitHub will give you a live web link to your personal news feed!

---

### 3. Setup Your News Sources

- Go to your newly published Github Pages page (`https://your-username.github.io/your-repository-name`)
- Click Config in the top right hand corner of your main feed page
- Use the simple web form to add or remove RSS feeds.
- After making changes, **copy** the updated JSON text by clicking the copy JSON button
- Then:
  - Go to your GitHub repository
  - Click <>Code to get back to your file system
  - Click `feeds.json` or the corresponding json file you were editing in your repository file listing
  - Click the ✏️ **edit button**.
  - Delete all content in that file
  - Paste your updated feeds.json
  - Click `Commit changes...` green button.

📌 You can add more than one .json file to the feeds/ folder. Each will be included in the daily update.

✅ Now you control exactly what news you see!
   
---

### 4. How Updates Work

- Every day 8pm UTC GitHub Actions will automatically update your news feed.
- You don't need to do anything — it refreshes itself!
- Note: if you wish to update outside of this schedule got to Actions (top menu) > "Update News Feed Daily" (left menu) > Run workflow dropdown (right side) > Run workflow.

---

### 5. View Your Personal News Feed

- Visit your GitHub Pages link (found in **Settings → Pages**).
- Use the source filter, time filter and keyword filter to your liking.
- Bookmark it for quick access! (yes, even with the filters!)

✅ You can filter articles by:
- Source
- Time range (24h, 48h, 7d, or all time)
- Keyword search (supports **AND**, **OR**, and **"quoted phrases"**) eg. (grapes OR berries) AND apples -bananas

💡 Tips
- Once you've applied your filters (sources, time range, keywords), save the page as a bookmark. The filters are saved in the URL link.

---

### ⏱ Optional: Manually Refresh Your Feed

If you don’t want to wait for the daily update:

1. Go to the **Actions** tab in GitHub
2. Click `Update News Feed Daily`
3. Open the dropdown on the right and choose **Run workflow**

✅ Your feed will refresh within a minute.

