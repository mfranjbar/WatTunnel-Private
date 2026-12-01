# Iran ↔ Kharej dedicated tunnel — deployment specification

Status: design and source-porting specification. No VPS has been changed and no live pair test is claimed.

## Source baseline

- Upstream reference: `JohnWatsoon/WatTunnel` tag `v4.1.1`, commit `830d60c6af3b5952e3be42b80d3be9e15fce4f6f` (2026-11-29).
- Current fork baseline before this upgrade: `mfranjbar/WatTunnel-Private` branch `import/upstream-3.3.7`, version `3.3.8`.
- The fork's custom `-direct-win-ms` knob must be retained when porting to 4.1.1. Upstream 4.1.1 still reads `WAT_DIRECT_WIN_MS` in `wat/cc.go`, but no longer exposes the fork's CLI flag or setter.
- Preserve the fork module path, repository defaults, fork-specific RSA release public key, and signing workflow. Never copy upstream signing keys or commit the fork's private signing key.

## Intended data path

Passwall2 clients continue to connect to the existing Iran-side service. The dedicated transport is only between the two VPSs:

```
Passwall2 clients
  -> existing Iran-side Xray/X-UI entry point
  -> explicitly selected local proxy/service port
  -> WatTunnel Iran endpoint
  -> encrypted WatTunnel carrier
  -> WatTunnel Kharej endpoint
  -> 127.0.0.1:<dedicated destination port> on Kharej
  -> selected egress service
```

WatTunnel is a TCP/UDP port-forwarding transport, not a transparent full-IP VPN or a replacement for Xray/WireGuard. If the desired Xray egress is to leave through Kharej, the Xray outbound chain must explicitly target a local forwarded port on Iran whose matching destination service listens on loopback on Kharej. Do not claim that forwarding a port automatically routes every Xray outbound flow.

Existing X-UI, Xray, WireGuard, BackPack, listeners, and firewall rules must remain untouched. No Flint 2 or AX3600 changes are part of this phase.

## Carrier decision policy

Do not hard-code a winner before testing the actual Iran↔Kharej route.

1. Run the normal carrier test on the real pair and record direct and reverse reachability separately.
2. Compare `udp`, `tcp`, `tls`, `ws`, `wss`, `h2c`, and `grpc` only where their route prerequisites are met.
3. Use `icmp` only if ordinary transports are filtered and ICMP echo actually passes with useful MTU and rate.
4. Test `ptcp` and `spray` only where packet-per-5-tuple filtering is observed. They are raw-socket/Linux features and require root; they are not generic speed upgrades.
5. Test `gre`/`ipip` only if the provider/network permits those IP protocols end-to-end.
6. Use reverse mode only when Kharej-initiated connections are the reachable direction or direct mode fails. Reverse changes who dials; it is not inherently faster.
7. Test a bond only after single-carrier baselines. Compare `balanced` and `active-backup`; use replication only for a demonstrated reliability need because it duplicates traffic.
8. Treat shaped carriers as WatTunnel-specific packet shapes, not interoperable instances of the real protocol they resemble. Do not enable shaping/noise by default.

## 4.1.1 features relevant to this deployment

- Auto carrier testing and later re-testing are more mature; v4.1.1 fixes re-testing a fixed-carrier tunnel through the pairing channel.
- Scepter provides an optional authenticated management plane from Iran to Kharej, including carrier tests, carrier changes with rollback, and remote operations. Keep pairing disabled in the initial data-plane acceptance test; enable it only as a separate, reviewed management-plane step.
- The web panel is optional and is not required for this dedicated tunnel.
- Offline signed bundles are available in 4.1.1 and are useful if the Iran VPS cannot fetch GitHub. The fork must rebuild and sign its own bundle with its own signing key.

## Per-route tuning

- Keep the 4.1.1 auto-tuned host defaults initially; record CPU, RAM, NIC driver/queue count, raw RTT, loss, retransmits, and raw TCP/UDP throughput first.
- The existing fork's direct reliable-carrier window override is an experiment, not a fixed production value. Preserve `-direct-win-ms 100..5000` with default 0 (built-in 1 s behavior), and compare 300/500/1000 ms using matched tests. Choose a value only from repeated A/B results in both traffic directions and under concurrent interactive load.
- Do not turn on BBR/`fq`, sysctl boosts, GSO, UDP batching, FEC, `fast-rtx`, `repair`, `rate-tune`, `burst-cap`, `noise`, or padding merely because they exist. First establish a baseline and then enable one variable at a time with a rollback path.
- Never expose metrics/pprof publicly. Bind metrics to loopback.
- Use dedicated unused carrier/listener ports and restrict peer access where the selected carrier supports it. Kharej target mappings must be explicit and limited to the intended loopback destination ports.

## Acceptance test before production

For every candidate carrier and direction, record:
- raw route RTT/loss and tunnel RTT/loss;
- TCP throughput (single stream and multiple streams) in both directions;
- UDP throughput and loss if UDP forwarding is needed;
- CPU per core, softirq, memory, NIC drops, retransmits, and socket queues on both VPSs;
- interactive latency during bulk transfer;
- 30-minute stability and recovery after interrupting the carrier;
- confirmation that existing X-UI/Xray/WireGuard services and their listeners are unchanged.

Use identical endpoints, stream counts, payload sizes, duration, and test direction for each A/B. Do not use the historical field numbers in `docs/PLAN-carriers.md` as a prediction for this VPS pair; they belong to a different measured route.

## Deployment prerequisites still to fill

- Verified Iran VPS public IP and Kharej VPS public IP (do not infer one from home-router IPs).
- Exact local Xray/proxy service port on Kharej and the corresponding local forwarded port on Iran.
- Carrier listener port(s) confirmed unused on both hosts.
- Confirmed direct/reverse reachability and chosen carrier from the actual route tests.

No token, PSK, private key, or credentials belong in this repository or in shell history.
