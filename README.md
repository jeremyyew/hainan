# Hainan itinerary + trip-itinerary-site skill

- `index.html`: the live family-trip site (redacted: no booking codes or phone numbers).
- `template/`: reusable copy of the site with sample content and placeholder travellers.
- `skill/`: Claude skill `trip-itinerary-site`. It quizzes you about a trip, creates a Claude Doc, renders the website from `template/`, and keeps doc and site in sync (doc first, then site, GitHub, republish).

Install the skill by adding `skill/SKILL.md` (with `reference.md` alongside) as a Claude skill.
