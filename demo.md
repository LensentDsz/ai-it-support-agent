# Synthetic demonstration

These are sanitized outputs from the local MCP prototype running against built-in mock data. Random local request identifiers have been removed. No real machine, account, network or model API was contacted during this demonstration.

## Case 1 — Network connectivity

```json
{
  "device": "mock-win",
  "operation": "network",
  "source": "mock",
  "state": "done",
  "metrics": {
    "adapters_up": 1,
    "ipv4_addresses": 1,
    "default_routes": 1,
    "dns_servers": 0,
    "proxy_configured": false
  }
}
```

**Suggested reasoning:** an IPv4 address and default route exist, but no configured DNS servers are reported. This suggests checking DNS configuration and connectivity. It does not prove that DNS is the cause or that a cache flush would help.

## Case 2 — Screen turns off unexpectedly

```json
{
  "device": "mock-win",
  "operation": "power",
  "source": "mock",
  "state": "done",
  "metrics": {
    "ac_display_timeout_seconds": 60,
    "dc_display_timeout_seconds": 60,
    "power_events_24h": 3,
    "standby_s0": true
  }
}
```

```json
{
  "device": "mock-win",
  "operation": "policy",
  "source": "mock",
  "state": "done",
  "metrics": {
    "machine_screensaver_timeout_seconds": 60,
    "machine_screensaver_policy": true,
    "mdm_enrollment_keys": 1
  }
}
```

**Suggested reasoning:** both display and machine screensaver timeouts are 60 seconds. Distinguish display-off from the screen saver or lock screen before recommending any changes. These aggregate indicators cannot reveal a particular user's effective settings or establish the actual cause.

## Separate repair authorization

A synthetic request for a DNS flush was submitted solely to check the approval boundary. It was not executed, and the synthetic request is not a recommendation to repair the network case above.

```json
{
  "device": "mock-win",
  "operation": "flush_dns",
  "source": "mock",
  "state": "pending",
  "metrics": null
}
```

The pending request demonstrates the separation of read-only diagnostics from repair execution. The examples above are gateway outputs with illustrative human reasoning, not transcripts of a live AI diagnosis.
