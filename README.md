# 3D Printed Compliant Origami Hinges — Fall 2026 Update

Static website for the Mississippi State University Aerospace Engineering senior seminar project. It preserves the seven-page structure of the original website while adding documented fall 2026 work. All links are relative, so this site works with any GitHub account or repository name. No build tools or external CSS libraries are required.

## Preview locally

Extract the ZIP and double-click `index.html`. Open other pages through the navigation. You may also run `python -m http.server 8000` in this directory and browse http://localhost:8000.

## Publish in a new repository

1. Sign into GitHub and open https://github.com/new. Choose your own account as Owner. Enter `structuresmsu26seniorseminar-v2` (or your preferred repository name), Public, and create the repository. Initialize with a README if desired so a main branch exists.
2. In the repository choose **Add file > Upload files** (if it is empty, choose **uploading an existing file**). Open the extracted ZIP folder and drag the CONTENTS — six page folders, assets, index.html and README.md — into GitHub. Do not upload the ZIP itself or its outer folder. Check that index.html is at repository root. If GitHub will not retain folders in the browser, use GitHub Desktop: clone the new repository, copy these files into the local clone, commit to main and push origin.
3. Commit changes directly to main. In Settings > Pages, choose Deploy from a branch, main, / (root), Save. Check Actions for the successful Pages build, then Settings > Pages > Visit site.
4. Confirm page navigation, the two CAD figures and the downloadable report work. URL pattern: https://YOUR-USERNAME.github.io/structuresmsu26seniorseminar-v2/ . The previous repository is untouched.

## File structure

- `index.html`: home
- `project/index.html`: scope and objectives
- `design/index.html`: CAD figures, geometry, constitutive equations, FEA plan and application
- `testing/index.html`: testing plan, exact listed parameter pairs, stowage, pending results
- `progress/index.html`: baseline timeline and updated plan
- `team/index.html`: responsibilities and advisor source distinctions
- `documents/index.html`: document links and citations
- `assets/styles.css`: responsive site styles
- `assets/site.js`: mobile navigation
- `assets/monolithic-hinge.png`, `assets/modular-lattice.png`: original report CAD figures
- `assets/semester-write-up.pdf`: original semester write-up, DRAFT; review permission before publicly publishing.

## Editorial checks before publishing

- Confirm both students and advisors approve the public draft PDF and CAD images; remove the PDF and its links if not cleared. The report includes a third-party illustration credited to its source. Verify public redistribution rights for the report; no separate copy of that illustration is included on the site.
- Confirm current advisor roster: the SOW names Dr. Khare and Dr. Sullivan; the write-up thanks Dr. Khare and Mr. Wolz. Both distinctions are documented.
- Results are pending: no numerical fit coefficients, experimental results, or fabricated proof-of-concept images have been invented. The 5 angle/thickness rows are reproduced as listed, not assumed to establish a 25-run factorial design.
- Replace planned milestones with verified outcomes as they become available. Upload original test photographs, plots, and drawings to `assets/` only after approval; edit the relevant HTML and commit to main.

Source basis: original website navigation and repository README; September 3 proposal; Statement of Work; fall 2026 Semester_Write_Up.pdf; prior Ye et al. article review. The original site's live HTML was not available to inspect, so the layout is a fresh reconstruction of the established maroon/serif academic style rather than a pixel-identical copy.
