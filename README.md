# Zhouyang Wu | Fudan University

Open `index.html` in a browser to preview the homepage. Save changes in a text editor, then refresh the page. No installation or build step is needed.

## Editing the page

| Search in `index.html` | Content |
| --- | --- |
| `class="profile"` | Name, position, affiliation, portrait and email link |
| `id="about"` | Biography |
| `id="interests"` | Research interests |
| `id="publications"` | Conference papers, journal articles and preprints |
| `id="education"` | University, degree and dates |
| `id="internships"` | Internship roles, organizations and dates |
| `id="awards"` | Award names, institutions and years |
| `<style>` | Typography, colors and responsive layout |

To add a publication, copy one complete `<li>` within the corresponding publication group. Update its reference number, title, author list, venue, status, links and accessible labels. Highlight your name using `<strong>`.

To add internships or awards, replace the paragraph marked `class="pending"` in the relevant section with a list like the one in Education. Add one list item per entry.

```html
<ul>
  <li>Role or award, institution
    <span class="dates">Year or date range</span>
    <p class="detail">Optional description</p>
  </li>
</ul>
```

The profile photo is `bio.png` next to `index.html`. If you change the filename or image dimensions, update the image tag in the header to match. The full photo is displayed without cropping.

## Before publishing

- Check dates, email and affiliation. Fill in the internship and award entries or hide empty sections and their navigation links.
- Use only material cleared for public release.
- Remove the `noindex` meta tag when the page is ready for search engines. It does not restrict access.

## Sync changes to the existing GitHub repository

Review the changes before committing and pushing.

```sh
git status
git add index.html README.md bio.png
git diff --cached
git commit -m "Update academic homepage"
git push origin main
```

Add new images separately with `git add assets/filename.jpg`. If GitHub Pages or another deployment workflow is active, a push may also update the live website.
