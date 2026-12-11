# Answers: Week 1 assignment

- **Name:** harishk02102023
- **Tool(s) used:** Claude Code in VS Code
- **Date:** 2026-12-10

---

## Part 1 · Orient

### 1. What does this application do?

- **What it does:** QuickBasket Orders is the behind-the-scenes system for a grocery delivery shop. A shopper picks groceries and a delivery time, and the system prices the order, sets the items aside and takes payment (simulated in this code: no real card is charged). It then follows the order until it is delivered, or cancels it if the customer asks or does not pay in time, refunding what is due (`order/CheckoutService.checkout`, `order/OrderService.pay`, `.cancel`, `.expireUnpaid`, `payment/FakePaymentGateway`).
- **Who calls it:** It has no screens of its own; other software, such as a shopping app or staff tool, sends it requests. The request names suggest three kinds of user: shoppers, operations staff who release orders held for checking, and store or delivery staff who mark orders packed, out for delivery or delivered (`order/OrderController`). The code has no login or permission check to confirm who is calling.
- **What it manages:** Products (`catalog`) and stock (`inventory`), delivery time slots (`delivery`), customers (`customer`) and loyalty points (`loyalty`), prices and promo codes (`pricing`), orders (`order`), payments (`payment`), refunds (`refund`) and fraud checks (`risk`). These are packages under `src/main/java/com/quickbasket/orders/`.

### 2. Build, run, test

Run these from the repo's main folder in Windows PowerShell, in this order. You need Java 21 (`pom.xml`, `java.version`). You do not need to install Maven: the `mvnw.cmd` file downloads and uses Maven 3.9.11 by itself (`.mvn/wrapper/maven-wrapper.properties`).

| | Command (on my machine) |
|---|---|
| Build | `.\mvnw.cmd -DskipTests package` |
| Run the tests | `.\mvnw.cmd test` |
| Start the app | `.\mvnw.cmd spring-boot:run` |

What each step does, and what I saw when I ran it:

1. **Build:** compiles the code and packs it into one runnable file, `target\quickbasket-orders-2.7.0.jar`. `-DskipTests` means the tests are not run in this step. Result: `BUILD SUCCESS` in 3.1 seconds.
2. **Run the tests:** runs every automated test against a temporary in-memory database. It does not need the app to be running. Result: `Tests run: 45, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS`.
3. **Start the app:** starts the service on http://localhost:8080 (`src/main/resources/application.yml`, `server.port`) with fresh demo data (`common/DemoDataLoader.java`). Result: `Started QuickBasketApplication in 3.797 seconds`. To check it works, open a second terminal and run `curl.exe http://localhost:8080/api/products`, which returns the 12 products. Stop the app with `Ctrl+C`.

Test numbers (tests are in `src/test/java/com/quickbasket/orders/`):

- **Number of tests:** 45 (0 failures, 0 errors, 0 skipped).
- **Number of test classes:** 14.
  - There are 19 `.java` files in the test folder, but only 14 contain tests.
  - The other 5 are helpers in the `support` folder (`ApiTest`, `MutableClock`, `TestClockConfig`, `TestData`, `TestSettings`). They set up a fake clock and sample data and run no tests of their own.
- **How long the suite takes:** about 11 seconds (Maven reported `Total time: 10.832 s`). Most of that is the first test class, which starts the app (about 6.5 seconds).

### 3. Entry point

- **File that starts the app:** `src/main/java/com/quickbasket/orders/QuickBasketApplication.java`. Its `main` method (line 11) starts everything.
- **What its annotations switch on** (an annotation is a label starting with `@` that tells the Spring framework to do something):
  - `@SpringBootApplication` (line 7): sets up the web server and database, then finds the app's classes and connects them to each other.
  - `@ConfigurationPropertiesScan` (line 8): copies the `quickbasket.*` settings from `application.yml` into `common/QuickBasketProperties`, so the code can read them.
