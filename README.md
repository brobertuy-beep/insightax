# Insight Tax landing page

Single-page site for Insight Tax (insightax.com.au), Robert Avey, CPA and Registered Tax Agent 75496000. Static HTML, no build step. Upload the `insight-tax/` folder to any static host.

## Files
- `index.html`: the full page (inline CSS and JS). Form delivery and booking settings sit in `SITE_CONFIG` at the top of the script near the end of the file.
- `privacy.html`: the privacy statement (currently a draft, marked `noindex`, for the practice to review)
- `assets/occupations.js`: the 40 ATO occupation and industry guides, each with its link and the expense topics the ATO says you can generally claim, and those that are usually not deductible. Read from ato.gov.au on 25 Dec 2026. Re-check each June before tax time.
- `robots.txt`, `sitemap.xml`, `llms.txt`: search and AI-assistant discovery. `llms.txt` is a plain-English summary of the practice for ChatGPT, Claude, Perplexity and similar tools; keep its facts (services, pricing policy, contact details) in step with the page. Add `privacy.html` to the sitemap once it is approved.
- `assets/brand/insightax-logo.png`, `assets/brand/insightax-logo-light.png`: the practice's logo (light version has white lettering for the footer)
- `assets/brand/tpb-registered.png`, `cpa-australia.png`, `xero-certified-advisor.png`: credential badges supplied by the practice
- `assets/brand/tax-technology.webp`: photo used in the in-house software section
- `assets/brand/business-team.webp`: photo banner in the Business Tax group
- `assets/brand/scene-*.png`: the practice's service illustrations (Individual, Business, Income Tax Returns groups)
- `assets/brand/value-*.webp`: the practice's Affordable / Fast Turnaround / Problem Free graphics, cropped so the captions are live text
- `assets/favicon.svg`, `assets/apple-touch-icon.png`: browser and phone icons
- `assets/hero.svg`, `assets/expat.svg`: custom section illustrations
- `assets/illustrations/`: unDraw illustrations recoloured to the brand palette (services groups, steps, why, pricing, reviews, about avatar, FAQ, contact)
- `assets/og-image.png`: 1200x630 preview image for link sharing

## Launch plan
Target launch: Friday 22 January 2027, before the current provider winds up. Items agreed with the practice:

- **Launch:** privacy statement page (`privacy.html`, wording reviewed by the practice); enquiry form where the client picks their main occupation and gets an instant email of typical deductions from the ATO occupation guides; online booking through Microsoft Bookings so appointments land in the practice's Outlook calendar; domain cut-over from the current provider with email (MX) kept working and old page URLs redirected.
- **Later:** a secure client portal for documents and messages, an indicative fee estimate on the enquiry form, and a reviews feed from Google.
- **Client data rule:** the website never collects tax file numbers. Web forms arrive by email, which is not secure enough for TFNs. TFNs and documents go through the portal once a client is engaged.

Private project files (quote, agreement, correspondence) live in `_client/`, which is git-ignored because this repository is public.

## Built for launch
- **Book-an-appointment webform with deduction lookup.** One form serves both tabs. It asks for the visitor's main occupation (40 ATO guides, plus "other"), rental property and investments (yes/no), and an optional date of birth. Picking an occupation shows the ATO's typical deductions on screen, with the 3 golden rules and a link to the full guide. The visitor gets an automatic email with the same list, and the practice gets everything needed for a fee estimate. There is no tax file number field; visitors are told it is collected at the appointment. If sending fails, the visitor is offered a pre-filled email instead.
  - **Book an appointment tab:** also asks how to meet (in person, video, phone) and a preferred date and time. The practice's email, subject "Appointment request: <day, date> at <time> (<name>)", includes an "add to Outlook" link that opens a ready-filled calendar event, one click to put it in the Outlook calendar. The visitor's reply also links the Google appointment form and lists what to bring.
  - **Success pop-up:** after sending, a pop-up repeats what the email says: the typical deductions for the chosen occupation, then "Your fee estimate" listing what Robert will price from (occupation, date of birth, rental property, investments), with tax file number shown as collected securely at the appointment. Buttons lead to the appointment form or, with Bookings connected, to choosing a time.
  - **Get a quote tab:** the same form without the appointment section, subject "Fee estimate request: <occupation> (<name>)" or "Enquiry: <service> (<name>)".
