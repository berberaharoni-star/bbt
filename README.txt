Dark Search — Netlify deployment folder

This project folder is prepared for Netlify. The .env file and node_modules are intentionally excluded.

1. In Netlify, choose Add new project > Deploy manually and upload this folder (or connect a Git repository containing it).
2. In the new site's environment variables, add YOUTUBE_API_KEY and paste the key from your local .env file. Do not paste the key into chat or commit it to Git.
3. Redeploy after saving the variable.

The site uses a Netlify Function for the YouTube API. If a drag-and-drop deployment treats this as static files and does not build the function, deploy this folder through a Git repository or the Netlify CLI instead.
