# Домашнє завдання 4
# Завдання 1
# 1.ubuntu@ubuntu:~$ sudo apt update
Ігн:1 cdrom://Ubuntu 22.04.5 LTS _Jammy Jellyfish_ - Release amd64 (20240911) jammy InRelease
В кеші:2 cdrom://Ubuntu 22.04.5 LTS _Jammy Jellyfish_ - Release amd64 (20240911) jammy Release
В кеші:3 http://archive.ubuntu.com/ubuntu jammy InRelease
В кеші:4 http://archive.ubuntu.com/ubuntu jammy-updates InRelease              
В кеші:5 http://security.ubuntu.com/ubuntu jammy-security InRelease            
Зчитування переліків пакунків... Виконано        
Побудова дерева залежностей... Виконано
Зчитування інформації про стан... Виконано   
487 packages can be upgraded. Run 'apt list --upgradable' to see them.

# 2. ubuntu@ubuntu:~$ sudo apt install tree -y
Зчитування переліків пакунків... Виконано
Побудова дерева залежностей... Виконано            
Зчитування інформації про стан... Виконано   
E: Не можу знайти пакунок tree
ubuntu@ubuntu:~$ sudo apt install htop -y
Зчитування переліків пакунків... Виконано
Побудова дерева залежностей... Виконано            
Зчитування інформації про стан... Виконано   
Пропоновані пакунки:
  lm-sensors
НОВІ пакунки, які будуть встановлені:
  htop
оновлено 0, встановлено 1 нових, 0 відмічено для видалення і 487 не оновлено.
Необхідно завантажити 128 kB архівів.
Після цієї операції об'єм зайнятого дискового простору зросте на 342 kB.
Отр:1 http://archive.ubuntu.com/ubuntu jammy/main amd64 htop amd64 3.0.5-7build2 [128 kB]
Отримано 128 kB за 0сB (913 kB/s)
Selecting previously unselected package htop.
(Reading database ... 210331 files and directories currently installed.)
Preparing to unpack .../htop_3.0.5-7build2_amd64.deb ...
Unpacking htop (3.0.5-7build2) ...
Setting up htop (3.0.5-7build2) ...
Processing triggers for mailcap (3.70+nmu1ubuntu1) ...
Processing triggers for desktop-file-utils (0.26-1ubuntu3) ...
Processing triggers for hicolor-icon-theme (0.17-2) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu3) ...
Processing triggers for man-db (2.10.2-1) ...

# 3. ubuntu@ubuntu:~$ dpkg -l | grep htop
ii  htop                                       3.0.5-7build2                                     amd64        interactive processes viewer
ubuntu@ubuntu:~$ htop --version 
htop 3.0.5

# 4. ubuntu@ubuntu:~$ sudo apt remove htop -y
Зчитування переліків пакунків... Виконано
Побудова дерева залежностей... Виконано            
Зчитування інформації про стан... Виконано   
Пакунки, які будуть ВИДАЛЕНІ:
  htop
оновлено 0, встановлено 0 нових, 1 відмічено для видалення і 487 не оновлено.
Після цієї операції об'єм зайнятого дискового простору зменшиться на 342 kB.
(Reading database ... 210341 files and directories currently installed.)
Removing htop (3.0.5-7build2) ...
Processing triggers for hicolor-icon-theme (0.17-2) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu3) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for mailcap (3.70+nmu1ubuntu1) ...
Processing triggers for desktop-file-utils (0.26-1ubuntu3) ...
ubuntu@ubuntu:~$ htop --version
bash: /usr/bin/htop: No such file or directory

