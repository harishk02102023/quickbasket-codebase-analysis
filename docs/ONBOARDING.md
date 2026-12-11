# QuickBasket Orders: onboarding

The back end for a grocery delivery shop. It has no screens: other software calls it. It takes an order, holds the
stock, takes payment (simulated in this code), and follows the order to delivery or cancellation.
Code paths below are under `src/main/java/com/quickbasket/orders/`.

## Run it

Java 21, PowerShell, from the main project folder:

```powershell
.\mvnw.cmd -DskipTests package   # build
.\mvnw.cmd test                  # 45 tests
.\mvnw.cmd spring-boot:run       # http://localhost:8080
```

## Architecture

```mermaid
flowchart TD
    CLIENT([Client]) --> ORDER & CATALOG & CUSTOMER & DELIVERY
    SWEEP[[ReservationSweeper<br/>timer, every 60 s]] --> ORDER
    ORDER[order] --> CATALOG & CUSTOMER & DELIVERY & INVENTORY
    ORDER --> PRICING & PAYMENT & RISK & REFUND & LOYALTY
    CATALOG[catalog] --> INVENTORY[inventory]
    CUSTOMER[customer] --> LOYALTY[loyalty]
    RISK[risk] --> CUSTOMER
    REFUND[refund] --> PRICING[pricing]
    ORDER -. OrderConfirmedEvent .-> LISTENER{{LoyaltyService.onOrderConfirmed<br/>event listener}}
    ORDER & CATALOG & CUSTOMER & DELIVERY[delivery] --> DB[(H2 database)]
    INVENTORY & PRICING & LOYALTY & LISTENER --> DB
    PAYMENT[payment<br/>simulated gateway]
```

Left out to keep it readable: `common` (settings, clock, errors, demo data), and the arrows where `pricing`, `payment`,
`risk`, `refund`, `inventory` and `loyalty` use the `order` data classes. `ReservationSweeper` lives in `inventory`.

## Paying for an order

```mermaid
sequenceDiagram
    participant Client
    participant OrderController
    participant OrderService
    participant OrderRepository
    participant PaymentService
    participant FakePaymentGateway
    participant Order
    participant InventoryService
    participant CustomerService
    participant RiskService
    participant OrderStateMachine
    participant LoyaltyService
    participant DB

    Client->>OrderController: POST /api/orders/{id}/pay
    OrderController->>OrderService: pay(id, cardToken)
    Note over OrderService: one transaction starts
    OrderService->>OrderRepository: findById(id)
    OrderRepository->>DB: read order
    break order is not PENDING_PAYMENT
        OrderService-->>Client: 409 via ApiExceptionHandler, nothing charged
    end
    OrderService->>PaymentService: charge(order, cardToken)
    PaymentService->>FakePaymentGateway: charge(request), up to 3 tries
    Note over OrderService,PaymentService: declined = 402, no answer = 503, nothing saved
    OrderService->>Order: markPaid(chargeId, now)
    OrderService->>InventoryService: commitReservations(orderId)
    InventoryService->>DB: read holds and stock
    Note over InventoryService: lower stock, delete holds
    OrderService->>CustomerService: load(customerId)
    CustomerService->>DB: read customer
    OrderService->>RiskService: requiresReview(customer, order)
    OrderService->>OrderStateMachine: transition(order, CONFIRMED or UNDER_REVIEW)
    Note over OrderService,DB: transaction commits, changes are saved
    opt status is CONFIRMED
        OrderStateMachine-)LoyaltyService: OrderConfirmedEvent, handled after commit
        LoyaltyService->>DB: save loyalty points
    end
    OrderService-->>OrderController: OrderResponse
    OrderController-->>Client: 200 and the order
```

## Order statuses

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: POST /api/orders
    PENDING_PAYMENT --> CONFIRMED: POST /pay
    PENDING_PAYMENT --> UNDER_REVIEW: POST /pay, new account over $150
    PENDING_PAYMENT --> CANCELLED: POST /cancel or ReservationSweeper
    UNDER_REVIEW --> CONFIRMED: POST /review/approve
    UNDER_REVIEW --> CANCELLED: POST /cancel
    CONFIRMED --> PACKED: POST /pack
    CONFIRMED --> CANCELLED: POST /cancel
    PACKED --> OUT_FOR_DELIVERY: POST /dispatch
    OUT_FOR_DELIVERY --> DELIVERED: POST /deliver
    DELIVERED --> [*]
    CANCELLED --> [*]
```

Short labels such as `/pay` mean `POST /api/orders/{id}/pay`.

## Verified arrows

| Arrow | File and line | Quoted line |
|---|---|---|
| Sequence: `OrderService` → `PaymentService` | `order/OrderService.java:83` | `String chargeId = payments.charge(order, cardToken);` |
| States: `UNDER_REVIEW` → `CONFIRMED` | `order/OrderService.java:100` | `stateMachine.transition(order, CONFIRMED);` |
| Architecture: `ReservationSweeper` → `order` | `inventory/ReservationSweeper.java:48` | `orderIds.forEach(orderService::expireUnpaid);` |

## Gotchas

- Payment is simulated: `FakePaymentGateway` is the only gateway in this code.
- Data is in memory: a restart rebuilds the demo data, and unpaid orders are cancelled after 15 minutes.
- No request has a login or permission check, including review approval.
- Change an order's status only through `OrderStateMachine`.
- Money is whole cents, and the time comes from the injected `Clock`.
- `docs/BUSINESS-RULES.md` is not always right: for example, promo codes do not combine (`pricing/PromotionEngine.best`).

## Known problems

- **Bug:** cancelling a paid order keeps the delivery fee (`refund/RefundCalculator.java:21`).
- Orders under review wait until someone approves or cancels them: there is no list of them and no alert.
- A promo code can raise the total, because the discount can take a basket below free delivery.

Evidence and next steps are in [ANSWERS.md](../ANSWERS.md#part-3--case-files).
