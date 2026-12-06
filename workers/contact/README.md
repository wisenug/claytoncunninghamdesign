# Contact form Worker

Handles the form on `contact.html`. The form posts to `/api/contact`, this
Worker checks the message and emails it to Clayton using Cloudflare Email
Routing (already set up for `info@claytoncunninghamdesign.com`). No outside
service is involved and nothing is stored.

## One-time setup

1. Sign in: `npx wrangler login`
2. Set the inbox that receives messages. It must be a **verified destination
   address** in Cloudflare (dashboard: Email, Email Routing, Destination
   addresses), which is the inbox `info@` already forwards to:

   ```
   cd workers/contact
   npx wrangler secret put CONTACT_TO
   ```

3. Deploy: `npx wrangler deploy`

## Check it

Send a message from the live contact page. It should arrive within a minute,
and Reply should address the visitor. If it doesn't arrive, run
`npx wrangler tail` in this folder and submit again to see the error.

## Notes

- The Worker only answers `POST /api/contact`. Everything else on the domain
  is untouched.
- Spam protection: the request must carry the site's Origin header, a hidden
  trap field must be empty, a page-load timestamp (`ts`, set by
  `js/contact.js`) must be 3 seconds to 24 hours old, messages with more than
  2 links are rejected, and lengths are capped. Trap and timing failures
  report success so bots don't adapt. Visitors with JavaScript off have no
  timestamp, so their message is dropped silently; that is a known tradeoff.
  If spam still gets through, add a rate limit rule for `/api/contact` in the
  Cloudflare dashboard (Security, WAF, Rate limiting rules).
- Until the Worker is deployed, the form shows its "didn't go through"
  message and points people to the email address.
