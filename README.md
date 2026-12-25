# Telwell Press website (telwellpress.com)

## What's here
| File | Live address | Purpose |
|---|---|---|
| index.html | telwellpress.com | Telwell Press home page, links to both kits |
| notice-desk.html | /notice-desk | CA landing page (₹699). Send CA ads here. |
| code-ready.html | /code-ready | HR landing page (₹499). Send HR ads here. |
| thank-you-ca.html | /thank-you-ca | Razorpay sends CA buyers here. Counts a ₹699 Purchase in the Meta Pixel. |
| thank-you-hr.html | /thank-you-hr | Same for HR buyers (₹499). |
| terms / privacy / refund / delivery / contact .html | /terms etc. | Policy pages Razorpay checks during review |
| style.css, vercel.json | — | Shared look; clean addresses without ".html" |

## Still to fill in (find and replace across all files)
| Placeholder | Where | Notes |
|---|---|---|
| `[Your full legal name]` | contact, terms, privacy | Legally required once, as owner and grievance officer |
| `[phone number]` | contact | Your second number |
| `[Full postal address, Bengaluru, Karnataka, PIN]` | contact | A coworking address works |
| `YOUR_PIXEL_ID` | landing pages and thank-you pages | From Meta Events Manager |
| `RAZORPAY_LINK_NOTICE_DESK` / `RAZORPAY_LINK_CODE_READY` | landing pages | Your two Razorpay Payment Page links |

Send these to Claude and it will fill them in for you.

## Deploy on Vercel (free), about 10 minutes
1. Install Node.js if you don't have it, open a terminal in this folder and run `npx vercel --prod`.
   Log in when asked, accept the defaults. You get an address like telwell-press.vercel.app.
   (Or: upload this folder to a new GitHub repo, then Vercel › Add New › Project › import it. No build settings needed.)
2. In Vercel › your project › Settings › Domains, add `telwellpress.com` and `www.telwellpress.com`.
3. Vercel shows the DNS records to add. Add them in **Namecheap › Domain List › Manage › Advanced DNS**:
   - `A` record, host `@`, value as shown by Vercel (usually 76.76.21.21)
   - `CNAME` record, host `www`, value as shown by Vercel (usually cname.vercel-dns.com)
   - Delete Namecheap's default parking records for `@` and `www`.
   **Keep Namecheap's own nameservers ("Namecheap BasicDNS").** Don't switch to Vercel's nameservers,
   or the free email forwarding below stops working.
4. Wait 5–30 minutes. Vercel turns on HTTPS by itself.

## Free business email (contact@telwellpress.com → your Gmail)
Namecheap › Domain List › Manage › Redirect Email › Add forwarder: `contact` → your Gmail.
This receives mail only. Replies from Gmail show your Gmail address.

## Razorpay
1. Sign up as **Unregistered**, with your PAN and the mobile number linked to your CKYC. Website: https://www.telwellpress.com
2. After activation, create two Payment Pages: Notice Desk – Founding Edition (₹699) and Code-Ready – Founding Edition (₹499).
   Fields: name, email, phone, firm name, GSTIN (optional).
3. Page Settings › Action after Success Payment › Redirect to your website:
   `https://www.telwellpress.com/thank-you-ca` and `https://www.telwellpress.com/thank-you-hr`.
4. Also add your Pixel ID in each Payment Page's Facebook Pixel setting (catches UPI buyers who close the app before the redirect).

## Known limits
- Anyone who opens a thank-you page counts as a purchase in the Pixel (once per browser; pages are hidden from search).
  Check Pixel purchases against Razorpay's dashboard each day.
- The policies are a solid starting draft, not legal advice.
