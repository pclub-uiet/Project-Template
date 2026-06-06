# Inkwell
> An open-source blogging platform built for writers who care about their craft.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![Stars](https://img.shields.io/github/stars/inkwell-oss/inkwell?style=social)

---

## Overview

Inkwell is a modern, open-source blogging platform that puts the writing experience first. Most blogging tools today are either too complex (WordPress) or too locked-down (Substack, Medium). Inkwell sits in the middle — clean, self-hostable, and hackable.

It was built out of frustration with platforms that bury the editor under dashboards, plugins, and paywalls. The goal was a distraction-free writing environment with everything a serious blogger needs: a rich Markdown editor, tag-based organization, RSS feeds, and a built-in newsletter system — all under your own domain.

Inkwell is intended for independent writers, developers running personal blogs, and small publications that want full ownership of their content and audience. Unlike Medium or Ghost, Inkwell is fully open source with no paid tiers or vendor lock-in.

---

## Features

- **Distraction-free Markdown editor** — Clean writing interface with live preview and slash commands
- **Built-in newsletter** — Collect emails and send post digests without a third-party service
- **Tag & series support** — Organize posts into tags and multi-part series with automatic navigation
- **RSS & SEO ready** — Auto-generated feeds, sitemaps, and Open Graph metadata out of the box
- **Comments via GitHub Discussions** — No database-heavy comment system; leverages GitHub's infrastructure
- **Self-hostable** — Deploy on any VPS, Railway, or Render with a single Docker command

---

## Live Demo

- **Website:** https://inkwell-demo.vercel.app
- **Video Demo:** https://youtube.com/watch?v=inkwell-demo
- **Docs:** https://docs.inkwell.dev

---

## Screenshots

| Editor | Blog Feed |
|--------|-----------|
| ![Editor](./assets/editor.png) | ![Feed](./assets/feed.png) |

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Backend | Next.js API Routes, Prisma ORM |
| Database | PostgreSQL |
| Auth | NextAuth.js (GitHub + email magic link) |
| DevOps | Docker, GitHub Actions, Vercel |

---

## Architecture

Inkwell is a Next.js monolith with a PostgreSQL database. The frontend and API routes live in the same Next.js app. Prisma handles all DB access. Static blog pages are server-side rendered and cached at the edge via Vercel.

```
Browser → Next.js (SSR/API Routes) → Prisma → PostgreSQL
                                   ↘ Resend (email/newsletter)
```

For self-hosted deployments, the entire stack runs in Docker Compose with Nginx as a reverse proxy.

---

## Project Structure

```
inkwell/
├── app/                  # Next.js app router pages and API routes
│   ├── (blog)/           # Public-facing blog pages
│   ├── (dashboard)/      # Author dashboard
│   └── api/              # REST API endpoints
├── components/           # Shared UI components
├── lib/                  # Prisma client, auth config, utilities
├── prisma/               # Schema and migrations
├── public/               # Static assets
└── tests/                # Unit and e2e tests
```

---

## Getting Started

### Prerequisites

- Node.js v18+
- PostgreSQL 15+
- A [Resend](https://resend.com) API key (for newsletter emails)

### Installation

```bash
git clone https://github.com/inkwell-oss/inkwell.git
cd inkwell
npm install
```

### Environment Variables

Create a `.env` file in the root:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/inkwell
NEXTAUTH_SECRET=your-secret-here
NEXTAUTH_URL=http://localhost:3000
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
RESEND_API_KEY=
```

### Run Locally

```bash
# Apply DB migrations
npx prisma migrate dev

# Start the dev server
npm run dev
```

Visit `http://localhost:3000`. The first account you create becomes the admin.

### Build for Production

```bash
npm run build
npm start
```

Or with Docker:

```bash
docker compose up -d
```

---

## Usage

1. Sign in with GitHub or your email
2. Go to **Dashboard → New Post** to open the editor
3. Write in Markdown — use `/` for slash commands (images, callouts, code blocks)
4. Add tags and set a cover image in the sidebar
5. Hit **Publish** — your post goes live and is added to the RSS feed automatically
6. Optionally send it as a newsletter digest from **Dashboard → Newsletter**

---

## API Reference

Inkwell exposes a simple REST API for headless use.

```
GET /api/posts              # List all published posts
GET /api/posts/:slug        # Get a single post by slug
POST /api/posts             # Create a post (auth required)
PATCH /api/posts/:slug      # Update a post (auth required)
DELETE /api/posts/:slug     # Delete a post (auth required)
```

Example response for `GET /api/posts/:slug`:

```json
{
  "slug": "my-first-post",
  "title": "My First Post",
  "content": "...",
  "tags": ["writing", "open-source"],
  "publishedAt": "2026-05-01T10:00:00Z",
  "author": {
    "name": "Mohit",
    "avatar": "https://avatars.githubusercontent.com/u/123"
  }
}
```

Full API docs: [docs.inkwell.dev/api](https://docs.inkwell.dev/api)

---

## Contributing

Contributions are welcome! Here's how to get started:

```bash
git checkout -b feature/your-feature
# make your changes
git commit -s -m "feat: describe your change"
git push origin feature/your-feature
# open a Pull Request
```

### Good First Issues

- Fix typos in documentation
- Improve error messages shown in the editor
- Add keyboard shortcuts to the toolbar
- Polish mobile layout on the blog feed

### Intermediate / Advanced

- Add support for custom themes
- Write Playwright e2e tests for the editor flow
- Improve newsletter scheduling (cron-based queuing)
- Add ActivityPub / Fediverse support

See [CONTRIBUTING.md](./CONTRIBUTING.md) for full guidelines.

---

## Roadmap

- [ ] Custom domain support for self-hosted instances
- [ ] Post scheduling with timezone picker
- [ ] Analytics dashboard (views, reads, subscribers)
- [ ] Import from Medium and Substack

---

## Testing

```bash
# Unit tests
npm test

# End-to-end tests
npm run test:e2e
```

Testing tools: Jest (unit), Playwright (e2e)

---

## License

This project is licensed under the [MIT License](./LICENSE).

---

## Contributors

| Name | Role |
|------|------|
| Mohit Sharma | Maintainer |
| Priya Kapoor | Frontend |
| Arjun Nair | Backend |

---

## Acknowledgements

- [Tiptap](https://tiptap.dev) for the editor foundation
- [Resend](https://resend.com) for transactional email
- [Giscus](https://giscus.app) for GitHub-powered comments
- Everyone who filed issues and sent PRs

---

## Contact

**Maintainer:** Mohit Sharma  
**Email:** mohit@inkwell.dev  
**GitHub:** https://github.com/inkwell-oss  
**LinkedIn:** https://linkedin.com/in/mohitsharma
