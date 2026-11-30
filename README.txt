Jia Mathur portfolio — deployment package

Files
- index.html: production-ready static website.

Deploy with Vercel
1. Sign in to https://vercel.com/ and create a new project.
2. Import a GitHub repository containing this index.html, or use Vercel's CLI to deploy this folder.
3. In Project Settings > Domains, add jiamathur.com and www.jiamathur.com.
4. At your domain registrar, add the DNS records Vercel displays. Do not guess these values; use the exact records shown in your Vercel dashboard.
5. Set jiamathur.com as the primary domain and configure www.jiamathur.com to redirect to it.

Notes
- This package does not register the domain or publish the site; those steps require access to your domain registrar and hosting account.
- The website loads Tailwind CSS and Google Fonts from their CDNs, so those services need to be reachable by visitors.
- The optional Customize Copy feature remains available, but editing mode is off by default for visitors.
