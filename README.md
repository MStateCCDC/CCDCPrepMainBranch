# CCDCPrepMainBranch
CCDC Prep for MState Moorhead

Windows Scripts
local-account-password-change.ps1
This Power Shell script changed local Windows account passwords.

create-dns-records.ps1
This Power Shell script creates and populates an Active Directory DNS

time-sync.bat
This Windows batch file sets the time servers to be used by Windows

6_ad_logon01_mait.pst
This Power Shell script creates Active Directory Logons, groups and group membership from a csv file.

Linux Scripts
create_logins.sh
This BASH shell script creates logins from a csv file.

delete_logins.sh
This BASH shell script deletes logins found in a csv file.

password_albatross.sh
This BASH shell script changes the password for several Linux accounts. Everything is hard coded.

auditd-log-search.sh
This BASH shell script searches the Linux auditd logs. Everything is hard coded.

journalctl-log-search.sh
This BASH shell script searches the Linux journalctl logs. Everything is hard coded.

messages-log-search.sh
This BASH shell script searches the Linux messages log file. Everything is hard coded.

chrony.conf
This is an AI generated list of all chrony.conf options. An example of serving time is included in the example.

ntp.conf
This is an AI generated list of all ntp.conf options. An example of serving time is included in the example.

powershell-all-domain-gpo-default.txt
This is an untested PowerShell script to reset all Domain GPO to Windows default.

powershell-all-local-gpo-default.txt
This is an untested PowerShell script to reset all Local GPO to Windows default.

powershell-selected-gpo-backup.txt
This is an untested PowerShell script to list all Domain GPO and backup the selected GPO.

powershell-selected-gpo-restore.txt
This is an untested PowerShell script to restore a Domain GPO from backup.
