# Hi, I'm Mark Kinuthia

**Full-stack developer in Kenya.** I build web apps end to end, from the database schema and API to the UI, the tests and the CI pipeline. I'm especially interested in AI that runs offline on ordinary hardware, so patient and business data never has to leave the machine.

Right now I'm building an **offline clinical consultation assistant**: local speech recognition with Whisper, a quantized medical LLM and an encrypted local database, all on a desktop with no internet connection.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)

---

## Featured projects

### [socialNET Intelligence](https://github.com/kinuthia-mark/Social-intelligence)

Brand monitoring dashboard: mentions, sentiment, crisis alerts, PDF reports and a data assistant. **Next.js 16 + TypeScript** frontend, **Django REST Framework** API.

<a href="https://github.com/kinuthia-mark/Social-intelligence"><img src="https://raw.githubusercontent.com/kinuthia-mark/Social-intelligence/main/docs/screenshots/dashboard.png" alt="socialNET dashboard" width="100%"></a>

- Wrote a sentiment and risk engine from scratch: handles negation, intensifiers, emoji and shouting, finds risk terms such as "recall" or "lawsuit", and agrees with 7 of 8 hand-labelled posts
- Every KPI, chart and the brand health score is computed from about 10,000 mentions in the database, each labelled by that engine
- JWTs never reach page scripts: Next.js route handlers keep them in httpOnly cookies, with refresh-token rotation and blacklisting
- 42 API tests, 17 frontend tests (Vitest), type check, production build and a full Docker Compose run in CI

---

### [eQueue](https://github.com/kinuthia-mark/Equeue-project)

Digital queue for any business where people wait their turn, such as clinics, salons, banks and repair shops. Customers join from their phone and watch the line get shorter, staff call the next person with one button, and a TV shows who goes where. Services, counters and staff are set up in the browser. **Laravel 12**.

<a href="https://github.com/kinuthia-mark/Equeue-project"><img src="https://raw.githubusercontent.com/kinuthia-mark/Equeue-project/main/docs/screenshots/board.png" alt="eQueue waiting-room display board" width="100%"></a>

- Wait estimates learned per service from real `called_at` / `completed_at` history
- Race-safe: queue numbers and "call next" run in locked database transactions, so two staff can never call the same person
- 59 tests on PHP 8.2 and 8.3, Pint style check, and a production-style Docker image (Apache, OPcache, cached config) started and checked in CI

---

### [Devsec-gate](https://github.com/kinuthia-mark/Devsec-gate)

Reusable GitHub Action that scans a container image and blocks the build only for flaws attackers are likely to use. Everything else is recorded. Each run comes with a dashboard that says what to fix and why; [see the live demo](https://kinuthia-mark.github.io/Devsec-gate/). **Python, Open Policy Agent (Rego), Trivy, GitHub Actions**.

<a href="https://kinuthia-mark.github.io/Devsec-gate/"><img src="https://raw.githubusercontent.com/kinuthia-mark/Devsec-gate/main/docs/dashboard.png" alt="Devsec-gate dashboard listing the packages to upgrade before the build can pass" width="100%"></a>

- Decides using CISA's list of exploited flaws, EPSS attack likelihood and fix deadlines, and gets stricter when any of that data is missing
- A pull request can't excuse itself: settings and exceptions are read from the base branch, and every exception needs a reason and an expiry date
- 153 Python tests and 24 policy tests; CI also runs the Action on itself, where a clean scan must pass and a deliberately vulnerable demo must be blocked

---

### [Nyumbani Website Rebuild](https://github.com/kinuthia-mark/Nyumbani-website-rebuild)

Website and content admin for a children's home in Kenya. **PHP 8 + MariaDB**.

<a href="https://github.com/kinuthia-mark/Nyumbani-website-rebuild"><img src="https://raw.githubusercontent.com/kinuthia-mark/Nyumbani-website-rebuild/main/docs/screenshots/blog.png" alt="Nyumbani blog page" width="100%"></a>

- Hashed passwords, prepared statements, safe uploads, CSRF tokens on every admin form, and no state change ever triggered by a plain link
- A Playwright browser test drives the whole admin against a real database in CI, including forged requests that must be refused
- Runs with one `docker compose up`

---

### More

| Project | What it is | Built with |
|---|---|---|
| [Medical-Pro](https://github.com/kinuthia-mark/MedicalProV1) | Turns a written consultation into a SOAP note and shows who said each line. Lines with no source are marked, and unfinished notes can't be copied or saved. [Try the browser demo](https://kinuthia-mark.github.io/MedicalProV1/), with recorded AI answers about made-up patients. 244 automated checks | Godot 4, GDScript, Gemini API |
| [Comfort Executive Suites](https://comfort-executive-suites.pages.dev/) | Live website for a hotel in Kiserian, with seven room types and rates linked to the hotel's booking form. A scroll-driven opening with a still version for reduced motion, validated HTML, WebP photos, and CI with link checks and an image size limit | HTML, CSS, JavaScript (GSAP), Cloudflare Pages |
| [Offline Clinical Consultation Assistant](https://github.com/kinuthia-mark/Offline-Desktop-Based-Medical-Professional-Clinical-Consultation-Assistant-) | Records a consultation, transcribes it and drafts clinical notes, fully offline (in progress) | Python, Whisper, local LLM, SQLCipher |

---

## What I work with

| Area | Tools |
|---|---|
| Languages | Python, TypeScript / JavaScript, PHP, SQL, C#, Java, GDScript |
| Backend | Django REST Framework, Laravel, Node.js |
| Frontend | Next.js, React, Tailwind CSS, Bootstrap, TanStack Query |
| Data | MySQL / MariaDB, SQLite, SQLCipher, Firebase |
| AI | Whisper, local LLMs (GGUF quantization, Ollama), Gemini API, lexicon-based NLP |
| Testing | PHPUnit, pytest, Django test runner, Vitest, Playwright, OPA test |
| DevOps and security | Docker, GitHub Actions, Terraform, Open Policy Agent, Checkov, TFLint, Trivy |

## How I build

- **Tests and CI from the start.** Every project here runs its checks on each push, and the Docker setups are started and exercised in CI, not just built.
- **Security by default.** Secrets in environment variables, CSRF on every form, prepared statements, unguessable links, least-privilege database users.
- **READMEs that explain the system**, with architecture diagrams, data models and screenshots, not just install steps.
