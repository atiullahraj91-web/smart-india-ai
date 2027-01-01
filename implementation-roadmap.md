# SMART INDIA AI — implementation roadmap

## Phase 0 — current starter
The supplied Flutter source is a front-end demo. It has navigation and placeholder service screens only. It has no backend, authentication, admin publishing, external API integrations or production data storage.

## Phase 1 — safe MVP foundation
- Define user roles: customer, service partner, moderator and admin.
- Choose initial launch geography and one or two services; do not launch every marketplace category at once.
- Create backend, database, role-based access, audit logging and backups.
- Add privacy notice, terms, consent records, grievance/support contact and account deletion process.
- Implement phone login with a reputable authentication provider; never store OTPs.

## Phase 2 — government information hub
- Admin creates a notice with title, authority, official URL, publish date, last-verified date, eligibility summary and deadline.
- Moderator verifies the official source before publishing.
- App labels content as informational and links out to the official portal.
- Add saved notices and optional reminders. Do not scrape or republish restricted content without permission.

## Phase 3 — service marketplaces
Launch each category only after onboarding real providers. Define service areas, price display, cancellation/refund rules, provider verification, support escalation and incident handling. Add maps and payment provider integration only after credentials, contracts and compliance review.

## Phase 4 — AI assistant
Use a server-side AI integration; keep secrets off the mobile app. Disclose AI-generated answers, ground government answers in approved sources, show citations/links, and provide a route to human support. Do not use AI to make eligibility or legal decisions on behalf of authorities.

## Release gates
- Automated build and tests pass.
- Privacy/security review completed.
- No secrets committed to Git.
- Android permissions are minimal and explained.
- Play Store listing, privacy policy, support details and content declarations are ready.