- **Where scheduling, the clock and error handling are configured** (these apply to the whole app, not one feature):
  - Timed jobs: `common/SchedulingConfig` switches timers on; `inventory/ReservationSweeper.run` uses one to cancel unpaid orders.
  - The time: `common/ClockConfig.clock` is the one clock the code asks, so tests can swap in a fake one.
  - Errors: `common/ApiExceptionHandler` turns a problem in the code into a clear reply, such as 404 "not found".
  - Request ID: `common/RequestIdFilter` tags every request so its log lines can be found.

### 4. Trace `POST /api/orders/{id}/pay`

Paths are under `src/main/java/com/quickbasket/orders/`.

| Step | Class.method (file) | What happens |
|---|---|---|
| 1 | `RequestIdFilter.doFilterInternal` (`common/RequestIdFilter.java:29`) | Tags the request with an ID |
| 2 | `PayRequest` (`order/dto/PayRequest.java:6`) | Rejects a blank card token (400) |
| 3 | `OrderController.pay` (`order/OrderController.java:50`) | Receives the request and hands it to `OrderService` |
| 4 | `OrderService.pay` (`order/OrderService.java:77`) | Opens one transaction: the database changes are saved together or not at all |
| 5 | `OrderService.load` → `OrderRepository.findById` (`order/OrderService.java:157`) | Reads the order from the database (404 if missing) |
| 6 | `OrderService.pay` (`order/OrderService.java:79`) | Refuses unless the order is `PENDING_PAYMENT` (409) |
| 7 | `PaymentService.charge` (`payment/PaymentService.java:40`) → `FakePaymentGateway.charge` | Charges the card. Retries a timeout, up to 3 tries, without charging twice. Declined (402) or no answer (503) leaves the order unpaid |
| 8 | `Order.markPaid` (`order/Order.java:124`) | Notes the charge ID and time |
| 9 | `InventoryService.commitReservations` (`inventory/InventoryService.java:60`) → `StockItem.deduct` | Stock: the held items leave the shelf count and the hold is removed |
| 10 | `CustomerService.load` (`customer/CustomerService.java:22`) | Reads the customer |
| 11 | `RiskService.requiresReview` (`risk/RiskService.java:28`) | Checks: account under 7 days old and total over $150? |
| 12 | `OrderStateMachine.transition` (`order/OrderStateMachine.java:64`) | Status becomes `UNDER_REVIEW` if yes, `CONFIRMED` if no. `CONFIRMED` also announces `OrderConfirmedEvent` |
| 13 | `OrderResponse.from` (`order/dto/OrderResponse.java:33`) | Builds the reply |
| 14 | End of the transaction | Order, stock and hold changes are saved to the database |

What happens after the response has been decided: after the save, `LoyaltyService.onOrderConfirmed` (`loyalty/LoyaltyService.java:42`) hears the announcement and adds points in its own transaction: 1 per whole dollar of groceries after discount. An order under review gets points only once approved. If this step fails, the payment still stands.

### 5. Data model

Entities and how they relate:

| Entity (table) | Holds | Linked to | Code |
|---|---|---|---|
| `Product` (`product`) | SKU, name, price | none | `catalog/Product.java:8` |
| `StockItem` (`stock_item`) | Units on hand | Product, by `sku` | `inventory/StockItem.java:8` |
| `Reservation` (`reservation`) | Held units and expiry | Order by `orderId`, Product by `sku` | `inventory/Reservation.java:16` |
| `Customer` (`customer`) | Shopper account | none | `customer/Customer.java:12` |
| `DeliverySlot` (`delivery_slot`) | Time window, capacity, bookings | none | `delivery/DeliverySlot.java:12` |
| `Order` (`orders`) | Status, price breakdown, times | Customer by `customerId`, slot by `slotId` | `order/Order.java:34` |
| `OrderLine` (`order_lines`) | Product, quantity, price copied at checkout | Belongs to Order (`order_id`) | `order/Order.java:56` |
| `PromoCode` (`promo_code`) | Discount definitions | Order stores the code as text | `pricing/PromoCode.java:13` |
| `LoyaltyEntry` (`loyalty_entry`) | Points earned or taken back | Customer by `customerId`, Order by number | `loyalty/LoyaltyEntry.java:12` |

