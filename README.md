# Moked · Customer intake

![New inquiry → Qualification → Booking](docs/portfolio-flow.svg)

An independent business receives a WhatsApp inquiry. Moked keeps the lead, qualification and appointment in one workflow so the owner can follow up after the conversation.

**WhatsApp · Supabase · Booking workflows**

[Product](https://moked-ten.vercel.app) · [Database notes](./docs/SUPABASE.md)

[More work by Yoni Levy](https://github.com/YoniLevy10/levy_tech_site#readme) · [Contact](https://www.linkedin.com/in/yoni-levy-6082a9358/)

---

## Project notes · עברית

מוקד תפעולי לעצמאים בישראל — ממיר שיחות לתוצאות עסקיות מדידות (לידים, תורים, הכנסות, שימור). WhatsApp הוא ערוץ תקשורת; הלוגיקה והנתונים בבעלות MOKED.

## קישורים

| | כתובת |
|--|--------|
| נחיתה (`/`) | https://moked-ten.vercel.app |
| Dashboard | https://moked-ten.vercel.app/dashboard |
| Login / Superadmin | …/login · …/superadmin |

פריסה אחת: שער הנחיתה ב־`/` והמערכת ב־`/dashboard`.

מסמכים: [`STATUS.md`](./STATUS.md) · [`docs/MOKED-DIFFERENTIATION.md`](./docs/MOKED-DIFFERENTIATION.md) · [`docs/MOKED-SUMMIT-PLAN.md`](./docs/MOKED-SUMMIT-PLAN.md) · [`docs/SUPABASE.md`](./docs/SUPABASE.md) · [`docs/META-CAPABILITY-AND-MARKET.md`](./docs/META-CAPABILITY-AND-MARKET.md)

## הרצה

```bash
npm install && npm run dev
```

### Superadmin

ב־`.env.local`:

```bash
ADMIN_EMAILS=you@mail.com
ADMIN_BOOTSTRAP_PASSWORD=moked-admin-change-me
AUTH_SECRET=change-me
```

ואז `/login` → `/superadmin`.

## גלים

| גל | תהליכים |
|---|---|
| A | Intake, Qualification, Booking |
| B | Reminders, Retention |
| C | Quote |
| D | Payment (אחרון; ספק `demo`) |

```bash
AUTO_SETUP=1 npm run smoke:wave-a
```
