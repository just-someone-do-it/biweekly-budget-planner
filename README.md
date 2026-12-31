# Budget & Planner — 2027 ADHD Biweekly Paycheck Edition

Independent static product. No build step.

- `index.html`: fictional demo, simulated as of January 20, 2027 (not the user's actual date); reset/reload discards changes.
- `buyer/index.html`: blank first-visit setup, browser-local persistent storage under a unique Biweekly Edition key, actual local date, JSON backup and yearly snapshots.
- Anchored 14-day recurring paycheck schedule, actual receipt linked to scheduled occurrence, prior or future cycle navigation, three-paycheck month counting, separate forecast and actual cash, current reserves and optional carry on rollover.
- Baseline pages: Home, Today, Paycheck Plan, Bills, Activity/Spending History, Setup, Envelopes, Calendar, Weekly Reset, Goals, Savings & Funds, Debt Tracker, Monthly/Yearly Review, Settings.
- No login, bank connection or cross-device sync. The two static pages do not provide purchase authentication. Noindex is not access control; anyone with the buyer link can open it. Backup private buyer data independently and do not commit a budget backup or buyer guide to this repository.
- Deploy the root with GitHub Pages. Both HTML files contain their own CSS and JavaScript and work from a repository subpath.
