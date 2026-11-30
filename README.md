# Gorilla Cycling Club ride booking prototype v0.4.22

[Open the deployed demo](https://gorilla-ride-booking-demo.vercel.app)

## User guides

- [Member guide](docs/member.md)
- [Ride leader guide](docs/leader.md)
- [Administrator guide](docs/admin.md)

The in-app Help tab shows guides relevant to the selected demo account. Administrators and ride leaders retain member booking capabilities. Administrators can edit role permissions and membership status from Members & roles. Mathew Mitchell is the sole administrator in the default demo directory.

## Demonstration limitations

Static browser-only prototype; no authentication, actual membership verification or shared database. Supplied names and photos are illustrative; membership statuses, permissions, contact details, historical results and bookings are simulated. Obtain club and photographer approval before public circulation. Do not enter real personal information. Role selection is not security. Weather, notifications and clock are simulated. No PAYG, payments, waitlist, actual attendance or automatic calendar sync. All changes stay in local storage; Reset demo discards them.

## Run and test

Serve the root locally with `python -m http.server 8000` or open index.html. Run `node test.js` for dependency-free logic tests. The tests are not browser, concurrency or production security tests. The simulated clock begins Thursday 3 December 2026 at 10:05.

## Deployment

The existing GitHub main branch is linked to Vercel. Commits automatically trigger deployment. For a new deployment, import the repository as Other, with no build step and the root output directory. No environment variables are needed for the prototype. Never commit credentials or deploy a home directory.

## Before production

Implement server-side authentication, role and membership checks, verified Squarespace entitlement, database transactions and capacity constraints, privacy controls and retention, backup, secure roster access, real forecasts and notifications, integration and concurrency tests. Verify committee policies on safety thresholds, rules acceptance, trial and payment arrangements. The historical sample data is synthetic and must not be used for awards or decisions about actual members.
