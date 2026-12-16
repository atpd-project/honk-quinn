# honk-quinn

Patched `quinn` (`0.11.12`), `quinn-proto` (`0.11.19`), and `quinn-udp` (`0.5`) fork used by [atpd-project/honk](https://github.com/atpd-project/honk).

## Patches over upstream
- BBRv3 & Brutal congestion control hooks (`pacer_rate`) from `Glassyiris/quinn`.
- Concord QUIC datapath improvements: `MAX_TRANSMIT_DATAGRAMS = 80`, per-batch `runtime.now()`, and `send_with_status` UDP burst handling.
