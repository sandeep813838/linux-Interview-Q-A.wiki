## # Welcome to the linux-Interview-Q-A wiki!
-------------------------------------------------------------------
Linux performance monitoring 
-----------------------------------
On a very high level, following are the four subsystem needs to be monitored 

cup, memory,i/o,network 



CPU 
-----------
you should under started the four critical performance metrics for CPU - Context switch, run queue, cpu utilization, and load average.

Context switch :
-------------
 it is process of move the process state to another state (The process of saving the context of one process and loading the
context of another process is known as Context Switching. In simple terms, 
it is like loading and unloading the process from the running state 
to the ready state) A higher level of context switching can cause performance issues.  
Like running state to sleeping, uninterrupted -----

We can view the context switches in /proc/pid/status 


Run queue 
-----------
> Run queue indicates the total number of active processes in the current queue for cpu. 
> When cpu is ready to execute a process, it picks up from the run queue based on the priority of the process (nice value ) 
> Please note that processes that are in sleep state, or i/o wait state are not in the run queue.
> So, a higher numbr of processes in the run queue can cause performance issues.

CPU Utilization 
-------
> How much of cpu is currently getting used 
> This is fairly straight forward, We can view the cpu utilization from the top,sar command. 
> 100% CPU utilization means the system is fully loaded. 
> So a higher %age of pu utilization will cause performance issues. 
   

Load Average
----------------------
>This indicate the average cpu load over a specific time period. 
>For example, a load average of "0.75 1.70 2.10" indicates that load on the system is coming down. 0.75 is load average at last 1min 
1.70 is at 5min back, 2.10 is at 15mins back.  
> Note that this load is calculated by combining both the total numer of process in the queue, and the total number of process 
in the uninterruptable task status.

Command  to check the cup utilization 
----------------------------------
uptime

top  (id :0.00 or below 90%) --> check the owner of the process and inform them to check (in case of root we need to check) 

ps -eo pmem,pcpu,pid,args |tail -n +2 | sort -rnk 2 | head   ( in sort 2 indicates soring with cpu ) 

sar -u 1 2 ( time inter-well 1 sec 2 count ) 




Memory 
--------------
Virtual memory = Physical memory + Swap space 
Kernel will divides the physical memory in the small chunks (called pages) and allocates to a process. 
When amount of memory full and inactive pages will move in to disk space called swap space. 
free command
top 
ps -eo pmem,pcpu,pid,args |tail -n +2 | sort -rnk 1 | head  ( in sort 1 indicates soring with mem) 
ps -ef pid,ppid,comm,%mem,%cpu --sort =-%mem |head 


Disk IO Operations on the Linux servers 
-------------
io -> read and write speed of physical disk 
IO wair --> The mount of time CPU waiting for the i/o. if you see consistent high io wait on ur  system, it 
indicates a problem in the subsystem. 
> you should also monitor read/sec and write/ sec. this is measured in blocks.
i.e number of blocks read/write per sec. these are also referred as bi and bo (block in and block out ).
> tps inticates total transactions per secs, which is sum of rtps  and wtps. 

Network 
---------------
check drops and collect the tcpdump logs and share with network team 



