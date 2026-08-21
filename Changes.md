# SplitCart Acceptance Criteria Review

## Investigation summary

The SplitCart prototype supports adding grocery items, removing items, viewing a shared total, and recording a payment for each participant. During code review and local behavior analysis, I found several missing guardrails that could produce incorrect totals or ambiguous payment states.

| Area | Observed issue | Product risk |
|---|---|---|
| Cart additions | The client optimistically inserts a temporary item twice before the server refreshes the cart. | Users can see duplicate items and an incorrect temporary total. |
| Cart validation | Empty names, negative prices, and zero-value items are accepted by the server. | Invalid items can enter the shared bill. |
| Cart deletion | The API deletes any item by ID and does not verify who added it. | A roommate can remove another roommate’s item. |
| Payment locking | There is no payment-in-progress state, so users can add or delete items while others are paying. | The split can change after payment calculations begin. |
| Payment amount | The server records any submitted amount and does not require it to equal the current share. | A participant can underpay, overpay, or pay against a stale total. |
| Duplicate payment | The server does not reject a second payment from the same participant. | The collected amount can exceed the intended participant count. |
| Split display | The UI hardcodes `2` participants even though the prototype has three participants. | The displayed share can contradict the actual calculation. |
| Money arithmetic | Totals use JavaScript floating-point addition and compare raw values. | Values such as 9.99 may fail an equality-style business rule because of precision drift. |

These findings are not implementation changes in this challenge. They are the missing behavioral rules that should become the team’s build contract before the prototype is productionized.

## Product interpretation

The core workflow is a shared cart that becomes immutable when payment confirmation begins. A participant may add an item before payment starts, but each item must have a valid name, a positive monetary value, and a known owner. Once payment begins, the system must preserve the amount that participants are being asked to pay. If a payment fails, the system should keep the cart locked and show the failure so the participant can retry without silently changing the bill.

For uneven splits, all currency calculations should use integer cents. The total should be divided into cent amounts, and any remainder should be assigned deterministically to the final payer who confirms. This prevents floating-point ambiguity and ensures that collected payments equal the cart total exactly.

## Acceptance criteria

### Feature 1: Adding items to the shared cart

**User story:** As a roommate, I want to add a valid grocery item to the shared cart so that everyone can see and share its cost.

| ID | Given | When | Then |
|---|---|---|---|
| AC-ADD-01 | The user is a recognized group participant and payment confirmation has not begun. | The user submits an item with a non-empty name and a price greater than $0.00. | The system creates exactly one item, records the submitting participant as its owner, and refreshes the shared cart total. |
| AC-ADD-02 | The user is not a recognized participant. | The user attempts to add an item. | The system rejects the request and shows an authorization error; no item is added. |
| AC-ADD-03 | The cart is open. | The user submits an empty name, whitespace-only name, negative price, zero price, or non-numeric price. | The system rejects the request with a validation message and leaves the cart unchanged. |
| AC-ADD-04 | Any participant has initiated payment confirmation. | Another user attempts to add an item. | The system blocks the request and shows: **“Cart is locked — payment in progress.”** |
| AC-ADD-05 | The cart is open. | The user submits a valid item once. | The client displays the server-created item once; temporary optimistic UI state must not create a duplicate. |

### Feature 2: Removing items from the shared cart

**User story:** As a roommate, I want to remove an item I added before payment so that I can correct a mistake.

| ID | Given | When | Then |
|---|---|---|---|
| AC-DEL-01 | The user owns an item and payment has not begun. | The user selects remove. | The item is deleted and the total updates for all viewers. |
| AC-DEL-02 | The item belongs to another participant. | The current user selects remove. | The system blocks the deletion and shows: **“You can only remove items you added.”** |
| AC-DEL-03 | Payment confirmation has begun. | Any user attempts to remove an item. | The system blocks the deletion and shows: **“Cart is locked — payment in progress.”** |
| AC-DEL-04 | The requested item ID does not exist. | The client sends a delete request. | The server returns a not-found response and the client preserves the current cart without reporting a successful deletion. |

### Feature 3: Starting and completing payment confirmation

**User story:** As a roommate, I want the payment split to remain stable while people pay so that every participant pays a fair and predictable amount.

| ID | Given | When | Then |
|---|---|---|---|
| AC-PAY-01 | The cart contains at least one valid item and no payment has begun. | A participant initiates payment confirmation. | The cart enters a locked payment state; subsequent additions and deletions are rejected. |
| AC-PAY-02 | The cart is locked and the participant has not paid. | The participant confirms the displayed amount. | The system records one payment for that participant against the locked total and marks the participant as paid. |
| AC-PAY-03 | The participant has already paid. | The same participant submits another payment. | The system rejects the duplicate payment and keeps one payment record for that participant. |
| AC-PAY-04 | The cart is locked. | A participant submits an amount that does not match the server-calculated share for that participant. | The system rejects the payment, returns the current expected amount, and does not add a payment record. |
| AC-PAY-05 | The cart total is not evenly divisible by the number of participants in cents. | The system calculates the shares. | The system assigns the remainder deterministically to the final confirming participant, and the sum of all shares equals the cart total exactly. |
| AC-PAY-06 | All recognized participants have submitted valid payments. | The server evaluates the payment state. | The system marks the settlement complete only when collected cents equal the locked cart total and every participant has one payment. |
| AC-PAY-07 | One participant’s payment fails. | The server rejects the payment attempt. | The cart remains locked, no partial payment is silently recorded, and the participant sees a retryable error. |

## Scope and implementation handoff

The assignment asks for a rulebook rather than a production implementation. These criteria deliberately separate **allow**, **block**, and **edge-case** behavior so that a developer and QA engineer can convert each row into a pass/fail test. The highest-priority build work is payment locking, owner-based deletion, server-side validation, duplicate-payment protection, and integer-cent calculations because each protects the correctness of the shared bill.

The prototype does not currently include authentication, persistent storage, or a hosted deployment. Those are outside the acceptance-criteria writing scope for this challenge and should be treated as separate constraints if the team later turns the prototype into a production service.
