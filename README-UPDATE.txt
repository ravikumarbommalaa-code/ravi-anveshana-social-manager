PWA INSTALL UPDATE FOR RAVI ANVESHANA

Upload/replace these files in the ROOT of your existing GitHub repository:
- manifest.webmanifest (replace existing)
- sw.js (replace existing)
- icon-192.png (new)
- icon-512.png (new)

Keep index.html in the repository root. It already links manifest.webmanifest and registers sw.js.
After committing:
1. Wait for GitHub Pages to redeploy.
2. Open the website in Chrome, reload it, and wait a few seconds.
3. Chrome menu > Install app / Add to Home screen.
If Chrome still offers only shortcut, clear the site cache or try Chrome > Settings > Site settings > Storage > clear this site's data, then reopen the URL.

This update improves PWA install metadata; Chrome/device policies may still vary.
This does not add live social publishing. Meta/YouTube API and secure backend are still required.