- **Self-service booking with Microsoft Bookings.** Set `SITE_CONFIG.bookingsUrl` and the Book tab changes: the date and time fields disappear, and after sending the details the visitor picks a live slot in the Bookings calendar shown underneath. Bookings writes straight into the practice's Outlook calendar and sends its own confirmation. If the practice uses a personal Outlook.com account rather than Microsoft 365, set `SITE_CONFIG.outlookHost` to `outlook.live.com` for the add-to-Outlook links.
- **Privacy statement page**, linked from the footer and the quote form.

## Search and AI visibility
- No Google Fonts or other font services: the site uses each device's built-in system font, so no visitor data goes to Google for fonts and there is one less download.
- Structured data (schema.org) in the page head describes the practice (AccountingService), Robert's credentials (CPA, Registered Tax Agent 75496000, Xero), the services and the FAQ. The FAQ entries copy the visible FAQ, so update both together. Do not add review markup until the testimonials are real.
- After the domain moves: add insightax.com.au to Google Search Console and Bing Webmaster Tools, submit `sitemap.xml`, and claim or update the Google Business Profile with the same name, phone and website.

## Switch on before going live
1. **Quote form delivery (FormSubmit, free).** Send one test enquiry from the live site. FormSubmit emails an activation link to info@insightax.com.au; click it. After that, enquiries arrive in that inbox and the visitor's automatic reply goes out. Optional: replace the address in `SITE_CONFIG.formEndpoint` with the random string FormSubmit provides, so the address is not visible in the page source.
2. **Microsoft Bookings.** In Microsoft 365, set up the booking page (services, durations, buffers, availability), publish it, copy its link into `SITE_CONFIG.bookingsUrl`, and send a test booking to confirm it appears in Outlook.
3. **Privacy statement.** The practice reviews `privacy.html`, fills in the approval date and the list of overseas service providers (section 6), then removes the draft notice and the `noindex` line.

## Fill in before going live (search the HTML for `OWNER:`)
1. Privacy statement: see "Switch on before going live" above (ABN 53 109 191 611 for Insightax Pty Ltd is in place).
2. Testimonials: the three reviews are samples. Replace with real client reviews (with permission) and delete the placeholder tags.
3. Pricing follows the owner's policy: Individuals fixed fee after key tax information is reviewed; Businesses and Trusts negotiated to scope; SMSFs fixed fee to start, with any complexity noted in the quote. Add dollar figures only if the practice wants them published.
4. Headshot: replace the illustrated avatar in the About section with a photo of Robert.
5. Badges: the TPB, CPA Australia and Xero Certified Advisor badges are in place; keep them current with each body's logo rules.
6. The practice's Google appointment form (intake details before the meeting) is linked from the steps, FAQ, footer, contact panel and the booking confirmation email. It must stay set to accept responses without sign-in.
7. Software section: confirm the three claims about the in-house tax preparation software are accurate.
8. Expat section: confirm the practice is comfortable advertising foreign income and residency work.

## Design notes
Structure and feel follow the Bright!Tax homepage pattern: navy and orange palette, deadline banner, quote-first hero, trust strip, services grid, how-it-works steps, pricing cards, reviews, team, FAQ and quote form. The logo, badges and photo are the practice's own; the copy, layout and illustrations do not copy Bright!Tax material. Copy draws on the existing insightax.com.au content (tagline, Affordable / Fast Turnaround / Problem Free, services, extended support, about text). Services are grouped as on the current site: 01 Individual Tax Return, 02 Business Tax, 03 Income Tax Returns by structure, 04 Extended Support.

## Illustration licence
Files in `assets/illustrations/` are from unDraw (undraw.co) by Katerina Limpitsouni, sourced via the `undraw-svg` npm package. The unDraw licence allows free commercial use on websites without attribution; a courtesy credit is included in the footer anyway. It does not allow repackaging them into a competing illustration library.

## Mobile support
Tested with no horizontal scrolling at 280px (Galaxy Z Fold folded), 320, 360, 375, 390, 412 and 430px portrait, plus 568, 667 and 932px landscape. Includes iPhone safe-area padding for the sticky call/quote bar, 16px form inputs (no iOS zoom on focus), WebKit prefixes for the sticky blurred header, and a reduced comparison table on very narrow screens. Testing used Chromium device emulation; a quick check in Safari on a real iPhone before launch is still worthwhile.
