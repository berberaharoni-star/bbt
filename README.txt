Dark Search — GitHub + Netlify

This project is prepared for Netlify Functions. The .env file and node_modules are intentionally excluded.

1. Create a new GitHub repository (Private is recommended).
2. Upload the contents of this folder to the repository root, including public/, netlify/, netlify.toml, package.json, package-lock.json, and server.js. Do not upload .env or node_modules.
3. In Netlify, choose Add new project > Import an existing project > GitHub. Authorize Netlify to access the repository, select it, and deploy. The included netlify.toml sets the publish folder to public and the Functions folder to netlify/functions.
4. In the Netlify site's environment variables, create YOUTUBE_API_KEY and paste the key from your local .env file. Do not put the key in GitHub or chat.
5. Redeploy the site after setting the variable.

After linking the repository, pushes to GitHub will trigger new Netlify deploys automatically.
