  **Task 1-** First we needed to join the room and deploy the machine as well as the attackbox. We then needed to scan the ip with nmap to answer 1 question to proceed. A1: 7

  **Task 2-** We then needed to use Samba enumeration to answer 4 questions.
1. nmap -p 445 --script=smb-enum-shares.nse,smb-enum-users.nse 10.10.34.21    A: 3
2. smbclient //10.10.34.21/anonymous    A: log.txt
3. smbget -R smb://10.10.34.21/anonymous   A: 21
4. nmap -p 111 --script=nfs-ls,nfs-statfs,nfs-showmount 10.10.34.21   A:/var

  **Task 3-** For this task we needed to use ProFtpd and enumeration to answer 3 questions.
1. nc 10.10.34.21 21   A: 1.3.5
2. searchsploit proftpd 1.3.5   A: 4
3. mkdir /mnt/kenobiNFS
   mount machine_ip:/var /mnt/kenobiNFS   >A: d0b0f3f53b6caa532a83915e19224899
   ls -la /mnt/kenobiNFS

**Task 4-** For this task we needed to run an enumeration (find / -perm -u=s -type f 2>/dev/null) and answer 2 questions as well as a third using the skills we learned in the room. A1: /usr/bin/menu    A2: 3    A3: 177b3cd8562289f37382721c28381f02

That concludes this room. I 