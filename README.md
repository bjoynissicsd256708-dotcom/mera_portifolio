# Personal Portfolio

A responsive, single-page portfolio website for an engineering student. It uses a clean visual style to present verified project work without inventing education details, skills, awards or experience.

## Features

- Responsive layout for desktop, tablet and mobile
- Dark and light themes with a working theme toggle
- Theme preference remembered in the browser when storage is available
- Mobile navigation menu
- Smooth in-page navigation
- Subtle reveal effects with reduced-motion support
- Accessible landmarks, skip link and visible keyboard focus
- Original decorative artwork made with CSS
- Project cards with a live project link
- No external images, fonts, libraries, build tools or backend

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript

All CSS and JavaScript are embedded in `index.html`.

## Project File Structure

```text
portfolio/
├── index.html
└── README.md
```

There are exactly two project files. No additional folders or dependencies are required.

## Run Locally

1. Download or extract the project ZIP.
2. Keep `index.html` and `README.md` in the same folder.
3. Double-click `index.html`, or right-click it and open it with a modern browser.
4. The website runs locally; no installation or server is required.

## Customise the Website

Open `index.html` in a text editor such as VS Code or Notepad.

### Update personal details

Edit the text inside the relevant HTML sections. The current version intentionally includes only the Food Pantry Tracker project details that were available when it was created.

Before publishing, you can add sections for:
- Your display name and professional headline
- Education and college
- Technical skills and tools
- Areas of interest and current learning
- Achievements and certifications
- Extracurricular activities
- Verified GitHub and LinkedIn profiles
- A public contact email, if you want it displayed

Only add information that is accurate and that you are comfortable making public. Remove any section that you do not need.

### Change colours

At the beginning of the `<style>` block, edit the CSS variables in `:root`:

```css
:root {
  --bg: #101411;
  --surface: #171e19;
  --text: #edf4ee;
  --muted: #a6b3a8;
  --accent: #b7ed78;
}
```

The `body.light` block contains the light-theme colours.

### Change project links

Find the project card in the `#projects` section and update its anchor `href` to your verified project URL. Do not leave links that you have not tested.

### Change the browser title

Edit the text inside the `<title>` element in the `<head>` section.

## Publish Using GitHub

1. Sign in to GitHub and create a new repository.
2. Choose a repository name, for example `my-portfolio`.
3. Upload `index.html` and `README.md` to the repository root.
4. Open the repository's **Settings**.
5. Select **Pages** from the left sidebar.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select the `main` branch and `/ (root)` folder, then save.
8. Wait for GitHub Pages to publish the site. The Pages settings will show the published URL when it is ready.

## Deploy Using Vercel

1. Sign in to Vercel.
2. Import the GitHub repository containing `index.html` and `README.md`, or use Vercel's option to deploy a project from your local folder.
3. For this static website, no framework preset or build command is needed. If asked, choose **Other** as the framework preset and leave the build command empty.
4. Keep the output directory at the project root (`.`).
5. Deploy the project.
6. Vercel will provide a deployment URL after a successful deployment.

The site is configured as a static website and does not require a backend, environment variables or API keys. This README does not claim that the project has already been deployed.
