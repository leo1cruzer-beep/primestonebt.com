# Website (static, no build step)

Files: `index.html` (the whole site), `CNAME` (the domain for GitHub Pages), `.nojekyll`.

## Put it online with GitHub Pages
1. On github.com create a new public repository, e.g. `primestonebt-site`.
2. Upload all files from this zip (Add file -> Upload files), including `CNAME` and `.nojekyll`. Commit.
3. Settings -> Pages -> Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`. Save.
4. At your domain registrar, DNS for primestonebt.com:
   - 4 x `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www` -> `<your-github-username>.github.io`
5. Back in Settings -> Pages: Custom domain shows primestonebt.com. When the check passes, tick "Enforce HTTPS".

## Before going public
- The "Request a demo" form does not send anything yet. Connect it to an email form service or replace it with your WhatsApp/email.
- Prices are suggested launch prices; change them in the PLANS list near the end of index.html.
