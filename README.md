# Sahulat — Everyday Services Web UI

Sahulat ("One app for everyday services") is a responsive front-end web application for discovering, comparing, and booking verified service professionals across Pakistan (Karachi, Lahore, and Islamabad).

## Live Demo
- **Live Link:** https://rabiazubair191.github.io/sahulat-web-ui/

## Pages Included

### `index.html` — Landing Page
- Navigation header with Sahulat branding, links (`Home`, `Service`, `How it works`, `Help`), and `Sign In` / `Get Started` actions.
- Hero section ("Everyday services, simplified.") with a search bar and popular quick-search tags (AC Repair, Lab Tests, Electricity Bill, Home Tutor).
- Explore Categories grid (Home Services, Health, Bills & Top-ups, Education).
- How Sahulat Works 3-step overview (Choose a Service, Schedule or Pay Instantly, Relax with Sahulat Guarantee).
- Dark footer with quick links and 24/7 helpline details.

### `service.html` — Service Directory & Providers
- Category cards showing verified expert counts.
- Available Service Providers directory powered by `providers.json` with keyword search, category dropdown, area filter, Verified Only checkbox, and quick category filter pills.
- Provider cards displaying ratings, reviews, PKR price ranges, areas served, `View Profile`, and `Book Now` actions.

### `booking.html` — My Bookings
- Client-side booking tracker saved in browser `localStorage`.
- Filter tabs (`All`, `Pending`, `Confirmed`, `Completed`, `Cancelled`), booking reference IDs, date/time slot details, PKR estimates, and status/cancellation controls.

### `help.html` — Help Center & Contact
- Frequently Asked Questions accordion with topic filter pills (`All Topics`, `Bookings & Status`, `Verified Providers`, `PKR Pricing & Payments`) and `Expand All` / `Collapse All` controls.
- Contact Channels (Talk to Sahulat) with direct support email, helpline, and contact form.

## How to Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/rabiazubair191/sahulat-web-ui.git](https://github.com/rabiazubair191/sahulat-web-ui.git)

   ## AI Tools Used
- **Google Gemini:** Used for debugging assistance, checking responsiveness breakpoints, and structuring the `README.md` documentation.