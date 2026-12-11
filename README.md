# EduCore Education Dashboard

EduCore is being developed as a South African school management and academic assessment platform, with a strong focus on CAPS/ATP-aligned assessment workflows.

## EduCore 2.0 — current V2 foundation

The `v2-foundation` branch contains an expanded interactive front-end prototype:

- Learner register and class filtering
- Assessment builder with sections, question maximum marks and curriculum/skill tags
- Automatic section and assessment totals
- Marks capture in spreadsheet mode and one-learner-at-a-time mode
- Mark validation and support for absent/incomplete entries
- Question and skill analytics
- Rule-based SPIP draft suggestions
- School settings, local JSON backup/restore and CSV marks export

## Try the prototype

Open `index.html` from the `v2-foundation` branch using GitHub Pages or a local static web server. No build step is required for this prototype.

## Important: prototype vs production

This branch is a functional front-end demonstration, not yet a secure multi-user school system. Data is stored in the current browser using `localStorage`. It is not synchronised between teachers or devices and should not be used to store real learner personal information.

Production still requires, at minimum:

- Secure user authentication and role-based access
- A backend API and shared PostgreSQL database
- School/tenant data isolation and audit trails
- Server-side validation, backups, monitoring and recovery
- POPIA-aligned privacy, retention and access controls
- Automated tests, security review and a pilot deployment

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the target architecture, data model, core rules and implementation phases.

## Branches

- `main`: earlier V1 prototype
- `v2-foundation`: EduCore 2.0 development foundation

