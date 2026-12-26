# Akash Ramesh — Personal Portfolio

**Live site:** [akashr.is-a.dev](https://akashr.is-a.dev/)

A personal portfolio for my professional background, learning projects and technical interests. It uses React and Vite for the front end, Three.js for the animated hero, and Node.js / Express for the API and static hosting.

## About me

MCA graduate based in Chennai, India. My experience includes enterprise desktop support, self-employed e-commerce operations at SEISZN, and a remote web development internship. My freelance work includes a hotel website project for Orange Residency OMR. My GitHub projects include personal demos and course-based exercises. I also have personal FDM 3D printing experience using an Elegoo Neptune 4 Plus.

## Selected client work

- [Orange Residency OMR](https://orangeresidencyomr.com/) — freelance hotel website project. The live site includes room information, a gallery, services, nearby attractions, and contact and payment information.

## Features

- Animated 3D hero, scroll-reveal sections and project cards.
- Skills, education, experience, and personal project information.
- Public GitHub repository metadata fetched through the Express API.
- Contact form forwarded through the server to Formspree; requires a configured form ID.

## Local setup

```bash
git clone https://github.com/akash2600707/AKASH_Portfolio.git
cd AKASH_Portfolio
npm install
cd client && npm install && cd ..
cp .env.example .env
```

Set `CLIENT_ORIGIN=http://localhost:5173` for local development, configure `FORMSPREE_ID` for the contact form, and optionally configure `GITHUB_TOKEN` for rate limits. Keep `.env` out of Git.

Start the API with `npm run dev`. In a second terminal, run `cd client && npm run dev`. Vite proxies API requests to Express.

## Production build

```bash
npm run build:client
NODE_ENV=production npm start
```

Express serves the built frontend and API together. The live site runs on Render. Deployment requires installing dependencies in the root and client folders and setting `NODE_ENV=production` and the appropriate environment variables.

| API | Purpose |
| --- | --- |
| GET `/api/repos` | Fetch public GitHub repository metadata |
| POST `/api/contact` | Rate-limited Formspree forwarding with server-side input validation |

This repository is a portfolio project, not a security-audited commercial service.

## Links

- [Portfolio](https://akashr.is-a.dev/)
- [LinkedIn](https://linkedin.com/in/akashr26)
- [GitHub](https://github.com/akash2600707)
