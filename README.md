# Sai Tejas portfolio: hosting guide (Vercel)

## What is in this folder
- index.html : the whole portfolio (photos, music and the hosting clip are inside it)
- favicon.png, favicon-32.png, apple-touch-icon.png : the tab and phone icons (your logo)
- og-image.png : the picture shown when the link is shared on WhatsApp, LinkedIn and similar
- api/visits.js : the visitor counter (works once you connect a free database in step 5)

## Step 1. Put the files on GitHub
1. Unzip this package on your computer.
2. Go to github.com and sign in (account: SaiTejasds05).
3. Click the + at the top right, then New repository. Name it `portfolio`. Public or private both work. Click Create repository.
4. Click "uploading an existing file". Drag in index.html, the four .png files and the `api` folder. If the folder will not drag in, click "creating a new file" instead, type `api/visits.js` as the name, and paste the contents of visits.js.
5. Click Commit changes.

## Step 2. Deploy on Vercel
1. Go to vercel.com and choose Sign up, then Continue with GitHub.
2. Click Add New, then Project, and import the `portfolio` repository.
3. Leave the settings as they are (Framework Preset: Other). Click Deploy.
4. After about a minute you get a web address like portfolio-abc123.vercel.app. Open it and test.

## Step 3. Set the share image address
Link previews need your real address.
1. In your GitHub repository, open index.html and click the pencil icon to edit.
2. Press Ctrl+F and search for YOUR-SITE.vercel.app. It appears twice, in og:url and og:image.
3. Replace both with your real Vercel address (for example portfolio-abc123.vercel.app), keeping the https:// in front and the rest of each line unchanged.
4. Click Commit changes. Vercel redeploys by itself in about a minute.

## Step 4. Optional: a shorter address
In Vercel open your project, then Settings, then Domains. You can add a free name like saitejas.vercel.app if it is available, or connect a domain you buy later. If you change the address, repeat Step 3.

## Step 5. Turn on the visitor counter
1. In your Vercel project open the Storage tab.
2. Choose Create Database, pick Upstash (Redis) from the marketplace list, choose the free plan, and connect it to your portfolio project for all environments.
3. Go to Deployments, open the three dots on the latest deployment, and click Redeploy.
4. Open your site. A VISITS number appears at the bottom, and it goes up by one on every page load or refresh, yours included.

## Step 6. Test
- The tab shows your logo.
- Tapping the clapperboard plays the clap, the curtains open and the music fades in.
- Reel and podcast cards open Instagram and YouTube, and the Email, WhatsApp and LinkedIn entries open.
- Open yoursite/api/visits in a browser. You should see something like {"count":12}. If you see "not connected yet", Step 5 is not finished.
- Share the link on WhatsApp to check the preview image. Apps remember old previews, so test with a fresh message.

## Changing things later
Edit index.html in GitHub (pencil icon), commit, and Vercel updates the site by itself. Or ask Claude for a new index.html and upload it over the old one.

## Good to know
- The visitor count includes your own visits and refreshes, as you asked. It does not tell visitors apart.
- Vercel's free plan has terms about personal versus commercial use. A portfolio is normally fine, but check their current terms if you plan to take paid bookings through the site.
- Vercel's screens change now and then. If a button has a slightly different name, pick the closest match.
