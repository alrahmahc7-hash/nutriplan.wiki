# NutriPlan Wiki

Welcome to the NutriPlan wiki. NutriPlan is a privacy-first, multilingual web app
that builds a daily eating routine from your body weight, with a tip for every
meal and a vitamin timetable.

> **Medical disclaimer:** NutriPlan gives general nutrition education, not medical
> advice. It is not for children, pregnancy, eating disorders or medical conditions.
> Talk to a doctor or registered dietitian before changing your diet or starting
> supplements.

## Contents
- [Getting Started](#getting-started)
- [How to Use the App](#how-to-use-the-app)
- [How the Numbers Are Calculated](#how-the-numbers-are-calculated)
- [Vitamin Timetable](#vitamin-timetable)
- [Languages](#languages)
- [Privacy and Security](#privacy-and-security)
- [Deployment](#deployment)
- [FAQ](#faq)

## Getting Started
Requires Node.js 22.13 or newer.

```bash
git clone https://github.com/<your-username>/nutriplan.git
cd nutriplan
npm install
npm start
```

Then open http://127.0.0.1:3000.

## How to Use the App
1. Create an account with your email and a password (at least 8 characters).
2. Enter your sex, age, height, weight, activity level, goal, eating style and
   wake-up time.
3. Click **Build my plan**.
4. Read your daily targets, your meal schedule with tips, and your vitamin timetable.
5. Use **Print / save as PDF** to keep a copy.

Your profile is saved, so your plan is ready the next time you log in.

## How the Numbers Are Calculated
| Item | Method |
| --- | --- |
| BMR | Mifflin-St Jeor equation |
| TDEE | BMR multiplied by an activity factor (1.2 to 1.9) |
| Lose weight | TDEE minus 20%, capped at 550 kcal (about 0.5 kg per week) |
| Gain weight | TDEE plus 300 kcal |
| Protein | 1.2 to 1.6 g per kg, capped at 35% of calories |
| Fat | 27% of calories |
| Carbs | Remaining calories |
| Water | About 32 ml per kg, clamped to 1.5 to 4 L |

**Safety rules**
- Adults only (18+).
- Calorie floor: 1,500 kcal for men, 1,200 kcal for women.
- No weight-loss plan if BMI is under 18.5; the plan switches to maintenance.

## Vitamin Timetable
The timetable covers **timing only, never doses**. The right dose depends on blood
tests and a clinician.

| Supplement | When | Note |
| --- | --- | --- |
| Multivitamin | Breakfast | Fat in the meal helps absorption |
| Vitamin B12 | Breakfast | Important for vegans |
| Vitamin C | Breakfast | Helps iron absorption |
| Vitamin D | Lunch | Fat-soluble, take with the biggest meal |
| Omega-3 | Lunch | Reduces fishy aftertaste |
| Zinc | Lunch | Keep away from iron and calcium |
| Iron | Mid-afternoon | Only if a test shows a need; avoid tea, coffee, dairy |
| Calcium | Dinner | Small amounts, away from iron |
| Magnesium | Before bed | Can help you relax |

## Languages
English, Arabic, Kurdish (Sorani), Turkish and French, with right-to-left layout
for Arabic and Kurdish. To add a language, copy the `en` block in
`public/i18n.js`, translate it, and add the code to `LANGS` in `src/app.js`.
`npm test` checks that no translation is missing.

## Privacy and Security
- No trackers, analytics or third-party requests.
- Passwords are hashed with scrypt.
- Sessions use an HTTP-only, SameSite=Strict cookie.
- Login and sign-up are rate limited.
- You can download all your data or delete your account permanently at any time.

## Deployment
- Run with Docker: `docker build -t nutriplan .`
- Serve it behind an HTTPS reverse proxy (Caddy, nginx, Traefik).
- Set `NODE_ENV=production` and `TRUST_PROXY=true`.
- Back up the SQLite file in the `data` folder.

## FAQ
**Does it replace a doctor or dietitian?**
No. It gives general guidance only.

**Why is there no supplement dose?**
Doses depend on your blood tests and health history, so a clinician should decide.

**Can I use it if I am under 18 or pregnant?**
No. Please ask a doctor or dietitian.

**Is there email verification or password reset?**
Not yet. Both need an email-sending service (SMTP) and are planned.