# Changelog

> Requires oks-ui ^1.7.0

## [Unreleased]

## [1.0.2] — 2026-12-06

### Changed

- Updated to oks-ui `^1.7.0` (from `^1.6.0`).

## [1.0.1] — 2026-11-10

### Changed

- Updated to oks-ui `^1.6.0` (from `^1.4.1`).

### Fixed
- Text contrast meets WCAG AA (4.5:1) in light and dark. Solid primary buttons are blue 600 (were 500, 3.7:1 under
  white labels), solid success buttons green 700, and links and accents in light mode use primary 600. Initials
  circles are drawn at 50% lightness (were 60 to 62%, down to 3.2:1 for some hues), the "+N" member count is
  amber 700 with a label that flips with the theme, and wallet addresses use success 700. In the store, sale and
  status badges are danger 600 with a label that flips with the theme, and the search term is danger 700; the
  active checkout step and the activity dates are 700 shades; solid warning buttons keep oks-ui's own fill.
- Links in the text of the 404 and 500 pages are underlined, so they are not told apart by colour alone.
- No sideways scrolling at 390 px on Billing plans (the table's screen-reader labels escaped its scroll area and
  widened the page to 653 px) or on the branded two-factor page (the one-column grid was 400 px wide).
- Desktop pages no longer show a second scrollbar. The panel's bottom margin made the page about 15 px taller than the window; the frame is now the window's height.

### Security
- Next.js 16.4.0 to 16.4.6, for three advisories in 16.0.0 to 16.4.0 (GHSA-2464-fhr4-w9xw, GHSA-673q-mjm6-r5xr, GHSA-p3m5-59mp-jv5r). The GitHub Pages demo is a static export with no server, so it was not exposed; running the template with `next start` was.

## [1.0.0] — 2026-10-13

### Added
- Project scaffold: Next.js App Router, TypeScript, Tailwind v4 (layout only), oks-ui.
- Application shell: fixed sidebar with grouped navigation and "Show more" rows, space switcher, search through a command palette (`cmd + /`), user menu, notifications and chat drawers, mobile menu drawer.
- Dashboard with highlights, teams table, block list and charts.
- Public Profile: nine profile layouts, projects (2 and 3 columns), works, teams, network, activity, campaigns (card and list) and an empty state.
- My Account: get started, user and company profile, four settings layouts, billing (basic, enterprise, plans, history), security (overview, allowed IPs, privacy, devices, backup and recovery, sessions, log), members and roles (teams, team info, members, import, roles, permissions toggler and check), integrations, notifications, API keys, appearance, invite a friend and activity.
- Network: get started, five user-card layouts and six user tables.
- Store - Client: home, search results (grid and list), product details, wishlist, four-step checkout, my orders and order receipt.
- Authentication: Classic and Branded layouts for sign in, sign up, two-factor, check email and the three reset-password screens; welcome message; account deactivated; 404 and 500 pages.
- GitHub Pages demo: a static export built and deployed by a workflow on every push to `main`.
- Component gallery at `/components`: buttons, form fields, feedback, navigation, data and overlays.
- README screenshots in `screenshots/`.
- Light and dark themes with a saved preference.
- Reusable building blocks: `Surface`, `PageHeader`, `Container`, `DataGridCard`, tile grids, help cards, FAQ card, generated product art.

### Changed
- All sample names, copy and data are original content.
- Component sizing follows a 28 / 34 / 40 px density scale through theme tokens.
- Modals, drawers and date pickers render only in the browser so server and client output always agree.

### Fixed
- Store search shortcut badge no longer wraps onto two lines.
- Sign-in and sign-up screens use the page surface colour behind the form.
- Dark theme no longer inverts status colours twice, which left tinted backgrounds, chips and offer cards light.
- Dark-on-dark buttons now invert correctly in dark mode.
- Low-contrast badges on the storefront were darkened.
- Account activity no longer overflows the page on narrow screens.

### Removed
- First-pass placeholder pages and routes that no navigation entry pointed to.
- Unused components, helpers and style rules.

## [0.1.0]

- Initial scaffold.
