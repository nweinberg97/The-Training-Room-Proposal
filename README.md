# The Training Room app: proposal

Proposal portal for Clifford Starks: why it's worth it, the package, pricing, payments, booking, and a dated plan for the month.

## Going live

Everything is set in one place: the `CONFIG` block near the top of the `<script>` in `index.html`. Any blank value keeps that part in sandbox mode.

| Setting | What to put |
| --- | --- |
| `nitaiEmail` | Your email, shown in the footer for questions |
| `calendly` | Your Calendly link. The page fills in his name and email |
| `stripe.m1`, `m2`, `m3` | Stripe Payment Links for $1,000, $750 and $750 (USD). Only the public link (https://buy.stripe.com/...). Never put a Stripe secret key in this file. |
| `stripe.care` | Optional: the $250/month care plan link |
| `startDate` | The agreed kickoff date, `YYYY-MM-DD` |
| `progress` | Live mode: the date each payment arrived, and the stage (0 building, 1 ready for clients, 2 live) |

Once `stripe.m1` and `calendly` are both filled in, the sandbox banner disappears.