Tables point to each other by storing an ID (no `@ManyToOne` links). The only link the database enforces is order lines to their order.

Order statuses and allowed transitions:

| From | Allowed to | Rule (`OrderStateMachine.java`) | Triggered by (`OrderService.java`) |
|---|---|---|---|
| `PENDING_PAYMENT` | `CONFIRMED`, `UNDER_REVIEW`, `CANCELLED` | line 31 | `pay` :89, `cancel` :134, `expireUnpaid` :148 |
| `UNDER_REVIEW` | `CONFIRMED`, `CANCELLED` | line 32 | `approveReview` :100, `cancel` :134 |
| `CONFIRMED` | `PACKED`, `CANCELLED` | line 33 | `pack` :105, `cancel` :134 |
| `PACKED` | `OUT_FOR_DELIVERY` | line 34 | `dispatch` :109 |
| `OUT_FOR_DELIVERY` | `DELIVERED` | line 35 | `deliver` :113 |
| `DELIVERED` | none | line 36 | none |
| `CANCELLED` | none | line 37 | none |

- Single source of truth for transitions (file): `order/OrderStateMachine.java` (`ALLOWED`, lines 28–38).
- What the API returns for an illegal transition: HTTP 409, for example `{"status":409,"error":"Conflict","details":["Order QB-1001 cannot move from DELIVERED to PACKED"]}` (`IllegalTransitionException`, handled by `ApiExceptionHandler.conflict`). Paying or approving an order in the wrong status also gives 409, with its own message from `OrderService`.

### 6. Where the business rules live

| # | Rule (in plain words) | File | Method |
|---|---|---|---|
| 1 | Delivery costs $4.99, free when groceries after discount come to $35.00 or more | `pricing/DeliveryFeeCalculator.java:23` | `feeFor` |
| 2 | Only one promo code applies: the one that saves the most | `pricing/PromotionEngine.java:35` | `best` |
| 3 | A slot cannot be booked in the last 90 minutes before it starts, or when full | `delivery/SlotService.java:47` | `book` |
| 4 | Checkout holds stock for 15 minutes; a still unpaid order is then cancelled | `inventory/InventoryService.java:49`, `order/OrderService.java:139` | `reserve`, `expireUnpaid` |
| 5 | An account under 7 days old with an order over $150 is held for a staff check | `risk/RiskService.java:28` | `requiresReview` |

The numbers are settings in `src/main/resources/application.yml` (lines 28-30, 33, 38-39).

Differences from `docs/BUSINESS-RULES.md`: it says two promo codes combine (lines 24-25), and it says "orders over $35" (line 16) without saying the discount comes off first.

### 7. Conventions

- (a) Money: whole US cents stored as `long` (`pricing/PriceBreakdown.java:17`, `catalog/Product.java:18`); no `BigDecimal` or floating point. Percent discounts round down (`pricing/PercentOffPromotion.java:23`).
- (b) The current time: one shared UTC `Clock` handed to the classes that need it (`common/ClockConfig.java:18`), times stored as `Instant`, no direct `now()` calls. Tests swap in a fake clock (`src/test/java/com/quickbasket/orders/support/TestClockConfig.java:21`).
- (c) Request and response bodies: Java `record`s (`order/dto/PayRequest.java:6`, `order/dto/OrderResponse.java:11`), requests checked with `@Valid` (`order/OrderController.java:50`). Database entities are never returned directly.
- (d) Errors (exception → HTTP status): one handler, `common/ApiExceptionHandler.java`, returns `ApiError(status, error, details)`.

| Exception | HTTP status |
|---|---|
| `NotFoundException` | 404 |
| `BusinessRuleException` (including `IllegalTransitionException`, `OutOfStockException`) | 409 |
| `PaymentDeclinedException` | 402 |
| `GatewayTimeoutException` | 503 |
| `MethodArgumentNotValidException` (failed validation) | 400 |
| `HttpMessageNotReadableException`, `MethodArgumentTypeMismatchException` (bad JSON or parameter) | 400 |

