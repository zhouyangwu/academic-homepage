# IC academic homepage

A single-page English website for a researcher in integrated circuit design. The profile, publications, plots and chip illustration are examples. Replace them before publication.

## Preview

Open `index.html` in a browser. The styles, illustrations and scripts are included in this file. No packages or build step are needed.

## Edit the page

Search for these terms in `index.html`.

| Search term | What to edit |
| --- | --- |
| `Your Name` | Page title, introduction and publication bylines |
| `id="about"` | Position, department, university, research summary and links |
| `<figure>` | Chip illustration and caption |
| `id="publications"` | Replace each sample article with a real title, authors, venue, year and abstract. Link to the DOI or an authorized PDF. |
| `id="research"` | Research interests |
| `your.name@example.com` | Email address in both the link and its label |
| `<style>` | Fonts, colors, spacing and responsive layout |

To replace the generated illustration or plot with an image, put the file in an `assets/` directory, use a relative image path and add descriptive alt text. The spectrum plot and chip diagram are drawn in the final script. Remove the corresponding drawing code if you remove its target element. If you replace both with images, remove the entire script.

## Before publishing

- Use only material cleared for public release, including die photos, layout images and measurements.
- Replace example data, update the footer and remove the sample notice in the publications section.
- Remove the `noindex` meta tag when the page is ready for search engines. It does not restrict access.
- Check links, headings and images on a phone and a desktop browser.

## First GitHub sync

From the repository root, install the GitHub CLI if needed and sign in to the intended account.

```sh
brew install gh
gh auth login --hostname github.com --git-protocol https --web
gh auth status
```

Choose Git authentication when prompted. Check the commit author information and the files you are about to upload.

```sh
git log -1 --format='%an <%ae>'
git ls-files
```

To create a new private repository under your account and push the local branch, run the following command once.

```sh
gh repo create academic-homepage --private --source=. --remote=origin --push
```

## Later updates

```sh
git status
git add index.html
git diff --cached
git commit -m "Update academic homepage"
git push origin main
```

Stage any new assets explicitly, for example `git add assets/die.jpg`. Pushing the code and publishing a website are separate steps.
