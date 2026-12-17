# Tayy (طيّ): Ride & Delivery App Product Plan

> Name: **Tayy / طيّ** (chosen, availability checks pending; see 8B). Launch country: **Egypt**. Built to support many countries from day one.

---

## 1. The idea in one paragraph

A ride-hailing and delivery app where **the rider (or sender) names the price** and drivers nearby send live offers. The rider picks the offer they like. **Drivers keep 100% of every fare.** The company does not take a commission; it earns money by selling **prepaid trip credits** to drivers. Each accepted trip uses one credit.

---

## 2. Business model

### 2.1 Who pays what

| Who | Pays | To whom |
|---|---|---|
| Rider / sender | The fare they agreed with the driver | The driver directly (cash at launch) |
| Driver | Credit packages | The company (in app) |

Riders and senders use the app **for free**.

### 2.2 Packages (one of each for now)

The original idea was $10 for 12 rides and $7 for 12 deliveries. At ~54 EGP per USD (Dec 2026) that is ~45 EGP per trip, which is **more than Uber's ~25% cut** on most Cairo trips (short trips cost 30–50 EGP). So Egypt gets its own, lower prices:

| Package | Egypt starting price (default, editable) | Credits | Per job | ≈ USD |
|---|---|---|---|---|
| **Rides** | **199 EGP** | 12 ride credits | ~16.5 EGP | ~$3.70 |
| **Delivery** | **119 EGP** | 12 delivery credits | ~10 EGP | ~$2.20 |

- Credits are **per trip, never per kilometer**. A 2 km trip and a 30 km trip both use 1 credit.
- Prices are set **per country, in local currency**, by the admin. They are not tied to the dollar; review every few months.
- Package price, credit count and active/inactive are all editable in the admin panel. The prices above are only the **default starting values**.
- **Changing a price** applies to **new purchases only**. Credits drivers already bought stay valid.
- Every price change is **logged** (old value, new value, who changed it, when).
- Admin can schedule a price change for a future date (e.g. after a fuel price increase).
- Before launch, check current Uber/inDrive fares on real Cairo routes to confirm these numbers.

### 2.3 Credit rules

- Every driver has **two separate balances**: ride credits and delivery credits. They can't be swapped.
- **One driver account can do both** rides and deliveries (if their vehicle and documents allow it).
- A driver needs **at least 1 credit** of the right type to send an offer.
- **A credit is used the moment the rider/sender accepts the driver's offer.**
- **Rider/sender cancels after accepting:** the credit is **refunded** to the driver, with fake-cancellation protection (GPS check, max 3 refunds/day, see 8D.1).
- **Driver cancels after being accepted:** the credit is **lost**.
- Credits do **not expire** (can be revisited later).
- **Sending offers is free.** Only an accepted offer uses a credit.
- **Starter credits:** every newly approved driver gets **5 free ride credits**.
- All credit changes are stored as an **append-only ledger** (purchase, use, refund, admin adjustment), so balances can always be audited.

### 2.4 Why drivers will join

> "Keep 100% of your fare. Pay less than 1 dollar a trip."

On a 100 EGP fare, a commission app takes 20–25 EGP. We take one credit, about 16.5 EGP.

---

## 3. Users and apps

| App | Users | Platform |
|---|---|---|
| **Customer app** | Riders and senders (same account) | Android + iOS |
| **Driver app** | Drivers / couriers (same account does both) | Android + iOS |
| **Customer web app** | Riders and senders, request from the browser (no install) | Web (SvelteKit, PWA) |
| **Admin panel** | Company staff | Web |

Drivers use the mobile app only (background GPS needed).

---

## 4. Core flows

### 4.1 Ride request (customer)

1. Customer opens the app and chooses **Ride**.
2. Sets **pickup** (current location by default) and **drop-off** on the map.
3. Chooses vehicle type (car, motorcycle, … depending on the city).
4. App shows a **price hint** based on what riders actually paid on similar trips (see 4.6). Guidance only.
5. Customer enters **the price they will pay**. Must be within the city's min/max.
6. Request goes **live** to nearby eligible drivers.
7. Offers arrive in **real time**. Each shows: price, driver name, photo, rating, car, ETA.
8. Customer **accepts one offer**; all other offers are closed.
9. Live tracking of the driver arriving, then of the trip.
10. Trip ends, customer pays cash, both sides rate each other.

### 4.2 Delivery request (sender)

Same as rides, plus:

- Sender enters **package description**, **size** (small / medium / large) and an optional **photo**.
- Sender enters **receiver name and phone**.
- Sender declares contents and value (**max 2,000 EGP**); prohibited items list (cash, weapons, drugs, etc.).
- Courier takes a **photo at pickup** as evidence.
- On acceptance, the system creates a **4-digit delivery code**, sent to the receiver (SMS) and visible to the sender.
- Courier must enter the code from the receiver to **complete** the delivery.
- Person-to-person only at launch. Business senders (shops, restaurants) are a later phase.

### 4.3 Driver flow

1. Sign up, upload documents, wait for **admin approval**.
2. Buy a package (ride and/or delivery) in the in-app wallet.
3. Go **online**. Choose to receive rides, deliveries or both.
4. See live requests near them: pickup, drop-off, distance, the customer's price.
5. **Accept the customer's price** or **send a counter-offer** (higher price).
6. If the customer picks them, 1 credit is used and the trip starts.
7. Navigate to pickup, then start the trip, then complete it (for delivery, entering the code).

### 4.4 Offer and counter-offer rules

**Example**

```
Rider: "Maadi → Zamalek, I'll pay 80 EGP"
   ├── Driver A: Accept 80 EGP   → offer: 80 EGP, 4 min away
   ├── Driver B: Counter 95 EGP  → offer: 95 EGP, 2 min away
   ├── Driver C: Counter 90 EGP  → offer: 90 EGP, 6 min away
   └── Driver D: ignores
Rider picks Driver B → B uses 1 credit, trip starts
Drivers A and C: "Rider chose another driver"
```