Why the team might have chosen these: cents avoid rounding errors; an injected clock lets tests jump 15 minutes or 7 days without waiting; separate records keep internal fields (such as the payment reference) out of the API; one handler gives every error the same shape.

### 8. Hidden flows

Paths are under `src/main/java/com/quickbasket/orders/` unless they start with `src/`.

| Flow | Triggered by | What it does | How the tests exercise it |
|---|---|---|---|
| Expired-hold sweeper (`inventory/ReservationSweeper.run`) | A timer, every 60 s (`common/SchedulingConfig`) | Cancels unpaid orders whose 15-minute hold ran out, freeing stock and slot (`order/OrderService.expireUnpaid`) | `ReservationSweeperTest` moves a fake clock forward and calls `sweep()` itself; the test settings put the timer at 24 h |
| Loyalty points listener (`loyalty/LoyaltyService.onOrderConfirmed`) | `OrderConfirmedEvent`, after a confirmed order is saved (`order/OrderStateMachine.transition`) | Adds the order's points | `LoyaltyTest` uses the HTTP API so each request really saves and the listener fires; `OrderStateMachineTest` checks the event is announced |
| Demo data loader (`common/DemoDataLoader.run`) | App startup | Loads products, customers, slots and orders, then cancels `QB-1006` | Switched off in tests (`@Profile("!test")`); tests build their own data (`TestData`) |

### 9. Configuration

All are in `src/main/resources/application.yml` under `quickbasket`.

| Setting | Current value | What it controls | Read in (file) |
|---|---|---|---|
| `delivery.fee-cents` | 499 | Delivery fee | `pricing/DeliveryFeeCalculator.java:27` |
| `delivery.free-threshold-cents` | 3500 | Free delivery from this amount, after discount | `pricing/DeliveryFeeCalculator.java:24` |
| `delivery.slot-cutoff-minutes` | 90 | When booking closes before a slot starts | `delivery/SlotService.java:32` |
| `delivery.zone` | UTC | Time zone for the `?date=` slot filter | `delivery/SlotService.java:33` |
| `inventory.reservation-ttl` | 15m | How long checkout holds stock | `inventory/InventoryService.java:33` |
| `inventory.sweep-interval` | 60s | How often expired holds are cleared | `inventory/ReservationSweeper.java:33` |
| `payment.max-attempts` | 3 | Tries per payment when the gateway times out | `payment/PaymentService.java:26` |
| `risk.new-account-age` | 7d | Accounts younger than this are "new" | `risk/RiskService.java:30` |
| `risk.review-threshold-cents` | 15000 | New accounts paying more than this are reviewed | `risk/RiskService.java:31` |
| `loyalty.points-per-dollar` | 1 | Points per dollar of groceries | `loyalty/LoyaltyService.java:32` |

Change a value with a startup option or environment variable, then restart. `server.port` (8080) and logging settings can be changed the same way; Spring Boot reads those itself.

---

## Part 2 · Map

- [x] I created `docs/ONBOARDING.md` with the three Mermaid diagrams.
- [x] It has a "Verified arrows" section with three arrows and file:line quotes.

Anything worth noting about your diagrams: The sequence diagram shows payment. To keep the architecture chart readable I left out `common` and the arrows back to the `order` data classes, so several packages depend on `order` in both directions.

---

## Part 3 · Case files

### CASE-01 · "You advertise free delivery over $35"

**Answer for Dana:** Nothing is broken: free delivery is judged on the grocery total *after* any discount. Maya's code took $6.00 off $40.00, leaving $34.00, which is under $35, so the $4.99 fee applied. Nobody was overcharged, so there is no number to send finance.

> **Line support can send:** "Free delivery starts at $35 of groceries after discounts. Your code saved you $6.00, which brought your groceries to $34.00, so the $4.99 delivery fee applied. You still paid $1.01 less than without the code, and we're sorry our banner didn't make that clear."

