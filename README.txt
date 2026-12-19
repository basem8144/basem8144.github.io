Bassem Magdy - work, folder by folder
=====================================

WHAT THIS IS
A plain website: HTML, CSS, one small script and the images. No build step, no
account, nothing to install.

OPEN IT ON YOUR COMPUTER
Double-click index.html. It opens in your browser and everything works: the
folders, the windows, the pieces, the images. Keep the whole folder together
(the images live in assets/), and move it rather than copying single files out.

PUT IT ONLINE, FREE
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page and wait for the upload to finish.
3. Netlify gives you a link like https://something.netlify.app. An unclaimed
   drop is temporary: it lasts about an hour, and until it is claimed every
   visitor is asked for the password My-Drop-Site.
4. To keep the link, sign up (free) and claim the site. Once claimed the
   password goes away and the link stays yours for good.
You can rename the site later in Netlify's settings, or point a domain you own
at it.

USING YOUR OWN DOMAIN LATER
Buy a domain, then in Netlify: Site settings > Domain management > Add a domain.
Netlify shows the DNS records to paste at your registrar.

FONTS
assets/fonts holds Aime and KMR Melange Grotesk. These are commercial licences,
so if you want to publish this under your own name, check the licence covers web
use on your domain, or delete assets/fonts and the site falls back to Georgia and
Helvetica. Nothing else breaks.

FILES
index.html ........ the desktop
<folder>/index.html ... one page per folder
<folder>/<piece>/index.html ... one page per piece
assets/styles.css .. all the styling
assets/app.js ...... opens the image viewer when you click a screenshot
assets/fonts/ ...... the two typefaces
assets/ ........... the images
