# 813 Creative website

Independent parent-company website for 813 Creative LLC. Separate source, domain, and Render Static Site from the EchoZero public homepage and member portal. No cross-links or shared application dependencies.

## Source and preview

Edit `dist/index.html` and `dist/styles.css`. Native HTML details/summary elements expand project rows, with no JavaScript. Only local fonts and favicon are used. Run `npm run dev` or `python3 -m http.server 8130 --bind 127.0.0.1 --directory dist`.

The previous elaborate draft is archived locally outside this repository. `.openai/` retains old Sites registration locally for reference only and is ignored by Git. This site is deployed to Render, not ChatGPT Sites.

## Deployment

Create a separate Render Static Site from this repository, branch `main`, build command `echo "Static files ready"`, publish directory `dist`. Use the existing My Workspace account but keep the service independent from Speed Of Light Labs. Start on the temporary onrender.com address. Public Git URL connections may require Manual Deploy > Deploy latest commit; verify deployment after pushing.

Staging pages are marked noindex. Only remove the homepage noindex and add canonical/production sitemap after an approved domain launch. No secrets, database, authentication, analytics, or forms are needed. Contact uses mailto:griffin@813creative.net.

## Project content and media

Project labels and descriptions were retained from the existing draft: Noah Kahan, Phil Wickham, and Red Bull. Detailed credits and approved photos/video URLs still need confirmation. The initial staging version has text-only expandable rows; there are no invented project photos, placeholder video controls, or concept images presented as client work.

Prefer direct official video page links. Third-party photo hotlinks can expire, change, or be blocked; only use stable permitted URLs. Approved photo copies can instead live in dist/assets with this small site. User approval of media rights and project attribution is needed before adding new media.

## DNS and costs

Do not change nameservers or any email/verification record. Capture complete current Squarespace DNS settings, specify exact web-only changes, then obtain the user's cutover approval. Domain registration and Google mail stay separate from Render hosting. Static sites have no base compute fee, but share workspace bandwidth/build limits and custom-domain allowances; do not assume all domains are free.
