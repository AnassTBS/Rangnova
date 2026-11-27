# Rangnova

**Live Website:** [www.rangnova.com](https://www.rangnova.com)

Rangnova is a multilingual business-to-business call-center website for European businesses. It presents the company’s customer communication services and provides a contact form that sends inquiries by email.

[GitHub repository](https://github.com/AnassTBS/Rangnova)

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev/learn)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Resend](https://img.shields.io/badge/Email-Resend-000000)](https://resend.com/)

## Project Overview

Rangnova’s website introduces a Morocco-based call-center team serving growing businesses across Europe. It describes customer support, inbound and outbound calling, lead generation, appointment setting, and telemarketing services. The site also provides company information, a contact channel, career information, and a privacy notice.

This repository contains the website frontend, its contact-email endpoint, and the build-time route prerendering script. It does not contain a customer management or inquiry-record system.

## Key Features

- Multilingual page content in five languages, including right-to-left layout support for Arabic.
- Responsive pages for the company overview, service descriptions, contact, careers, and privacy information.
- Contact form with required-field, email, consent, and length validation before submission.
- Server-side contact request validation and email delivery through Resend.
- Per-route HTML output with page-specific title, description, canonical URL, and social metadata generated during builds.
- Lazy-loaded page modules and motion effects that account for the user’s reduced-motion preference.
- Vercel response headers that configure browser security policies and caching.

## Supported Languages

The interface supports:

- English
- French
- Spanish
- German
- Arabic (right-to-left)

The selected language is saved in browser local storage. Arabic updates the document direction to RTL; the other supported languages use LTR direction.

## Website Pages

| Page | Route | Purpose |
| --- | --- | --- |
| Home | `/` | Introduces Rangnova and highlights its services. |
| Services | `/services` | Describes customer support, inbound and outbound calls, lead generation, appointment setting, and telemarketing. |
| About | `/about` | Presents the company’s background and approach. |
| Contact | `/contact` | Collects business inquiries for email delivery. |
| Careers | `/careers` | Shares career-related information. No vacancies are currently published in the project data. |
| Privacy | `/privacy` | Explains contact-form information handling and related processing. |

Unknown routes show a not-found page. The careers code also defines a job-detail route, but the vacancies array is currently empty.

## Technology Stack

The following are the direct dependencies and declared version ranges in `package.json`:

| Technology | Declared version |
| --- | --- |
| React | `^18.3.1` |
| React DOM | `^18.3.1` |
| Vite | `^6.0.7` |
| `@vitejs/plugin-react` | `^4.3.4` |
| React Router DOM | `^7.18.4` |
| Framer Motion | `^13.4.4` |
| `react-international-phone` | `^4.8.0` |
| Resend | `^6.32.0` |
| TypeScript | `~5.7.2` |

The application source is JavaScript and JSX. TypeScript is present as a dependency; the project does not define a TypeScript compilation script.

## Architecture Overview

- **Frontend:** React renders the website, with Vite providing the development server and production bundling. React Router DOM handles browser routes, and page components are lazy-loaded.
- **Localization:** `src/translations.js` holds language strings and page metadata. `src/i18n.jsx` provides the selected language to the UI and updates the document language and text direction.
- **Contact endpoint:** `api/contact.js` implements the `POST /api/contact` handler. It validates requests and uses the Resend SDK to deliver inquiries. The Vite configuration also mounts this handler as local development middleware.
- **Prerendering:** `npm run build` first runs `vite build`, then `scripts/prerender-routes.js` writes route-specific HTML files and metadata into `dist`. `vercel.json` rewrites the public paths to those generated files and provides a fallback for other non-API paths.
- **Hosting configuration:** `vercel.json` declares response headers, cache policies, redirects, and rewrites for Vercel hosting.

## Contact Form and Email Integration

The contact form requires a first name, last name, valid email address, and consent. It also checks field length in the browser. The endpoint repeats important validation server-side: it accepts only `POST` requests with JSON content, limits the request body to 16 KiB, checks required fields and email format, enforces per-field length limits, and rejects a filled honeypot field.

For valid submissions, the endpoint sends the inquiry to the configured contact address through Resend and uses the submitter’s email as the reply-to address. The endpoint returns an error response if the email service is unconfigured or delivery fails. It does not store submissions in an application database.

The contact endpoint needs these environment variables:

- `RESEND_API_KEY` — the Resend API key.
- `CONTACT_TO_EMAIL` — the destination mailbox for inquiries.
- `CONTACT_FROM_EMAIL` — the sender address used for outgoing email.

The same values are needed when testing the contact flow locally. The API key must be kept server-side and must not be committed or exposed to browser code.

## Project Structure

```text
Rangnova/
├── api/
│   └── contact.js
├── public/
│   ├── images/
│   ├── videos/
│   ├── rangnova-mark-light.webp
│   ├── rangnova-mark.webp
│   ├── robots.txt
│   └── sitemap.xml
├── scripts/
│   └── prerender-routes.js
├── src/
│   ├── pages/
│   │   ├── AboutPage.jsx
│   │   ├── CareersPage.jsx
│   │   ├── ContactPage.jsx
│   │   ├── Home.jsx
│   │   ├── NotFoundPage.jsx
│   │   ├── PrivacyPage.jsx
│   │   └── ServicePage.jsx
│   ├── careersData.js
│   ├── i18n.jsx
│   ├── main.jsx
│   ├── PhoneInputField.jsx
│   ├── sharedComponents.jsx
│   ├── styles.css
│   └── translations.js
├── test/
│   ├── contact.test.js
│   └── prerender-routes.test.js
├── .gitignore
├── .env.example
├── index.html
├── package-lock.json
├── package.json
├── README.md
├── vite.config.js
└── vercel.json
```

`dist/` is generated by the production build and is not source code.

## Getting Started

Install a current Node.js release with npm. `package.json` does not declare a specific Node.js engine version.

In Windows PowerShell, from the repository directory:

```powershell
npm install
Copy-Item .env.example .env
```

For a fresh checkout, edit `.env` with the email configuration described below. Keep the file private and do not commit real credentials. Start the development server with:

```powershell
npm run dev
```

Vite prints the local URL when the server starts.

## Environment Configuration

`.env.example` documents the variables used by the contact endpoint. Create a local `.env` file and supply values appropriate for your setup:

```dotenv
RESEND_API_KEY=your_resend_api_key
CONTACT_TO_EMAIL=your-inbox@example.com
CONTACT_FROM_EMAIL=Rangnova <your-verified-sender@example.com>
```

The Vite configuration loads these variables for local development. In a deployed environment, configure them as server-side environment variables in the hosting platform. Do not expose `RESEND_API_KEY` in frontend code or publish real credentials.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server, including local middleware for the contact endpoint. |
| `npm run build` | Builds the frontend and prerenders the configured routes into `dist`. |
| `npm run preview` | Serves the built frontend locally for preview. |
| `npm run test` | Runs the test files with Node.js’s built-in test runner. |

## Testing

Tests use the Node.js built-in `node:test` runner and can be run with `npm run test`.

- `test/contact.test.js` checks method and content-type handling, oversized requests, missing email configuration, invalid consent, normalized email delivery, and provider failures.
- `test/prerender-routes.test.js` checks generated route metadata and verifies that Vercel’s explicit route rewrites come before the single-page-app fallback.

These tests cover selected contact-endpoint and prerendering behavior; they do not represent a claim of complete test coverage.

## Deployment

The repository includes a Vercel configuration. It defines security and cache headers, canonical trailing-slash redirects for non-root pages, rewrites for the prerendered routes, and a fallback to the frontend entry point that excludes API paths. The build script generates the prerendered HTML in `dist`.

The contact endpoint depends on the three email environment variables being configured in the hosting environment. No deployment script is defined in `package.json`.

## Security and Privacy Notes

- The contact handler restricts requests to JSON `POST` requests, caps request bodies at 16 KiB, validates required values and lengths, checks email format and consent, and rejects a non-empty honeypot field.
- `vercel.json` configures `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and `Strict-Transport-Security` headers.
- Contact inquiries are sent by email through Resend. The contact endpoint does not write inquiry records to an application database. Messages may remain in the configured mailbox according to that mailbox’s retention settings.
- Hosting, Resend, and the receiving email provider may process request or message information as needed to provide their services. See the Privacy page for the site’s description of contact-form handling.
- Never commit `.env` files or expose email API credentials in frontend code.

These are the protections and handling described by the current implementation and configuration, not a claim that the site is fully secure or that all provider-side processing is controlled by this application.

## Project Scope and Limitations

This repository implements a public-facing company website and a contact-by-email flow. It does not provide a CRM, admin dashboard, customer database, analytics system, or database-backed inquiry history.

The careers page provides career-related information, but `jobs` is currently an empty array, so no vacancies are published. Role-specific email applications are disabled, and the site does not provide a job-application management workflow. Career content marked as proposed or example data should not be read as a confirmed company benefit or recruitment policy.

Email delivery depends on valid deployment configuration and the external Resend service. The repository does not include a separate analytics integration or automated deployment pipeline. No license file or license declaration is included in the repository metadata.