# Завдання 2
# 1.ubuntu@ubuntu:~$ systemctl status ssh
Unit ssh.service could not be found.
ubuntu@ubuntu:~$ systemctl status cron
● cron.service - Regular background program processing daemon
     Loaded: loaded (/lib/systemd/system/cron.service; enabled; vendor preset: >
     Active: active (running) since Mon 2026-05-18 15:31:30 UTC; 1 week 1 day a>
       Docs: man:cron(8)
   Main PID: 1352 (cron)
      Tasks: 1 (limit: 4522)
     Memory: 2.2M
        CPU: 682ms
     CGroup: /system.slice/cron.service
             └─1352 /usr/sbin/cron -f -P

тра 26 15:30:01 ubuntu CRON[20327]: pam_unix(cron:session): session closed for >
тра 27 02:17:01 ubuntu CRON[20887]: pam_unix(cron:session): session opened for >
тра 27 02:17:01 ubuntu CRON[20888]: (root) CMD (   cd / && run-parts --report />
тра 27 02:17:01 ubuntu CRON[20887]: pam_unix(cron:session): session closed for >
тра 27 03:10:01 ubuntu CRON[21625]: pam_unix(cron:session): session opened for >
тра 27 03:10:01 ubuntu CRON[21626]: (root) CMD (test -e /run/systemd/system || >
тра 27 03:10:01 ubuntu CRON[21625]: pam_unix(cron:session): session closed for >
тра 27 03:17:01 ubuntu CRON[21762]: pam_unix(cron:session): session opened for >
тра 27 03:17:01 ubuntu CRON[21763]: (root) CMD (   cd / && run-parts --report />
тра 27 03:17:01 ubuntu CRON[21762]: pam_unix(cron:session): session closed for >
lines 1-21/21 (END)

# 2.ubuntu@ubuntu:~$ sudo systemctl stop cron
ubuntu@ubuntu:~$ systemctl status cron
○ cron.service - Regular background program processing daemon
     Loaded: loaded (/lib/systemd/system/cron.service; enabled; vendor preset: >
     Active: inactive (dead) since Wed 2026-05-27 14:14:58 UTC; 6s ago
       Docs: man:cron(8)
    Process: 1352 ExecStart=/usr/sbin/cron -f -P $EXTRA_OPTS (code=killed, sign>
   Main PID: 1352 (code=killed, signal=TERM)
        CPU: 686ms

тра 27 02:17:01 ubuntu CRON[20887]: pam_unix(cron:session): session closed for >
тра 27 03:10:01 ubuntu CRON[21625]: pam_unix(cron:session): session opened for >
тра 27 03:10:01 ubuntu CRON[21626]: (root) CMD (test -e /run/systemd/system || >
тра 27 03:10:01 ubuntu CRON[21625]: pam_unix(cron:session): session closed for >
тра 27 03:17:01 ubuntu CRON[21762]: pam_unix(cron:session): session opened for >
тра 27 03:17:01 ubuntu CRON[21763]: (root) CMD (   cd / && run-parts --report />
тра 27 03:17:01 ubuntu CRON[21762]: pam_unix(cron:session): session closed for >
тра 27 14:14:58 ubuntu systemd[1]: Stopping Regular background program processi>
тра 27 14:14:58 ubuntu systemd[1]: cron.service: Deactivated successfully.
тра 27 14:14:58 ubuntu systemd[1]: Stopped Regular background program processin>
lines 1-18/18 (END)

# 3.ubuntu@ubuntu:~$ sudo systemctl start cron
ubuntu@ubuntu:~$ systemctl status cron
● cron.service - Regular background program processing daemon
     Loaded: loaded (/lib/systemd/system/cron.service; enabled; vendor preset: >
     Active: active (running) since Wed 2026-05-27 14:16:56 UTC; 10s ago
       Docs: man:cron(8)
   Main PID: 24769 (cron)
      Tasks: 1 (limit: 4522)
     Memory: 436.0K
        CPU: 33ms
     CGroup: /system.slice/cron.service
             └─24769 /usr/sbin/cron -f -P

тра 27 14:16:56 ubuntu systemd[1]: Started Regular background program processin>
тра 27 14:16:56 ubuntu cron[24769]: (CRON) INFO (pidfile fd = 3)
тра 27 14:16:56 ubuntu cron[24769]: (CRON) INFO (Skipping @reboot jobs -- not s>
тра 27 14:17:01 ubuntu CRON[24772]: pam_unix(cron:session): session opened for >
тра 27 14:17:01 ubuntu CRON[24773]: (root) CMD (   cd / && run-parts --report />
тра 27 14:17:01 ubuntu CRON[24772]: pam_unix(cron:session): session closed for >

# 4.ubuntu@ubuntu:~$ sudo systemctl enable cron
Synchronizing state of cron.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable cron

# Завдання 3
# 1.ubuntu@ubuntu:~$ cd /var/log
ubuntu@ubuntu:/var/log$ sudo tail -n 10 syslog
May 27 14:16:56 ubuntu systemd[1]: Started Regular background program processing daemon.
May 27 14:16:56 ubuntu cron[24769]: (CRON) INFO (pidfile fd = 3)
May 27 14:16:56 ubuntu cron[24769]: (CRON) INFO (Skipping @reboot jobs -- not system startup)
May 27 14:17:01 ubuntu CRON[24773]: (root) CMD (   cd / && run-parts --report /etc/cron.hourly)
May 27 14:20:26 ubuntu systemd[1]: Reloading.
May 27 14:20:27 ubuntu systemd[1]: Configuration file /run/systemd/system/netplan-ovs-cleanup.service is marked world-inaccessible. This has no effect as configuration data is accessible via APIs without restrictions. Proceeding anyway.
May 27 14:20:27 ubuntu systemd[1]: Reloading.
May 27 14:20:28 ubuntu systemd[1]: Configuration file /run/systemd/system/netplan-ovs-cleanup.service is marked world-inaccessible. This has no effect as configuration data is accessible via APIs without restrictions. Proceeding anyway.
May 27 14:20:28 ubuntu systemd[1]: Reloading.
May 27 14:20:28 ubuntu systemd[1]: Configuration file /run/systemd/system/netplan-ovs-cleanup.service is marked world-inaccessible. This has no effect as configuration data is accessible via APIs without restrictions. Proceeding anyway.

# 2. ubuntu@ubuntu:/var/log$ sudo journalctl -p err
тра 18 15:31:03 ubuntu kernel: vmwgfx 0000:00:02.0: [drm] *ERROR* vmwgfx seems >
тра 18 15:31:03 ubuntu kernel: vmwgfx 0000:00:02.0: [drm] *ERROR* This configur>
тра 18 15:31:03 ubuntu kernel: vmwgfx 0000:00:02.0: [drm] *ERROR* Please switch>
тра 18 15:31:45 ubuntu pulseaudio[1567]: ALSA woke us up to read new data from >
тра 18 15:31:45 ubuntu pulseaudio[1567]: Most likely this is a bug in the ALSA >
тра 18 15:31:45 ubuntu pulseaudio[1567]: We were woken up with POLLIN set -- ho>
тра 18 15:32:24 ubuntu pulseaudio[1567]: GetManagedObjects() failed: org.freede>
тра 18 15:32:39 ubuntu pulseaudio[1567]: ALSA woke us up to write new data to t>
тра 18 15:32:39 ubuntu pulseaudio[1567]: Most likely this is a bug in the ALSA >
тра 18 15:32:39 ubuntu pulseaudio[1567]: We were woken up with POLLOUT set -- h>
тра 18 15:33:17 ubuntu ubiquity[1621]: log-output -t ubiquity debconf-copydb co>
тра 18 15:33:17 ubuntu ubiquity[1621]: log-output -t ubiquity debconf-copydb co>
тра 18 15:33:18 ubuntu ubiquity[1621]: log-output -t ubiquity debconf-copydb co>
тра 18 15:33:32 ubuntu gdm-autologin][4697]: gkr-pam: couldn't unlock the login>
тра 18 15:33:36 ubuntu systemd[1557]: Failed to start Application launched by g>
тра 18 15:33:36 ubuntu systemd[1557]: Failed to start Application launched by g>
тра 18 15:33:36 ubuntu systemd[1557]: Failed to start Application launched by g>
тра 18 15:34:07 ubuntu pulseaudio[4993]: GetManagedObjects() failed: org.freede>
тра 18 15:35:03 ubuntu pulseaudio[4993]: ALSA woke us up to write new data to t>
тра 18 15:35:03 ubuntu pulseaudio[4993]: Most likely this is a bug in the ALSA >
тра 18 15:35:03 ubuntu pulseaudio[4993]: We were woken up with POLLOUT set -- h>
тра 18 19:09:49 ubuntu kernel: e1000 0000:00:03.0 enp0s3: Reset adapter
тра 22 06:06:14 ubuntu kernel: e1000 0000:00:03.0 enp0s3: Reset adapter

# 3.ubuntu@ubuntu:/var/log$ sudo journalctl -u cron --since "1 hour ago"
тра 27 14:14:58 ubuntu systemd[1]: Stopping Regular background program processi>
тра 27 14:14:58 ubuntu systemd[1]: cron.service: Deactivated successfully.
тра 27 14:14:58 ubuntu systemd[1]: Stopped Regular background program processin>
тра 27 14:16:56 ubuntu systemd[1]: Started Regular background program processin>
тра 27 14:16:56 ubuntu cron[24769]: (CRON) INFO (pidfile fd = 3)
тра 27 14:16:56 ubuntu cron[24769]: (CRON) INFO (Skipping @reboot jobs -- not s>
тра 27 14:17:01 ubuntu CRON[24772]: pam_unix(cron:session): session opened for >
тра 27 14:17:01 ubuntu CRON[24773]: (root) CMD (   cd / && run-parts --report />
тра 27 14:17:01 ubuntu CRON[24772]: pam_unix(cron:session): session closed for >
тра 27 14:30:01 ubuntu CRON[24999]: pam_unix(cron:session): session opened for >
тра 27 14:30:01 ubuntu CRON[25000]: (root) CMD ([ -x /etc/init.d/anacron ] && i>
тра 27 14:30:01 ubuntu CRON[24999]: pam_unix(cron:session): session closed for >


# Завдання 4
# 1.ubuntu@ubuntu:/var/log$ cd ~
ubuntu@ubuntu:~$ nano myscript.sh


#!/bin/bash

while true
do
	date >> ~/mylog.txt
	sleep 1
done


ubuntu@ubuntu:~$ chmod +x myscript.sh
ubuntu@ubuntu:~$ ./myscript.sh
^C
ubuntu@ubuntu:~$ cat ~/mylog.txt
середа, 27 травня 2026 14:59:52 +0000
середа, 27 травня 2026 14:59:53 +0000
середа, 27 травня 2026 14:59:54 +0000
середа, 27 травня 2026 14:59:55 +0000
середа, 27 травня 2026 15:02:14 +0000
середа, 27 травня 2026 15:02:15 +0000
середа, 27 травня 2026 15:02:16 +0000
середа, 27 травня 2026 15:02:17 +0000

# 2.ubuntu@ubuntu:~$ sudo nano /etc/systemd/system/myscript.service
[Unit]
Description=My Date Logger Script
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu
ExecStart=/home/ubuntu/myscript.sh
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target

# 3. ubuntu@ubuntu:~$ sudo systemctl daemon-reload
ubuntu@ubuntu:~$ sudo systemctl start myscript
ubuntu@ubuntu:~$ systemctl status myscript
● myscript.service - My Date Logger Script
     Loaded: loaded (/etc/systemd/system/myscript.service; disabled; vendor pre>
     Active: active (running) since Wed 2026-05-27 15:44:59 UTC; 27s ago
   Main PID: 26363 (myscript.sh)
      Tasks: 2 (limit: 4522)
     Memory: 532.0K
        CPU: 225ms
     CGroup: /system.slice/myscript.service
             ├─26363 /bin/bash /home/ubuntu/myscript.sh
             └─26479 sleep 1

тра 27 15:44:59 ubuntu systemd[1]: Started My Date Logger Script.
ubuntu@ubuntu:~$ sudo systemctl enable myscript
Created symlink /etc/systemd/system/multi-user.target.wants/myscript.service → /etc/systemd/system/myscript.service.

# 4.ubuntu@ubuntu:~$ cat ~/mylog.txt
середа, 27 травня 2026 14:59:52 +0000
середа, 27 травня 2026 14:59:53 +0000
середа, 27 травня 2026 14:59:54 +0000
середа, 27 травня 2026 14:59:55 +0000
середа, 27 травня 2026 15:02:14 +0000
середа, 27 травня 2026 15:02:15 +0000
середа, 27 травня 2026 15:02:16 +0000
середа, 27 травня 2026 15:02:17 +0000
середа, 27 травня 2026 15:44:59 +0000
середа, 27 травня 2026 15:45:00 +0000
середа, 27 травня 2026 15:45:01 +0000
середа, 27 травня 2026 15:45:03 +0000
середа, 27 травня 2026 15:45:04 +0000
середа, 27 травня 2026 15:45:05 +0000
середа, 27 травня 2026 15:45:06 +0000
середа, 27 травня 2026 15:45:07 +0000
середа, 27 травня 2026 15:45:08 +0000
середа, 27 травня 2026 15:45:09 +0000
середа, 27 травня 2026 15:45:10 +0000
середа, 27 травня 2026 15:45:11 +0000
середа, 27 травня 2026 15:45:12 +0000
середа, 27 травня 2026 15:45:13 +0000
середа, 27 травня 2026 15:45:14 +0000
середа, 27 травня 2026 15:45:15 +0000
середа, 27 травня 2026 15:45:16 +0000
 
ubuntu@ubuntu:~$ tail -f ~/mylog.txt
середа, 27 травня 2026 15:50:35 +0000
середа, 27 травня 2026 15:50:37 +0000
середа, 27 травня 2026 15:50:38 +0000
середа, 27 травня 2026 15:50:39 +0000
середа, 27 травня 2026 15:50:40 +0000
середа, 27 травня 2026 15:50:41 +0000
середа, 27 травня 2026 15:50:42 +0000
середа, 27 травня 2026 15:50:43 +0000
середа, 27 травня 2026 15:50:44 +0000
середа, 27 травня 2026 15:50:46 +0000
середа, 27 травня 2026 15:50:47 +0000
середа, 27 травня 2026 15:50:48 +0000
середа, 27 травня 2026 15:50:49 +0000
середа, 27 травня 2026 15:50:50 +0000
середа, 27 травня 2026 15:50:52 +0000
середа, 27 травня 2026 15:50:53 +0000

