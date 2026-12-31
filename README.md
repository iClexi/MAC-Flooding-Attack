**English** &nbsp; / &nbsp; [Español](README.es.md)

<h1 align="center">MAC learning and port security</h1>

Record how many legitimate devices share each access port. Compare the learned addresses with the configured limit and the recorded violation counter.

I reviewed the screenshots included in this lab. The observations refer to the original material. The December 27, 2026 review involved no live network traffic.

## 1. Read the saved access-port policy

The configuration for `GigabitEthernet0/1` shows a limit of one address and the `shutdown` action. I recorded both values alongside the interface name before interpreting the event log.

![Read the saved access-port policy](images/mitigation_port_security.png)

## 2. Match the event to the interface state

The log identifies `PSECURE_VIOLATION` on the same port and shows the transition to `err-disable` and then `down`. The address is masked. Recovery of the approved endpoint and the subsequent counter reading are still unverified.

![Match the event to the interface state](images/verification/port-event.png)

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- |
| Approved devices | | | |
| Learned addresses | | | |
| Violation counter | | | |
| Interface status | | | |

A phone and a computer sharing a port need a different baseline from a single workstation. Note any approved virtualization hosts too.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/26-x/configuration_guide/sec/b_26x_sec_9400_cg/port_security.html)

---

[MIT](LICENSE) for original contributions by Michael Robles. Third-party code, brands and assets retain their own terms.
