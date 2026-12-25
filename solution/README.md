# Reference solution

Both patches apply to a clean copy of `workspace/`:

```bash
cp -r workspace /tmp/booking-ref
cd /tmp/booking-ref
git apply /path/to/solution/reference.patch
```

`alt.patch` is a second, deliberately different correct implementation. It is not a variant of the
reference solution that merely renames code; it changes the approach in three key places.

## What the fixes do

1. **Local calendar date**
   - `lib/time.mjs` now formats an instant in the requested IANA time zone and returns the local
     `YYYY-MM-DD`. `functions/slots.mjs` validates the time zone and the calendar date before
     filtering.
   - Reference: `Intl.DateTimeFormat('en-US', ...).formatToParts(...)`.
   - Alternative: `Intl.DateTimeFormat('sv-SE', ...).format(...)` plus a round-trip date check.
2. **Cursor pagination**
   - `functions/slots.mjs` decodes the opaque cursor, rejects malformed or cross-query cursors, filters
     strictly after the last item, and returns at most `limit` items plus `nextCursor`.
   - Reference: base64url JSON with service/date/timezone/startUtc/id.
   - Alternative: base64url of a pipe-delimited string with the same fields.
   - `public/api-client.mjs` forwards `cursor` and leaves `date` unchanged (no UTC conversion).
   - `public/app.mjs` forwards the cursor, appends only new slot ids, and updates the load-more state.
3. **Idempotent booking and concurrency**
   - `functions/appointments.mjs` requires a non-empty `Idempotency-Key`, binds it to the
     authenticated user, and stores the first successful appointment per `(user, key)`.
   - Booking attempts are serialized around the simulated datastore's check-then-write gap, so a slot
     is never sold twice even when requests arrive concurrently. Replays return the original
     appointment (HTTP 200 or 201), a key reused for another slot returns 409, and a different key
     racing for the same slot gets 409 for all but one request.
   - Reference: promise-chain mutex + `Map` keyed by `userId:key`.
   - Alternative: FIFO waiter-queue mutex + array-backed idempotency records.
   - `public/app.mjs` creates one key per booking attempt and reuses it if the user clicks retry; it
     clears the key after success.
4. **Fixtures remain untouched**: `lib/store.mjs` and `data/seed.mjs` are identical in both solutions;
   their hashes are checked by the verifier.

## Expected results

- Initial workspace: visible tests 2/5 pass; verifier 5/14 pass; reproduction script reports three
  defects.
- Reference and alternative: visible tests 5/5 pass; verifier 14/14 pass; reproduction script prints
  `all reproduction checks passed`; browser E2E passes.

The patches do not add runtime dependencies. The reference and alternative implementations are
independently checked by the verifier's black-box API/handler/client tests and browser flow.
