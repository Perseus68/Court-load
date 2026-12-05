# Turn on the Claude buttons (one-time setup, about 20 minutes)

The "Write this week's practice plan" and "Ask Claude about form & fatigue" buttons need a small server that holds your Anthropic API key. The server is a Supabase Edge Function called `coach` (code in `supabase/functions/coach/index.ts`). The same server will be used by the Android app later.

Never paste your API key into a chat, an email, the web page, or GitHub. It goes in exactly one place: Supabase Secrets (step 3).

## 1. Create your Anthropic API key

1. Go to <https://console.anthropic.com> and sign up. This is a separate account from your claude.ai chat account.
2. Open **Settings > Billing** and add a small amount of credit, for example $5.
3. Open **Settings > Limits** and set a **monthly spend limit**, for example $10. This is your safety net: Claude stops answering once it is reached.
4. Open **Settings > API keys** and click **Create key**. Name it `court-load`.
5. Copy the key (it starts with `sk-ant-`). It is shown only once, so keep the tab open until step 3.

## 2. Create the Supabase project

1. Go to <https://supabase.com> and click **Start your project**. Sign in with GitHub.
2. Click **New project**. Name: `court-load`. Make up a database password and save it in your password manager. Pick the region closest to you. Free plan is fine.
3. Wait a minute or two until the project is ready.

## 3. Add the secrets

1. In the left menu open **Edge Functions**, then **Secrets**.
2. Add these two, one at a time:
   - Name `ANTHROPIC_API_KEY`, value: the key you copied in step 1.
   - Name `COACH_PASSCODE`, value: a passcode you make up (for example three random words). You will type this once on each phone or computer that uses the page.
3. Click **Save**. You can now close the Anthropic tab.

## 4. Create the `coach` function

1. Still in **Edge Functions**, click **Deploy a new function**, then **Via Editor**.
2. Name it exactly `coach`.
3. Delete the sample code. Open [`supabase/functions/coach/index.ts`](../supabase/functions/coach/index.ts) on GitHub, click the **Copy raw file** button, and paste it into the editor.
4. Click **Deploy function**.
5. Open the function's **Details** (or **Settings**) tab and turn **Enforce JWT Verification** (sometimes called "Verify JWT") **off**, then save. The passcode protects the function instead.
6. Copy the function URL. It looks like `https://abcdefgh.supabase.co/functions/v1/coach`.

## 5. Connect the page

1. Open <https://perseus68.github.io/Court-load/> on your phone and go to **Matches & plan**.
2. Open **Claude connection** under "Weekly plan from Claude".
3. Paste the function URL into **Server address**, type your passcode, and tap **Save**.
4. Tap **Write this week's practice plan**. The answer appears as Claude writes it.

Repeat step 5 on each device. The address and passcode are saved only on that device.

## What protects your key and your bill

- The key lives only in Supabase Secrets. The page never sees it.
- The server only answers requests from the GitHub Pages site and only with the right passcode.
- Each visitor can make at most 20 requests an hour, and each answer is capped in length.
- Your Anthropic monthly spend limit is the hard stop.

## Cost

The server uses Claude Opus 5.5. A weekly plan costs roughly 3 to 6 cents; a clip review with photos is similar. To spend less, add a secret `CLAUDE_MODEL` with the value `claude-haiku-5-5` (well under a cent per plan, simpler answers).

## If something goes wrong

- "Wrong passcode": retype it under Claude connection. It must match `COACH_PASSCODE` exactly.
- "Could not reach Claude (error 401)": the API key secret is wrong. Create a new key and replace `ANTHROPIC_API_KEY`.
- "Could not reach Claude (error 400)" right after setup: check that the Anthropic account has credit.
- Nothing happens at all: check the Server address ends in `/functions/v1/coach` and that JWT verification is off.
- If you ever host the page somewhere else, add a secret `ALLOWED_ORIGINS` with that site's address (for example `https://perseus68.github.io,https://example.com`).
