**English** &nbsp; / &nbsp; [Español](README.es.md)

# MAC flooding · Address table and port security

The VLAN 1 table held three dynamic addresses in the first reading and 23,442 in the second. The walkthrough shows the change in the table, the configuration of Gi0/1 and the log that explains why the link was disabled.

> This lab ran on an isolated virtual network. Screenshots and results come from the original session. Identifying details have been omitted from the affected examples.

## Lab objective

Observe growth in the MAC address table of a Layer 2 switch. After applying port security, look for a violation recorded on the same port where the limit was set.

## Lab topology

The diagram identifies the port tracked from configuration through to the console events. Identifying details from the original image are omitted.

```text
Kali (eth0) ----- Gi0/1 [SW-1]
                          |
                        VLAN 1
```

| Item | What was checked |
| --- | --- |
| VLAN 1 | Dynamic and static address counts. |
| Gi0/1 | Access mode, address limit and violation action. |
| Switch console | Recorded cause and interface state transition. |

## Lab walkthrough

### 1. Initial switch state

Before the incident, the lab checked the MAC address count on the switch.

```cisco
show mac address-table count
```

![VLAN 1 with three dynamic addresses and no static entries](images/mac_table_before_attack.png)

The heading `Mac Entries for Vlan 1` identifies the scope of the reading. In the first screenshot, `Dynamic Address Count` and `Total Mac Addresses` have the same value because the static count is zero.

### 2. Verify the increase in MAC addresses

During the incident the switch showed a substantial increase in the number of learned dynamic MAC addresses.

```cisco
show mac address-table count
```

![Count of 23,442 dynamic addresses on the same VLAN](images/mac_table_after_attack.png)

| Field | First reading | Second reading |
| --- | --- | --- |
| `Dynamic Address Count` | 3 | 23442 |
| `Static Address Count` | 0 | 0 |
| `Total Mac Addresses` | 3 | 23442 |

The difference is 23,439 dynamic entries. The two screenshots establish the change in the count but do not establish a per-second learning rate or the exact event duration.

The `Total Mac Address Space Available` line appears separately from the VLAN count. Determining whether the table filled up would require checking the device's effective capacity and the change in entries over time.

### 3. Apply the countermeasure

On the port connected to Kali, **port security** is configured with a maximum of one MAC address, sticky learning and the shutdown violation action.

```cisco
enable
configure terminal
interface gigabitEthernet0/1
description HACIA-KALI-ATACANTE
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
switchport port-security mac-address sticky
exit
end
write memory
```

![Port security settings on GigabitEthernet0/1 as the switch starts saving the configuration](images/mitigation_port_security.png)

The configuration for `GigabitEthernet0/1` shows a limit of one address and the `shutdown` action. I recorded both values alongside the interface name before interpreting the event log.

## Countermeasure applied

This lab used **port security** on the port connected to the test host. The key settings were as follows.

- `switchport mode access` sets the port to access mode.
- `switchport port-security maximum 1` permits one MAC address on the port.
- `switchport port-security mac-address sticky` retains the learned secure address. Compare that identity with the authorized device inventory.
- `switchport port-security violation shutdown` places the interface in an error-disabled state on a violation.

The one-address limit reflects this lab's design. The entry count across the entire VLAN and a limit on a single interface measure different things.

## Evidence of a security violation

### 4. Read the switch log

The notes suggest this command for reviewing the log. The screenshot captures the switch messages.

```cisco
show logging
```

![Port security messages on Gi0/1 and the link state change](images/verification/port-event.png)

The log identifies `PSECURE_VIOLATION` on the same port and shows the transition to `err-disable` and then `down`. The address is masked. Recovery of the approved endpoint and the subsequent counter reading are still unverified.

### 5. Put the events in order

| Console time | Message | What it establishes |
| --- | --- | --- |
| 21:21:47.229 | `ERR_DISABLE` | The switch identifies a security violation on Gi0/1. |
| 21:21:47.234 | `PSECURE_VIOLATION` | The affected port is recorded. The MAC is hidden. |
| 21:21:48.235 | `LINEPROTO` | The line protocol changes to `down`. |
| 21:21:49.252 | `LINK` | The interface is reported as `down`. |

## Conclusion

The increase appeared in the VLAN 1 counter. The port security response was then verified in the Gi0/1 log. The last screenshot establishes that the port was disabled. Completing the recovery record requires documenting the authorized device's return and the subsequent counter reading.

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- | --- |
| Approved devices | | | |
| Learned addresses | | | |
| Violation counter | | | |
| Interface status | | | |

A phone and a computer sharing a port need a different baseline from a single workstation. Note any approved virtualization hosts too.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/26-x/configuration_guide/sec/b_26x_sec_9400_cg/port_security.html)

---

[MIT license](LICENSE)
