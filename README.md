# CAdesk Website

A static, multi-page frontend website for **CAdesk**, a CA practice-management product concept. The repository contains the homepage, feature and information pages, stylesheets, images, and video assets.

> **Scope:** This repository is a website frontend. It does not include a backend, database, or verified live GST/accounting integrations. Do not use it to process real client records or confidential information.

## Pages and content

The root `index.html` is the homepage. Other HTML pages cover areas such as:

- GST and income-tax topics
- Audit, billing, tasks, file management, and services
- Pricing, blogs, privacy, sign-up, and WhatsApp information

The pages and their images/media are stored in the repository root. Keep their relative paths intact when moving or renaming files.

## Built with

- HTML
- CSS (`style.css`, plus styles embedded in some HTML pages)
- JavaScript embedded in the pages
- Google Fonts and Font Awesome loaded from external CDNs

There is currently no `package.json` or npm build step; this is a static website.

## Run locally

### Requirements

- A modern web browser
- Python 3 for the simple local web server
- Git and Git LFS if cloning the repository and downloading all media

### Recommended: clone with Git LFS

`video4.mp4` is stored using Git Large File Storage (Git LFS). Clone the repository with Git LFS installed so the real video is downloaded, rather than just its small pointer file:

```bash
git lfs install
git clone https://github.com/Suraj84762687/CAdesk-Website.git
cd CAdesk-Website
git lfs pull
python3 -m http.server 8000
```

Open **http://localhost:8000/** in your browser. Stop the server with **Ctrl+C** in the terminal.

### If you download a ZIP

GitHub ZIP archives may contain an LFS pointer instead of the actual `video4.mp4`. To include the real LFS file in a ZIP, a repository administrator can go to **Settings → Archives** and enable **Include Git LFS objects in archives**, then download a fresh ZIP. Alternatively, use the Git LFS clone steps above.

After extracting a ZIP, start the server from the extracted project folder:

```bash
python3 -m http.server 8000
```

Then open **http://localhost:8000/**.

## Project structure

```text
CAdesk-Website/
├── index.html          # Homepage
├── style.css           # Main stylesheet
├── *.html              # Feature, product, and information pages
├── *.png               # Images and illustrations used by the pages
├── *.mp4               # Video assets; video4.mp4 uses Git LFS
├── .gitattributes      # Git LFS rule for video4.mp4
├── .gitignore
└── .vscode/            # Editor settings
```

## Notes and limitations

- The homepage loads Google Fonts and Font Awesome from external CDNs, so internet access is needed for those fonts/icons to appear as designed.
- The homepage contains a link to `demo.html`, but that page was not present in the repository file list when this README was prepared. Add the page or update the link if it should work.
- Interactive forms, chat, sign-up, or other actions require their intended services or backend to be configured; the HTML files alone do not provide those services.
- No license file is currently included. Add a license if you want to grant others permission to reuse or modify the project.
- The repository is public. Do not commit credentials, private customer information, or other sensitive data.

## Updating the project

After changing files in your local clone:

```bash
git add .
git commit -m "Describe your changes"
git push
```

For any new large media file, configure Git LFS for that file before committing it.
