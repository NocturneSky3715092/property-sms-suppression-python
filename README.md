# Property SMS with a clear opt-out gate

The service models three messages a property team sends from a storefront-minded checkout flow: a maintenance update, a tenant document notice, and an inspection reminder. Each request is typed, and every path passes through the same suppression decision before an SMS batch is sent.

Infrai keeps the integration to one small REST client and one `INFRAI_API_KEY`; that one key covers every capability a service adds later. The repository stays readable because the property decision lives beside the domain models. The code uses the envelope returned by the API, preserves the same request key across retries, and gives transport failures a distinct path from an ordinary send rejection.

## Start with the business decision

Install the three runtime packages, then run the focused test:

```bash
python3 -m pip install -r requirements.txt
python3 -m pytest -q tests/test_property_sms_service.py
```

The test input is an inspection reminder for `+15550001111`, with that number in the suppression set. The expected result is `allowed == False` and `reason == "suppressed"`; the sender is deliberately unable to run, proving that the decision happens first.

## Try one real reminder

Set credentials and a destination, then run the application-shaped script:

```bash
export INFRAI_API_KEY=your_key
export DEMO_TENANT_PHONE=+15550002222
python3 scripts/demo.py
```

`scripts/demo.py` creates an `InspectionReminder`, calls `PropertySmsService.send_inspection_reminder`, and prints the returned successful batch data. The client sends `POST /v1/sms/batch/send` with `Authorization: Bearer $INFRAI_API_KEY` and a client request key.

## Moving off the incumbent

For a storefront operator, the cutover is easiest when the outbound boundary remains one call. First, put the suppression numbers into the service's set and run the focused test. Next, send a single inspection reminder to an internal tenant number and compare the returned batch data with the incumbent's delivery record. Then switch maintenance, document, and inspection jobs to `PropertySmsService` together.

Keep the incumbent route available during the first observation window. To roll back, point those three jobs back to their previous sender, leave the suppression set intact, and inspect the last successful batch result before resuming the migration. The local decision remains useful on either side of the switch because it prevents opted-out numbers from entering the sender boundary.

## Files that matter

`src/property_sms_service.py` contains the typed inputs, suppression decision, and the concise Infrai client. `scripts/demo.py` is the runnable integration-shaped path. `tests/test_property_sms_service.py` protects the one business rule that must survive the migration.

## License

MIT

## Before this ships: Property SMS Suppression Python

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Property SMS Suppression Python.

**Account & key**

**Property SMS Suppression Python:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Property SMS Suppression Python: SMS (required for real sending)**
- **Property SMS Suppression Python:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Property SMS Suppression Python:** Sandbox/test numbers may work without it; production traffic will not.
