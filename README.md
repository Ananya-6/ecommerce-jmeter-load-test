# Ecommerce Load Test — JMeter

A realistic performance test simulating registered and guest user shopping journeys, built to demonstrate load-test design (not just script recording) — thread modeling, funnel distribution via Throughput Controllers, request correlation, and token-based auth handling.

## Test Configuration

| Setting | Value |
|---|---|
| Threads per journey | 10 |
| Ramp-up | 2 seconds |
| Duration | 30 minutes (1800s), scheduler-driven |
| Thread Groups | 2 — run concurrently: `Registered User Journey`, `Guest User Journey` |

Each journey is its own Thread Group (10 threads / 2s ramp-up / 30 min each) rather than splitting one pool of 10 between the two, so registered and guest traffic can be scaled independently later (e.g. testing a guest-checkout promotion where guest traffic spikes relative to registered).

## User Journeys & Funnel Split

**Registered User** — login → search → PDP → add to cart → [60% complete order / 40% abandon]
- 60% — fill payment info → place order
- 40% split evenly: 20% abandon right after add-to-cart, 20% fill payment info then abandon

**Guest User** — search → [20% exit after search] → PDP → add to cart → [0% place order] → funnel split
- 20% — browse only, exit after search results (no PDP view)
- Of the remaining 80% who view the PDP and add to cart: 37.5% abandon immediately after adding to cart (≈30% of all guests), 62.5% proceed to fill payment info then abandon (≈50% of all guests)
- 0% place an order — guest checkout completion isn't modeled as a success path in this version

> **Note on the guest split:** the original ask specified 0% order completion and 40% distributed across the funnel, which only accounts for 40% of guest traffic. I distributed the remaining 60% across earlier funnel stages (browse-only exit, PDP view) so every guest thread has a defined path. If your actual funnel data differs, the percentages live entirely in each `ThroughputController`'s `percentThroughput` property — easy to retune without touching the request logic.

Funnel splits are implemented with **Throughput Controllers** (not Random Controllers) because they distribute a *percentage of total executions* deterministically across a run, which produces stable, repeatable ratios — important when you want to report "60% of registered users complete checkout" as a real, reproducible test result rather than an approximate random split.

## Pre-Processors — what and why

| Where used | Type | Purpose |
|---|---|---|
| Search Product request (both journeys) | JSR223 PreProcessor (Groovy) | Picks a random search term from a fixed list each iteration, so every thread isn't hammering the exact same query — closer to real traffic and avoids artificially cache-friendly results |
| Guest Thread Group (top-level) | JSR223 PreProcessor (Groovy) | Generates a UUID per guest thread and stores it as `guestSessionId`, simulating how a guest cart is normally tracked server-side without a login — used as a header on every subsequent guest request |

I used JSR223 (Groovy) over the older BeanShell PreProcessor — JSR223 compiles and caches the script, so it's noticeably faster under load, which matters once you're running this at higher thread counts than 10.

## Post-Processors — what and why

| Where used | Type | Extracts | Why |
|---|---|---|---|
| Login response | JSON Extractor | `authToken` from `$.token` | Correlates the session — every request after login needs this token |
| Search response | JSON Extractor | `productId` from `$.results[0].id` | The PDP and Add-to-Cart requests both depend on which product was returned, not a hardcoded ID |
| PDP response | Regular Expression Extractor | `csrfToken` | The API returns this embedded in the page payload rather than as clean JSON in this scenario, so regex handles it where JSONPath wouldn't apply |
| Add-to-Cart response | JSON Extractor | `cartId` from `$.cartId` | Needed by both Payment Info and Place Order requests downstream |
| Place Order response | JSON Extractor | `orderId` from `$.orderId` | Confirms order creation; paired with a Response Assertion checking the response body contains `orderId` |

**JSON Extractor vs. Regex Extractor:** I used JSON Extractor wherever the API returns clean JSON, since it's more resilient to formatting changes (key order, whitespace) than regex. Regex Extractor is reserved for the one case where the token is embedded in non-JSON-clean content — this mirrors a real decision point interviewers often ask about: *why did you choose one extractor over the other for this field.*

## Correlation & Auth Handling

This is the core of what separates a load test script from a load test *design*, and worth being able to walk through in an interview:

1. **Login once per thread, not once per request.** The Thread Group's `same_user_on_next_iteration` is enabled, so a virtual user logs in once and reuses that session for the rest of its loop — matching real user behavior instead of re-authenticating on every call, which would both be unrealistic and would overload the auth endpoint disproportionately.

2. **Token correlation via JMeter Variables.** The JSON Extractor on the Login response stores the token as a JMeter variable (`${authToken}`), scoped to that thread. Because JMeter variables are thread-local by default, each of the 10 concurrent virtual users carries its own token — there's no risk of one thread's session leaking into another's requests, which is a common mistake when people hardcode tokens instead of correlating them.

3. **Injecting the token.** An HTTP Header Manager placed after Login adds `Authorization: Bearer ${authToken}` to all subsequent registered-user requests in that Thread Group. Using a Header Manager (a config element) rather than manually adding the header to every sampler means the auth logic lives in exactly one place — change the header format once, and every downstream request picks it up.

4. **CSRF token handling.** Extracted from the PDP response and passed into both the Payment Info and Place Order request bodies — this simulates protecting the checkout flow from cross-site request forgery, which most real ecommerce checkout APIs enforce, and it's a detail that's easy to miss if you're just recording a script rather than understanding the flow.

5. **Guest identity without login.** Guests never hit `/api/auth/login`, so there's no bearer token. Instead, a JSR223 PreProcessor generates a UUID once per guest thread and sends it as `X-Guest-Session` on every request — mirroring how ecommerce platforms typically track anonymous carts server-side via a session identifier rather than a user account.

## Assertions

- **Response Assertion on Login** — checks HTTP 200, catches auth failures early rather than letting a bad token cascade into confusing failures three requests later
- **Response Assertion on Place Order** — checks the response body contains `orderId`, confirming the order was actually created and not just that the endpoint returned 200 with an error payload

## Running the Test

```bash
jmeter -n -t ecommerce_load_test.jmx -l results/results.jtl -e -o results/html-report
```
- `-n` — non-GUI mode (required for real load, GUI mode is for script debugging only)
- `-l` — results file
- `-e -o` — auto-generate an HTML dashboard report after the run

Before running: update `BASE_URL` and `PROTOCOL` in the Test Plan's User Defined Variables to point at your target environment, and confirm `test-data/registered_users.csv` has valid credentials for that environment.

## Project Structure
```
ecommerce-jmeter-load-test/
├── ecommerce_load_test.jmx
├── test-data/
│   └── registered_users.csv
├── results/              (generated on run, gitignored)
└── README.md
```

## What I'd add next
- A Random Controller alternative benchmarked against the Throughput Controller approach, to compare distribution consistency across long runs
- Distributed testing config (multiple JMeter injector machines) for higher thread counts than a single machine can generate accurately
- InfluxDB + Grafana backend listener for real-time monitoring instead of the batch HTML report