Overview Sysstat package utilities ( it provide the utilities for linux performance monitoring. 
------------------------------
this utility provides the below commands 
. mpstat --> details about cpus (individual or combined)
.iostat --> reports all statistics about your cpu and io statistics for io devices 
pidstat --> statistics about running processes /task , cpu memory etc.
pidstat  -p 1290 -r 1 ( 1sec intervel mem statics )
pidstat -p 1290 -u 1 ( cpu utizisation) 
tapestat --> Used for the statistics for tape drives attached to linux system. 
cifsiostat --> Reportd statistics on shared file systems, printers, or serial ports over a network.
sar --> Save and report details about different resources (CPU, memory, io, network, kernel ect) 

iostat Commands 
iostat (show the info about cpu and disks io ) 
iostat -c (only cpu info)
iostat -d (only disks statics )
iostat -k (kbs )-m mbs  
iostat 1 3 ( with one sec delay 2 time will will show ) 
iostat -x (extended format ) 
iostat -xd sda 1 2 

mpstat Command
mpstat (show the info about cpu like number of cups, %iowait, nice , %idel ) 
mpstat -P ALL ( show the all individual cpu statistics)
mpstat -P 0 (1st cpu stattistics)
mpstat 1 3 (time delay with 3 times of o/p)

pidstat -p ALL  (all the process statistics )
pidstat (only shows the active process ) 
pidstat -p pid ( to check the specific pid statictics ) 

OVERview of sar
-----------------------
System activity Reporter -SAR 
>Using sar you can monitor performance of different linux subsystems (CPU, Memory, IO) in real time. 
> The system Activity Reporter SAR, Can display a lot of informations about your computer and save that info to files for later analysis .
this program and its related tools are part of the sysstat package.
> SAR cammand can be used interactively.
> To use it noninteractivly, an agent is executed at a scheduled time using  the cron command to collect data .
>Corn file name is in /ect/cron.d/sysstat which runs the /usr/lib64/sa/sa1 ( it runs every 10 mins )  and /usr/lib64/sa/sa2 commands
> Some configuraton can be done in the /etc/sysconfig/sysstat file. the /ect/sysconfig/sysstat fle is read by the sa1
and sa2 scripts and allows some configurable options for the sar command. 
> For example , change the HISTORY variable to set number of days archives are kept for the sar command. by default it store the 28 days   

SAR commands 

cd /usr/lib64/sa

ls -l 
sa1 sa2
ls -l  sa1 ( this script will responsible for generating logs in /var/log/sa/  like sa1 sa2 sa3..sa28)
ls -l  sa2 ( this script will create the summary report file sar1..sar128) 

Configuring sar after installation of sysstat utility 
#cd /ect/cron.d/
cat sysstat 
   # Run system activity accounting tool every 10 minutes 
    */10 * * * * root /usr/lib64/sa/sa1 1 1 
   # Generate a daily summary of process accounting at 23:53 
    53 23 * * * * root /usr/lib64/sa/sa2 -A 
systemclt start sysstat.service 
systemclt enable sysstat.service 

Command SAR 
sar -u | less  (CPU utilization 
sar -P ALL 1 2 
sar -P 1 1 2 

sar -r 1 3 (memory ) 

cd /var/log/sa 
sar -u -f sa16 
sar -S 1 2 (swap Utilization ) 

sar -b 1 3 (io statistics ) 
sar -d 1 2 ( block devie io status ) 

sar -n DEV 1 1 (network statistics ) 


	


 
DISK Management 
------------------------------------
Data is stored on disk drives that are logically divided into partitions. A partition can exist on a portion of a
disk, on an entire disk, or it may span multiple disks. Each partition may contain a file system, a raw data
space, a swap space, or a dump space.
A file system is used to hold files and directories, a raw data space may be used for databases and other applications for
faster access, a swap space is defined to supplement the physical memory on the system, and a dump space is created
to store memory and kernel images after a system crash has occurred.

MBR vs GPT

A disk in RHEL can be carved up into several partitions. This partition information is stored on the disk in a small
region, which is read by the operating system at boot time. This region is referred to as the Master Boot Record (MBR)
on the BIOS-based systems, and GUID Partition Table (GPT) on the UEFI-based systems. At system boot, the
BIOS/UEFI scans all storage devices, detects the presence of MBR/GPT, identifies the boot disks, loads the boot loader
program in memory from the default boot disk, executes the boot code to read the partition table and identify the /boot
partition, and continues with the boot process by loading the kernel in the memory and passing control over to it.

MBR(MSDOS) Limitations leads to develop a GPT. 
1) only 4 partitions                                    1) 128 partitions 
2) Each sector size is 512byts (32 bin nature )         2)Each sector size 4KB (64 bin )
3)It supports upto 2TB                                  3) Supports beyond 2TB 

-------------------
Parted command used to create formations and creating partitions (supports both MBR/GPT)
lsblk 
parted /dev/sdb print
parted /dev/sdb 
mklable msdos (for mbr partitions ) / mkbable gpt 

fdisk supports upto 2 TB
we can use gdisk for both mbr and gpt

