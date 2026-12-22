# My portfolio

The personal portfolio of Ali Jamshidy, a full-stack developer. It is a single-page Next.js 16 site with a hero, services, selected projects, tabbed skills, and a contact form.

Live site: [my-portfolio-dun-eight-43.vercel.app](https://my-portfolio-dun-eight-43.vercel.app)

![Hero section of the portfolio](docs/screenshots/hero.png)

## Sections

| Section | Anchor | Content |
| --- | --- | --- |
| Header | none | Fixed navigation bar with anchor links and a mobile menu |
| Hero | `#home` | Introduction, availability badge, call-to-action buttons, and GitHub and LinkedIn links |
| About | `#about` | Four service cards |
| Projects | `#projects` | One featured project with a CSS dashboard mockup and three project cards that link to GitHub |
| Skills | `#skills` | Frontend, backend, and workflow tabs with skill level bars |
| Contact | `#contact` | Contact details and a form |
| Footer | none | Social links |

![Projects section of the portfolio](docs/screenshots/projects.png)

## Tech stack

- [Next.js 16](https://nextjs.org/) (App Router), [React 19](https://react.dev/), and [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS 4](https://tailwindcss.com/) with `tw-animate-css`
- shadcn-style components in `components/ui/`, built on [Radix UI](https://www.radix-ui.com/) and [Base UI](https://base-ui.com/)
- [Lucide](https://lucide.dev/) and [Hugeicons](https://hugeicons.com/) for icons
- Inter, Geist, and Geist Mono through `next/font`

## Getting started

You need Node.js 20.9 or later and [pnpm](https://pnpm.io/).

```bash
git clone https://github.com/alijamshidy/my-portfolio.git
cd my-portfolio
pnpm install
pnpm dev
```

Open `http://localhost:3000`. The site needs no environment variables.

| Script | Description |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Run the production build |
| `pnpm lint` | Run ESLint |

## Customize the content

`lib/data.ts` holds the name, title, description, email, social links, navigation links, project list, and skill levels. The page metadata reads from the same file, so edits appear in the page title and description too.

The contact form posts to a `mailto:` address, which opens the visitor's email client. The site has no backend.

## Project structure

```text
app/          root layout, page, and global styles
components/   one component per section, plus ui primitives
lib/          site content in data.ts and the cn() helper
public/       static assets
docs/         README screenshots
```

The package name is `cv`, from the time this project started as a CV site.
