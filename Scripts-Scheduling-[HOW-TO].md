This page is aimed at describing how to schedule the scripts for a typical NAS4Free setup

Setup
=====

This section describes the setup of a typical NAS4Free installation on which the scripts can be used:
(This is only example. The scripts are pretty versatile and can be used on nearly any setup)

- Data storage: 2 ZFS pools:
    - 1 data pool called "tank"
        - 1 ZFS filesyste, called "data_user1"
        - 1 ZFS filesyste, called "data_user2"
        - 1 ZFS filesyste, called "data_common"
        - 1 ZFS filesystem, called "nas_scripts" (containing the scripts, log folder... Note that the script can also be used in any other filesystem)
    - 1 pool called "tank_backup" and aimed at holding backups of "tank" (This pool does not need to contain any filesystem prior the first script run)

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

Scheduling strategy
===================

Scripts run at hourly (resp. always in an endless loop)
-------------------------------

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>At NAS startup</th><th>Hourly</th><th>Goal</th>
  </tr>
  <tr>
    <td>manageAcpi.sh</td><td>-a 11:50,12:10 -c 22:00,7:00,5 -n 7:00,22:00,3,600,192.168.1.102+192.168.1.103</td><td>X (endless)</td><td></td><td>Make the NAS sleep when it is not in use. Ensure that it does not go to sleep around noon to allow admin tasks</td>
  </tr>
  <tr>
    <td>checkPools.sh</td><td></td><td></td><td>X</td><td>Check the health of the pools</td>
  </tr>
  <tr>
    <td>checkTemps.sh</td><td>55 40</td><td></td><td>X</td><td>Monitor temperature of CPUs and HDDs</td>
  </tr>
  <tr>
    <td>checkSpace.sh</td><td>-f tank</td><td></td><td>X</td><td>Check remaining disk space in pool tank</td>
  </tr>
  <tr>
    <td>manageSnapshots.sh</td><td>-k tank</td><td></td><td>X</td><td>Create snapshots in tank (superfluous snapshots not deleted to avoid interference with backup script)</td>
  </tr>
</table>

Scripts run once a week
-------------------------------

These scripts are aimed at performing administration tasks ...... TODO ......

M=Monday, T=Tuesday, W=Wednesday, T=Thursday, F=Friday, S=Saturday

<table>
  <tr>
    <th>Script name</th><th>Arguments</th><th>M</th><th>T</th><th>W</th><th>T</th><th>F</th><th>S</th><th>Goal</th>
  </tr>
  <tr>
    <td>manageSnapshots.sh</td><td>-n tank</td><td>X</td><td></td><td></td><td></td><td></td><td></td><td>Delete superfluous snapshot in tank</td>
  </tr>
  <tr>
    <td>backupData.sh</td><td>tank tank_backup</td><td></td><td>X</td><td></td><td></td><td></td><td></td><td>Backup everything</td>
  </tr>
  <tr>
    <td>manageSnapshots.sh</td><td>-n -w 26 -m -1 tank_backup</td><td></td><td></td><td>X</td><td></td><td></td><td></td><td>Delete superfluous snapshot in tank_backup</td>
  </tr>
  <tr>
    <td>checkSpace.sh</td><td>-f tank_backup</td><td></td><td></td><td></td><td>X</td><td></td><td></td><td>Check remaining disk space in pool tank_backup</td>
  </tr>
  <tr>
    <td>scrubPools.sh</td><td></td><td></td><td></td><td></td><td></td><td>X</td><td></td><td>Scrub the ZFS pools to find inconsistencies</td>
  </tr>
  <tr>
    <td>acpiStats.sh</td><td>-p 50000,2400,1000</td><td></td><td></td><td></td><td></td><td>X</td><td></td><td>Computes the ACPI statistics for the NAS</td>
  </tr>
  <tr>
    <td>reportFromLogs.sh</td><td></td><td></td><td></td><td></td><td></td><td></td><td>X</td><td></td>
  </tr>
</table>

How to create the cron jobs in NAS4Free
=======================================

TODO

