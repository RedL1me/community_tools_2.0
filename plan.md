Community Tool-Sharing CMS

Scope Summary

A closed community mobile web platform (PWA-compatible) for tool-sharing, with OAuth2 authentication via Nextcloud. Members log in through Nextcloud, access restricted to configured groups. Users can list physical tools (drills, bikes, etc.) they're willing to lend, and others can browse the catalog, check availability, and book a tool for a specific date range.

Nextcloud OAuth2 Integration

Nextcloud supports OAuth2 authentication, allowing secure login without sharing passwords. The app uses the bahuma/oauth2-nextcloud PHP library for OAuth2 flows. Users initiate login via a "Login with Nextcloud" button, redirecting to Nextcloud's auth page. Upon approval, Nextcloud redirects back with an authorization code, exchanged for access/refresh tokens. The backend fetches user details (ID, name, email, groups) and checks membership in configured groups for access.

This requires:
- Nextcloud instance URL, client ID, and client secret configured as environment variables
- Configured allowed groups in the app (e.g., "toolsharers" group for access)
- Backend endpoints for OAuth2 flow (/auth/nextcloud for login, /auth/refresh for token renewal)
- Secure token storage (encrypted in database)

Key Features

- Tool catalog — members can add tools with a name, description, category, photos, and their contact/location info
- Availability & booking — each tool shows a calendar of bookings; any logged-in member can request a booking for a date range; the tool owner can approve/decline requests
- Browse & search — filter tools by category, availability, or keyword
- Group-restricted access — users in specified Nextcloud groups are auto-approved upon login; others are denied access
- OAuth2 Login — primary authentication method via Nextcloud redirect flow
- Mobile-responsive UI — touch-friendly interface with PWA features (installable app, offline catalog browsing)

Data Model (database needed)

Table

Key Fields

Users

nextcloud_id (string, primary key), first name, last name, email, role (member / admin), access_token, refresh_token, token_expires

Tools

name, description, category, photos, owner (linked → Users), availability notes

Bookings

tool (linked → Tools), borrower (linked → Users), start date, end date, status (pending / approved / declined / returned)

Groups (config table)

group_name (string, e.g., "toolsharers")

Assumptions

- "Group-restricted" means users log in via OAuth2, and access is granted only if they belong to configured Nextcloud groups — no pending status or manual approval
- The Nextcloud instance is accessible from the backend (not firewalled) and OAuth2 is enabled with a configured client
- Booking conflicts are surfaced visually (calendar/timeline) but not enforced at the database level (owner manages overlaps manually via approve/decline)
- No payment or deposit tracking is in scope
- Mobile web app runs in modern browsers with redirect support; PWA enhances mobile experience

Out of Scope

- In-app messaging between members
- Email notifications on booking status changes (can be added later with Nextcloud email integration)
- Ratings or reviews of tools/borrowers
- True SSO beyond OAuth2 (already implemented)