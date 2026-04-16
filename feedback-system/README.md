# EduFeedback — Student Feedback Portal
A complete frontend-only feedback system with student & admin portals.

## Files
- `index.html` — Landing page (choose Student or Admin)
- `student-login.html` — Student login
- `feedback-form.html` — 5-step feedback form with topic spinner
- `admin-login.html` — Admin login
- `admin-dashboard.html` — Admin dashboard with charts & export

## Quick Start
Open `index.html` in any browser. No server needed.

## Demo Credentials
**Students:** STU001 / student123 | STU002 / pass123  
**Admin:** admin / admin2026

## Features
- 🎡 **Spinning Topic Wheel** — 10 preset topics + custom input
- ⭐ **Star Ratings** — Overall + 5 aspect ratings
- 📊 **Admin Dashboard** — Charts, filters, CSV export
- 💾 **LocalStorage** — Submissions persist across page reloads
- 📧 **Email** — Feedback sent via `mailto:` or EmailJS

## Email Setup (EmailJS — Free)
1. Sign up at https://www.emailjs.com
2. Create an Email Service (Gmail, Outlook, etc.)
3. Create a Template with these variables:
   `{{to_email}}`, `{{from_name}}`, `{{student_id}}`, `{{department}}`,
   `{{semester}}`, `{{faculty}}`, `{{topic}}`, `{{feedback_type}}`,
   `{{rating}}`, `{{aspects}}`, `{{feedback}}`, `{{suggestions}}`, `{{submitted_at}}`
4. In `feedback-form.html`, update these 3 constants:
   ```js
   const EMAILJS_SERVICE_ID  = 'YOUR_SERVICE_ID';
   const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID';
   const EMAILJS_PUBLIC_KEY  = 'YOUR_PUBLIC_KEY';
   const USE_EMAILJS = true;  // ← set to true
   ```

## Without EmailJS
Leave `USE_EMAILJS = false`. Clicking "Send to Admin" opens your
default email client with a pre-filled message.

## Admin Email
On the preview page (step 5 of the feedback form), students enter
the admin email. Default is `admin@edufeedback.edu` — change it to
your institution's email.
