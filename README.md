# Sofran Group website (sofrangroup.org)

A static website with no build step. Upload every file to the root of your GitHub repo.

## Pages
- `index.html` is Home, with the photo slideshow
- `about.html` is About
- `real-estate.html` is Real Estate & Brokerage
- `construction.html` is Construction & Development
- `mortgage.html` is Finance & Mortgage
- `title.html` is Title & Closing
- `contact.html` is Contact, with the form

## Shared files
- `styles.css` sets the colors, layout and animations for every page
- `script.js` runs the slideshows, the mobile menu and the scroll animations
- `logo.svg` is the full logo, for business cards and social media
- `favicon.svg` is the browser tab icon
- `CNAME` connects GitHub Pages to sofrangroup.org

## Photos
The photos are free Unsplash images that load from images.unsplash.com.
To use your own photos, add them to an `images/` folder and replace the Unsplash links in the HTML.

## Contact form
The form sends messages through FormSubmit (formsubmit.co) to helshe@sofrangroup.org.
The first time someone submits it, FormSubmit sends a confirmation email to that address.
Click the link in that email once to turn the form on.

## Going live with GitHub Pages
1. Upload all the files to the repo.
2. Open Settings → Pages, choose Deploy from a branch, then pick `main` and `/ (root)`.
3. At your domain registrar, add four `A` records pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.
4. Add a `CNAME` record for `www` pointing to `<your-username>.github.io`.
5. Once DNS updates, turn on Enforce HTTPS.
