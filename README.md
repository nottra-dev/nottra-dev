# Nottra

**Self-hosted web apps and small AI tools that do one job properly, for small teams that want the code and the data on their own machines.**

<p>
  <a href="https://github.com/nottra-dev/atlas-ai"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white"></a>
  <a href="https://github.com/nottra-dev/lead-machine"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white"></a>
  <a href="https://github.com/nottra-dev/UnionTV-OS-Experience"><img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white"></a>
  <a href="https://github.com/nottra-dev/atlas-ai"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white"></a>
  <a href="https://github.com/nottra-dev/axsends"><img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white"></a>
  <a href="https://github.com/nottra-dev/axsends"><img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white"></a>
  <a href="#projects"><img alt="MIT licence on the open-source projects" src="https://img.shields.io/badge/licence-MIT-blue"></a>
</p>

I build software for people who would rather run it themselves: assistants that
talk to real services, CRMs that keep their data in a local file, dashboards with
authentication and row-level security, and native utilities with no dependencies.
Each project ships with a written case study that states what works, what does
not, and what it costs to run.

## What I build

**Self-hosted AI assistants.** Python and FastAPI services that expose a real
tool set to a language model — weather, prices, search, email, calendar, a
browser — behind per-user authentication. Email and messages wait for a human
confirmation; the sending call is never handed to the model.

**Web apps with real data.** Next.js and TypeScript interfaces over Postgres,
SQLite or Supabase: catalogues, orders, pricing rules, analytics, and the boring
parts that have to keep working without attention.

**Small native tools.** Android TV launchers and mobile clients built with the
platform SDK, no frameworks and no background network traffic.

**Static sites that load fast.** Hand-built pages with inline critical CSS, no
client-side framework, and a Netlify deploy that stays free.

## Projects

| Project | What it does in one line | Stack | Site | Code |
| --- | --- | --- | --- | --- |
| **WhatsApp Digital Secretary** | Answers WhatsApp enquiries with your prices and hours, and waits for approval before every send. | Python, FastAPI, Gemini | [gina-nottra.netlify.app](https://gina-nottra.netlify.app/) | [repo](https://github.com/nottra-dev/whatsapp-digital-secretary) |
| **Lead Machine** | Local-first CRM: finds businesses on OpenStreetMap, scores the ones worth a call, tracks the follow-up. | Next.js, TypeScript, SQLite | [leadmachine-nottra.netlify.app](https://leadmachine-nottra.netlify.app/) | [repo](https://github.com/nottra-dev/lead-machine) |
| **AXSends** | Dropshipping workspace: CJ product research, AI ad packages, publishing to four platforms, orders and margins. | Next.js, TypeScript, Supabase | [axsends-nottra.netlify.app](https://axsends-nottra.netlify.app/) | [repo](https://github.com/nottra-dev/axsends) |
| **Atlas AI** | Family assistant with a PIN per person, shared lists and budget, and tools that touch real services. | Python, FastAPI, React Native | [atlas-nottra.netlify.app](https://atlas-nottra.netlify.app/) | [repo](https://github.com/nottra-dev/atlas-ai) |
| **UnionTV OS Experience** | Native Android TV launcher for a TCL set: zero dependencies, no network calls. | Java, Android TV | — | [repo](https://github.com/nottra-dev/UnionTV-OS-Experience) |
| **WebsiteBuilder Pro** | From one description to a complete site, with a visual editor and a static export. | Next.js, AI generation | [websitebuilder-premium.vercel.app](https://websitebuilder-premium.vercel.app/) | private |
| **Locanda del Re** | Restaurant and rooms site, online with real content and a booking request form. | Static HTML site | [locandadelre.netlify.app](https://locandadelre.netlify.app/) | private |

## How I work

- **One repository, one job.** A small surface that can be read in an afternoon
  beats a platform that nobody can maintain.
- **Nothing invented.** No fake screenshots, no sample metrics, no demo data in
  production. When a key is missing, the interface says which one.
- **Limits are part of the deliverable.** Every case study lists what the
  software does not do yet, in the same place as what it does.
- **Keys stay server-side.** Only public configuration reaches the browser;
  secrets live in the host environment.
- **Boring deploys.** Static builds or a single process behind a reverse proxy,
  with tests and a CI workflow on each repository.

## Elsewhere

- Portfolio and case studies: **[nottra.is-a.dev](https://nottra.is-a.dev/)**
- The contact form on that site is the only channel. No email address, phone
  number or social profile is published here.

---

<sub>Nottra · independent studio · open-source projects are MIT unless the repository says otherwise.</sub>

---

Built by [Nottra](https://nottra.netlify.app) — self-hosted web apps and small AI tools, open source.
