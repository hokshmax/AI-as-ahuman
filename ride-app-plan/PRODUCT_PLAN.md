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

| Package | Example price | Credits | Used for |
|---|---|---|---|
| **Rides** | $10 (local equivalent set by admin, e.g. ~150 EGP) | 12 ride credits | Passenger trips |
| **Delivery** | $7 (local equivalent set by admin) | 12 delivery credits | Parcel deliveries |

- Prices are set **per country, in local currency**, by the admin. They are not converted live from USD.
- Package price, credit count and active/inactive are all editable in the admin panel.

### 2.3 Credit rules

- Every driver has **two separate balances**: ride credits and delivery credits. They can't be swapped.
- **One driver account can do both** rides and deliveries (if their vehicle and documents allow it).
- A driver needs **at least 1 credit** of the right type to send an offer.
- **A credit is used the moment the rider/sender accepts the driver's offer.**
- **Rider/sender cancels after accepting:** the credit is **refunded** to the driver.
- **Driver cancels after being accepted:** the credit is **lost**.
- Credits do **not expire** (can be revisited later).
- All credit changes are stored as an **append-only ledger** (purchase, use, refund, admin adjustment), so balances can always be audited.

### 2.4 Why drivers will join

> "Keep 100% of your fare. Pay less than 1 dollar a trip."

On a 100 EGP fare, a commission app takes 20–25 EGP. We take one credit, about 12 EGP at the example price.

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
4. App shows the trip distance and a **suggested price range** (guidance only).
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

### 4.4 Offer rules

- A request stays open for a set time (e.g. **2 minutes**, set per city). If nobody is picked, it expires; the customer can raise the price and resend.
- Max offers per request (e.g. 10), so customers aren't flooded.
- Driver can have only **one active trip** at a time.
- Driver offer expires after e.g. 30 seconds if the customer doesn't respond.
- Request is shown to drivers within a radius that **widens** if no one responds.

### 4.5 Request status lifecycle

```
OPEN ──(offer accepted)──► ACCEPTED ──► DRIVER_ARRIVED ──► IN_PROGRESS ──► COMPLETED
  │                          │                │
  └─(timeout)─► EXPIRED      ├─(customer cancels)─► CANCELLED_BY_CUSTOMER  → credit refunded
  └─(customer)─► CANCELLED   └─(driver cancels)──► CANCELLED_BY_DRIVER    → credit lost
```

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
| Suggested price formula | Optional guidance (base + per km), **guidance only, not enforced** |
| Request timeout | e.g. 120 s |
| Search radius | Start radius and max radius |
| Status | Active / Coming soon / Disabled |

Launch order idea: **Cairo → Giza → Alexandria**.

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
- **Credit payments:** a local gateway such as **Paymob** (cards, wallets incl. Vodafone Cash, kiosks) and/or **Fawry** (pay at kiosk with a reference code). Many drivers prefer kiosk or mobile-wallet top-ups to cards.
- **Vehicle types to consider:** car, motorcycle (delivery), possibly tuk-tuk in some areas.
- **Regulation:** Egypt's ride-hailing law (Law 87 of 2018) requires company licensing and driver permits. **Confirm current requirements with a local lawyer before launch.**
- **SMS:** OTP and delivery codes need a local SMS provider with good Egyptian coverage.

---

## 10. Technical design

### 10.1 Suggested stack

| Part | Choice | Why |
|---|---|---|
| Customer & driver apps | **Flutter** | One codebase for Android + iOS, good RTL/Arabic support, already used in your other project |
| Backend API | **Node.js (NestJS)** | Strong real-time support, large ecosystem |
| Real-time | **WebSockets (Socket.IO)** | Live requests, offers, tracking |
| Database | **PostgreSQL + PostGIS** | Reliable, PostGIS handles service areas and "drivers near me" |
| Cache / live locations | **Redis** (geo commands + pub/sub) | Fast driver lookup by location |
| Maps | **Google Maps** (or Mapbox) | Good Egypt coverage |
| Push notifications | **Firebase Cloud Messaging** | Android + iOS |
| Admin panel | **Next.js (React)** | Fast to build dashboards |
| File storage | S3-compatible storage | Driver documents, package photos |
| Hosting | A cloud with a Middle East region | Low latency in Egypt |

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

## 13. Open questions

- [ ] App name and branding
- [ ] Final package prices in EGP
- [ ] Free starter credits for new drivers? How many?
- [ ] Which payment gateway(s) for buying credits
- [ ] Which vehicle types in Cairo at launch
- [ ] Should drivers be able to buy more than one package at once?
