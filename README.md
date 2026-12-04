---
permalink: /
---

# NETGEAR PoE Manager 2.0

NETGEAR PoE Manager 2.0 is a monitoring-only development plugin for Universal Devices PG3x on eisy. Each installation monitors one NETGEAR switch through read-only SNMP. It can report switch health, PoE administrative and detection states, and power telemetry where the switch supports it. The development build provides no PoE power control commands.

## Evaluation scope

Live read-only discovery was validated on GS752TPPv3 switches running firmware 6.2.1.13. The offline package was qualified on FreeBSD 14.5-RELEASE-p3 amd64 with CPython 3.12.14. Live PG3x installation and customer onboarding are pending.

Use a dedicated read-only SNMP community for evaluation. SNMP v2c sends the community in cleartext on the network. Review the physical-to-SNMP port map before enabling per-port monitoring. The installed plugin supplies configuration guidance in PG3x.

## Documentation and terms

- [Private Development Evaluation License](./evaluation-license/)
- [Proprietary License Notice](LICENSE.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

This repository contains documentation and license text. Access to the documentation does not grant permission to install or redistribute the proprietary software. Evaluation access is arranged separately with Chris Deslongchamp.

Copyright © 2026 Chris Deslongchamp. All rights reserved.

The copyright notice applies to proprietary materials owned by Chris Deslongchamp. Third-party components retain their respective licenses.
