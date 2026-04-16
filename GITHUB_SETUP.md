GitHub Pages setup for your new site

1. Create a GitHub account if needed.
2. Create a new PUBLIC repository.
   - Easiest option for a personal root site: username.github.io
   - Alternative: any public repository name, such as academic-site

3. Upload these files to the repository root:
   - index.html
   - .nojekyll

4. Enable GitHub Pages
   - Open the repository
   - Go to Settings > Pages
   - Under Build and deployment, choose Deploy from a branch
   - Select branch: main
   - Select folder: /(root)
   - Save

5. Wait for GitHub Pages to publish.
   - GitHub looks for index.html at the top level of the publishing source.
   - Public repositories can publish static files with GitHub Pages.

6. Your default site URL will be one of these:
   - https://USERNAME.github.io/    if the repository is username.github.io
   - https://USERNAME.github.io/REPOSITORY/   for any other repository name

Custom domain setup

7. Buy your new domain.
8. In GitHub repository Settings > Pages, enter your custom domain and save.
   - GitHub says you should add the custom domain in GitHub before configuring DNS.
   - Saving the custom domain may create a CNAME file automatically when publishing from a branch.

9. DNS records at your domain registrar

If using the apex domain (example.com), create these A records for @:
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

Optional IPv6 AAAA records for @:
- 2606:50c0:8000::153
- 2606:50c0:8001::153
- 2606:50c0:8002::153
- 2606:50c0:8003::153

Also create a CNAME record for www:
- Host: www
- Value: USERNAME.github.io

GitHub recommends setting up the www subdomain alongside the apex domain, and GitHub Pages can redirect between them when configured correctly.

10. Back in GitHub Pages settings
   - Wait for DNS check to succeed
   - Enable Enforce HTTPS when it becomes available
   - DNS changes can take up to 24 hours to propagate

Important notes
- Do not use wildcard DNS records like *.example.com.
- GitHub Pages supports static files only, not server-side languages.
- If you use a repository that is not username.github.io, the custom domain can still point to it once configured in Pages settings.

Recommended path for you
- Create a repository named username.github.io if you want the cleanest setup.
- Upload index.html and publish it.
- After you buy the domain, tell me the exact domain name and your GitHub username, and I can tell you the precise DNS values to enter.
