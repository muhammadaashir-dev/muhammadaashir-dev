# Upload Guide

## Final structure
    muhammadaashir-dev/
    ├── README.md
    └── assets/
        ├── hero-banner.svg
        └── divider.svg

## Upload in the browser
1. Unzip `github-profile.zip` on your computer.
2. Sign in to GitHub as `muhammadaashir-dev`.
3. If you already have a repository with that name, open it and skip to step 5.
4. Click **+ → New repository**. Name it exactly `muhammadaashir-dev`, choose **Public**, tick **Add a README file**, then **Create repository**.
5. Back up any README text you want to keep, because the next step replaces it.
6. Click **Add file → Upload files**.
7. Drag in `README.md` and the whole `assets` folder (drag the folder itself so the paths stay correct).
8. Enter the message `Add profile README`, then **Commit changes**.
9. Open https://github.com/muhammadaashir-dev and hard refresh (Ctrl+F5).

## Check after publishing
- Banner and dividers show: file names are case-sensitive and must be inside `assets/`.
- Analytics cards load. They come from free third-party services that sometimes time out or rate-limit. Refresh after a few minutes.
- A new account shows small numbers. They grow as you push commits.

## If a card stays broken
- Stats or languages: see https://github.com/stats-organization/github-stats-extended (self-hosting or a GitHub Action).
- Streak: see https://github.com/DenverCoder1/github-readme-streak-stats, which can generate the SVG inside your own repository with a GitHub Action.
- Or simply delete that image line from README.md. The layout still works.

## Adding a project
Edit README.md, copy the template inside the `<!-- -->` comment under Featured Projects, fill it in, and remove the "being curated" text.
