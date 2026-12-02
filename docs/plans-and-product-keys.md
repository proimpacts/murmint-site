# Plans, payments and product keys

How Murmint's paid plans work, and how to set them up on your own deployment. No real keys or secrets belong in this
repo: put them in `site/discord.env` on your own PC (git-ignored) or in your host's environment variables.

## What happens when someone buys a plan

1. They pick **Starter**, **Basic** or **Max** on the Plans page. The button opens `/checkout/<plan>`.
2. If they aren't signed in, they sign in with Discord first and come straight back. A plan always belongs to a Discord account.
3. Stripe Checkout takes the payment.
4. Stripe sends them back to `/purchase`, which checks with Stripe that the payment finished and belongs to them, and shows their **redeemable code** (a product key, `MURM-XXXX-XXXX-XXXX-XXXX`).
5. Buying a plan gives **instant closed-alpha access**: their Discord ID is added to the alpha access list and they get the Alpha Tester role, so they can download Murmint right away.
6. `/purchases` lists every code they bought and where each one is in use. `/billing` opens Stripe's customer portal to change the card or plan, or cancel.

Stripe's webhook does the same work in the background, so the code and the alpha access exist even if the buyer closes the tab before `/purchase` loads. A purchase only ever gets one code.

## Using a plan in the app

There are two ways, and either is enough:

- **Sign in** in the app (Settings → General → Account) with the Discord account that bought the plan. The plan turns on by itself, on every PC signed in that way.
- **Product key**, for people who'd rather not sign the app in: paste the code under **Settings → General → Product keys** and press **Redeem**.

A product key is redeemed once and locked to one PC. Each install makes its own random device ID and secret, kept encrypted on that PC; the server keeps only the ID and a hash of the secret, and every request about the key is signed with it. To move a key, press **Remove from this PC** in the app, or **Remove from that device** on `/purchases`, then redeem it on the other PC.

The app never stores the code itself, only the plan and the code's last four characters, and the server never sends an unused code back to the app.

When the subscription lapses, the key stays locked to its PC but unlocks nothing until the plan is paid again.

## Server endpoints

| Route | Who | What it does |
|---|---|---|
| `GET /checkout/<plan>` | signed in with Discord | starts Stripe Checkout for `starter`, `basic` or `max` |
| `GET /purchase?session=…` | the buyer | confirms the payment and shows the redeemable code |
| `GET /purchases` | signed in | the buyer's codes; `POST /purchases/release` frees one from its device |
| `GET /billing` | signed in | Stripe's customer portal |
| `POST /api/billing/webhook` | Stripe (signed) | records payments and subscriptions, issues codes, gives alpha access |
| `POST /api/keys/validate` | the app (device-signed) | is this code valid and unused |
| `POST /api/keys/redeem` | the app (device-signed) | redeems a code and locks it to this PC |
| `POST /api/keys/release` | the app (device-signed) | this PC lets go of its code |
| `GET /api/entitlement` | the app | what this PC, or its signed-in account, may use |

`/api/entitlement` answers with whether the plan is active, which plan, and the features it unlocks for the plan's AI
(`aiPrompts`, `hostedModels`, `chooseModels` on Max, `monthlyWords` on Starter). Wrong codes are limited to a handful an
hour per device.

## Stored data

Codes are kept in the server's data store (`DATA_DIR/state.json`, which should be on a persistent volume) under `codes`,
one record per code: `code`, `plan`, `purchaser` (Discord ID), `subscription`, `created_at`, `redeemed_at`,
`redeemed_by` (device ID), a hash of the device's secret, and `status` (`unused` or `redeemed`). The server creates the
table on start-up if it's missing. Subscriptions are kept under `billing`, by Discord ID: plan, status, Stripe customer
and subscription, and the end of the paid month.

## Setting it up

### 1. Stripe

1. In the Stripe Dashboard, create a product for each plan with a **monthly recurring price** in USD, and give each price a **lookup key**: `murmint_starter_monthly`, `murmint_basic_monthly`, `murmint_max_monthly`. The server finds prices by these keys, so prices can change in Stripe without touching code.
2. **Developers → Webhooks → Add endpoint**: `https://<your site>/api/billing/webhook`, with these events:
   `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`,
   `customer.subscription.deleted`, `invoice.payment_failed`. Copy its **signing secret**.
3. **Settings → Billing → Customer portal**: turn it on and save, so `/billing` works.

Use test mode keys while trying it out; switch to live keys when you go live.

### 2. Settings

Alongside the Discord settings in the main README, add (values left out on purpose):

```
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
DISCORD_ACCESS_CHANNEL=
```

- The Stripe secret key and the webhook's signing secret come from the Stripe Dashboard.
- The access channel is the private staff channel whose posted Discord IDs get alpha access. Buying a plan posts the buyer's ID there.
- The Discord bot needs **Manage Roles**, and its role must sit above **Alpha Tester**, to give the role.
- The Discord application's redirect list needs `<PUBLIC_URL>/auth/discord/callback`.

### 3. Deploy

1. Deploy the server as usual (it serves the built `website/` folder and listens on `$PORT`).
2. Add the settings above as environment variables on the host. Never commit them.
3. Mount a persistent volume at `/data` (or set `DATA_DIR`), so codes and subscriptions survive deploys.
4. After the first deploy, send a test event from the Stripe webhook page: it should answer `200`. A `400` means the signing secret doesn't match; a `503` means it isn't set.

### 4. Check it works

With test keys: buy a plan with Stripe's test card, check `/purchase` shows a code, redeem it in the app, then try the same code on a second PC (it should say **Code invalid or already used.**). Remove it from the first PC and redeem it on the second.
