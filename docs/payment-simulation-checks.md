# Verify bill isolation and payment retries

For the code path behind this check, see the [walkthrough](payment-simulation.md).

1. Install dependencies and run `npm test` from the repo root.
2. Read the session and ownership tests before exercising the demo with throwaway accounts.
3. Trace the first simulation request and a replay of its idempotency key. Compare the response statuses and the recorded payment attempt.

## Expected result

An unauthenticated bill request fails. A bill created under one account is isolated from another account. Repeating the same simulation should reuse the payment attempt instead of recording a second one.

## References

- [API scenarios](../tests/api.test.ts)
- [Financial unit tests](../tests/finance.test.ts)
