# Ride & Delivery App: Product Plan

> Working name: **TBD**. Launch country: **Egypt**. Built to support many countries from day one.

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
- **Rider/sender cancels after accepting:** the credit is **refunded** to the driver.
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
| **Admin panel** | Company staff | Web |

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
| Payment methods for credits | Card, Fawry, Vodafone Cash, InstaPay (via gateway) |
| Fare payment methods | Cash (wallet/card later) |
| Required driver documents | National ID, driving license, vehicle license, criminal record certificate |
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

## 9. Egypt launch notes

- **Language:** Arabic first (right-to-left layout), English second.
- **Cash first:** fares are paid in cash to the driver. Credits are bought in-app.
- **Credit payments:** manual top-up (office/agents) plus a local gateway such as **Paymob** (cards, wallets incl. Vodafone Cash, kiosks) and/or **Fawry** (pay at kiosk with a reference code). Many drivers prefer kiosk or mobile-wallet top-ups to cards.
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
| Payments | Paymob + Fawry (licensed gateways), plus manual top-up |
| SMS | Local Egyptian SMS provider, own SMS gateway (GSM modem/SIMs) or WhatsApp |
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
driver_documents id, driver_id, type, file_url, expiry_date, status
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

---

## 11. Build phases

### Phase 1: MVP (Cairo, rides only)
- Customer app: phone sign-up, ride request, name price, live offers, accept, live tracking, rating
- Driver app: sign-up with documents, ride credit wallet, buy package, see requests, offer/counter, trip flow
- Admin: driver approval, package prices, Cairo service area, basic trip list
- Credit system with ledger and cancellation rules
- One payment gateway for buying credits

### Phase 2: Delivery
- Delivery request flow, package photo, receiver details, 4-digit code
- Delivery credit balance and package
- Driver can switch rides/deliveries/both

### Phase 3: Safety & operations
- Share trip link, SOS, admin live map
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

## 14. Open questions

- [ ] App name and branding
- [ ] Payment gateway(s) for buying credits (Paymob, Fawry, both?)
- [ ] Which vehicle types in Cairo at launch
- [ ] Login: SMS code only, or also WhatsApp / email
- [ ] Should drivers be able to buy more than one package at once?
- [ ] Scheduled rides, multiple stops, in-app chat/calls, women-only option: now or later?
- [ ] Ratings rules, driver verification steps, fraud and dispute handling
- [ ] Driver and rider launch marketing; legal setup; support channels; budget and timeline
