# 813 Creative website

Independent parent-company website for 813 Creative LLC. Separate source, domain, and Render Static Site from the EchoZero public homepage and member portal. No cross-links or shared application dependencies.

## Source and preview

Edit `dist/index.html` and `dist/styles.css`. Native HTML details/summary elements expand project rows, with no JavaScript. Only local fonts and favicon are used. Run `npm run dev` or `python3 -m http.server 8130 --bind 127.0.0.1 --directory dist`.

The previous elaborate draft is archived locally outside this repository. `.openai/` retains old Sites registration locally for reference only and is ignored by Git. This site is deployed to Render, not ChatGPT Sites.

## Deployment

Production: https://813creative.net/

Render: https://eight13-creative-website.onrender.com/

The independent Render Static Site uses branch `main`, build command `echo "Static files ready"`, and publish directory `dist`, in My Workspace. Keep it independent from Speed Of Light Labs. Public Git URL connections may require Manual Deploy > Deploy latest commit; verify deployment after pushing.

The production homepage uses a canonical URL and sitemap for 813creative.net. Privacy and error pages remain noindex. No secrets, database, authentication, analytics, or forms are needed. Contact uses mailto:griffin@813creative.net.

## Project content and media

Selected artist and project credits are supported by completed-work records reviewed privately. Public copy distinguishes artist/project experience from direct client relationships. Never commit invoices, correspondence, internal production documents, or private source links.

Project media uses links to matching official artist or event pages. The site does not copy or hotlink third-party photographs, embed players, or load external tracking scripts. Gallery/video availability remains under each publisher’s control. Only add locally hosted photos after establishing publication rights and credits.

## DNS and costs

Do not change nameservers or any email/verification record. Capture complete current Squarespace DNS settings, specify exact web-only changes, then obtain the user's cutover approval. Domain registration and Google mail stay separate from Render hosting. Static sites have no base compute fee, but share workspace bandwidth/build limits and custom-domain allowances; do not assume all domains are free.
