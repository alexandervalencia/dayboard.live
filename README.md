# dayboard.live

The website behind Dayboard's invite links. It is plain files, served by GitHub Pages.

- `.well-known/apple-app-site-association` tells an iPhone that links under
  `https://dayboard.live/join/` belong to the Dayboard app
  (`66KC7PPJA4.com.alexvalencia.dayboard`). The app names this site in its Associated
  Domains (`applinks:dayboard.live`). Apple's servers read the file within a day of a
  change, and a phone looks again about once a week.
- `404.html` answers every address with no file of its own. For an invite link opened
  where the app is not installed, it shows the code to type into the app.
- `index.html` is the home page.
- `CNAME` names the site's address for GitHub Pages. `.nojekyll` makes GitHub Pages serve
  the `.well-known` folder as it is.

An invite link is `https://dayboard.live/join/<code>`: eight characters, used once, good
for a week. The code is in the address, so it reaches GitHub's servers when the page is
opened in a browser.

The file Apple reads must be reachable over HTTPS with no redirect, so the site's address
is `dayboard.live` itself, not `www.dayboard.live`.
