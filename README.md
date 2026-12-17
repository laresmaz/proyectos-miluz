# 🏗️ Proyectos Miluz

The website for my father's engineering and renovation business in Caracas: **[www.proyectosmiluz.com](https://www.proyectosmiluz.com)**.

![The site's share card with the Proyectos Miluz logo](frontend/public/og-image.jpg)

Until my father has reviewed it, the home page only shows the logo. The full site is already live at [www.proyectosmiluz.com/?preview](https://www.proyectosmiluz.com/?preview).

---

## ⁉️ Why it's built like this

A static side don't need all of this, It's over-engineered on purpose, because it's also my playground where I'm practicing things I care about as a dev. The only constrains are.

- **It has to work for my father.** Fast on slow Venezuelan connections, one tap away from WhatsApp, and easy to find on Google.
- **It has to stay free.** Everything runs on free tiers of cloud providers.

---

## 🧩 How it fits together

```
 Visitor ──▶ Firebase Hosting (www.proyectosmiluz.com)
              ├─ React static build, served from a global CDN
              └─ /api/** ──rewrite──▶ Cloud Run: FastAPI (in progress)
                                        └─▶ Supabase: Postgres, Auth, Storage
```

- **Frontend:** React, TypeScript, Vite and Tailwind, with React Router and i18next (Spanish first, English too).
- **Hosting:** Firebase Hosting, for its CDN, free SSL.
- **Infrastructure:** all of Google Cloud is Terraform in [`infra/`](infra/README.md), so nothing is set up by hand.
- **Backend (in progress):** Python and FastAPI on Cloud Run, with Supabase for the database, login and photos. The API sits under the same domain, so there's no CORS to configure.

## 🚦 CI/CD

- **CI** (GitHub Actions, on every PR) runs only for the parts that changed:
  - _Frontend:_ Prettier, ESLint, Vitest, the build, visual tests of the Storybook components on Chromatic, and Lighthouse with a summary in the run.
  - _Infra:_ `terraform fmt` and `validate`, with the plan in the run summary.
- **CD** (after the merge to `main`) applies Terraform, deploys to Firebase, then runs a smoke test and Lighthouse against production.

---

## 🛣️ Roadmap

- ✅ Visual tests on Chromatic.
- ✅ Google Cloud infrastructure in Terraform.
- ✅ Automatic frontend deployment.
- ✅ Public site: home, services, projects and the engineer's story.
- ✅ Image pipeline: three WebP sizes per photo.
- ✅ SEO, performance and security headers.
- 🔜 My father's review, then launch.
- 🚧 Backend: database schema, login and roles, project and photo management, contact requests, GDPR tools, and its own CI/CD.
- 🔜 Admin panel in React, so my father can manage his projects himself.
- 🔜 AI integration: a materials catalogue, then quotes, then an AI agent that helps draft them.

---

## 📝 TODO

- Look into a hard billing cap: Google budgets only send emails, so spending past the 1 € budget isn't stopped. A probably a listener function that disables billing would cap it.
- Automatic rollback

---

## 🍓 Credits

- **My father, Ing. Miguel Lares**, for the business, the photos of his work, and being a very patient first user.
