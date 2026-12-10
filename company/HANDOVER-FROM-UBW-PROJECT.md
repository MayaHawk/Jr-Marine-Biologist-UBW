# Under Blue Waters (UBW): Agent Handoff

> **Filed here 2026-12-10**, pasted by Maya, word for word. It replaces the September handover that used to be in this file (merged 2026-09-19; still in the file history).
> **Where this file disagrees with older files in this repository, this file wins** (decision D-017). The disagreements that still need Maya are listed in `company/open-questions.md` under "DECEMBER HANDOFF".

Read this before doing any Under Blue Waters work.

Prepared Dec 9, 2026 from Maya's claude.ai "Under Blue Waters" project: the project instructions, project docs UBW 0-13 and saved notes. When two facts disagree, the newer dated decision wins. Section 17 lists the facts that still need Maya to confirm. Update this file whenever something changes.

---

## 1. Hard rules (never break these)

1. **No action on Maya's accounts without her OK for that exact step.** Never send, post, publish, schedule, delete, change, buy or refund anything without it. Drafts, previews and read-only checks are fine. One OK covers one step, not the next one.
2. **No refunds, credits, discounts or free items for customers without Maya's OK**, even when the policy allows it. Write the reply, then put "NEEDS YOUR OK" at the top.
3. **Never test checkout with a real paid purchase**, not even Maya's own card. Fees never come back, and the test shows up as a fake sale.
   - Use a 100%-off coupon: usage limit 1, expires today, named like `TEST100-2026-12-09`. Delete it right after the test.
   - To test the card step itself, use Stripe test mode and Stripe's test cards.
   - Label every test record "TEST" and clean it up the same day (orders, subscriptions, FluentCRM contacts).
4. **Never type passwords or payment details.** Maya logs in herself.
5. **Never contact existing subscribers about plan changes** unless Maya asks.
6. **Prices come from UBW 1 (Products and Prices).** If the live site disagrees, tell Maya. Don't guess.
7. **Photos of kids only with signed consent.** Maya has consent for the camp and field-trip photos.
8. **Scheduled tasks for UBW belong in the Under Blue Waters project.**
9. If a file conflicts with what Maya says in chat, follow Maya and tell her which file needs updating.

## 2. How Maya wants you to work

- Give exact click-by-click steps ("tell me exactly where to click") and explain the why.
- Think several steps ahead. Flag risks and blind spots. Challenge weak ideas.
- Recommend the highest-ROI, most automated option. Think about the whole business, not only the task in front of you.
- Do the work properly and completely rather than shipping a partial version.
- Flag mistakes you notice along the way instead of skipping them.
- Rework costs her time and credits, so confirm the rules with her before big batch changes.

## 3. Agent lanes (who reads what)

| Agent | Owns | Must-read sections |
| --- | --- | --- |
| Store and website | underbluewaters.com, WooCommerce, MemberPress, Elementor pages, online labs | 1, 5, 6, 9, 10 |
| Orders and fulfillment | Shipping, Pirate Ship labels, Monthly Shipments Tracker | 1, 5, 7, 8 |
| Customer email | Replies from info@underbluewaters.com | 1, 5, 8, 11 |
| Marketing | Email, social, Meta ads, partners, affiliates | 1, 5, 6, 11, 15 |
| Course production | Canva FINAL flashcard masters, kit sheets, packing lists, lab content | 12, 13 |
| SEO and Google Shopping | Search Console, Merchant Center, articles | 9, 10, 15 |
| Homeschool by the Sea | In-person classes, co-op, schools, field trips | 14 |

All agents: sections 1, 2 and 17.

## 4. The business

- **Under Blue Waters (UBW):** a marine EDUCATION company based in Delray Beach, Florida, teaching kids since 2009. Mission: inspire children and families to explore, understand and protect the ocean through hands-on experiences.
- **Founder:** Maya Hawk: marine educator, PADI scuba instructor, licensed boat captain, B.S. Environmental Education (Eckerd College) with a Marine Biology minor, homeschool mom of two. Default title is "marine educator." Never use "M.S. Zoological Education."
- **Jr. Marine Biologist** is the flagship product line (kits, digital packs, course). It is not a separate company.
- **Main goal:** 3,000 monthly subscribers to the Marine Biology Adventure Kits.
- **Step Up For Students approved:** kits AND digital lesson packs are reimbursable.
- **Business Mom in a Bikini** is Maya's separate entrepreneur brand. The site footer credits it, but it is not UBW's parent brand. Keep the two brands' messaging separate, and keep Maya's other brands out of UBW work.
- **Origin story:** the 24 kit topics started as lessons from UBW's South Florida ocean camps and were tested on real kids. Thousands of kids snorkeled, sailed, surfed and dived with UBW.

## 5. Products and prices (current Dec 9, 2026)

