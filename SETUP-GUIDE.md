# Women’s STEM Learning Nexus: setup guide (all free, nothing to buy)

## A. Google Analytics 4 (free)
1. Go to https://analytics.google.com and sign in with your Google account.
2. Create an account, then a **Property** (name: Women’s STEM Learning Nexus, pick your time zone).
3. Choose **Web** as the platform. Website URL: `https://womeninstemalliance.netlify.app`. Leave **Enhanced measurement** on.
4. Copy the **Measurement ID** (looks like `G-ABC123XYZ9`).
5. Open `public/index.html` and `index.html` (both are identical) and find:
   `var GA_MEASUREMENT_ID='PASTE_YOUR_GA4_ID_HERE';`
   Replace the text inside the quotes with your ID. Save both files.
6. Publish the site (section C). Then visit your site and check Analytics > Reports > Realtime.

**Where to see your numbers (private, only you can see them):**
- Total views: Reports > Engagement > Pages and screens (Views).
- Estimated unique visitors: Reports > Acquisition > "Total users".
- Course clicks: Reports > Engagement > Events > `course_click`.
- Platform clicks (IBM, Cisco, Google...): `platform_click` event (from the platforms list), and `platform` on `course_click` for course cards.

**To see the most-clicked individual courses and platforms by name (one-time, free):**
Admin > Data display > **Custom definitions** > Create custom dimension. Create four, scope **Event**:
| Dimension name | Event parameter |
|---|---|
| Course name | `course_name` |
| Platform | `platform` |
| Subject | `subject` |
| Level | `level` |
After that, Explore > Free form: rows = Course name, values = Event count, filter Event name = `course_click`. Custom dimensions only count data collected after they are created, and may take up to 24 hours to appear.

## B. Google Search Console (free)
1. Go to https://search.google.com/search-console and sign in.
2. Add property > **URL prefix** > `https://womeninstemalliance.netlify.app/`.
3. Verify: easiest is **Google Analytics** (same Google account, after step A is live). Alternative: HTML tag, which needs a `<meta name="google-site-verification" ...>` line added inside `<head>`.
4. Sitemaps > enter `sitemap.xml` > Submit.
5. URL Inspection > paste your address > **Request indexing**.
New sites usually take a few days to a few weeks to appear in Google.

## C. Publish on your existing Netlify site
Your site name and address stay the same.
- **If connected to GitHub:** replace the files in your repository with this project's files and commit. Netlify rebuilds automatically.
- **If you deploy manually:** Netlify > your site > **Deploys** > drag the **`public` folder** (not the zip) onto the deploy box. If it requires the whole project, drag the unzipped project folder; `netlify.toml` already publishes `public`.
Then open the site, and confirm the paragraph under "Explore Free Online STEM Courses" is gone.

## Free limits and cost
- **Google Analytics 4 (standard):** free, no payment needed. Standard properties have data-retention settings (up to 14 months for event data) and report-sampling limits that matter mainly at very large scale; a small site is unaffected.
- **Google Search Console:** free, no limits that affect this site.
- **Netlify Free plan:** you already use it. It includes monthly bandwidth/build allowances. This site is static with no build steps, so it uses very little. Netlify may pause a site if allowances are exceeded on the free plan, but nothing in this update increases usage meaningfully, and no purchase is required.
- No logins, accounts, subscriptions or paid add-ons are needed for visitors or for this setup.

## Privacy note
GA4 uses cookies and does not store full IP addresses. If you have many visitors from the EU/UK or other regions with cookie-consent laws, consider adding a consent notice later. I did not add one so the design stays unchanged.
