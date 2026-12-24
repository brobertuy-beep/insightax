# Insight Tax landing page

Single-page site for Insight Tax (insightax.com.au), Robert Avey, CPA and Registered Tax Agent 75496000. Static HTML, no build step. Upload the `insight-tax/` folder to any static host.

## Files
- `index.html`: the full page (inline CSS and JS). Form delivery and booking settings sit in `SITE_CONFIG` at the top of the script near the end of the file.
- `privacy.html`: the privacy statement (currently a draft, marked `noindex`, for the practice to review)
- `assets/occupations.js`: the 40 ATO occupation and industry guides, each with its link and the expense topics the ATO says you can generally claim, and those that are usually not deductible. Read from ato.gov.au on 25 Dec 2026. Re-check each June before tax time.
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
- **Quote form with deduction lookup.** "Get a quote" asks for the visitor's main occupation (40 ATO guides, plus "other"), rental property and investments (yes/no), and an optional date of birth. Picking an occupation shows the ATO's typical deductions on screen, with the 3 golden rules and a link to the full guide. On sending, the practice gets the enquiry by email, subject "Fee estimate request: <occupation> (<name>)", and the visitor gets an automatic email with the same deduction list. There is no tax file number field, and a note asks visitors not to send one. If sending fails, the visitor is offered a pre-filled email instead.
- **Booking ready for Microsoft Bookings.** Set `SITE_CONFIG.bookingsUrl` and the Book tab shows the Bookings calendar, which writes straight into Outlook, with a link to the Google appointment form for intake. Until then the Book tab shows the Google Form as before.
- **Privacy statement page**, linked from the footer and the quote form.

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
6. The practice's Google appointment form is linked from the steps, FAQ and footer, and stays embedded in the Book tab until Microsoft Bookings is connected. It must stay set to accept responses without sign-in for the embed to work.
7. Software section: confirm the three claims about the in-house tax preparation software are accurate.
8. Expat section: confirm the practice is comfortable advertising foreign income and residency work.

## Design notes
Structure and feel follow the Bright!Tax homepage pattern: navy and orange palette, deadline banner, quote-first hero, trust strip, services grid, how-it-works steps, pricing cards, reviews, team, FAQ and quote form. The logo, badges and photo are the practice's own; the copy, layout and illustrations do not copy Bright!Tax material. Copy draws on the existing insightax.com.au content (tagline, Affordable / Fast Turnaround / Problem Free, services, extended support, about text). Services are grouped as on the current site: 01 Individual Tax Return, 02 Business Tax, 03 Income Tax Returns by structure, 04 Extended Support.

## Illustration licence
Files in `assets/illustrations/` are from unDraw (undraw.co) by Katerina Limpitsouni, sourced via the `undraw-svg` npm package. The unDraw licence allows free commercial use on websites without attribution; a courtesy credit is included in the footer anyway. It does not allow repackaging them into a competing illustration library.

## Mobile support
Tested with no horizontal scrolling at 280px (Galaxy Z Fold folded), 320, 360, 375, 390, 412 and 430px portrait, plus 568, 667 and 932px landscape. Includes iPhone safe-area padding for the sticky call/quote bar, 16px form inputs (no iOS zoom on focus), WebKit prefixes for the sticky blurred header, and a reduced comparison table on very narrow screens. Testing used Chromium device emulation; a quick check in Safari on a real iPhone before launch is still worthwhile.