| Product | Price and notes |
| --- | --- |
| **Monthly subscription, "Marine Biology Adventure Kits"** | **$45.99/month. THE MAIN OFFER** (what ads promote). MemberPress + Stripe hosted checkout. Billed monthly on the sign-up date. Cancel anytime. One subscription per child. 10% sibling discount on request (NOT applied automatically at checkout). Staying on MemberPress; a move to WooCommerce Subscriptions is a maybe for 2027 (reminder Jan 4, 2027). |
| Starter Kit | The subscription's first box. The subscriber picks the first topic (Sharks, Coral Reefs, Marine Mammals; see section 17 about Sea Turtles). Its product page stays live on purpose (WooCommerce ID 2187). See section 17: the page's current role needs confirming. |
| Single Adventure Kit | **$49.99**, or **$45.99 each for 2 or more** in one order (automatic in the cart, WooCommerce Discount Rules, no code). For gift buyers and one-off orders. |
| Kit Bundles (Prepay & Save) | 12 kits **$499.99** / 24 kits **$949.99**. Customer picks size, age and delivery (one a month or all at once). **No bonus kit for bundle buyers.** KIT10 not valid. Product ID 1874. |
| Gift Subscription | **Live since Nov 17, 2026.** Prepaid, no renewal: 3 months **$137.97** / 12 months **$499.99**. 12-month gift earns the Certification + bonus kit after kit 12. Buyer picks age, first adventure and first ship date. Kept OFF Google Shopping. Refund policy for unshipped gift kits is NOT set: ask Maya. |
| Digital Lesson Pack (24 topics) | **$9.99 each.** All 24 have Ages 7-9 and 10+. Ages 4-6 is on select topics only, so don't promise a 4-6 file without checking. Includes a certificate and a "10% off any Adventure Kit" KIT10 coupon page. Instant download, worldwide. |
| Certificates pack (24 editable awards) | **$9.99** |
| Digital Library (all 24 topics) | **$99, LIVE since Nov 15, 2026.** Includes the 24 editable certificates. One file per topic. |
| Free Ocean Game | Free lead magnet, "Fun Jobs Protecting Our Oceans." Sign-up at underbluewaters.com/free-lesson sends the game + KIT10 by email. Messaging GAME to the Facebook or Instagram page triggers an auto-reply with the sign-up link. |
| Homeschool by the Sea | $90 per child per class; $20 non-refundable deposit per child per date. See section 14. |
| Schools, after-school, field trips | Written quote only, no public prices. Purchase orders accepted. |
| Local pickup | Kits sold locally at **$10 off** with pickup in Delray Beach at Emma's Little Farm (Maya, Dec 2026). |
| Planned, not live | Birthday Goodie Bags; themed 3-topic digital bundles; ocean-themed digital greeting cards (paused; must be Maya's own Canva designs, never AI-made); family scuba (waitlist only); camps and educational travel (future). |

**Age levels (everywhere):** Ages 4-6 / 7-9 / 10+. Write "10+", never "10-12," on the site. Between levels? Go up. The kits cover ages 4-12.

**Every Adventure Kit includes:** an illustrated lesson, real marine vocabulary, **5 hands-on STEAM activities (science, technology, engineering, art and math)** with supplies, real-photo flash cards, a Certificate of Completion, unique take-home extras (toys, pool floats, sunglasses, bracelets and so on) and one collectible marine biologist tool. Families add water, scissors and the occasional household item.

## 6. Offers, rewards, coupons and partners

**Rewards**
- **After 12 kits (monthly subscribers):** the Jr. Marine Biologist Certification plus a bonus kit (extra marine biologist tools and a gift).
- **After all 24 lessons (any child, subscribers and bundle buyers): graduation.** Always "graduation" or "graduate," never "crew." Perks: the entire digital course kept current, with certifications and a teaching manual; a letter of recommendation; live video calls with real marine biologists (kids join with a parent); a graduate spotlight (with parent permission); graduate group access with partnership perks in the field; field opportunities around the world; graduate discounts on Ocean Adventures. No kids' group chat.

**Black Friday 2026 (ended Nov 30)**
- Subscriptions started Nov 11-30, 2026 get 2 free kits: kit 12 free plus the bonus kit. Kit 11, kit 12 and the bonus kit ship together in one box after the 11th payment. One per child.
- Each Nov 11-30 subscriber is owed this. Their list comes from a MemberPress export.
- The Black Friday banners were still live on Dec 9 (see section 16).

**Coupons**
- **KIT10** = 10% off ONE Adventure Kit (kits category, limit 1 item). It's 10% off, never "$10 off." It DOES combine with the 2+ kits price. NOT valid on bundles, the subscription, the Gift Subscription or digital products. Can't be combined with other coupons. Never expires.
- Never create, offer or promise any other discount without Maya's OK.

**Partner (affiliate) program (started Dec 8, 2026)**
- Homeschool moms, co-op leaders and creators earn commission for selling the kits.
- One WooCommerce coupon code per partner (free setup).
- Payouts are flat: **$5 per kit sold, $7 per new monthly subscriber**, first payment only (not recurring).
- Whether customers get a discount with a partner code is NOT decided.

## 7. Shipping and fulfillment

- **Free US shipping** on every physical order. Digital products work worldwide. (International kit shipping: see section 17.)
- **Ship times:** single kits and the subscription's first box ship within **3 business days**. Each later monthly kit ships within 3 business days of that month's payment (not on the 1st).
- **Confirm the payment actually reached the account before shipping.**
- **Carrier:** USPS Media Mail; most arrive 2-8 business days after shipping.
- **Media Mail rule:** NO coupons, flyers, ads or promo inserts in the box. A handwritten gift card is fine.
- **Labels:** Pirate Ship, **info@underbluewaters.com account only** (connected to WooCommerce, tracking emails on). Never use the old Gmail Pirate Ship account. Labels go directly on the kit box.
- **One kit per box** (Dec 2, 2026): multi-kit orders go as separate boxes and labels.
- **Print the kit topic on every label** (Pirate Ship rubber stamps).
- **Multi-kit orders:** checkout asks "All kits at once" (default) or "One kit per month." Read the order note starting "KIT DELIVERY:" before shipping. A multi-kit order once shipped one a month by mistake and led to a chargeback.
- **Subscription boxes don't create WooCommerce orders** (MemberPress), so they don't import into Pirate Ship. Track them in the **UBW Monthly Shipments Tracker** (Artifacts folder "Shipping & Orders," which also holds the Orders, Refunds & Payments list). A subscriber's age level and first kit are in MemberPress → Members → the member → Membership Information.
- **Gift orders:** if there's a gift message in the order notes, Maya tucks a handwritten card into the box. Each Gift Subscription goes on the Monthly Shipments Tracker using the first-box date from the order.
- **Box:** the teal wave "Marine Biology for Kids" box, 7x5x3 in, about 1 lb 13 oz. The old blue shark-print UBW box is retired; never show it.

## 8. Customer service and policies

- **Only customer address:** info@underbluewaters.com. Support is email only. Reply within one business day.
- **No phone support.** Never give out a phone number. A number shows on Stripe/WooPayments receipts, so if a parent calls, the answer is a friendly "please email us at info@underbluewaters.com."
- **Signing info@ emails:** sign as **~ Raina ~** (a made-up team name, no job title). Personal check-in notes from Maya herself are signed **~ Maya ~**. Style: "Hi [First name]," short warm paragraphs, a thank-you, an occasional ":)".
- **Missing or damaged item:** ask for a photo first. Within 30 days, we send the replacement part or a new kit.
- **Unopened kits:** returnable within 30 days of delivery for the kit price. Customer emails first for the address and pays return postage.
- **Opened kits and digital downloads:** not returnable. "If something isn't right, tell us. We'd rather fix it than argue about it."
- **Bundle cancellations:** unshipped kits can be cancelled; kits already sent are re-priced at the single-kit price. Maya confirms before any refund is quoted.
- **Subscription:** cancel anytime from the account page; pause by cancelling and re-subscribing, or email us. Already did some topics? We skip them.
- **Step Up (approved wording):** "Jr. Marine Biologist kits and digital lesson packs are Step Up For Students approved for reimbursement." Steps: order, keep the receipt, submit it through the scholarship account. Do NOT say Homeschool by the Sea, field trips or scuba are Step Up covered.
- **Florida sales tax:** kits taxable, digital exempt. It is NOT confirmed that WooCommerce charges it correctly. Check before quoting tax.

## 9. Systems and accounts

| What | Where / how |
| --- | --- |
| Main store and checkout | **underbluewaters.com:** WordPress + WooCommerce + MemberPress on GoDaddy Managed WordPress. Pages built in **Elementor**. Maya logs into WordPress directly with her own password. |
| Store payments | **WooPayments** (since Nov 14, 2026). GoDaddy Payments is off but stays installed for old refunds and disputes. |
| Subscription payments | **MemberPress + Stripe hosted checkout** (shows "Under Blue Waters"; statements read UNDERBLUEWATERS.COM). |
| Payouts | Both processors pay out daily to the same Bank of America business account. |
| Content/SEO site | **jrmarinebiologist.com** (GoDaddy Website Builder): 24 topic pages, Step Up page, older GoDaddy store. Buy buttons send buyers to underbluewaters.com. It still brings real traffic and sales. |
| Google Shopping | Merchant Center "Under Blue Waters" **5902337389**, owned by maya@underbluewaters.com, connected through the Google for WooCommerce plugin. Digital products and the Gift Subscription are set to "don't sync." |
| Search Console | sc-domain:underbluewaters.com. Only the Yoast sitemaps are submitted. |
| Email marketing | **FluentCRM** on underbluewaters.com, sent through FluentSMTP + Google Workspace info@ (about 2,000 emails a day, shared with order emails). Sender "Maya from Under Blue Waters," small batches. |
| Forms (Fluent Forms) | 3 = Homeschool by the Sea Registration · 4 = School Program Request · 5 = Free Ocean Game · 6 = Homeschool by the Sea Co-op (free) · 7 = Collect 12 Bonus Box Claim |
| Code snippets | "UBW - Multi-kit shipping choice at checkout"; WPCode snippet 3004 "UBW - Homeschool by the Sea deposit: children x Fridays" |
| Tracking | PixelYourSite (Meta pixel, UTM sources on orders) |
| Shipping labels | Pirate Ship, info@ account only |
| Email accounts | info@underbluewaters.com: customers, marketing, Pirate Ship, WooCommerce.com. maya@underbluewaters.com: Merchant Center, grants, supplier and partner emails. |
| Canva | Course designs live on Maya's **Maya Hawk** Canva account. The **info@underbluewaters.com** Canva account is signed in on her Chrome. Some designs are shared between the two. |
| Social | Main page **"Marine Biology for Kids by Under Blue Waters"** (facebook.com/UnderBlueWaters) + Instagram @under_blue_waters. Small "Marine Biology for Kids" page + @marinebiologyforkids (tagged in posts). Homeschool by the Sea page + @homeschool_marine_biology. Pinterest /jrmarinebiologist, TikTok @jrmarinebiologist, YouTube @JrMarineBiology. |
| Meta ads | Ad account "Under Blue Waters Ads" (posts as the main page) |
| Media for content | Google Drive folder "UBW Upcoming Posts"; Google Photos albums "UBW Marketing Picks" and "UBW" |
| Grants | Hello Alice account (maya@) |

**Key URLs (all on underbluewaters.com)**

| Page | Path |
| --- | --- |
| Subscription (main offer) | /marine-biology-adventure-kits/ |
| Starter Kit page | /product/jr-marine-biologist-starter-kit-pick-your-first-adventure/ |
| Single kits | /adventure-kits/ · each kit /product/[slug]-kids-marine-biology-adventure-kit/ |
| Bundles | /product/jr-marine-biologist-kit-bundles/ |
| Gift Subscription | /product/marine-biology-gift-subscription-for-kids/ |
| Gift guide | /marine-biology-gifts-for-kids/ |
| Digital packs | /digital-lessons/ · /product-category/digital-products/ · each pack /product/printable-[slug]-for-kids/ |
| Free Ocean Game | /free-lesson/ |
| Online labs hub | /lab/ (one page per topic, /lab/[slug]/) |
| Hear the Whales | /hear-the-whales/ |
| Homeschool by the Sea | /homeschool/ and /homeschool/sign-up/ |
| Schools and field trips | /field-trips/ |
| FAQ / Shipping & returns | /faq/ · /shipping-returns/ |
| Ocean Activities article | /ocean-activities/shark-activities-for-kids/ (the only one published) |

## 10. Website gotchas (underbluewaters.com)

- **Edit page text in Elementor.** Changing only the WordPress page content won't show on the live site.
- **After ANY change, clear both caches:** admin bar → LiteSpeed Cache → **Purge All**, then admin bar → GoDaddy Quick Links → **Flush Cache**. Then check the page as a logged-out visitor (LiteSpeed "Optimize for Guests Only" is ON).
- **Wordfence "core file modified" warnings** on 5 wp-includes files are GoDaddy's own hooks. **Never click Repair.**
- Speed settings: Load JS Deferred ON (jQuery excluded), CSS Combine ON. If something breaks, turn the newest setting off, then purge both caches.
- WordPress's auto-paragraph filter breaks `<tr>`, `<div>` and similar tags inside page scripts. The lab build writes `<` inside script strings as a variable (ZLT).
- "Add to cart" is off on shop and category grids (bots were firing fake AddToCart events to Meta). Buying works on product pages.
- Stock check without logging in: `/wp-json/wc/store/v1/products?per_page=100&stock_status=outofstock` (or `=instock`).
- Cloud sessions get a 403 when curling underbluewaters.com; WebFetch works for public pages. Scheduled cloud tasks can't use Chrome unless the task has "Require this computer" turned on.
- Kids' Lab pages: no sign-up pop-ups. Student Lab is a no-password button (no kid accounts).

## 11. Brand, voice and marketing rules

**Voice**
- Fun, adventurous, real science. **The parent is the hero; UBW is the guide.** Make parents feel they're doing a great job. No fear or guilt wording ("falling behind," "subjects you dread").
- Selling line: **"We bring the ocean to your doorstep."**
- US spelling and US units only.
- Describe each kit as "5 hands-on STEAM activities (science, technology, engineering, art and math)."
- Digital pack marketing covers all ages, 4-12.

**Customer path (every piece of marketing)**
Free Ocean Game or $9.99 digital pack → monthly subscription ($45.99/mo) → Bundle, with Step Up mentioned alongside. Single kits are for gift buyers and one-off orders. **One offer per post.**

**Social media**
- Ask genuine questions, but never "comment below," "tag a friend" or comment-a-keyword. Invite messages instead ("Send us a message that says GAME").
- Encourage follows (the main page is monetized).
- Real photos and video, ideally Maya's own footage. No AI imagery. Finish Reels natively in Facebook/Instagram (text and trending audio added there, not in Canva).
- Facebook allows 2 caption links a month per page: save them for sales posts.
- Schedule through **Meta Business Suite** to Facebook and Instagram together. **Never schedule through Canva.**
- Tag **WC Surf Camps (@wcsurfcamps)** on Homeschool by the Sea posts. Never tag CWS Camps (Corwin Water Sports).
- When a competitor advertises in our comments, hide or delete it rather than reply.

**Email marketing**
- From "Maya from Under Blue Waters" at info@underbluewaters.com, in small batches.
- **Every marketing email needs the footer address: 5138 Cleveland Rd, Delray Beach, FL 33484.**
- Promise to subscribers: "a few emails a month, never more."
- Keep any @tropicalsailing.com address, Adam Bailie and Mason Bailey off UBW email lists. (Tropical Sailing is Maya's client; she has permission to email its contact list from UBW in small batches.)
- Remove addresses that bounce back to info@.

**Visual identity**
- Website colors: light blue **#53BAE6** (buttons and accents, never yellow), ocean blue **#1E92C4** (header), royal blue **#21359C** (headings, footer).
- Website fonts: **Outfit** for headings, except the homepage's top hero heading, which stays **Eczar**. **Nunito Sans** for body.
- Social designs: full-bleed real photos or video, no borders or frames, text low on the screen with no bar behind it, Eczar in white with a thick outline (dark blue #014aad or light blue), shades of blue and teal, a logo only once in a while.
- Logos: the Under Blue Waters logo for the company. The round **Marine Biology for Kids** badge is always shown as a circle, never on a white square.
- Certificates read **"MARINE BIOLOGY FOR KIDS BY UNDER BLUE WATERS / PROUDLY AWARDS THIS"** with the round logo.
- Photos that are NOT Maya: the blonde woman in ubw-camp-face-paint-crew.jpg and the woman holding a bonito in ubw-boat-trip-bonito-catch.jpg. Photos of Maya: maya-hawk-boat-portrait.jpg, ubw-camp-fish-printing.jpg, Maya-Hawk-Scuba-Instructor-.jpg.

## 12. Course production (flashcards, labs, digital packs)

**The 24 topics, their Canva FINAL masters and online labs**

| # | Topic | FINAL master (Maya Hawk Canva) | Lab |
| --- | --- | --- | --- |
| 01 | Sea Turtles | DAHaoh0X7ao | /lab/sea-turtles/ |
| 02 | Camouflaging Cephalopods | (template for new topics) | /lab/camouflaging-cephalopods/ |
| 03 | Creatures of the Deep | DAHa6U8opqM (being reworked in another chat) | Draft, page 3211, held |
| 04 | Fresh vs Salt Water | done | /lab/fresh-vs-salt-water/ |
| 05 | Fun Jobs Protecting Our Oceans | DAHbmg7UDbM | /lab/ocean-careers/ |
| 06 | Impacts on the Ocean | DAHb2nKGxas | /lab/ocean-impacts/ |
| 07 | Importance of Mangroves | DAHb2HbFL7o | /lab/mangroves/ |
| 08 | Invasion Under the Sea | DAHb3pAnXIg | /lab/invasive-species/ |
| 09 | Making Sense of Sharks | done | /lab/sharks/ |
| 10 | Marine Mammals | done | /lab/marine-mammals/ |
| 11 | Seashells, Creation to Collection | DAHb3CioPxw | /lab/seashells/ |
| 12 | Life of a Lobster | DAHb3WVh1W8 | /lab/lobster/ |
| 13 | Coral Reefs | done | /lab/coral-reefs/ |
| 14 | Aquaculture | DAHb4ARaNJQ | /lab/aquaculture/ |
| 15 | Dangerous Marine Life | DAHb2ESyemw | /lab/dangerous-marine-life/ |
| 16 | Echinoderms | DAHb3DsE6yM | /lab/echinoderms/ |
| 17 | Fish ID, Rules and Regulations | DAHb2ViwC5k | /lab/fish-id/ |
| 18 | Inverts vs. Verts | DAHb4fjPY5g | /lab/inverts-verts/ |
| 19 | Mother Nature: Weather, Tides and Currents | DAHb37v-6I4 | /lab/weather-tides-currents/ |
| 20 | Navigating Our Oceans | DAHb31Lmffo | /lab/ocean-navigation/ |
| 21 | Ocean Chatter | DAHb22I9Y1Q | /lab/ocean-chatter/ |
| 22 | The Sea Before Time | DAHb3iP-DKo | /lab/sea-before-time/ |
| 23 | Will It Sting? | DAHb2zQuxW0 | /lab/will-it-sting/ |
| 24 | Under Pressure, Ocean Zones | DAHb10iRB2k | /lab/ocean-zones/ |

**File rules**
- ONE master per topic, named **"FINAL - [Topic]"**, used for both the kit boxes and the digital download.
- 36 core pages: three age sets of 12 pages, youngest first (4-6, then 7-9, then 10+). Print order within a set: front 1, front 2, back 1, back 2, front 3, front 4, back 3, back 4, front 5, certificate, back 5, blank. Extra or old cards go at the back marked EXTRA. Printable kit sheets go at the very end.
- **Never delete Maya's pages.** Superseded files get renamed "OLD - DO NOT USE - ..." instead of deleted.
- Masters are 6x4 in; cards print at 5x7 (size switch not decided). Keep text, QR codes and logos at least 1/4 in from the left and right edges.
- Each age set covers all five STEAM letters: Science, Technology, Engineering, Art and Math.
- Maya's claude.ai skills **marine-flashcard-print-format** and **ubw-digital-pack-upload** hold the full build and upload steps. Copy them into this folder if agents here need them.

**Card fronts**
- Full-bleed real photo, no title bar, no habitat bar, no shadow box behind the caption.
- Small caption bottom-right: "[Topic] · [STEAM subject] · No. X of 5" (white Tinos 11).
- **Round Marine Biology for Kids logo on card fronts and certificates** (Dec 9, 2026). Kit sheets and QR codes keep the Under Blue Waters logo.
- Front photos never repeat between age groups. Ages 10+ fronts may show divers or faces in water.

**Card backs**
- Activity steps: Tinos 8 pt, line spacing 1.0, each step one paragraph starting with a bold **"Step N. Title:"** then the instruction in normal weight, a small 3 pt gap between steps. Steps sit in a tinted box that matches that card's Materials box.
- Box colors: bright ocean colors (blues, aquas, turquoise; lean blue over green). Matching within a card, **different on every card and across age groups.** No dull faded colors, no pinks, purples or oranges.
- **Ages 7-9:** every card ends with "Step 5. Record It:" saying exactly what to write in the field notebook.
- **Ages 10+:** every card ends with "Step 5. Record It in the Lab:" pointing to the QR code. Each 10+ back carries a QR code (Under Blue Waters logo in the middle) to /lab/[slug]/#card-1 to #card-5.
- Materials list and the Word to know / Term line are center-aligned. "Word to know" line is 8 pt; only the label and the word are bold. Ages 10+ use "Term:" the same way.
- **No quantities on card Materials lists** ("pipe cleaners," not "10 pipe cleaners"); counts go only on the packing list.
- Not-included items come AFTER the label: "(not included) scissors," never "scissors (not included)."
- The STEAM word goes only on the front caption. The back corner shows "[Topic] · No. X of 5."
- Ages 4-6 backs get a picture filling empty space: **real photos only, no cartoons, no googly eyes.** Pages must never look empty.
- No "Field Note" boxes. Use real bullet lists, not typed "•" characters.

**Online labs:** one interactive lab per topic for Ages 10+, matching the 5 cards (data table, chart, online tool, question, printable lab report). 23 labs live; Creatures of the Deep held as a draft until its card rework is done.

**Digital pack downloads (Nov 15, 2026 standard), in order:** Ages 4-6, Ages 7-9 and Ages 10+ files (certificate included in each), then "Extra Resources," then a separate editable certificate, then the KIT10 coupon labeled "BONUS." Numbered, topic-first labels; uploaded file names end in "UnderBlueWaters." Export from Canva as compressed digital PDF. Maya exports the whole topic file and the agent splits it by age.

**Kit packing**
- Packing lists follow Maya's "Making Sense of Sharks" sheet: each activity's materials in their own clear bag (S-T-E-A-M order, ages side by side with quantity columns), plus a "pack in box, not plastic bag" section.
- Exactly one collectible tool per kit (magnifier, tweezers, pipettes, test strips, measuring tools...). Tools can repeat across topics.
- Fossil shark teeth only in the Sharks and Sea Before Time kits.
- Ages 4-6 get a colored pencil; Ages 7+ get a topic pencil.
- Maya is moving from dollar-store runs to bulk ordering. Her staff prep kit pieces by hand.
- Supplier emails go from maya@underbluewaters.com.

## 13. Activity rules

- Every activity is hands-on: a game, craft, experiment, science, technology or art activity using kit or household items. Maya's bar: physically active, fast and game-like (throw, hide, race, quick-look-then-draw), not tabletop sorting.
- Every kit should feel fun and exciting to receive, worth its ~$50 price.
- Say **"field notebook,"** never "paper." Mark household items "(not included)."
- **Safety:** no face-in-water or breath-holding activities.
- No food items as materials (no gummy bears, no eggs). Food coloring, salt, shortening and oil are fine.
- No pom-poms in water.
- Ages 7+ need no grown-up: no "a grown-up does X" steps on 7-9 or 10+ cards.
- Glow sticks: "bend and shake," never "crack" (Ages 4-6: "Grown-up bends and shakes the glow stick"). Glow paint is charged in sunlight.
- **Don't repeat activity formats across topics,** and don't build a creature in every kit. Mix games, experiments, crafts, tests and challenges. The full ledger of formats already used is in UBW 12.
- Kits can include rubber bands, paint, glitter, pom-poms, sunglasses, balloons, field notebooks, pipe cleaners, gloves, oil, shortening, pool toys, inflatable world balls, shells, toothpicks, marbles, glow sticks, flashlights, the 5-jar clear stackable set, flat magnifying sheets and similar supplies.
- Where an activity needs special paper (a map grid, say), add a printed kit sheet instead.

## 14. Homeschool by the Sea and in-person programs

**Homeschool by the Sea (status Dec 9, 2026: RUNNING)**
- In-person **"marine biology and watersports"** for homeschool families. Tagline: "Ocean classes on the beach, kits at home."
- **Every Friday except holidays, 10 am-3 pm.** Dates: Fri Dec 11 and Dec 18, 2026; Jan 8, 15, 22 and 29, 2027. No class Dec 25 or Jan 1.
- **Ages 5+** (the kits stay 4-12). Max 12 kids per group, grouped by age.
- Palm Beach County beaches between Delray Beach and Boca Raton, matched to the day's activity. Families get the beach once they register.
- **$90 per child per class** (not re-confirmed Dec 9). **$20 non-refundable deposit per child, per date** holds the spot and goes toward that class. **$70 balance due 24 hours before drop-off** by pay link or Zelle.
- Sign-up: /homeschool/sign-up/ (Fluent Form 3) sends families to checkout with the deposit product (ID 2595), quantity = children × dates (WPCode snippet 3004). The date checkboxes in Form 3 are updated by hand.
- Activities: snorkeling, surfing, paddleboarding, skimboarding, boogie boarding. Discover Scuba is a paid add-on for ages 10+ (price not set). Maya has her own liability waiver.
- **Step Up is not confirmed for classes.** Don't claim coverage.
- **Co-op:** Homeschool by the Sea is also a free outdoor co-op (ocean, water, nature, tropical). Join through Fluent Form 6 (FluentCRM tag "HBTS Co-op"). No dates or prices for family adventures yet. Maya chose a private Facebook group for it (Dec 9).
- Maya wants a Homeschool by the Sea promo post every day, and an email to her list announcing it opening up and inviting families to contact UBW for birthdays.

**Schools, after-school and field trips:** classroom visits, weekly Marine Biology Club, single sessions, on-the-water field trips, sailing field trips with Tropical Sailing (Fort Lauderdale), co-op days. Written quote only; purchase orders accepted. Request form at /field-trips/#request.

**Family scuba:** PADI training for parents and kids, ages 8+. Waitlist only, no prices.

**Camps:** ran from 2009; not running now. Camps and educational travel are future offerings; don't advertise dates.

## 15. Marketing and growth status (Dec 9, 2026)

- **Subscribers:** last full count was 6 active ($275.94/month) on Nov 18; more have joined since. Check MemberPress for the current number. Goal: 3,000.
- **Sales direction (Nov 24):** the business needs sales now. Marketing restarted around affiliates, creator videos and free resources for parents (the Free Ocean Game and the online labs).
- **Email:** FluentCRM had about 2,555 contacts (Nov 18). Maya's larger list of about 30,000 parents is NOT in FluentCRM yet; verify it with an email-verification service before importing. Free Ocean Game welcome emails are meant to be a series with a sales chance in each.
- **Social (Dec 8):** scale the main page to 3 posts + 5 stories a day, promoting the kits and local Delray Beach pickup. Homeschool by the Sea gets a post every day.
- **Meta ads:** running again in December. New kit ads go under the same budget as the first live ad. The separate "Monthly Kits" subscription campaign is held as an unpublished draft.
- **SEO:** all 53 tracked store URLs were on Google as of Nov 20. 50 Google clicks in 28 days as of Dec 5. Sales have come in from Google search and from ChatGPT referrals. The daily SEO task was turned off Dec 9; a monthly SEO report runs on the 1st. Three Ocean Activities articles (Sea Turtles, Coral Reefs, Ocean Zones) are overdue. Maya approved sending free kits to homeschool bloggers for honest reviews.
- **Partners:** call with FAU Shark Lab (Dr. Kajiura) on Tue Dec 15, 2026. Sharks4Kids reply on hold ("don't email them yet"). Marine mammal outreach (Manatee Lagoon, Sarasota Dolphin Research Program) on hold. UBW asks little in return from partners.
- **Grants:** Amber Grant submitted Nov 17 (winners by Dec 21). Hello Alice account for grant matches. Arizona ESA (ClassWallet) curriculum vendor pre-registration submitted Nov 19.

## 16. Open items (as of Dec 9, 2026)

1. **Black Friday banner still live** ("2 FREE KITS... Subscribe by Nov 30") on the homepage, kit pages and Ocean Activities. It should have come down Dec 1. Needs Maya's OK. Known Elementor widgets: subscription page (post 2254) 0a5521f, 7cbbf6c, 4bc79b3; homepage (post 1793) 764ff40; Adventure Kits page (post 2249) 58887c9. The site-wide notice bar is somewhere else. Bring Prepay & Save back on the subscription page too.
2. **Nov 11-30 subscribers** are each owed kit 12 free + the bonus kit. Confirm the MemberPress export exists.
3. **Sibling discount isn't automatic** at checkout, so siblings get charged full price.
4. **Two SEO plugins installed** (Yoast and All in One SEO). Only one should be active.
5. **Florida sales tax** setup in WooCommerce unconfirmed.
6. All 21 out-of-stock kits were restocked Dec 8. Confirm Google Shopping now shows them in stock.
7. Gift guide page /marine-biology-gifts-for-kids/: confirm it's indexed.
8. Dec 9 card rules are applied only on Sharks, Marine Mammals and part of Sea Turtles. Applying them to the other masters (about 210 backs and 315 fronts) waits on Maya's OK; suggested order is Coral Reefs first.
9. QR codes and kit sheets for many topics are waiting in Maya's Downloads › "UBW Canva Uploads" to be uploaded into Canva.
10. Fresh vs Salt Water Ages 10+ set has 5 fronts but only 4 backs (Card 1 back missing).
11. Topic 19's $9.99 digital pack still teaches ocean food webs, not Weather, Tides and Currents.
12. An old WooCommerce monthly subscription from a past customer (old WooCommerce login) should be cancelled: Maya's call on how.
13. FAQ page may still say "2-5 days" for delivery; the policy is 2-8 business days.
14. Supply questions for Maya are listed at the end of UBW 12 (small parts, Field Kit, fossil teeth, calculators and more).

## 17. Stale facts to confirm with Maya

The project instructions were last dated Nov 11, 2026. These newer decisions override them:

| Older statement | Newer decision |
| --- | --- |
| Homeschool by the Sea ON HOLD, $65, 2 hours, $50 refundable deposit | Running Fridays 10 am-3 pm, $90/child, $20 non-refundable deposit per child per date, ages 5+ |
| Digital Library NOT live | Live at $99 since Nov 15 |
| Move subscription to WooCommerce Subscriptions at 20 subscribers | Staying on MemberPress; maybe 2027 |
| Certificates "MARINE BIOLOGY FOR KIDS / PROUDLY AWARDS THIS" | "...BY UNDER BLUE WATERS / PROUDLY AWARDS THIS" with the round logo |
| jrmarinebiologist.com price fix parked | Price update published Nov 20 |
| UBW 3: sign customer emails as Maya | info@ emails signed ~ Raina ~ |

Still unclear, ask before acting:
- **Starter Kit topics:** Maya asked Nov 20 to remove Sea Turtles from the first-box choices; the project instructions still list it.
- **Starter Kit page role:** Nov 11 says it's only the subscription's first box and not marketed separately. A Dec 8 note says the page now sells one kit ($49.99) with the subscription offered on the same page, and should be the main "Start Here" link in posts and emails.
- **International shipping:** Maya approved Canada ($20/kit) and the UK ($24/kit) on Nov 19, with bundles and gift subscriptions US-only. The project instructions and UBW 3 still say US only. Check whether it's live before quoting.

## 18. Where the full detail lives

These docs are in the claude.ai "Under Blue Waters" project. Agents in this folder can't read them unless they're copied here.

| Doc | What's in it |
| --- | --- |
| UBW 0 - Fresh Start Brief (Nov 18) | Snapshot of status, systems and stale files |
| UBW 1 - Products and Prices | Source of truth for prices and offers |
| UBW 2 - 24 Topic Catalog | Topic list and known content issues |
| UBW 3 - Policies and Customer Service | Policies, shipping internals, website maintenance |
| UBW 4 - In-Person Programs | Homeschool by the Sea, co-op, schools, scuba |
| UBW 5 - Brand, Voice and Messaging | Voice, pitches, social rules, visual identity |
| UBW 6 - Business Registration (Sunbiz) | Business registration |
| UBW 7 - Payments Map (Nov 19) | All payment setups |
| UBW 8 - Marketing Plan (Nov 20) | Marketing plan |
| UBW 9 - Analytics Snapshot (Nov 20) | Analytics |
| UBW 10 - Online Labs Build Notes | How the labs are built |
| UBW 11 - Sales Sprint, Affiliates and Creators (Nov 24) | Affiliate and creator push |
| UBW 12 - 24 Topic Build Tracker | Flashcard and lab status, activity ledger, open supply questions |
| UBW 13 - Flashcard Print Order (Dec 9) | Print order work |
| UBW Grant Application Answers | Reusable grant answers |
| UBW Shark / Marine Mammals Outreach | Partner pitch emails |
