# Knexa AI: changes, rotation and deployment checklist

Status: code changes are complete and tested locally (21/21 backend tests passing). Nothing has been pushed to GitHub, deployed to Vercel or Render, or changed in production environment variables.

## 1. Credential rotation (required before going live)

The repository is public. `.env.example` in commit dd6daf1 and in HEAD contained real-looking values. Treat every value below as exposed and rotate it. Names only are listed here.

- PAYSTACK secret key (rotate in the Paystack dashboard)
- GROQ_API_KEY (rotate in the Groq console)
- GEMINI_API_KEY (rotate in Google AI Studio)
- UPSTASH_REDIS_REST_TOKEN (rotate in Upstash, then update the Render service)
- SECRET_KEY (generate a new value; this signs everyone out and invalidates recovery-linked sessions, so schedule it)
- Any Upstash REST URL that was committed

The working `.env` in the uploaded archive was never committed to git. Rotate its values anyway, because the archive was shared.

## 2. Git history purge (run only after your approval)

The old values remain in history. After rotation, purge them with:

    git filter-repo --path .env.example --invert-paths   # or --replace-text for exact strings
    git push --force origin <branch>                    # only after approval

Collaborators must re-clone after a history rewrite.

## 3. Environment variables

Set these in Render (names only; never commit values):

- SECRET_KEY (required in production; the app refuses to start without it)
- PUBLIC_APP_URL (required in production for Paystack callbacks)
- TURNSTILE_SITE_KEY and TURNSTILE_SECRET_KEY (optional; enables the sign-up bot check)
- ADMIN_IP_ALLOWLIST (optional; comma-separated IPs allowed to use owner admin routes)
- ACCOUNTS_PER_HOUR, LOGIN_PER_ACCOUNT_HOUR, RECOVER_PER_ACCOUNT_HOUR (optional tuning)
- PENDING_PAYMENT_TTL (optional, default 86400)
- RESTRICTED_MSG and DEVICE_RESTRICTED_MSG (optional wording)

See `.env.example` for placeholders.

## 4. Behaviour changes users will notice

- Checkout requires a valid receipt email. Paystack receives it and it is saved to the account.
- New accounts must choose a username on first sign-in. Usernames are not unique; Knexa IDs are.
- Restricted accounts and devices are refused on existing sessions and protected APIs, with a clear message. Account records and payment history are preserved.
- Dashboard stats are real. They start from the date the results log ships; earlier exams were never stored.
- Service worker cache renamed to `knexa-shell-v3`, so clients get the new shell.

## 5. Deployment steps (after approval)

1. Rotate credentials (section 1).
2. Set Render environment variables (section 3).
3. Push the branch, confirm the Render build passes, and run the smoke checks: sign-in, checkout initialisation with a test key, webhook signature rejection, and the dashboard in light and dark themes.
4. Merge to the production branch.

## 6. Not yet verified

- A browser (Playwright) visual check of the dashboard at desktop and phone widths in both themes has not been run.

## Update: sign-in, payer details and admin panel

- Sign-in is remembered on the device (stored in localStorage, not sessionStorage). Opening the app signs you in automatically until you sign out or the 30-day session expires. Users signed in before this update need to sign in once.
- Signed-in users open Solve as their home. The Dashboard stays in the menu and in the bottom bar.
- Admin payments now show: paid date and time, the email used to pay, plan, reference, username with Knexa ID, amount and status.
- Payment records get two new informational fields, `payer_email` and `paystack_paid_at`, saved when a payment is verified or confirmed by Paystack's webhook. They never change payment status, amount or subscription. Older payments have no `payer_email`; the table then shows the email typed at checkout.
- Admin users table shows the account's contact (receipt) email, as a mailto link.
- Admin device lists show the username of each device's owner.
- Placeholder text: "Username" replaces the example name in the username fields.
- Local testing: when the page is opened from localhost it calls the local server.
