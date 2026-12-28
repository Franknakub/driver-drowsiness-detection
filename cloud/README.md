# Cloud: Supabase + Cloud Dashboard

Trip history goes from the Device to Supabase, and the Driver views it in the Cloud Dashboard ([ADR 0002](../docs/adr/0002-device-first-history-synced-to-supabase.md), [ADR 0003](../docs/adr/0003-device-ingest-via-postgres-rpc.md))

```
Device (FFat) --sync.cpp--> POST /rest/v1/rpc/ingest (publishable key + DEVICE_SECRET)
                              -> trips / samples / events  (RLS: a Driver sees only their own Device)
Cloud Dashboard (docs/dashboard/) --email login--> trip_summary (view) + trip_series() + events
```

- Project: `https://iatzjmxjbxcakotczoko.supabase.co` · the publishable key is in `config.h` and in the dashboard page (it is public by design)
- **Never put in the repo:** service_role / secret key, database password, `DEVICE_SECRET`

## Setup (once)

1. Supabase → SQL Editor → paste all of [sql/001_trip_history.sql](sql/001_trip_history.sql) → Run (safe to run again, does not delete data)
2. Authentication → URL Configuration: Site URL = `https://franknakub.github.io/driver-drowsiness-detection/dashboard/` · add `http://127.0.0.1:8765/dashboard/` to Redirect URLs (for local testing)
3. Set `DEVICE_SECRET` in `secrets.h` (letters/digits, ≥ 16 characters), then flash
4. Open the Cloud Dashboard → sign up / log in → "Add Device" (the button is labeled in Thai) and enter the `device_id` (from `/api/status`) + the same `DEVICE_SECRET`

## Tests

```bash
cd firmware/tests && g++ -std=c++17 -Wall -I../DrowsyFW/src/trip trip_record_test.cpp ../DrowsyFW/src/trip/trip_record.cpp -o trip_record_test && ./trip_record_test   # creates trip_fixture.json
cd cloud/test && npm install && node sql_test.mjs     # runs the SQL on an emulated Postgres (PGlite): RLS, re-sending, Trip Summary matches the Device
```

Open the dashboard locally: `cd docs && python -m http.server 8765 --bind 127.0.0.1` → <http://127.0.0.1:8765/dashboard/>

Check from outside that the SQL is live (should return 403 `unknown device or wrong secret`):

```bash
curl -s -X POST https://iatzjmxjbxcakotczoko.supabase.co/rest/v1/rpc/ingest -H "apikey: <publishable key>" -H "Content-Type: application/json" -d '{"payload":{"device":"00:00:00:00:00:00","secret":"x","trip":{"boot":1,"nonce":1}}}'
```

## Notes

- Free projects are paused after 7 days without use — check before demo day
- The Trip Summary in the cloud is computed only from Samples that have been Synced. It matches the Device once Sync is complete
- The charts use `trip_series(trip_id, bucket_s)` to group Samples into buckets, because the API returns at most 1000 rows at a time
