# Hemang Dhanani — Personal Portfolio

A modern, professional portfolio website showcasing expertise in Data Science, Machine Learning, AI/LLM projects, and Azure cloud solutions.

Built with **Next.js 15**, **TypeScript**, and **Tailwind CSS**.

## Prerequisites

Install [Node.js 18+](https://nodejs.org/) (LTS recommended). This includes npm.

Verify installation:

```bash
node --version
npm --version
```

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Customizing Content

All portfolio content lives in `src/data/` — edit these files to personalize the site:

| File | What to update |
|------|----------------|
| `src/data/profile.ts` | Name, tagline, bio, email, LinkedIn, GitHub |
| `src/data/projects.ts` | Project titles, descriptions, technologies, outcomes |
| `src/data/skills.ts` | Skill groups and individual skills |
| `src/data/experience.ts` | Job titles, organizations, timelines, highlights |

Look for `// TODO:` comments in `profile.ts` for placeholder contact links.

After deploying, update the site URL in:
- `src/app/layout.tsx` (`metadataBase`)
- `src/app/sitemap.ts`
- `public/robots.txt`

## Build for Production

```bash
npm run build
npm start
```

## Upload to GitHub

### 1. Create a repository on GitHub

1. Go to [github.com/new](https://github.com/new)
2. Name it (e.g. `portfolio` or `Personal_Website`)
3. Leave it **empty** — do not add a README, .gitignore, or license (this project already has them)
4. Click **Create repository**

### 2. Push your code from the project folder

```bash
cd d:\Personal_Website

git init
git add .
git commit -m "Initial commit: personal portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

### 3. Verify locally before pushing (recommended)

```bash
npm install
npm run build
```

If the build succeeds, your site is ready to push.

## Deployment

### Vercel (Recommended)

1. Push the project to GitHub (steps above)
2. Go to [vercel.com](https://vercel.com) and sign in with GitHub
3. Click **Import Project** and select your repository
4. Vercel auto-detects Next.js — click **Deploy**
5. Update `metadataBase` in `src/app/layout.tsx` with your Vercel URL

### Azure Static Web Apps

1. Uncomment `output: "export"` in `next.config.ts`
2. Run `npm run build` — output goes to `out/`
3. Deploy via [Azure Static Web Apps](https://azure.microsoft.com/products/app-service/static)

### GitHub Pages

1. Uncomment `output: "export"` in `next.config.ts`
2. Set `basePath` in `next.config.ts` if using a project repo (e.g. `/portfolio`)
3. Add a GitHub Actions workflow or deploy the `out/` folder manually

## Project Structure

```
src/
├── app/           # Next.js App Router (layout, page, styles, sitemap)
├── components/    # UI sections (Hero, Projects, Skills, etc.)
├── data/          # Editable content (profile, projects, skills)
└── hooks/         # Custom React hooks (scroll animations, active nav)
```

## License

Private — all rights reserved.
