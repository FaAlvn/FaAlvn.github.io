# Minimal academic website

A standalone static website inspired by the [al-folio academic Jekyll starter](https://github.com/alshedivat/al-folio). This is a simplified reimplementation, not the full al-folio Jekyll project. No Ruby, Gemfile, Jekyll, plugins, external fonts, JavaScript, or GitHub Actions workflow is needed. It works with GitHub Pages and ordinary static web hosting.

## Preview

Unzip the archive and open `index.html` in your browser. The gallery and placeholder CV also work locally. The external social/publication links are examples until you customize them.

## Personalize

| What | File / instructions |
|---|---|
| Name | Replace `Your Name` in `index.html` and `gallery.html` (also `Your` and `Name` in the split homepage heading). |
| Bio and affiliation | Edit the `intro` section in `index.html`. |
| Profile photo | Put your JPG or PNG in `assets/img/`; change `src="assets/img/profile.svg"` and the alt text in `index.html`. |
| CV | Replace `assets/pdf/cv.pdf` with your own PDF using the same filename. Both CV links work automatically. |
| Email and social links | In the `social-links` block in `index.html`, replace `you@example.com`, `YOUR_SCHOLAR_ID`, and the two `YOUR_USERNAME` values. Set each full link to your actual profile. |
| Education, research, teaching, honors | Edit or duplicate the `article class="entry"` blocks in `index.html`. Keep the section IDs so the tabs continue working. |
| Publications | Edit or duplicate `article class="publication"` blocks in `index.html`; replace all `example.com` links and sample content. |
| Gallery | Add photos to `assets/img/`. In `gallery.html` edit each `figure`: update both `href` and `src` to the photo path, alt text, and `figcaption`. Duplicate a figure for more photos. |
| Accent color, spacing and fonts | Edit `assets/css/style.css` (the `:root` variables set the main colors). |

All example dates, roles, institutions, awards, paper titles and captions are illustrative, not factual claims. Replace or remove them before publishing.

## Publish to GitHub Pages

1. Extract this ZIP. Back up your existing website repository or create a separate test repository first.
2. If replacing an existing al-folio site, remove obsolete theme files and old deployment workflows from the branch you intend to publish **only after backing them up**. Do not mix the old Jekyll template with this static site. Preserve your own content and any needed custom-domain `CNAME` file. Never delete the `.git` directory if working in a local clone.
3. Upload the extracted **contents**, not the enclosing directory or the ZIP, to the root of your repository. Keep `assets/` intact and include `.nojekyll` (hidden on some systems). If GitHub's upload interface omits it, create an empty `.nojekyll` file using Add file → Create new file.
4. In the repository go to **Settings → Pages → Build and deployment**. Set Source to **Deploy from a branch**, branch `main`, folder `/(root)`, and Save. If the old theme used a GitHub Actions deployment, switch the source to branch deployment.
5. After deployment, open the URL shown in Settings → Pages. A user-site repo named `USERNAME.github.io` uses that root address; a project repository normally uses `https://USERNAME.github.io/REPOSITORY/`. All internal paths are relative so either works.

Do not upload private files or credentials. GitHub Pages sites are normally public. The placeholder CV is not a real CV.

## Structure

```
index.html               Homepage and all academic sections
gallery.html             Separate photo gallery
assets/css/style.css     Shared visual styling
assets/img/              Profile and gallery images
assets/pdf/cv.pdf        Replaceable placeholder CV
.nojekyll                Disable Jekyll processing
README.md                Editing and deployment instructions
```

Design inspiration: al-folio, by its contributors (MIT-licensed). The standalone HTML and CSS here are newly written and do not require the upstream theme. Inline social symbols are included for convenience and identify their respective services.
