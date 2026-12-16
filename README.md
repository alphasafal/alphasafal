# Safal Gupta

**Backend systems and developer tools** · C++20, Python, TypeScript, PostgreSQL

I work on what happens when a request arrives twice, a process dies before it replies, or two people try to book the same seat.

B.Tech Computer Science, VIT Vellore · Class of 2027 · Open to backend and developer infrastructure roles in India

[Portfolio](https://safalgupta.tech/) · [LinkedIn](https://www.linkedin.com/in/safal-gupta/) · [Merged contributions](https://github.com/pulls?q=is%3Apr+author%3Aalphasafal+is%3Amerged+-user%3Aalphasafal)

## Fixes in other projects

| Project | What changed | Evidence |
| --- | --- | --- |
| AWS Lambda Powertools | Fixed how the Kafka reader decodes Protobuf message indexes. The old reader could silently drop fields. | [Patch and regression tests](https://github.com/aws-powertools/powertools-lambda-python/pull/8670) · [Maintainer verification](https://github.com/aws-powertools/powertools-lambda-python/pull/8670#pullrequestreview-5724035451) |
| Swift Foundation | Corrected calendar quarters on March 31, June 30 and September 30. Added boundary tests for leap and non-leap years. | [Change and review](https://github.com/swiftlang/swift-foundation/pull/2364) |
| Stripe Python | Made lists of booleans and dates use the same encoding as individual values. | [Patch and tests](https://github.com/stripe/stripe-python/pull/1978) |
| Google ADK | Preserved multiline skill descriptions when parsing Markdown headers. | [Imported into main via Copybara](https://github.com/google/adk-python/pull/7726#issuecomment-6429853595) |

## Projects

### [exchange-core](https://github.com/alphasafal/exchange-core) · C++20

A single-node matching engine and exchange simulator with a write-ahead journal and deterministic replay. If a process stops after writing an order but before replying, how can the client safely retry? The design uses increasing order IDs per account and instrument. Clients must coordinate those IDs because live orders on the same instrument share an ID space.

[Design alternatives](https://github.com/alphasafal/exchange-core/blob/main/docs/adr/0004-increasing-order-ids.md) · [Crash and retry tests](https://github.com/alphasafal/exchange-core/blob/main/tests/test_resend.cpp) · [Run the engine in your browser](https://alphasafal.github.io/exchange-core/)

**Order priority after a rejected change.** Repricing a post-only order across the spread could remove it from the book while the risk engine still counted it. The [fix and regression tests](https://github.com/alphasafal/exchange-core/commit/12cb4e7a1e93f307a6009647daf8ade4b3c1ac00) check that a refused amendment preserves the original order, its place in the queue and the account’s exposure. [Compiler and sanitizer checks](https://github.com/alphasafal/exchange-core/actions/runs/49739371526).

**Benchmark correction.** Of 250,000 cancellations in the original synthetic workload, 164,116 targeted orders that had already filled. I separated those rejections from the cost of removing a live order and [published both workloads and their limits](https://github.com/alphasafal/exchange-core/blob/main/docs/comparison.md#a-correction-to-the-original-benchmark).

### [CONTRI](https://github.com/alphasafal/contri) · TypeScript

A browser extension that helps contributors decide whether a GitHub issue is available. A refusal like “Please don’t assign this to me” used to mark an issue as taken. [The regression suite](https://github.com/alphasafal/contri/actions/runs/49740167656) now covers refusals, example text and overlapping offers.

**Code review.** In [a contributor’s pull request](https://github.com/alphasafal/contri/pull/18#issuecomment-6271570769), I caught a keyboard interaction that broke after dragging the launcher and requested a regression test.

[Install the extension](https://chromewebstore.google.com/detail/njglkdpnkbieohopledjohcpkafogbid) · [How the metrics work](https://github.com/alphasafal/contri/blob/main/docs/METRICS.md) · [Test cases](https://github.com/alphasafal/contri/blob/main/tests/unit/claims.test.ts)

### [Ticket Booking System](https://github.com/alphasafal/ticket-booking-system) · PostgreSQL, TypeScript

A booking prototype with expiring holds and a FIFO waitlist. In one test, 20 customers compete for a seat and exactly one gets it. Payment is simulated.

**When the same client retries.** Two requests could both miss the initial lookup. After waiting for a row lock, the second could report a missing hold even though the booking succeeded. The service now rechecks the key and booking owner after rollback. Eight copies of one checkout return the same booking ID.

[Concurrency tests](https://github.com/alphasafal/ticket-booking-system/tree/main/tests/concurrency) · [Transaction design](https://github.com/alphasafal/ticket-booking-system/blob/main/docs/SYSTEM_DESIGN.md) · [Before the fix, 2 failures](https://github.com/alphasafal/ticket-booking-system/actions/runs/49740658440) · [After the fix, 43 passed](https://github.com/alphasafal/ticket-booking-system/actions/runs/49741203156)
