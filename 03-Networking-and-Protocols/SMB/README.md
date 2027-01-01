# SMB Enumeration in Active Directory


## 1-2 Discover SMB and netbios services

`└╼ANRx07$ nmap -Pn -vv -p 139,445 -sV $target`

```bash
PORT    STATE SERVICE      VERSION
139/tcp open  netbios-ssn  Microsoft Windows netbios-ssn
445/tcp open  microsoft-ds Windows Server
```

**139/tcp**: netbios session service, commonly associated with legacy smb communication

**445/tcp**: SMB directly over TCP

**-Pn**: skip host discovery phase

**-vv**: increase verbosity

**-p 139,445**: scan the specified ports

**-sV**: attempt service/version detection

<br>

## 2-1 specific scripts 

`└╼ANRx07$ nmap -Pn -p 445 --script smb-protocols,smb2-security-mode "$TARGET"`

```bash
| smb2-security-mode:
|   3:1:1:
|_    Message signing enabled but not required
```

for example this result refers to that `message signing enabled ... `, this information is important in `security assesment` but not a proof on its own of that an `NTLM Relay`  attack possible    

## ADDITIONALY : 
`└╼ANRx07$ nxc smb "$TARGET" -u "$user" -p 'PASSWORD' --shares`

## 2-2 nmap smb scripts

`smb-protocols`	identifies supported smb protocol versions
```bash
nmap -Pn -p 445 --script smb-protocols $target
```
<br>

`smb2-security-mode`: checks smb signing configuration
```bash
nmap -Pn -p 445 --script smb2-security-mode $target
```
<br>

`smb-os-discovery`	: attempts to identify the operating system, hostname, domain, and system time
```bash
nmap -Pn -p 445 --script smb-os-discovery $target
```
<br>

`smb-enum-shares`	: enumerates available smb shares
```bash
nmap -Pn -p 445 --script smb-enum-shares $target
```
<br>

`smb-enum-users`	: attempts to enumerate domain or local users
```bash
nmap -Pn -p 445 --script smb-enum-users $target
```
<br>

`smb-enum-domains`	: attempts to enumerate windows domains and related information
```bash
nmap -Pn -p 445 --script smb-enum-domains $target
```
<br>

`smb-enum-groups`	: attempts to enumerate groups
```bash
nmap -Pn -p 445 --script smb-enum-groups $target
```
<br>

`smb-enum-services`
```bash
nmap -Pn -p 445 --script smb-enum-services "$target"
```
<br>

`smb2-capabilities`	: identifies smb2/smb3 capabilities supported by the server
```bash
nmap -Pn -p 445 --script smb2-capabilities $target
```
<br>

**remember / note** : start with `smb-protocols`, `smb2-security-mode`, `smb-os-discovery`, and `smb-enum-shares`, some enumeration scripts require authentication or specific permissions, so a lack of results does not necessarily mean the information does not exist


## 3 - Host and domain enumeration

`└╼ANRx07$ nxc smb $target`

This command attempts to connect to smb without supplying credentials and collect available host information

hostname + domain + windows server

example result :
```bash
SMB  10.10.10.10  445  DC01  [*] Windows Server ... (name:DC01) (domain:ANR.LOCAL)
```
from this output, we may identify:

**Hostname**: DC01,
**Domain**: ANR.LOCAL,
**Operating system**: Windows Server, if reported.

*Note*: a hostname such as `DC01` does not prove that the host is a domain controller, 
link the result with other evidence, such as LDAP and Kerberos services

<br>

## 4-1- SMB null session and sahres enumeration

`└╼ANRx07$ nxc smb "$target" -u '' -p ''`

`└╼ANRx07$ smbclient -N -L //$target`

`-u '' -p ''`: attempt authentication using empty username and password fields

`-N`: do not prompt for a password

`-L`: list available shares

**results** : 

1:`STATUS_LOGON_FAILURE`: The authentication attempt failed

2:`STATUS_ACCESS_DENIED`: The requested operation was denied

`└╼ANRx07$ nxc smb "$TARGET" -u "$user" -p 'PASSWORD' --shares`

3:`STATUS_SUCCESS`: null session success as an anonymous authentication/session: (here must read result and analyse the permissions and authentication)

<br>

for example here : (smb null session + listing sahres) 

```bash
└╼ANRx07$ smbclient -N -L //$target

	Sharename       Type      Comment
	---------       ----      -------
	ADMIN$          Disk      Remote Admin
	C$              Disk      Default share
	IPC$            IPC       Remote IPC
	NETLOGON        Disk      Logon server share 
	support-tools   Disk      support staff tools
	SYSVOL          Disk      Logon server share 
```
`ADMIN$`, `C$`: administrative shares that typically require elevated privileges to access

