# my-porto

Personal portfolio site for **Dimas Prasetyo**, Backend Software Engineer. Live at **[dimaspra27.github.io/my-porto](https://dimaspra27.github.io/my-porto/)**.

Built with React 18 and Vite, and deployed to GitHub Pages.

## Features

- Single-page layout with Hero, Projects, Experience, Skills and Contact sections
- Header navigation that scrolls smoothly to each section
- Light/dark theme toggle, saved in `localStorage`
- All personal content (bio, links, experience, projects, skills) lives in one JSON file
- Experience descriptions can contain HTML (rendered with `html-react-parser`)

## Getting started

Requires Node.js 18 or later.

```bash
npm install
npm run dev        # start the dev server at http://localhost:5173
```

## Scripts

| Command           | What it does                                                  |
| ----------------- | ------------------------------------------------------------- |
| `npm run dev`     | Start the Vite dev server with hot reload                     |
| `npm run build`   | Build the production bundle into `dist/`                      |
| `npm run preview` | Serve the built `dist/` locally                               |
| `npm run lint`    | Run ESLint                                                    |
| `npm run deploy`  | Build and publish `dist/` to the `gh-pages` branch              |

## Editing content

Most updates only need [src/profile.json](src/profile.json). Its shape:

```jsonc
{
  "fullName": "Dimas Prasetyo",
  "firstName": "Dimas",
  "lastName": "Prasetyo",
  "role": "Software Engineer",
  "description": "Short bio shown in the hero",
  "socialmedia": {
    "twitterUrl": "",          // leave empty to hide
    "githubUrl": "...",
    "linkedinUrl": "...",
    "cvUrl": "..."             // link to the resume PDF
  },
  "workingExperience": [
    {
      "companyTitle": "Company name",
      "companyLogo": "URL to logo",
      "workStartDate": "YYYY-MM",
      "workEndDate": "YYYY-MM or PRESENT",
      "workPositions": [
        {
          "position": "Job title",
          "positionStartDate": "YYYY-MM",
          "positionEndDate": "YYYY-MM or PRESENT",
          "description": "Text, HTML allowed (e.g. <br />)"
        }
      ]
    }
  ],
  "projects": [
    { "name": "Project name", "logo": "URL to image", "description": "Short summary" }
  ],
  "skills": {
    "backend": ["..."],
    "frontend": ["..."],
    "database": ["..."],
    "tools": ["..."]
  }
}
```

### Images and files

Static assets in [public/](public/) are copied to the site root as they are:

- `public/experience/`: company logos
- `public/projects/`: project images
- `public/Resume_Dimas_prasetyo.pdf`: the downloadable CV

`profile.json` points to these with absolute URLs, so a new image only shows up on the live site after you deploy it.

## Project structure

```
src/
├── main.jsx              # Entry point, wraps App in Theme and Profile providers
├── App.jsx               # Page layout and section refs for navigation
├── profile.json          # All site content
├── common/
│   ├── ProfileContext.jsx  # Provides profile.json through useProfile()
│   ├── ThemeContext.jsx    # Light/dark theme state through useTheme()
│   ├── ExperienceList.jsx
│   ├── ProjectCard.jsx
│   └── SkillList.jsx
├── sections/             # One folder per section, each with a CSS module
│   ├── Header/  Hero/  Projects/  Experience/  Skills/  Contact/  Footer/
└── assets/               # Icons and images imported by components
public/                   # Static files served as-is
```

## Deployment

The site is hosted on GitHub Pages at `https://dimaspra27.github.io/my-porto/`.

```bash
npm run deploy
```

This builds the site and pushes `dist/` to the `gh-pages` branch with [`gh-pages`](https://github.com/tschaub/gh-pages).

Two settings must match for the page to load:

- **GitHub → Settings → Pages → Source** must be *Deploy from a branch*, branch `gh-pages`, folder `/ (root)`. Serving `main` shows a blank page, because the browser gets the unbuilt `index.html`.
- `base` in [vite.config.js](vite.config.js) must match the URL path (`/my-porto/`). If you move to a custom domain, change it to `/` and add a `CNAME` file.

## Known limitations

- The contact form isn't connected to a backend yet, so submitting it does nothing. `emailjs-com` is installed but not wired up.
