## Prerequisites

### Description

- All devices in your network should have static IP addresses (static DHCP is fine too)
- NAS with a Motherboard supporting:
    - Wake on LAN (WoL) from Magic paket
    - ACPI : (See explanations on ACPI here: http://en.wikipedia.org/wiki/Advanced_Configuration_and_Power_Interface)
        - ACPI S3 (Suspend to RAM) and/or
        - ACPI S5 (soft-OFF)
- Script running outside the NAS in order to wake the NAS according to specific rules:
    - If you have a router supporting DD-WRT firmware, you can use the following script in your router: https://github.com/fritz-hh/autowake_NAS
    - Alternatively you can wake up your NAS using for example an Android WoL app (e.g. this one: https://play.google.com/store/apps/details?id=jp.xii.relog.pcautowaker&hl=en)

### How to check if your NAS supports Wake-on-LAN

TODO

### How to check if your NAS supports Sleep (ACPI S3 and/or S5)

TODO

## Example

Imagine that:
- you would like your NAS to sleep if none of your PCs are online
- you have 2 PCs that may access the NAS (192.168.1.102 and 192.168.1.103)

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>At NAS startup</th><th>Hourly</th><th>Goal</th>
  </tr>
  <tr>
    <td>manageAcpi.sh</td><td>-a 11:50,12:10 -c 22:00,7:00,5 -n 7:00,22:00,3,600,192.168.1.102+192.168.1.103</td><td>X (endless)</td><td></td><td>Make the NAS sleep when it is not in use. Ensure that it does not go to sleep around noon to allow admin tasks</td>
  </tr>
</table>