parted /dev/sdc mklabel msdos 
parted /dev/sdc mkpart primary ext4 1 200m
parted /dev/sdc1 print 
mkfs.ext4 /dev/sdc1 

Real time usered commands 
-------------------
fdisk -l /dev/sda ############ is the one of the method (only use if partision size 2TB and below.)

parted /dev/sdb 

print 

mklable gpt

unit TB 

mkpart primary 0.00TB 2.7TB  ( partiation size from 0 to 2.7TB)

print

quit 


pvcreate /dev/sdb1 
vgcreate vg_name /dev/sdb1
lvcreate -L 2t lv_name vg_name 
mk.ext4 /dev/vg_name/lv_name
 

----------------------
LVM management 
----------------------------
pvcreate /dev/sdd 
vgcreate vg-name /dev/sdd -v
lvcreate -L 1g -n lv-name vg-name 

LVM extend 
vgs 
lvextend -L +500M /dev/vg-name/lvname 

Create lvolxfs logical volume of size 188MB in vg10 volume group using the lvcreate command. Make sure that
the command uses only vdc1 partition and no other physical volume space. Use the –v option if you want to
view details.
# lvcreate –L 188m –n lvolxfs vg10 /dev/vdc1


'lvextend -l 100%FREE' resizing to the number of free extents rather than adding them to the current size in RHEL
 SOLUTION VERIFIED - Updated November 27 2017 at 2:15 AM - English 
Environment
Red Hat Enterprise Linux (RHEL) 4, 5, 6 or 7
Issue
I believe it to be the case that:

Raw
# lvextend -l 100%FREE /dev/VolGroup00/lv_root
Error

Raw
  New size given (XXX extents) not larger than existing size (XXX extents)
...will extend the logical volume lvroot to be its current size plus the current free space in the volume group.  That is not what it is attempting to do however.

When resizing a logical volume with the following command, it is try to resize it to the number of free extents, rather than the current size plus the number of free extents

Raw
# lvextend -l 100%FREE <logvol path>
Resolution
Use the + symbol in front of X%FREE to indicate the space should be added to the current size.

Raw
# lvextend -l +100%FREE /dev/volgroup/logvol

---------------------------------------
. LOGICAL VOLUME BACKUPs

Metadata backups and archives are automatically created whenever there is a configuration change for
a volume group or logical volume, unless this feature is disabled in the lvm.conf file. By default, the
metadata backup is stored in the /etc/lvm/backup file and the metadata archives are stored in the
/etc/lvm/archive file. How long the metadata archives stored in the /etc/lvm/archive file are kept and
how many archive files are kept is determined by parameters you can set in the lvm.conf file. A daily
system backup should include the contents of the /etc/lvm directory in the backup.
Note that a metadata backup does not back up the user and system data contained in the logical
volumes.
You can manually back up the metadata to the /etc/lvm/backup file with the vgcfgbackup command.
You can restore metadata with the vgcfgrestore command. The vgcfgbackup and vgcfgrestore
commands are described in Section 4.3.13, “Backing Up Volume Group Metadata” .
------------------------------
[root@client ~]# vgs
  VG     #PV #LV #SN Attr   VSize   VFree
  centos   1   2   0 wz--n- <19.00g     0
  vg_new   1   1   0 wz--n-  <1.07g <1.02g  ( Unallocated space in vg_new is 1.02g)

[root@client ~]# lvextend -l 100%FREE /dev/vg_new/lvol0  ( Without + symbol it will just allocate the 1.02g to lvol0) ( free space =LVsize ) 
  Size of logical volume vg_new/lvol0 changed from 52.00 MiB (13 extents) to <1.02 GiB (260 extents).
  Logical volume vg_new/lvol0 successfully resized.
[root@client ~]# vgs
  VG     #PV #LV #SN Attr   VSize   VFree
  centos   1   2   0 wz--n- <19.00g     0
  vg_new   1   1   0 wz--n-  <1.07g 52.00m
[root@client ~]# lvextend -l 100%FREE /dev/vg_new/lvol0 
  New size given (13 extents) not larger than existing size (260 extents)
