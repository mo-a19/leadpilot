# LeadPilot: AI Lead CRM

Never lose a lead. Follow up in seconds.

LeadPilot captures leads from a website, calls and WhatsApp, scores them with AI, replies fast and moves every deal from new to won.

**Live demo:** https://mo-leadpilot.netlify.app

![LeadPilot landing page](docs/screenshot.png)

## Features

- **Pipeline board** with stages from New to Won
- **Lead capture** and a lead list with AI scores
- **Follow-up sequences** and meeting booking
- **Reports** on pipeline and team results
- **Team and billing** screens
- **Role-based demo logins:** Owner/Admin, Sales Rep and Viewer

## Tech stack

| Part | Used |
| --- | --- |
| Front end | HTML, CSS, vanilla JavaScript |
| Data | Browser localStorage |
| Hosting | Netlify (`netlify.toml` included) |

## Run locally

No build step.

```bash
git clone https://github.com/mo-a19/leadpilot.git
cd leadpilot
python3 -m http.server 8000
```

Open http://localhost:8000 and click **Try live demo**.

## Demo limits

- All leads, companies and people are fictional.
- Messaging and payments are simulated and labelled in the app.
- Data stays in one browser.

## Production path

Next.js with Supabase (Auth, Postgres, row-level security), Stripe billing, Twilio for WhatsApp and SMS, and lead scoring with OpenAI or Claude on the server. API keys live in hosting environment variables, never in client code.
