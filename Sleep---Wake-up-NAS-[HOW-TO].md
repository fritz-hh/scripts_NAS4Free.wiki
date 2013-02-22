TODO

Specific setup requirements for the manageAcpi.sh script:

- NAS with a Motherboard supporting (required for manageACPI.sh)
    - Wake on LAN from Magic paket
    - Either:
        - Sleep (Suspend to RAM - also called ACPI-S3)
        - Or/And soft-OFF (also called ACPI-S5)
- Script running outside the NAS in order to wake the NAS according to specific rules:
    - In order to ensure the NAS is running when administrative task are scheduled (e.g. backup)
    - If are have a router supporting DD-WRT firmware, you can use the following script your router: https://github.com/fritz-hh/autowake_NAS

Additional information to be considered when seting up manageAcpi.sh

- Devices potentially accessing the NAS: (information needed for manageACPI.sh)
    - device 1 (e.g. PC) with static IP address: 192.168.1.102
    - device 2 with static IP address: 192.168.1.103
