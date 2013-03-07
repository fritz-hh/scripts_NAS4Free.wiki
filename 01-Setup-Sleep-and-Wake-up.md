THIS IS A DRAFT VERSION TO BE REWORKED AND COMPLETED !!!!

Unfortunately, NAS4Free does not currently include any feature to shutdown / sleep when the server does not need to be accessed. Even if the energy consumption of a running server may be pretty low thanks to the disk spin down feature integrated in NAS4Free, the annual energy cost may still be rather high in some countries.
Given, your motherboard supports power saving states S3 or S5 (where the energy demand should be less than 2W) and wake on LAN, you may use the manageAcpi.sh script to save additional energy and costs.

The server uses so much less energy as it runs only when it is really needed. On a small sample calculation based on electricity prices in germany, I want to show that it is really worth:

Case A: No sleep mode, the server is running 24 hours a day

This results in a consumption of 365 per year * 24 * 30W = 262,800 Wh = 262.8 kWh.
In a kWh price of € 0.29 up to an estimated cost of 262.8 kWh * 0.29 € / kWh = 76 €

Case B: Power Save mode, the server will be used 5 hours a day

This results in a consumption of 365 per year * (5h * 30W +19 h * 1W) = 61,685 Wh = 61.7 kWh.
In a kWh price of € 0.29 up to an estimated cost of 61.7 kWh * 0.29 € / kWh = 18 €

At this calculation can see already that one year can save about 75% of the energy needs if the server is not being used around the clock. The monthly electricity costs are therefore based on usage less than € 2.



## Prerequisites

### Requirements

- All devices in your network should have static IP addresses (static DHCP is fine too)
- NAS with a Motherboard supporting:
    - Wake on LAN (WoL) from MAGIC PACKET (This feature must be activated in the BIOS)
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

TO BE UPDATED ---------------------

First change to Network -> LAN management. In the lower part, you choose at the point of Media 1000BaseSX, in the line duplex selects full-duplex and now the most important point in the line Wake on Lan selects WOL_MAGIC you. The changes are saved and you can switch to System -> Advanced. There, select the tab above command script. Here again you choose the blue plus sign represents the value for type post Init and copied the following line in the command text:
/ Mnt/RAID1Mount/Apps/manageAcpi.sh-p 30-w 30-a-c 11:50,12:10 23:00,7:00,5 n 7:00,23:00,5,10,192.168. 0102 +192.168.0.106 &
The explanation for this command is in the header of the file manageAcpi.sh. Here again a short summary: First, the path is called to the script, then with the px-time is defined in x seconds between two checks, even if the network devices are online. with wx-time is specified in seconds, that the NAS does not go after waking up in the standby mode. With-a 11:50,12:10 a time (11:50 to 12:10) is set in the NAS does not go into standby mode, eg because expire during that period some automated audits should. With-c 23:00,7:00,5 one time interval is defined in which the NAS always changes to the standby mode, which means 5 at the end that will be changed in the S5 mode, one registered 3 turns the system in the S3 mode, which requires more energy but quickly woke up, I would recommend, however, the S5 mode! The final part of n & 7:00,23:00,5,10,192.168.0.102 +192.168.0.106 describes a time interval, it is checked in which, if one of the devices whose IP addresses behind currently listed on the network is If not then the server goes into standby Mouds. Here, so you need to enter the IP addresses of the computers on the network that are to access the NAS, so must also be a DHCP reservation in the router so that the IP addresses of the PCs do not change the time. Again, the 5 stands again for the S5 state, the 10 means that 10 seconds after the last device has left the network to the NAS enters the S5 mode. Now the settings are applied and the server must be rebooted for this is via System -> Restart possible.

Now on Windows PC has the possibility to create, start the server again by WOL. For this purpose you need the program WakeUP! which is downloaded. The. Exe file, you simply put in a folder on the PC, eg in C: \ WakeUP. . In this folder you can make a txt file with Notepad and add the following text:
Wake xx-xx-xx-xx-xx-xx 192.168.0.255
The portion xx-xx-xx-xx-xx-xx will be replaced by the MAC address of the NAS, which for example is able to decide the software of your own router. The rear portion corresponding to the IP address of the NAS, but the part was replaced after the third point by 255. Man saves. Txt file and now changes to the ending of the Explorer. Txt. Asked thereby obtaining a batch file. Of this batch file you created a shortcut and paste it into the Startup folder. Now, the PC is started automatically on the NAS wakes up from S5 state and is available in about one minute. If the PC is shut down again so the server switches after 10 seconds in the S5 mode.

END TO BE UPDATED ------------------------

The section only covers an examplary use case.

If your use case is different, you should TAKE TIME TO READ THE HEADER OF THE SCRIPT. 
It explains in detail how to use the script.

### Usecase

Imagine that:
- you would like your NAS to sleep (S3 - suspend to RAM) if none of your PCs are online
- you have 2 PCs that may access the NAS (192.168.1.102 and 192.168.1.103)
- you do not want your NAS to sleep everyday from 11:50 to 12:10, because various administration scripts are scheduled to run at 12:00

### How to configure the manageAcpi.sh

This section will describe how to configure the script so that it takes into account the use case described above.

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>At NAS startup</th><th>Hourly</th><th>Goal</th>
  </tr>
  <tr>
    <td>manageAcpi.sh</td><td>-a 11:50,12:10 -n 7:00,22:00,3,600,192.168.1.102+192.168.1.103 &</td><td>X (endless)</td><td></td><td>Make the NAS sleep when it is not in use. Ensure that it does not go to sleep around noon to allow admin tasks</td>
  </tr>
</table>

### Compute week/sleep statistics

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>M</th><th>T</th><th>W</th><th>T</th><th>F</th><th>S</th><th>Goal</th>
  </tr>
  <tr>
    <td>acpiStats.sh</td><td>-p 50000,2400,1000</td><td></td><td></td><td></td><td></td><td>X</td><td></td><td>Computes the ACPI statistics for the NAS</td>
  </tr>
</table>
