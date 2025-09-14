# Micro‑runbooks (What to check next)

### Zeebe gateway backpressure (“writer is full”)
- Gateways (last 10m):  
  `kubectl -n paymenthub logs deploy/phee-zeebe-gateway --since=10m | egrep -i "writer is full|Failed to write client request"`
- Broker partition health & leaders: check `phee-zeebe-0` logs; look for raft elections or append timeouts.
- Consider throttling client load, scaling gateway/brokers, and verifying disk IO for the journal.

### ClientStatusException / Gateway internal error
- Connectivity gateway ↔ broker (`phee-zeebe:26502`), partition leader transitions, and timeouts.
- Pod resource pressure:  
  `kubectl -n paymenthub top pods | egrep "zeebe|gateway"`

### Ops‑App p95 latency (SLO breach)
- Filter: `TenantAwareHeaderFilter.doFilter` and find slow endpoints.
- DB latency for `operationsmysql`; check threads and GC in Ops‑App.
- Warm caches (identity/account‑mapper), verify downstream connector health.

### Channel suspicious inbound payloads
- Track by `clientRefId` across Channel → Connectors → Zeebe.
- Enforce strict validation for enums (partyIdType), amount ranges, currency codes; sanitize `note` and free text.
- Consider WAF rules on ingress for XSS/SQLi signatures.

### Channel error‑rate surge
- Split 4xx vs 5xx; check downstream Mojaloop/AMS responses.
- Compare with Zeebe gateway/broker health to rule out upstream saturation.
