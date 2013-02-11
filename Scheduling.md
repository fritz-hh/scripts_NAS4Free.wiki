This page describes the typical scheduling of the scripts in NAS4free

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
             <desc>Backup everything except tank/pcs_images</desc>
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
             <command>/mnt/tank/nas_scripts/scripts_released/backupData.sh tank/data_common,tank/data_user1,tank/data_user2,tank/nas_scripts tank_backup 10</command>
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