`IPC$`: used for inter-process communicationm, it is not a regular file share

`SYSVOL`: it may contain group policy files, configuration data and scripts

`NETLOGON`: may contain logon scripts and other domain related files

`support-tools`: a custom share name

this step helps identify available shares and determine which ones deserve further investigation

<br>

## 4-2- connecting to a specfic share, listing and retrieving files

depending on the last example result and after identifying an interesting share, attempt to connect and inspect its contents

```bash
└╼ANRx07$smbclient //$target/support-tools -N 
smb: \> ls
  .                                   D        0  Wed Jul 20 18:01:06 2022
  ..                                  D        0  Sat May 28 12:18:25 2022
  7-ZipPortable_21.07.paf.exe         A  2880728  Sat May 28 12:19:19 2022
  npp.8.4.1.portable.x64.zip          A  5439245  Sat May 28 12:19:55 2022
  putty.exe                           A  1273576  Sat May 28 12:20:06 2022
  SysinternalsSuite.zip               A 48102161  Sat May 28 12:19:31 2022
  UserInfo.exe.zip                    A   277499  Wed Jul 20 18:01:07 2022
  windirstat1_1_2_setup.exe           A    79171  Sat May 28 12:20:17 2022
  WiresharkPortable64_3.6.5.paf.exe      A 44398000  Sat May 28 12:19:43 2022

		4026367 blocks of size 4096. 968048 blocks available
smb: \> pwd
Current directory is \\10.129.230.181\support-tools\
smb: \> get UserInfo.exe.zip 
getting file \UserInfo.exe.zip of size 277499 as UserInfo.exe.zip (53.5 KiloBytes/sec) (average 53.5 KiloBytes/sec)
```

**analysing the files**, may contains some sensitive informations (`inforamtion disclosure`) (usernames and domain names, configuration files and scripts, credentials, authentication material, internal hostnames, software versions), like the prevouis example was for a machine where i found credenatials of a user then i used these credenatials in ldap enumeration 

etc ...

**Methodology**: discover - enumerate - validate access - inspect files - correlate findings - select the next step

<br>

## 5- additional smb enumeration

`smbmap -H $target`
useful for reviewing smb shares and accessible permissions

`enum4linux -a $target`
attempts multiple smb/netbios enumeration techniques

`rpcclient -U "" -N $target`
attempts an RPC connection using an empty username and no password, available information depends on server configuration and permissions

`nxc smb $target -u "$user" -p 'password' --shares`
use authorized credentials to enumerate shares and assess the permissions available to that account

<br>

**Testing write access**

only test write access where explicitly authorized, using a harmless test file

`smb: \> put test.txt`
successful upload confirms write access to that location under the current session context. It does not prove write access to other shares

<br>

## SMB Enumeration Checklist


-identify open smb ports: 139, 445

-identify supported smb protocols

-check smb signing configuration

-collect hostname, domain, operating system information

-test null session and guest access

-enumerate available shares

-validate read/write permissions

-inspect relevant files for information disclosure

-record findings and supporting evidence

-follow up the next step with ldap or other active directory enumeration depending on the result

<br>

## notes

share listing and file access are separate checks

anonymous access, guest access, and authenticated access are different contexts

smb signing configuration alone does not establish NTLM relay attack is possible


<br>

## 1-1 red team methodoly and minsdet 

the objective is to understand the attack surface, identify trust boundaries and access permissions, and determine how each finding may contribute to a potential attack path

#### questions to ask during this phase :

1. **port discovery**: is smb exposed? are ports 139 and 445 open? what does this tell me about the target?

2. **protocols**: which smb dialects are supported? is an older protocol enabled?

3. **smb signing**:	is signing enabled and required? what does this tell me about relay protections? what other conditions must i validate?

4. **host identification**: what is the hostname? which domain does it belong to? is there evidence that this host is a domain controller?

5. **anonymous access**: can i enumerate anything without credentials? which operations are permitted, and which are denied?

6. **share enumeration**: which shares are available? which ones look interesting based on their names and descriptions?

7. **share access**: can i connect to a specific share? can i list directories, read files, or write files?

8. **file analysis**:	could these files reveal usernames, credentials, internal hosts, scripts, or configuration details?

9. **correlation**:	can i validate a finding through ldap, Kerberos, or another service? does the evidence support my hypothesis?

10. **next step**: what is the most promising lead? what evidence do i have, and what should i test next?