Extract of NAS4Free config file
===============================

       <cron>
          <job>
             <enable/>
             <uuid>d230151f-0cd7-4718-b6c8-e762e3a149e3</uuid>
             <desc>Create snapshots in tank (superfluous snapshots not deleted to avoid interference with backup script)</desc>
             <minute>0</minute>
             <hour/>
             <day/>
             <month/>
             <weekday/>
             <all_mins>0</all_mins>
             <all_hours>1</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>1</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/manageSnapshots.sh -k tank</command>
          </job>
          <job>
             <enable/>
             <uuid>a41df59f-50bc-4a54-a69c-19c0c80daf5c</uuid>
             <desc>Scrub the ZFS pools to find inconsistencies</desc>
             <minute>5</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday>5</weekday>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>0</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/scrubPools.sh</command>
          </job>
          <job>
             <enable/>
             <uuid>37f50d10-ffa5-4b24-b097-505a7953cc46</uuid>
             <desc>Check the health of the pools</desc>
             <minute>0</minute>
             <hour>
             <day/>
             <month/>
             <weekday/>
             <all_mins>0</all_mins>
             <all_hours>1</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>1</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/checkPools.sh</command>
          </job>
          <job>
             <enable/>
             <uuid>3c287d26-635b-4a21-8360-135bd90806ca</uuid>
             <desc>Check remaining disk space in pool tank</desc>
             <minute>0</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday/>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>1</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/checkSpace.sh -f tank</command>
          </job>
          <job>
             <enable/>
             <uuid>f3ae2fb7-40c0-4a80-b484-3043d15e65ba</uuid>
             <desc>Backup everything</desc>
             <minute>5</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday>2</weekday>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>0</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/backupData.sh tank tank_backup</command>
          </job>
          <job>
             <enable/>
             <uuid>a8a01bfa-6680-491a-aa59-4ae82c6a48a4</uuid>
             <desc>Check remaining disk space in pool tank_backup</desc>
             <minute>0</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday>4</weekday>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>0</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/checkSpace.sh -f tank_backup</command>
          </job>
          <job>
             <enable/>
             <uuid>7afbb7f2-cd9a-4454-971b-0a82ea9d91a3</uuid>
             <desc>Delete superfluous snapshot in tank_backup</desc>
             <minute>0</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday>3</weekday>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>0</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/manageSnapshots.sh -n -w 26 -m -1 tank_backup</command>
          </job>
          <job>
             <enable/>
             <uuid>0964d819-ee08-46f4-92da-5a9edc965fbd</uuid>
             <desc>Delete superfluous snapshots in tank</desc>
             <minute>5</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday>1</weekday>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>0</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/manageSnapshots.sh -n tank </command>
          </job>
          <job>
             <enable/>
             <uuid>65a41bb4-ef91-4d36-b765-23b008f940bc</uuid>
             <desc>Computes the ACPI statistics for the NAS</desc>
             <minute>0</minute>
             <hour>12</hour>
             <day/>
             <month/>
             <weekday>5</weekday>
             <all_mins>0</all_mins>
             <all_hours>0</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>0</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/acpiStats.sh -p 50000,2400,1000</command>
          </job>
          <job>
             <enable/>
             <uuid>07a763df-a686-49cc-9c39-ce2cbfcdb8b5</uuid>
             <desc>Monitor temperature of CPUs and HDDs</desc>
             <minute>0</minute>
             <hour/>
             <day/>
             <month/>
             <weekday/>
             <all_mins>0</all_mins>
             <all_hours>1</all_hours>
             <all_days>1</all_days>
             <all_months>1</all_months>
             <all_weekdays>1</all_weekdays>
             <who>root</who>
             <command>/mnt/tank/nas_scripts/scripts_released/checkTemp.sh 55 40</command>
          </job>
       </cron>
       <rc>
          <preinit/>
          <postinit>
             <cmd>/mnt/tank/nas_scripts/scripts_released/manageAcpi.sh -a 11:50,12:10 -c 22:00,7:00,5 -n 7:00,22:00,3,600,192.168.1.102+192.168.1.103+192.168.1.104</cmd>
          </postinit>
          <shutdown/>
       </rc>
