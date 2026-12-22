# drkhairilidham.github.io

Personal site of Dr Khairil Idham Ismail: https://drkhairilidham.github.io. Plain HTML, no build step.

## How the site fits together

| Page | Repository | Address |
|---|---|---|
| Home (About, Projects, HTA work, Publications, Talks, Contact) | `drkhairilidham.github.io` | https://drkhairilidham.github.io/ |
| The work parents give up (caregiver burden model) | `paly-autism-caregivers` | https://drkhairilidham.github.io/paly-autism-caregivers/ |
| Who will pay for care, and who will give it? (long-term care financing) | `ltc-financing-malaysia` | https://drkhairilidham.github.io/ltc-financing-malaysia/ |
| Far from care in Sabah | `sabah-health-access` | https://drkhairilidham.github.io/sabah-health-access/ |
| Clinics everywhere, care that costs (Klang Valley) | `klang-valley-health-access` | https://drkhairilidham.github.io/klang-valley-health-access/ |

Each project is its own repository with GitHub Pages switched on. Because this repository is the user site, every project repository is published under the same address as a sub-folder. Each project page has a bar at the top that links back to the home page.

## Publish or update
1. Open the repository on github.com, then **Add file > Upload files**.
2. Drag in the changed files (same names replace the old ones), add a short message, **Commit changes**.
3. Wait a minute or two, then reload the site (Ctrl+Shift+R, or Cmd+Shift+R on a Mac).

GitHub Pages must be on: **Settings > Pages > Source: Deploy from a branch**, branch `main`, folder `/ (root)`.

## Edit
- Add a project: create a new repository with an `index.html`, switch on Pages, then in this `index.html` copy one `<a class="feature">` block in the Projects section and add a 1200 × 630 thumbnail to `assets/`.
- Add ORCID / Google Scholar / LinkedIn: uncomment the lines in the Contact section.
- Tabs link by URL hash, e.g. https://drkhairilidham.github.io/#projects