**Drivers**
1. Two choices: **Accept [rider's price]** or **Offer higher**.
2. Quick counter buttons: `+5` `+10` `+15` `+20` EGP, plus a custom amount.
3. Counters can only be **higher** than the rider's price, never lower.
4. Counter limit: at most **+50% of the rider's price**, and never above the city maximum.
5. **One offer per driver per request.** A declined driver can't re-offer on that request.
6. **One pending offer at a time.** While waiting for a rider's answer, a driver can't offer on other requests (prevents two riders accepting the same driver).
7. An offer **expires after ~20–30 seconds** if the rider doesn't answer; the driver is then free again.
8. Driver can have only **one active trip** at a time.

**Riders**
9. Offers appear **live**, each showing price, ETA, rating, car and trips completed. Tags such as "Lowest price" and "Closest".
10. **Accept** or **Decline** each offer.
11. **One round only:** riders don't counter back to a single driver.
12. Instead, a **"Raise price" button** resends the request to all nearby drivers at the new price, including drivers who ignored it before.
13. A request stays open for **~2 minutes** (set per city). If nothing is accepted: "No offers yet. Raise your price?"
14. Max offers shown per request (e.g. 10).

**Matching**
- Request is shown to drivers within a radius that **widens** if no one responds.
- Deliveries follow the same rules; the courier sees package size and photo before offering.

**Later (not in first version)**
- Driver **auto-accept** (e.g. "any ride over 100 EGP within 3 km").
- Tips to drivers whose counters are far above average.

### 4.5 Request status lifecycle

```
OPEN ──(offer accepted)──► ACCEPTED ──► DRIVER_ARRIVED ──► IN_PROGRESS ──► COMPLETED
  │                          │                │
  └─(timeout)─► EXPIRED      ├─(customer cancels)─► CANCELLED_BY_CUSTOMER  → credit refunded
  └─(customer)─► CANCELLED   └─(driver cancels)──► CANCELLED_BY_DRIVER    → credit lost
```

### 4.6 Price hint (from real trips)

Before the rider types a price, the app shows: 💡 *"Similar trips were 70–90 EGP"*.

- Based on the **final accepted prices** of past completed trips:
  - in the **same city**,
  - from near the same pickup area to near the same drop-off area (within ~1 km of each),
  - with the **same service and vehicle type**,
  - in the **last 30–60 days** (follows fuel price changes and inflation).
- Shows the range most riders paid (middle 50%), not one fixed number.
- **Fallback** when there isn't enough data:
  1. Same route areas → best hint
  2. Trips of similar length in the same city
  3. Starting formula, only in the first weeks after launch (rides: 15 EGP + ~4 EGP/km, min 40; delivery: 10 EGP + ~3 EGP/km, min 30)
  4. No hint
- Hint only. It never limits the rider's price beyond the city min/max, and has **no effect on credits**.
- Later: adjust by time of day, and warn when offers below a level usually get no drivers.

---

## 5. Countries, cities and restrictions

Everything below is configured in the admin panel. **No code change needed to open a new country or city.**

### 5.1 Country settings

| Setting | Egypt example |
|---|---|
| Name, flag, ISO code | Egypt, 🇪🇬, EG |
| Phone code | +20 |
| Currency code | EGP |
| Currency symbol | ج.م / E£ |
| Languages | Arabic (RTL, default), English |
| Time zone | Africa/Cairo |
| Package prices | Set in EGP |
| Payment methods for credits | Launch: Paymob (cards, mobile wallets) + manual top-up (cash, InstaPay). Phase 2: Fawry kiosks |
| Fare payment methods | Cash (wallet/card later) |
| Required driver documents | National ID, driving license, vehicle license, criminal record certificate, vehicle photos, selfie (see 8C) |
| Driver age limits | 21–65 |
| Status | Active / Coming soon / Disabled |

### 5.2 City settings

| Setting | Description |
|---|---|
| Service area | Polygon(s) drawn on a map. Pickups outside are blocked. |
| Services enabled | Rides, delivery or both |
| Vehicle types | Car, motorcycle, tuk-tuk, etc. |
| Min / max fare | Per service and vehicle type, to stop lowball or abusive prices |
| Driver counter limit | e.g. +50% of the rider's price |
| Price hint fallback formula | Used only until enough real trips exist (see 4.6) |
| Request timeout | e.g. 120 s |
| Search radius | Start radius and max radius |
| Status | Active / Coming soon / Disabled |

Launch order idea: **Cairo → Giza → Alexandria**.

**Cairo starting values (proposed)**

| Setting | Rides (car) | Delivery (motorcycle) |
|---|---|---|
| Minimum fare | 40 EGP | 30 EGP |
| Maximum fare | 2,000 EGP | 1,000 EGP |
| Driver counter limit | +50% | +50% |
| Request timeout | ~2 min | ~2 min |

### 5.3 Restrictions and safety rules

- Drivers can't work until documents are **approved**.
- Documents with expiry dates (licenses) are tracked; driver is auto-paused when they expire.
- Admin can **suspend / block** customers and drivers.
- Automatic flags: high cancellation rate, low rating, many complaints.
- Customer phone verification (OTP) required.

---

## 6. Live tracking

- Driver app sends location every **3–5 seconds** while online, every **1–2 seconds** during a trip.
- Customer sees driver moving on the map with **live ETA**.
- **Share trip:** a web link family can open to watch the trip live.
- **SOS button** in both apps: alerts admin, shares location, optional call to emergency number (122 in Egypt).
- Admin **live map**: all online drivers, open requests, active trips, filterable by city.
- Trip route is saved for disputes and safety reviews.

---

## 7. Analytics dashboard

All figures filterable by **country, city, service (ride/delivery) and date range**. Money is shown in local currency, with a combined **USD** report view.

**Business**
- Packages sold (count and revenue) per day/week/month
- Credits sold vs. used vs. refunded
- Revenue per city

**Activity**
- Requests, completed trips, completed deliveries
- Active customers and drivers (daily/monthly)
- New signups, driver approvals pending

**Marketplace health**
- % of requests that receive at least one offer
- Average time to first offer and to acceptance
- Average offers per request
- Average fare vs. suggested price
- Cancellation rate by customer and by driver

**Maps**
- Demand heat map (where requests come from)
- Supply map (where drivers are)
- Busy hours chart

**People**
- Top drivers (trips, rating)
- Drivers/customers with high cancellations or complaints
- Drivers with low or zero credits (top-up reminders)

---

## 8. Admin panel features

- Dashboard (section 7)
- Live map (section 6)
- Countries & cities management (section 5)
- Package management (price, credits, active)
- Driver approval queue and document review
- Customer and driver profiles, ratings, history, block/suspend
- Credit ledger per driver, manual adjustments (with reason, logged)
- Trips & deliveries list with full details and route
- Complaints and disputes
- SOS alerts
- Push notification / SMS campaigns
- Staff accounts with roles (super admin, country admin, city operator, support)

---

## 8A. Vehicles and login

### 8A.1 Vehicle types

**Launch (Cairo): Car + Motorcycle**

| Vehicle | Rides | Deliveries |
|---|---|---|
| **Car** | Up to 4 passengers | Small, medium, large packages |
| **Motorcycle** | 1 passenger, helmet required | Small and medium packages |

- **Later, per city (configurable in admin):** comfort car (newer, AC guaranteed), van/cargo, tuk-tuk (only where allowed; restricted on main roads in parts of Cairo/Giza), minibus.
- **Package size → vehicles:** small/medium → motorcycle or car; large → car (van later).
- **Requirements per country (admin):** car: minimum model year, 4 doors, vehicle license, AC yes/no; motorcycle: motorcycle license, helmet + spare for passenger, vehicle license.
- **Minimum fare per vehicle type**, e.g. car 40 EGP, motorcycle 25 EGP (editable).
- **Credits:** same ride/delivery packages for all vehicle types for now; admin can set per-vehicle prices later.
- **One active vehicle per driver:** a driver can register several, chooses one when going online.
- Rider picks the vehicle type before entering a price; the **price hint is per vehicle type**.

### 8A.2 Login (customers and drivers)

- **Phone number is the account.** No passwords. No Google/Apple sign-in.
- **6-digit code**, valid 5 minutes, single use, max 5 wrong attempts.
- **Code channel: own WhatsApp number connected to our server**, with **SMS backup (mandatory)**:
  ```
  Send code by WhatsApp → channel down / banned / not delivered in 30 s → automatic SMS
  ```
- Android SMS auto-fill (SMS Retriever API) for the SMS path.
- **Rate limits** per phone, device and IP (e.g. 3 codes / 10 min). Codes only to countries we operate in (stops SMS pumping fraud). Alerts on spikes.
- **Sessions:** access token 15 min + refresh token 60 days, rotated on each use (reuse detection). Device list, "log out all devices".
- **Web app:** refresh token in a secure httpOnly cookie; self-hosted proof-of-work challenge against bots.
- **Drivers:** biometric/PIN lock on app reopen; admin notified on new-device login (optional selfie check); phone number change verifies old + new number or goes to admin review.
- **Delete account** inside the apps (required by Apple and Google).

### 8A.3 WhatsApp channel (own number)

> ⚠️ **Decision taken with known risk:** connecting a normal WhatsApp number through an unofficial library is **against WhatsApp's terms**. The number **can be banned** without warning. The design below makes sure a ban never stops logins.

- Runs as a **separate small service**: **Go + whatsmeow** (no browser, light and stable). Rust backend talks to it over an internal API.
- Rust backend uses a **`MessagingChannel` trait** with `WhatsAppChannel` and `SmsChannel`; automatic fallback to SMS.
- WhatsApp session stored **encrypted** on our server.
- **Used for:** login codes, delivery code to the receiver, shared trip links, driver approval / document expiry, low credits, payment confirmation, optional receipts, support replies.
- **Not used for:** offers, driver location, trip status (WebSocket + push are instant and free).
- **Keep risk low:** only messages users expect (codes they requested, their own delivery codes, receipts); **no marketing or bulk messages** from this number; strict rate limits; short consistent message text.
- **Admin panel:** WhatsApp status (connected / disconnected / banned), QR re-link screen, alerts on disconnect or rising failures, stats (sent, delivered, failed, SMS fallback rate).
- **Exit plan:** if bans happen, switch to the **official WhatsApp Business Platform (Cloud API)** with a new number. Only the adapter changes.

### 8A.4 Admin login

Email + password (Argon2 hashing) + **2FA (TOTP)**, optional IP allowlist, every admin action logged.

---

## 8B. Name and brand

**Tayy / طيّ**

- **Meaning:** from *طيّ الأرض* ("folding the earth"), the old Arabic idea of crossing great distances in an instant, plus *طيّ المسافات* ("shortening distances"). Also recalls the Tayy tribe of **Hatim al-Tai**, the Arab symbol of generosity (fits "drivers keep 100%").
- **Same sound in both languages:** Arabic *tayy*, English reads like "tie". Short (4 letters), works for rides and delivery, not tied to Egypt.
- **Tagline ideas:** *اطوي المسافة… بسعرك* ("Fold the distance… at your price"), *قول سعرك واطويها*.
- **Things to check before final:**
  - Trademark at Egypt's trademark office (and future countries)
  - Google Play / App Store for same or similar names. A quick search found no ride or delivery app called Tayy, but found **TAY** (a social app) and **Tayar** (an Egyptian electric-motorcycle delivery fleet company, similar sound in the same sector)
  - Domains: tayy.com / tayy.app / tayy.eg (or variants like gotayy, tayyapp)
  - Social handles (Facebook, Instagram, TikTok)
  - Spelling to use everywhere: **Tayy** (recommended over Tay/Tai to avoid confusion)

### 8B.1 Visual identity (decided)

Design boards: [Tayy logo and colors](https://claude.ai/artifact/XfvACAvJvkxXEVyTobB2mc) (board 2, "modern & bold").

- **Direction:** modern & bold: dark, high contrast, geometric, big confident type.
- **Logo: H · Speed wordmark:** **TAYY** in bold capitals slanted ~10° forward, with three amber speed lines on the left; Arabic **طيّ** below or beside it.
- **App icon / small mark:** the slanted **T** with speed lines, on Indigo. Needed because a full wordmark is too small on a phone icon.
- **Palette: Midnight Amber**

| Role | Color | Hex |
|---|---|---|
| Dark (backgrounds, night mode) | Midnight | `#0B0C16` |
| Primary (brand, buttons, icon) | Indigo | `#232A8C` |
| Accent (speed lines, highlights, tags) | Amber | `#FFB020` |
| Light (light backgrounds, cards) | Ivory | `#FBF8F1` |

- Text on Indigo / Midnight: white. Amber is for shapes, tags and highlights, not for small text on light backgrounds (too little contrast).
- **Fonts** (free, open licence; bundled in apps and served from our own servers):
  - Logo / headings: **Space Grotesk** Bold
  - Arabic: **IBM Plex Sans Arabic** (Bold for headings)
  - Body / UI: **Inter**
- **Taglines:** *قول سعرك. واطوي المسافة.* · *Move fast. Pay your price.* · Driver message: *السواق ياخد ١٠٠٪*
- **Next steps for the brand:**
  - A designer refines the wordmark into **custom-drawn letters** (based on Space Grotesk now), so it's unique and easier to register as a trademark, and draws the Arabic طيّ to match the slant
  - Logo files: SVG + PNG, full color / white / black versions, minimum sizes, clear space rules
  - App icon set for Android and iOS, splash screen, car sticker, driver ID card, social media kit
  - Check the final logo doesn't look like any registered mark before filing the trademark

---

## 8C. Driver verification

### 8C.1 Documents (Egypt; configurable per country)

| Document | Car | Motorcycle | Checks |
|---|---|---|---|
| National ID (front + back) | ✅ | ✅ | Name, 14-digit number, photo, expiry |
| Driving license (front + back) | ✅ | ✅ motorcycle license | Type, expiry, name matches ID |
| Vehicle license (front + back) | ✅ | ✅ | Plate, model, year, expiry |
| Criminal record certificate (فيش جنائي) | ✅ | ✅ | Recent (e.g. issued within 3 months), renewed yearly |
| Vehicle photos (front with plate, back, sides, inside) | ✅ | ✅ + helmet | Matches vehicle license, condition |
| Profile photo / selfie | ✅ | ✅ | Matches ID photo |
| Authorization (توكيل) if vehicle not in driver's name | If needed | If needed | Owner allows use |

- **Age: 21–65** for cars and motorcycles (editable per country).
- **Professional license / permit:** open question for the lawyer (Egypt's 2018 ride-hailing law).

### 8C.2 Sign-up flow

```
1. Phone + code (WhatsApp / SMS)
2. Services (rides / delivery / both) + vehicle (car / motorcycle)
3. Personal info (name exactly as on ID)
4. Documents with in-app camera
5. Selfie with liveness (blink / turn head)
6. Automatic checks (seconds)
7. Admin review (target < 24 h)
8. In-person activation at the office
9. Approved → 5 starter credits → go online
```

- **Guided camera** (card-shaped frame), gallery only as fallback; on-device blur/glare/framing check; compressed upload; progress saved.

### 8C.3 Automatic checks (server)

- National ID number format, plus encoded **birth date, governorate, gender** must match entered data
- Age 21–65; no expired documents
- **Duplicates:** same ID number, plate, phone or device on another account → flag
- **Banned list:** banned ID numbers and plates can't re-register
- Image quality re-check; name on driving license = name on ID (or authorization uploaded)

### 8C.4 Admin review

- Side-by-side views (ID vs selfie, vehicle license vs vehicle photos)
- Approve / reject per document with ready reasons; driver resubmits **only** rejected documents (WhatsApp / push notice)
- Queue sorted by waiting time, target < 24 h
- **Verification officer** role (documents only, no payments or prices)
- Every decision logged

### 8C.5 In-person activation (decided for launch)

One visit to the office (or partner location) before first trip:
- Check **original documents**
- Quick vehicle look
- ~10-minute training: offers, credits, cancellations, safety
- Tayy stickers for the car
- Admin marks "activated" → starter credits added

Can switch to fully online approval later, once automation and ratings data are in place.

### 8C.6 Ongoing checks

| Check | Rule |
|---|---|
| Expiring documents | Reminders 30 / 7 / 1 days before; **auto-pause** on expiry until new document approved |
| Criminal record | Renew every 12 months |
| Random selfie check | Sometimes when going online, matched to profile (stops account sharing) |
| Vehicle change | New vehicle documents + photos reviewed before use |
| Low ratings / complaints | Auto flag → review → warning, training or suspension |
| Rider report "driver doesn't match photo" | Instant suspension until reviewed |

### 8C.7 Self-hosted automation (Phase 3)

Helps admins; a human still decides.
- OCR (Arabic): PaddleOCR or Tesseract → pre-filled fields
- Face match: OpenCV YuNet + SFace (Apache license)
- Liveness: on-device MediaPipe (Apache license)
- **Use only models licensed for commercial use** (e.g. InsightFace pretrained models are non-commercial).
- External Egyptian KYC providers (e.g. Valify) kept only as an option.

### 8C.8 Data protection

- Documents encrypted in MinIO, no public links
- Access only for verification officers; **every view logged**; watermark (admin + time) on viewed images
- Retention policy: delete after account deletion, except what law requires
- Egypt Personal Data Protection Law (Law 151 of 2020): confirm compliance with lawyer

### 8C.9 Riders

Phone + code at launch. Later: optional rider ID verification ("verified rider" badge).

---

## 8D. Ratings, fraud and disputes

### 8D.1 Fake cancellation protection (credit-model specific)

Risk: rider and driver match (credit used), rider cancels (credit refunded), trip happens anyway off-app.

| Check | Rule |
|---|---|
| GPS check | After a rider cancel, if driver and rider phones **move together along the route** → **no refund**, flag, warning |
| Refund limit | Max **3 rider-cancel refunds per driver per day** (editable) |
| Pair pattern | Same rider + same driver cancelling repeatedly → flag both |
| Time window | Refund only if cancelled **before the trip starts** |
| Penalties | 1st: warning · 2nd: credits removed · 3rd: suspension |

Riders with high cancellation rates are flagged too.

### 8D.2 Ratings

- **Two-way**, 1–5 stars after each completed trip; optional; quick tags:
  - Low: late, unsafe driving, rude, car not clean, asked for more money, different driver than photo
  - 5 stars: great driving, clean car, friendly, fast delivery
- **Anonymous:** users see their average and tag summary, not who rated what.
- Score = average of **last 100 rated trips**; **"New"** badge until 10 ratings.
- Shown on every offer (driver rating) and every request (rider rating).

**Driver thresholds (editable)**

| Average / tag | Action |
|---|---|
| < 4.6 | Warning + tips from low-rating tags |
| < 4.4 | Review + mandatory re-training |
| < 4.2 | Suspension until reviewed |
| "Different driver than photo" | Instant suspension until reviewed |
| "Asked for more money" (repeated) | Review and penalty |

- Low-rated riders: visible on requests (drivers can skip); repeated serious reports → suspension.
- **Rating fraud:** only completed trips; ratings from suspicious pairs (same device, repeated same pair) ignored.
- **Block button:** never match me with this driver/rider again.

### 8D.3 Other fraud

| Fraud | Protection |
|---|---|
| Fake GPS apps | Mock-location detection, impossible speed jumps, rooted/jailbroken phone flags |
| Multiple driver accounts (starter credit farming) | Unique ID / plate / device / phone + in-person activation |
| Account sharing | Random selfie checks |
| Stolen cards | Paymob 3-D Secure; **chargeback → credits removed**, negative balance pauses account |
| Fake InstaPay transfers | Admin confirms in bank account |
| Insider fraud | **Two-person approval** for manual top-ups above a limit (e.g. > 500 EGP); daily manual-credit report |
| Fake rider accounts / spam | Rate limits on requests and cancellations; device limits |
| Driver demands more money | Report → review → penalty (in-app price is the agreed price) |

### 8D.4 Disputes

Price is agreed before the trip, so no route-based price disputes.

| Dispute | Handling |
|---|---|
| Cash "paid" vs "not paid" | Driver taps **Cash received** / **Not paid** at trip end; "Not paid" opens a case; rider must settle before next trip |
| Lost item | "Lost item" button → masked contact with driver |
| Safety incident | SOS + top-priority case; trip data preserved |
| Delivery lost / damaged | Photo at pickup + delivery code at drop-off as evidence; sender declares contents; prohibited items list; **max declared value 2,000 EGP** |
| Rude behavior / harassment | Report → review → warning / suspension / ban |

**Process:** "Report a problem" on any trip → case with auto-attached evidence (route, timestamps, offers, price, cancellation details, delivery code and photos) → review (target 24 h; safety immediately) → outcome (none / warning / credit adjustment / suspension / ban) → one appeal.

### 8D.5 Trust & Safety module

- Backend module `trust_safety/`: **rules engine** (editable in admin), **risk score** per driver and rider, signals (device ID, IP, mock location, root/jailbreak, cancellation and refund rates, pair patterns, GPS co-movement).
- Automatic actions only when certain; everything else → review queue. All actions logged. Self-hosted.
- Admin panel: flags queue, cases queue, risk profile per user, rules editor.

---

## 9. Egypt launch notes

- **Language:** Arabic first (right-to-left layout), English second.
- **Cash first:** fares are paid in cash to the driver. Credits are bought in-app.
- **Credit payments:** **Paymob** (cards + mobile wallets) and **manual top-up** (cash, InstaPay) at launch; **Fawry** kiosks in Phase 2. See 10.1.2.
- **Vehicle types to consider:** car, motorcycle (delivery), possibly tuk-tuk in some areas.
- **Regulation:** Egypt's ride-hailing law (Law 87 of 2018) requires company licensing and driver permits. **Confirm current requirements with a local lawyer before launch.**
- **SMS:** OTP and delivery codes need a local SMS provider with good Egyptian coverage.

---

## 10. Technical design

### 10.1 Stack (decided)

Guiding rules: **app speed first**, and **self-hosted**: no Firebase, Supabase or other hosted backend services.

| Part | Choice | Why |
|---|---|---|
| Customer & driver apps | **Flutter** + **MapLibre** | Compiles to native code, 60–120 fps, GPU-rendered maps, good Arabic RTL |
| Backend API | **Rust (Axum + Tokio)** | Fastest runtime, lowest memory, very stable under heavy real-time load |
| Database access | **SQLx** | Async, compile-time checked SQL, works with PostGIS |
| Real-time | **WebSockets (Axum built-in)** | Live requests, offers, tracking |
| Database | **PostgreSQL + PostGIS** | Service areas, "drivers near me", distances |
| Live locations + messages between servers | **Redis** (GEO + pub/sub) | Fast nearest-driver lookups |
| Admin panel | **Svelte 5 + TypeScript + Vite**, own components (no admin template packages) | Fastest UI framework, tiny bundles |
| Customer web app | **SvelteKit** + MapLibre GL JS, PWA, own Web Push (VAPID) | Fast first load, SEO, shares code with admin |
| Admin map | **MapLibre GL** | Live map, drawing service areas, heat maps |
| Admin charts | Own SVG charts (or Apache ECharts if needed) | |
| File storage | **MinIO** (self-hosted, S3-compatible) | Driver documents, package photos |
| Map tiles | **OpenStreetMap**, served by our own tile server (pre-generated) | No Google Maps cost |
| Routing / distance / ETA | **OSRM** (or Valhalla), self-hosted | |
| Address search | **Photon / Nominatim**, self-hosted, plus our own landmark list | OSM Arabic search in Egypt is weaker; riders can drop a pin |
| Login | Own phone + OTP, JWT tokens | |
| Monitoring | Prometheus + Grafana | |
| Deploy | **Docker Compose + Caddy** on VPS servers in **Frankfurt or the Middle East** | Low delay to Egypt, free HTTPS |

**Parts that can't be 100% in-house (minimum use only)**

| Need | Approach |
|---|---|
| Push notifications | Driver app keeps its own WebSocket while online (Android foreground service). Apple APNs (`a2` crate) / FCM HTTP API only to wake a closed app. |
| Payments | Paymob at launch, Fawry in Phase 2 (licensed gateways), plus manual top-up |
| SMS | Local Egyptian SMS provider or own SMS gateway (GSM modem/SIMs); mandatory backup for login codes |
| WhatsApp | Own number on our server via Go + whatsmeow service (unofficial, ban risk, see 8A.3) |
| App distribution | Google Play, Apple App Store |

### 10.1.1 Payments in Rust

No official Rust SDKs are needed. Paymob and Fawry are plain HTTPS + JSON APIs with signed notifications.

```
1. Driver taps "Buy 12 rides – 199 EGP"
2. App → backend: create purchase
3. Backend → Paymob: create payment, get payment key/URL
4. App opens Paymob secure checkout (card / wallet / kiosk). Card data never touches our servers.
5. Paymob → backend webhook: payment succeeded
6. Backend verifies signature + amount, then in ONE transaction: payment = paid, +12 credits in ledger
7. App gets a WebSocket message: "12 ride credits added"
```

- Crates: `reqwest`, `serde`, `hmac` + `sha2` (Paymob HMAC-SHA512, Fawry SHA-256 signatures).
- Fawry: backend creates a reference number, driver pays at any kiosk, Fawry notifies us.
- Rules: never trust the app's "payment done"; verify every signature; check amount and currency; process each payment **once** (idempotent); store the raw webhook; follow each provider's current API docs.
- **Manual top-up** in the admin panel (cash at an office or agent), logged with who added it and why.

### 10.1.2 Payment gateway decision

| Phase | Method | Covers |
|---|---|---|
| **Launch** | **Paymob** | Cards (Visa, Mastercard, Meeza) + mobile wallets (Vodafone Cash etc.) |
| **Launch** | **Manual top-up: cash** | At office or agents; admin adds credits |
| **Launch** | **Manual top-up: InstaPay** | Driver transfers to company account and enters the reference; admin **confirms in the bank account** before adding credits (never from a screenshot alone) |
| **Phase 2** | **Fawry** | Cash at kiosks with a reference code, credits added automatically |
| Option | Kashier | Compare with Paymob if faster settlement (same day / T+1) is needed |

**Rules**
- **Gateway fee paid by us**, built into the package price (on 199 EGP, ~2.75% + 3 EGP ≈ 8.5 EGP; fees reported by comparison sites, **get written quotes incl. 14% VAT on the fee**).
- **Unused credits:** no refund, but they never expire. Confirm with a lawyer under Egyptian consumer protection law.
- Failed or repeated payments: credits added exactly once (idempotency), nothing on failure.
- Receipt in app + WhatsApp. **E-invoicing / e-receipt** requirements to be confirmed with an accountant.
- Every manual top-up logged: admin, amount, method, proof/reference.
- Admin panel: payments list, manual top-up screen with proof, **daily reconciliation** (gateway settlements vs. credits sold).
- Bigger packages later lower the fee percentage.

### 10.2 Main data tables

```
countries        id, name, iso, phone_code, currency_code, currency_symbol,
                 languages, timezone, status, settings(json)
cities           id, country_id, name, service_area(polygon), services_enabled,
                 vehicle_types, min_fare, max_fare, request_timeout, radius, status
packages         id, country_id, type(ride|delivery), price, credits, active
users            id, phone, name, role(customer|driver|admin), country_id, status
drivers          user_id, vehicle_type, vehicle_info, approval_status,
                 ride_credits, delivery_credits, rating, online_status
driver_documents id, driver_id, type, side, file_url, number, expiry_date, status,
                 reviewed_by, reject_reason, reviewed_at
verification_log id, driver_id, action, actor, reason, created_at
banned_identities id, type(national_id|plate|device|phone), value, reason
credit_ledger    id, driver_id, credit_type, change(+/-), reason
                 (purchase|use|refund|admin), request_id, payment_id, created_at
payments         id, driver_id, package_id, amount, currency, gateway, status
requests         id, customer_id, city_id, type(ride|delivery), pickup, dropoff,
                 offered_price, currency, status, accepted_offer_id, created_at
delivery_details request_id, description, size, photo_url,
                 receiver_name, receiver_phone, delivery_code
offers           id, request_id, driver_id, price, eta, status, created_at
trip_locations   request_id, lat, lng, recorded_at
ratings          id, request_id, from_user, to_user, stars, comment
complaints       id, request_id, from_user, type, text, status
rating_tags      rating_id, tag
blocks           id, user_id, blocked_user_id, created_at
risk_flags       id, user_id, type, signal(json), status, created_at
cases            id, request_id, opened_by, category, status, outcome, evidence(json), appeal_status
rules            id, key, value(json), country_id, city_id, updated_by
sos_alerts       id, request_id, user_id, location, status
```

Balances on `drivers` are a fast copy; **`credit_ledger` is the source of truth.** Credit use on acceptance must be done in **one database transaction** (check balance, deduct, accept offer) so a driver can never go below zero.

### 10.3 Real-time events

| Event | From → To |
|---|---|
| `request.created` | Server → nearby eligible drivers |
| `offer.created` | Driver → server → customer |
| `offer.accepted` | Customer → server → chosen driver (others get `request.closed`) |
| `driver.location` | Driver → server → customer (during trip) |
| `trip.status` | Driver → server → customer (arrived, started, completed) |
| `request.cancelled` | Either side → server → other side |

Keep messages small (compact JSON or MessagePack), especially location updates. Never poll; use WebSockets for all live data.

### 10.4 Scaling target: 50,000 users online

Assumed mix: ~15,000 drivers + ~35,000 customers online at once.

| Load | Rough number | Capacity |
|---|---|---|
| Open WebSocket connections | 50,000 | One Rust/Tokio server can hold hundreds of thousands (~1–2 GB RAM for 50k) |
| Driver location updates | ~3,000–5,000 / sec | Axum handles tens of thousands / sec per server |
| Redis GEO operations | ~5,000 writes / sec + searches | One Redis handles 100,000+ ops / sec |
| New requests | tens to a few hundred / sec | Easy for PostgreSQL |
| Offers | hundreds / sec at peak | Easy |

**Setup**

```
                    ┌──────────────┐
  Apps / Admin ───► │ Load balancer│  (Caddy or HAProxy)
                    └──────┬───────┘
              ┌────────────┼────────────┐
        ┌─────▼────┐ ┌─────▼────┐ ┌─────▼────┐
        │ Rust API │ │ Rust API │ │ Rust API │  3 servers (8 vCPU / 16 GB each)
        └─────┬────┘ └─────┬────┘ └─────┬────┘
              └─────── Redis ───────────┘   live GPS + messages between servers
                        │
                ┌───────▼────────┐
                │ PostgreSQL     │  main + 1 replica (reports & backup)
                └────────────────┘
        Separate: map server (tiles + OSRM + Photon), MinIO for files
```

- Rough total: **6–8 servers** for 50k online, including redundancy (Node/PHP would typically need 2–4× more).
- Grows further by adding Rust servers behind the load balancer.

**Real limits to watch (not the language)**
1. Don't write every location to PostgreSQL. Keep live locations in Redis; save trip routes in batches.
2. Serve map tiles as pre-generated static files from cache.
3. Cache routes; call OSRM only when needed.
4. Run analytics queries on the **replica**, never on the main database.

**Before launch:** load-test with a tool that simulates 50,000 moving drivers and riders, requests and offers, to measure real capacity.

### 10.5 Architecture and design patterns

#### Backend (Rust): modular monolith + DDD + hexagonal + events

One Rust binary, split inside into **bounded contexts** (DDD) with strict borders. Each can be cut out into its own service later, only when traffic demands it.

```
backend/modules/
├── identity/        login, OTP, JWT, roles
├── geo/             countries, cities, service areas, price limits
├── drivers/         profiles, documents, approval, vehicles
├── credits/         packages, wallet, ledger
├── payments/        Paymob, Fawry, manual top-up
├── marketplace/     requests, offers, counter-offers, matching
├── trips/           trip lifecycle, live tracking, delivery codes
├── ratings/         ratings, complaints, SOS
├── trust_safety/    rules engine, risk scores, flags, cases, fake-cancel detection
├── notifications/   WebSocket, push, SMS, web push
└── analytics/       reports (read replica only)
```

Inside each module (hexagonal / ports & adapters): `domain/` (pure rules) · `application/` (use cases) · `ports/` (traits) · `adapters/` (Postgres, HTTP, Paymob…).

**Ubiquitous language:** Request, Offer, Counter-offer, Package, Credit, Ledger entry, Trip, Service area, Delivery code. The code uses exactly these names.

**Key patterns**

| Area | Pattern |
|---|---|
| Credits | Append-only **ledger** + row lock in one transaction |
| Requests & trips | **State machine** (Rust enum, only allowed moves) |
| Accepting an offer | **Atomic check-and-commit**: lock request + driver, check credits, deduct, accept, close other offers |
| Between modules | **Domain events + outbox** (events saved in the same transaction) |
| Payments | **Strategy** (one `PaymentGateway` trait) + **idempotency** |
| Real-time across servers | **Pub/sub** over Redis |
| Analytics | **CQRS-lite**: reads from replica + summary tables |
| Country/city settings | **Cached config**, refreshed by event when admin changes it |

**Aggregates:** `Request` (with its offers), `DriverWallet` (balances + ledger), `Trip`. **Value objects:** `Money` (amount + currency), `Location`, `PhoneNumber`, `DeliveryCode`, `PriceRange`.

**DDD depth:** full in Marketplace, Credits, Trips, Payments; medium in Drivers, Ratings; light (simple CRUD) in Geography, Identity, Analytics.

**Rules:** one module owns its tables; no module reads another's tables; business rules never import database/web code; every external service sits behind a trait; critical actions are atomic; reports read from the replica.

#### Mobile apps (Flutter): feature-first clean architecture + MVVM (Riverpod) + DDD-lite

> The server is the source of truth. The app's domain mirrors the rules for instant feedback and correct screens.

```
mobile/
├── apps/
│   ├── customer_app/lib/contexts/   identity, marketplace, trips, ratings
│   └── driver_app/lib/contexts/     identity, onboarding, marketplace, trips, wallet, tracking
└── packages/
    ├── core/            API client, WebSocket client, auth, errors, config
    ├── domain_models/   shared kernel: Money, Location, PhoneNumber, typed IDs…
    ├── design_system/   own UI kit, RTL
    ├── maps/            MapLibre widget, smooth car animation
    └── localization/    Arabic + English
```

Each context: `domain/` → `application/` (use cases) → `infrastructure/` (API, WebSocket, DTOs, mappers) → `presentation/` (Riverpod view models + screens).

```
Screen → ViewModel (Riverpod Notifier, thin) → Use case → Domain ← Repository (API/WebSocket/cache)
```

- **One-way data flow:** events come in → `state = state.apply(event)` → screen redraws.
- **Client aggregates:** `RequestDraft`, `OfferBoard`, `CounterOfferComposer`, `DriverWallet`, `TripSession`.
- **Sealed classes** for states (`TripState`) and events; the compiler forces every state to have a screen.
- **Anti-corruption layer:** server JSON → DTO → mapper → domain. JSON never reaches the UI.
- **Typed IDs** with Dart extension types; `Money` stored in minor units (piasters).
- Minimal packages: `flutter_riverpod`, `go_router`, `maplibre_gl`, `web_socket_channel`, `geolocator`, `flutter_secure_storage`, `drift`.
- Why not others: BLoC (good, more code), Provider (weaker at scale), GetX (messy), full DDD on mobile (overkill).

#### Mobile performance and stability rules

| Area | Rules |
|---|---|
| Rendering | Impeller, `const` widgets, small widgets + Riverpod `select`, `RepaintBoundary` on map/cards, lazy lists, sized/cached images, heavy work in isolates |
| Map | MapLibre native, car marker **interpolated** and rotated smoothly, simplified routes, reused markers |
| Startup | < 2 s: cached first screen (last location, wallet, active trip), lazy init, split per ABI |
| WebSocket | One connection, heartbeat 15 s, reconnect with backoff + jitter, **sequence numbers** (no missed or duplicate events), instant reconnect on network change |
| API calls | Timeouts, retries with backoff, **idempotency keys** on accept/buy/offer, offline queue, small payloads |
| Errors | `Result` types with typed failures; global safety net (`runZonedGuarded`, `FlutterError.onError`, `PlatformDispatcher.onError`, friendly `ErrorWidget`); safe DTO parsing; unknown events ignored; state machine ignores invalid events |
| Survival | Active trip saved locally and restored after app kill; driver foreground service; battery-saver guidance (Xiaomi, Oppo, Realme, Samsung); permission and GPS-loss screens; memory pressure handling |
| UX | Optimistic UI, skeleton loaders, haptics, sounds for drivers, prefetching, RTL first, big touch targets in driver app |
| Battery | Adaptive GPS accuracy, no sending when stopped, batching on weak signal, cached tiles, dark map |
| Monitoring | Self-hosted **GlitchTip** / Sentry; targets: crash-free ≥ 99.9%, start < 2 s, janky frames < 1%, ANR ~0, offer shown < 500 ms |
| Testing | Unit (domain), golden (AR/EN, small/large), integration (full flows), bad-network, real low-end phones, 8-hour driver runs, profile-mode DevTools |
| Releases | Staged rollout 5% → 20% → 100%, force update, remote kill switch, API versioning |

#### Customer web app (SvelteKit)

Riders and senders can **request rides and deliveries from the browser**, with no install. Drivers stay on the mobile app (they need background GPS).

- **SvelteKit**, not Flutter Web: much faster first load, smooth on low-end phones, landing pages work in Google search, shares code with the admin panel.
- Same flow as the customer app: OTP login → ride/delivery → pickup and drop-off → price hint → price → live offers → accept → live tracking → rating, history.
- Also hosts the **shared live trip link** page and "book for someone else"; later, business accounts.
- Self-hosted: MapLibre GL JS + own tiles, same Rust WebSocket, **Web Push with own VAPID keys** (no Firebase), installable as a **PWA**.
- Limits: no background tracking in the browser (fine for riders); Web Push on iPhone needs the PWA installed (iOS 16.4+).

#### Admin panel (Svelte 5)

Feature folders following the same bounded contexts (dashboard, countries, drivers, credits, payments, trips, live-map, analytics), own component kit, Svelte stores, typed API client.

#### Shared web code

```
web/
├── packages/
│   ├── domain/       Money, Location, Offer, TripState… (shared by admin + customer web)
│   ├── api-client/   typed API + resilient WebSocket client
│   └── ui/           own component kit
└── apps/
    ├── customer-web/ SvelteKit (landing pages pre-rendered + booking app)
    └── admin/        Svelte admin panel
```

TypeScript types are **generated from the Rust backend** (`ts-rs`), so web and admin always match the API.

---

## 11. Build phases

### Phase 1: MVP (Cairo, rides only)
- Customer app: phone sign-up, ride request, name price, live offers, accept, live tracking, rating
- Driver app: sign-up with documents, ride credit wallet, buy package, see requests, offer/counter, trip flow
- Admin: driver verification queue, in-person activation, package prices, Cairo service area, basic trip list
- Driver verification: guided document camera, selfie liveness, automatic checks, expiry reminders and auto-pause
- Credit system with ledger and cancellation rules
- Buying credits: Paymob (cards + wallets) + manual top-up (cash, InstaPay)

### Phase 2: Delivery
- Delivery request flow, package photo, receiver details, 4-digit code
- Delivery credit balance and package
- Driver can switch rides/deliveries/both
- **Fawry** kiosk payments for credits

### Phase 3: Safety, operations & web
- Self-hosted OCR + face match to assist verification; random selfie checks
- Share trip link, SOS, admin live map
- **Customer web app**: request rides/deliveries from the browser, PWA, web push
- Complaints and disputes
- Automatic flags (cancellations, low ratings, expired documents)

### Phase 4: Analytics & multi-city
- Full analytics dashboard and heat maps
- More Egyptian cities
- Staff roles

### Phase 5: Expansion
- New countries (all settings already configurable)
- Business senders package
- In-app wallet / card payment for fares
- Package options (bigger bundles, monthly unlimited)

---

## 12. Risks and how we handle them

| Risk | Mitigation |
|---|---|
| Lowball prices nobody accepts | City min/max fare + suggested price range |
| Slow matching vs. fixed-price apps | Short timeouts, widening radius, "raise your price" prompt |
| Drivers taking customers off-app | Cheap credits make it not worth it; safety features and ratings only work in-app |
| Not enough drivers at launch | Start in one city; free starter credits for early drivers |
| Unfair credit loss | Clear refund rules (section 2.3), admin can adjust with a logged reason |
| Fake accounts / safety | Document checks, OTP, ratings, SOS, trip recording |
| Regulation | Legal review before launch (section 9) |

---

## 13. Decisions log

| Topic | Decision |
|---|---|
| Business model | Rider names price, drivers keep 100%, drivers buy trip credits |
| Packages | One ride package + one delivery package; separate balances; one driver can do both |
| Credit charging | Per trip, never per km; used when rider accepts the offer |
| Cancellations | Rider cancels → credit refunded; driver cancels → credit lost |
| Delivery proof | 4-digit code from the receiver |
| Delivery scope | Person-to-person first; business package later |
| Launch country | Egypt; all countries/cities configurable in admin |
| Counter-offers | One round; higher only; max +50%; one pending offer per driver; rider can "Raise price" |
| Price hint | From real accepted prices on similar trips in the same city; formula only as early fallback |
| Egypt prices | Defaults 199 EGP (12 rides) / 119 EGP (12 deliveries); all prices, limits and credits controlled from admin panel |
| Starter credits | 5 free ride credits per new approved driver (editable in admin) |
| Stack | Flutter apps, Rust backend, Svelte 5 admin (own components), self-hosted everything possible |
| Admin panel | Built from scratch, no admin template packages |
| Backend architecture | Modular monolith + DDD + hexagonal + domain events/outbox |
| Mobile architecture | Feature-first clean architecture + MVVM (Riverpod) + DDD-lite, one-way data flow |
| Mobile quality | No-lag, no-crash rules (section 10.5): crash-free ≥ 99.9%, start < 2 s |
| Customer web app | SvelteKit, riders request rides/deliveries from browser; drivers mobile only |
| App name | **Tayy / طيّ** (pending availability checks) |
| Brand | Modern & bold direction; logo **H · Speed wordmark**; palette **Midnight Amber** (#0B0C16, #232A8C, #FFB020, #FBF8F1); Space Grotesk + IBM Plex Sans Arabic + Inter |
| Payments | Paymob + manual top-up (cash, InstaPay) at launch; Fawry in Phase 2; we absorb gateway fees |
| Driver verification | Documents + selfie liveness + automatic checks + admin review + **in-person activation at launch**; age 21–65 |
| Fake cancellations | GPS co-movement check, max 3 refunds/day, pair patterns, warning → credits removed → suspension |
| Ratings | Two-way, tags, last 100 trips; thresholds 4.6 / 4.4 / 4.2 |
| Delivery limits | Max declared value 2,000 EGP; prohibited items list; pickup photo + delivery code |
| Launch vehicles | Car + Motorcycle (rides and deliveries); more types later per city |
| Login | Phone + 6-digit code; own WhatsApp number (whatsmeow) first, SMS backup mandatory; admin email + password + 2FA |

## 14. Open questions

- [ ] Tayy: trademark, domain and social handle checks
- [ ] Designer: refine Speed wordmark (custom letters + matching Arabic), logo files, app icon set, brand kit
- [ ] Paymob contract: written fee quote (incl. VAT), settlement schedule; compare with Kashier
- [ ] Accountant: e-invoicing / e-receipt for credit sales; lawyer: unused-credit refund policy
- [ ] Which SMS provider (or own GSM gateway) for the backup channel
- [ ] Should drivers be able to buy more than one package at once?
- [ ] Scheduled rides, multiple stops, in-app chat/calls, women-only option: now or later?
- [ ] Lawyer: professional license / permit requirement for drivers (2018 ride-hailing law); data protection (Law 151/2020)
- [ ] Office or partner location for in-person activation
- [ ] Prohibited items list for delivery (final wording, with lawyer)
- [ ] Driver and rider launch marketing; legal setup; support channels; budget and timeline