[root@client ~]# lvextend -l +100%FREE /dev/vg_new/lvol0 ( With +symbol current size + FRee extents in VG) ( once we do this vg size will become zero )
  Size of logical volume vg_new/lvol0 changed from <1.02 GiB (260 extents) to <1.07 GiB (273 extents).
  Logical volume vg_new/lvol0 successfully resized.
[root@client ~]# vg
-bash: vg: command not found
[root@client ~]# vgs
  VG     #PV #LV #SN Attr   VSize   VFree
  centos   1   2   0 wz--n- <19.00g    0
  vg_new   1   1   0 wz--n-  <1.07g    0
[root@client ~]#
----------------------------
LVM attributes 
https://www.unixarena.com/2013/08/redhat-linux-lvm-volume-attributes.html/



1) User issues (Remote connection closing automatically )

#getent passwd sam13 or cat /etc/passwd|grep sam13
#chsh -s /bin/bash sam13 or usermod -s /bin/bash sam13

2) Collecting the information(logs) 

> Useing the system journal there are two logging services for the system logs: 

   1) Systemd-journald -which keeps the logs in memory 
   2) Rsyslogd- which get the messages sent to it by systemd-journald( and others) and stores them on disk.

To see the current boot message use 

#journalctl -b
To check the list last boots
#journalctl --list-boots  

We can able to see the last boot messages by storing the journal logs in to disk.

>By default journal logs stored/run/log/jouranl.
> To do persistent we need to create a journal dir in /var/log/ and change the owrship permision to root:systemd-journal( same like /run/log/journal) and restart the  systemd-journald service.


3) Hardware information

Identifying HW 

# cat /proc/meminfo 
#cat /proc/cpuinfo 
#lsscsi -v (disk info )
#hdparm (disk info )
#hdparm -I /dev/sda (more detail like SN, model,FW)
#lspci | grep -i fc
#lspci |grep -i hba  
#dmidecode -t memory 
#dmidecode -t1 

Identifying HW issues
---------------------------

>mcelog logs and accounts machine checks (in particular memory, IO,and CPU hardware errors) on modern x86 Linux systems.
> All errors are loggod to /var/log/mcelog or syslog or the journal.
#yum install mcelog 
#systemctl start mcelog 
#journalctl -u mcelog.service 
#tail -f /var/log/mcelog
#grep -i "hardware error" /var/log/mcelog

rasdaeman (relaibility availabilty servicesibilty) - moderen replacement of mcelog
#yum install rasdaemon
#systemctl start rasdaemon 
#ras-mc-ctl --status
#ras-mc-ctl --errors 

Managing the kernel modules 
-----------------------------------
>Its is the main component of most computer systems, It provides the interface b/w the application and the actual data procesing with hardware components. In simple words it provides the hardware control, security, permisions, and allocate resources such as CPU mem ext. 

>Kernal has large part of functionality split out into modules and small pieces of code.

list of loaded moduled 
--------------------------
#lsmod 
# ll /sys/modules/ 
#modinfo st (detal about module) 
#modprobe st (load module) 
#modeprobe -r st (unload )


1) how to chech the communication between two servers 

For checking server connectivity you have 4 tools at your disposal.
# ping -c 1 server2 
#traceroute server2
# telnet server2 22 
ssh

ssh can be used in BatchMode to test connectivity. With BatchMode=yes you'll attempt to connect to another server, bypassing the use of username/passwords and only public/private keys. This typically speeds things up quite a bit.

# ssh -o "BatchMode=yes" skinn


2)Mem, cpu, io utilization issues and test them with some load, statistics 

=====================RAM======================
Running out of memory 
 
 
Random-access memory is a form of computer data storage that stores data and machine code currently being used.

Swap (virtual Memory ) - part of hard disk, It is just like RAM but slow.

Cache : This memory is typically integrated directly into the CPU chip or placed on a separate chip that has a separate bus interconnect with the CPU.
the purpose of the cache memory is to store programs instructions and data that are used repeatedly. 

Troubleshooting commands 
free -m or -h (human readable) 
top
vmstat (VMs )
dmesg |grep -i  "Out of memory" (/var/log/messages or /var/log/syslog)
memory commitment in configuration /etc/sysctl.config ( for some data bases some memory reservations required )





   