**Where in the code:** `pricing/PricingService.price` (line 36); `pricing/DeliveryFeeCalculator.feeFor`

**Evidence:**

```
curl http://localhost:8080/api/orders/QB-1001/price-breakdown
{"orderId":"QB-1001","subtotalCents":4000,"promoCodesEntered":["FRESH15"],"appliedPromoCode":"FRESH15","discountCents":600,"deliveryFeeCents":499,"totalCents":3899}
```

Test: `PricingServiceTest.freeDeliveryThresholdIsCheckedAfterTheDiscount`

**Verdict:** Intended

**Recommended next step:** Support sends the line above, with no refund. Product (Marco Bellini) rewords the banner and rules page to "Free delivery on $35 or more of groceries, after discounts". Product also decides about small discounts: from the code (not run), $36.00 of groceries with the avocado offer ($1.99 off) costs $39.00 instead of $36.00.

### CASE-02 · "Only one of my promo codes worked"

**Answer for Dana:** The engineer is right: the app uses only one code per order, whichever saves the most, and never adds two together. Daniel got FRESH15 ($9.02 off), which beat SAVE5 ($5.00). The rules page is wrong about combining, so please don't promise a refund until Marco confirms; if the business chooses to honour the page for this order, the difference is $5.00.

**Where in the code:** `pricing/PromotionEngine.best`; `order/dto/CheckoutRequest` (line 23 accepts up to two codes)

**Evidence:**

```
curl http://localhost:8080/api/orders/QB-1002/price-breakdown
{"orderId":"QB-1002","subtotalCents":6015,"promoCodesEntered":["SAVE5","FRESH15"],"appliedPromoCode":"FRESH15","discountCents":902,"deliveryFeeCents":0,"totalCents":5113}
```

Tests: `PromotionEngineTest.onlyTheSingleBestCodeIsApplied`, `CheckoutApiTest.priceBreakdownShowsWhatWasEnteredAndWhatWasApplied`

**Verdict:** Doc or process gap (`docs/BUSINESS-RULES.md` lines 24-25 say codes combine)

**Recommended next step:** Product (Marco Bellini) confirms the rule and corrects the rules page and help page. Support tells Daniel that only one code applies, with no refund promise. No code change unless product wants codes to combine.

### CASE-03 · "The app said 3 avocados in stock"

**Answer for Dana:** The stock count is right: there were 3 avocados on the shelf, but 2 were set aside for other customers who had checked out and not yet paid, so only 1 could be sold. The app sets items aside for 15 minutes; when those customers didn't pay, the 2 came back and Sam's order went through. The confusing part is that the screen appears to have shown the shelf count (3) instead of the number Sam could actually buy (1).

**Where in the code:** `inventory/InventoryService.availabilityOf` and `reserve`; `inventory/ReservationSweeper.sweep`; `application.yml` line 33 (15-minute hold)

**Evidence:** (fresh start of the app, on port 8081)

```
curl http://localhost:8081/api/products/AVO-HASS/availability
{"sku":"AVO-HASS","onHand":3,"reserved":2,"available":1}
curl -X POST http://localhost:8081/api/orders -H "Content-Type: application/json" -d '{"customerId":3,"slotId":24,"lines":[{"sku":"AVO-HASS","quantity":2}]}'
{"status":409,"error":"Conflict","details":["Not enough AVO-HASS available: requested 2, available 1"]}

# 17 minutes later
curl http://localhost:8081/api/products/AVO-HASS/availability
{"sku":"AVO-HASS","onHand":3,"reserved":0,"available":3}
same POST -> HTTP 201, order QB-1011, PENDING_PAYMENT
```

Test: `ReservationSweeperTest.theSweeperReleasesExpiredReservationsAndCancelsTheUnpaidOrder`

**Verdict:** Intended

**Recommended next step:** No recount needed. The team that builds the app screens shows `available` rather than `onHand`. Ops could also shorten the hold (a setting, no code change), which gives customers less time to pay; Product would then update the rules page.

### CASE-04 · "Under review since yesterday"

**Answer for Dana:** "Under review" is a fraud check on accounts less than a week old that pay more than $150, and your operations team is meant to approve these. It will not sort itself out: the order waits until someone approves or cancels it, nothing alerts anyone, and the system has no list of waiting orders. In the demo data one other customer is stuck the same way, Aisha Khan (order QB-1005, $159.93).

**Where in the code:** `risk/RiskService.requiresReview`; `order/OrderService.approveReview`; `order/OrderController` (line 60 approves; no request lists orders)

**Evidence:**

```
curl http://localhost:8080/api/orders/QB-1003
"status":"UNDER_REVIEW","totalCents":17536,"confirmedAt":null

# on a second copy of the app (port 8081)
curl -X POST http://localhost:8081/api/orders/QB-1003/review/approve
HTTP 200, "status":"CONFIRMED", still booked on the slot that had passed
```

Test: `RiskReviewTest.approvingTheReviewConfirmsTheOrder`

**Verdict:** Doc or process gap

**Recommended next step:**

- **Ops, today:** check QB-1003, then approve it and call Jordan to agree a new time (the app can't move a slot), or cancel it for a full $175.36 refund. Check QB-1005 urgently too, because its slot is still ahead.
- **Dev team:** count orders under review in the live database; add a list and an alert for them, a way to change the slot, and a limit on who can approve.
- **Product:** the rules page should say who checks and how quickly.

### CASE-05 · "I paid but got no loyalty points"

**Answer for Dana:** The points are not lost: points are given when an order is confirmed, and QB-1005 is still waiting in the same "Under review" fraud check as Jordan's order. Once operations approves it, 159 points appear automatically. Support should not add them by hand.

**Where in the code:** `order/OrderStateMachine.transition` (lines 67-69); `loyalty/LoyaltyService.onOrderConfirmed`; `risk/RiskService.requiresReview`

**Evidence:**

```
curl http://localhost:8080/api/customers/5/loyalty
"pointsBalance":21        (from QB-1004 only)
curl http://localhost:8080/api/orders/QB-1005
"status":"UNDER_REVIEW","totalCents":15993

# on a second copy of the app (port 8081)
curl -X POST http://localhost:8081/api/orders/QB-1005/review/approve
curl http://localhost:8081/api/customers/5/loyalty
"pointsBalance":180       (21 + 159 for QB-1005)
```

Test: `LoyaltyTest.ordersUnderReviewEarnPointsOnlyOnceApproved`

**Verdict:** Intended

**Recommended next step:** Ops checks and approves QB-1005 (see CASE-04). Support tells Aisha that the order is being checked and the 159 points arrive on approval. Product could show "points pending" on held orders.

### CASE-06 · "My refund was $4.99 short"

**Answer for Dana:** It is a bug, and it is not just Tom: when a paid order is cancelled before packing, the app sends back the grocery money but keeps the delivery fee. Every such cancellation is short by the fee that was charged ($4.99), while orders with free delivery are refunded in full. Tom is owed $4.99.

**Where in the code:** `refund/RefundCalculator.refundFor` (line 21), called from `order/OrderService.cancel`

**Evidence:**

```
curl http://localhost:8080/api/orders/QB-1006
"status":"CANCELLED","totalCents":3549,"refundCents":3050

# new orders on a second copy of the app (port 8081): check out, pay, cancel
QB-1010 (eggs, $4.99 delivery):    "totalCents":1049,"refundCents":550
QB-1011 (salmon, free delivery):   "totalCents":4800,"refundCents":4800
```

Test: no existing test covers this. `RefundCalculatorTest.aPaidOrderIsRefundedWhatTheCustomerPaid` passes only because its order has free delivery, so refunding groceries and refunding the total give the same number.

A temporary test for $30.50 of groceries plus $4.99 delivery, added to `RefundCalculatorTest` and removed afterwards, failed with `expected: 3549L but was: 3050L`:

```java
@Test
void aPaidOrderWithADeliveryFeeIsRefundedInFull() {
    Order order = new Order(1L, 1L, List.of(new OrderLine("X", "Groceries", 3050, 1)),
            new PriceBreakdown(3050, null, 0, 499), List.of(), TestClockConfig.START);
    order.markPaid("ch_1", TestClockConfig.START);
    assertThat(calculator.refundFor(order)).isEqualTo(3549);
}
```

**Verdict:** Bug

**Recommended next step:**

- **Finance, now:** pay Tom $4.99, then find past cancellations where the refund was less than the amount paid and pay the difference. The app can't send a second refund, so this is done by hand.
- **Dev team, next sprint:** have `refundFor` return what was charged (`pricing.getTotalCents()`). Leave `merchandiseTotalCents()` alone, because loyalty points use it too.
- **Proof of fix:** add a test where a paid order of $30.50 plus $4.99 delivery refunds $35.49. It fails today and must pass afterwards, with all other tests still passing.

**If this is a bug: what goes wrong, who it affects, and the exact line responsible (don't fix it):** A cancelled order is refunded its groceries only. This affects every customer who paid a delivery fee and cancelled before packing. The line is `refund/RefundCalculator.java:21`, `long refund = pricing.merchandiseTotalCents();`. It breaks `docs/BUSINESS-RULES.md` line 56: "full refund, delivery fee included".

---

## Other risks noticed

Not part of the six cases. I found these by reading the code and have **not** reproduced them.

- **No login or permission check.** Nothing in the code checks who is calling, including `review/approve`, `pack`, `dispatch`, `deliver` and `cancel` (`order/OrderController`; `pom.xml` has no security library).
- **Simultaneous checkouts could oversell or overbook.** The stock check (`inventory/InventoryService.reserve`) and the slot check (`delivery/SlotService.book`) read first and write afterwards, with no `@Version` or `@Lock` to stop two requests passing at once.
- **A customer could be charged for a cancelled order.** If a real processor took the money but every attempt timed out (`payment/PaymentService.charge`), the order would stay unpaid. Unless the customer retried in time, it would be cancelled with a $0 refund (`order/OrderService.expireUnpaid`). The fake gateway cannot show this.

---

## Part 4 · Reflect

1. **Tool and features used:** I used Claude Code in VS Code, with Plan mode, Auto mode, its approval questions, and terminal commands to build, test and run the app. Sometimes the mode changed to manual after I approved a plan. I did not use subagents, MCP or an instructions file.

2. **The prompt that helped most (copied exactly), and why:**

   ```text
   Prepare my answers for Part 1 of ASSIGNMENT.md.

   Rules:
   - Don't change application code.
   - Don't use README.md as a source. Use code, tests, config and docs/,
     and tell me where the docs disagree with the code.
   - Take one question at a time. For each, show me:
     1. the draft, exactly as it would be written, in plain English
     2. the code behind it (file and line, with the key lines)
     3. how you verified it (run it on your own copy where you can,
        and say what you only read)
     4. commands I can run to check it, with the expected output
   - Then wait. I may ask follow-up questions.
   - Write to ANSWERS.md only after I approve, and only what
     ASSIGNMENT.md asks for.
   - If something is a judgement call, say so and recommend one option.

   Done when every question in Part [1] is approved and written,
   and git status shows no code changes.
   ```

   **Why it worked:** It said which sources to trust, made the agent show how it verified each answer, and had me approve one question at a time before anything was written.

3. **One thing the agent got wrong, and how I caught it:** The agent relied on README.md to explain the app. I noticed this, stopped it, and sent my prompt again with the line "Ignore the readme.md it might be incorrect".

4. **Time spent per part, and what I'd do differently:** Next time I would put all my rules in the first prompt, so I need fewer prompts and use fewer tokens.

| Part | Time |
|---|---|
| Setup | 15 minutes |
| 1 · Orient | 2 hours |
| 2 · Map | 30 minutes |
| 3 · Case files | 1 hour |
| 4 · Reflect | 5 minutes |
