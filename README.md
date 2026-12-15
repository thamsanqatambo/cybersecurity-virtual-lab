# Cybersecurity Virtual Lab

This lab uses Kali Linux as an administrative and assessment workstation and Ubuntu Server as the system under review. Both run in VirtualBox on Windows. The lab covers network discovery, SSH administration, service exposure, firewall rules, and a local configuration audit.

The recorded lab run used Kali Linux 2026.3 and Ubuntu Server 26.04.1 LTS. The lab network used Kali at `192.168.77.10` and Ubuntu at `192.168.77.20`.

## 1. Install VirtualBox and create the VMs

1. Open Windows Task Manager, go to Performance > CPU, and check that Virtualization says Enabled. Install the [VirtualBox Windows host package](https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html). If virtualization is disabled, enable it in your computer's UEFI setup before trying to boot a VM.
2. Download the [Kali prebuilt VirtualBox image](https://www.kali.org/get-kali/#kali-virtual-machines). Compare its SHA-256 checksum with Kali's published value, extract the archive with 7-Zip, and select Machine > Add in VirtualBox. Open the extracted .vbox file. Start Kali, sign in using the prebuilt image's initial kali account and password, then run **passwd** to choose a new password.
3. Download the [Ubuntu Server 24.04 LTS image for amd64](https://releases.ubuntu.com/24.04/). Compare its checksum with Ubuntu's SHA256SUMS file. In VirtualBox, select New, attach the ISO, choose manual installation if offered, and name the VM Ubuntu Security Lab. Start with 2 virtual CPUs, 2 GB RAM, and a new 25 GB or larger virtual disk. Use the virtual disk offered by the installer, create the user **labadmin** and hostname **ubuntu-lab**, and select Install OpenSSH server. Restart and sign in at the Ubuntu console. If it starts the installer again, eject the ISO from the VM's optical drive and reboot.
4. Set Kali to 2 virtual CPUs and around 2 GB RAM if it runs comfortably with Ubuntu. Keep Adapter 1 set to NAT on both VMs while downloading packages. NAT gives each guest outbound internet access for updates.

In Windows PowerShell, use this command to calculate the checksum of each downloaded file. Replace the quoted path with the actual file path.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\path\to\downloaded-file'
~~~

In Ubuntu, update installed packages and install the lab tools.

~~~bash
sudo apt update
sudo apt upgrade
sudo apt install openssh-server ufw lynis python3
~~~

In Kali, run **nmap --version**. If it is missing, install it while NAT is available.

~~~bash
sudo apt update
sudo apt install nmap
~~~

Restart Ubuntu if its update requests a reboot. Shut down both guests from their consoles with **sudo poweroff**. In VirtualBox, take a snapshot of Ubuntu named **Before hardening**. You can restore this snapshot if you need to repeat the exercise.

## 2. Put both VMs on a private lab network

In each VM's VirtualBox settings, change Network > Adapter 1 > Attached to to **Internal Network**. Give both adapters the name **cyberlab**, leave **Cable Connected** selected, and keep the other adapters disabled. Start both VMs. This network connects the two guests on the same host without giving them a path to the physical network.

Use **ip -br link** in each VM to identify its Ethernet interface. Replace **enp0s3** in the Ubuntu commands and **eth0** in the Kali commands if your interface has a different name.

Ubuntu console:

~~~bash
sudo ip link set dev enp0s3 up
sudo ip address add 192.168.77.20/24 dev enp0s3
ip -br address
~~~

Kali terminal:

~~~bash
sudo ip link set dev eth0 up
sudo ip address add 192.168.77.10/24 dev eth0
ip -br address
ping -c 3 192.168.77.20
ip neigh show 192.168.77.20
~~~

Both addresses belong to 192.168.77.0/24, so the guests can communicate directly. This lab needs no gateway. The **ip address add** commands are temporary. Reapply them after a reboot if needed. If ping fails, check that both adapters use the exact same Internal Network name and that each IP appears on the correct interface. **ip neigh** shows the neighbor entry learned for Ubuntu.

## 3. Capture the baseline

On the Ubuntu console, record the active listening services, firewall status, and effective SSH settings. **ss** shows what Ubuntu listens on locally. **sshd -T** shows the effective defaults and settings after loading configuration files.

~~~bash
sudo ss -lntp
sudo ufw status verbose
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) '
sudo lynis audit system
sudo cp /var/log/lynis-report.dat "$HOME/lynis-before.dat"
~~~

Read the Lynis summary and record the specific recommendations relevant to this lab. Some suggestions concern controls outside this exercise. The report can contain host details, so retain it locally and publish a short summary.

On Ubuntu, in a separate console terminal or TTY, run a temporary HTTP service with a harmless test page. Leave this process open until the firewall retest.

~~~bash
mkdir -p "$HOME/cyberlab-demo"
printf 'Cybersecurity virtual lab demo\n' > "$HOME/cyberlab-demo/index.html"
python3 -m http.server 8080 --bind 192.168.77.20 --directory "$HOME/cyberlab-demo"
~~~

From Kali, record whether ports 22 and 8080 are reachable before applying the firewall rules. Use the lab VM's exact address.

~~~bash
nmap -sT -p 22,8080 192.168.77.20
~~~

Port 22 is SSH. Port 8080 is the deliberately started demonstration service. An open port means Kali can connect to a listening service. Record the real output and mark the HTTP listener as a simulated finding. If 8080 is already filtered, document its actual baseline and check the Ubuntu firewall and listener before moving on.

## 4. Set up and verify SSH key authentication

On Ubuntu, run **sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub**. On the first SSH connection from Kali, compare the displayed fingerprint with Ubuntu's console output before accepting it. The host key identifies the server. The user key you create on Kali identifies you to the server.

On Kali:

~~~bash
ssh -o HostKeyAlgorithms=ssh-ed25519 labadmin@192.168.77.20
exit
ssh-keygen -t ed25519 -f "$HOME/.ssh/cyberlab_ed25519" -C cyberlab-kali
ssh-copy-id -i "$HOME/.ssh/cyberlab_ed25519.pub" labadmin@192.168.77.20
ssh -i "$HOME/.ssh/cyberlab_ed25519" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey labadmin@192.168.77.20
~~~

Use the Ubuntu account password for the initial login and key copy. Set a passphrase on the new private key. After key login succeeds, run **whoami** and **hostname** to confirm you are on Ubuntu. Keep the working SSH session open and use the Ubuntu console for changes. If the Ubuntu installer already disabled password login, use the Ubuntu console to append the single public key line from Kali to **~/.ssh/authorized_keys** as labadmin, with **700** permissions on **~/.ssh** and **600** on **authorized_keys**. Record the password setting as already hardened.

## 5. Harden SSH and set firewall rules

At the Ubuntu console, create the SSH configuration snippet. **sshd -t** checks syntax. **sshd -T** lets you confirm the settings are effective before you reload the running service.

~~~bash
sudo tee /etc/ssh/sshd_config.d/00-cyberlab.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
EOF
sudo sshd -t
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) '
~~~

Verify the three login restrictions show **no** and public key authentication shows **yes**. If the syntax check succeeds and the values match, run **sudo systemctl reload ssh**. Open a new key-based session from Kali using the last command from step 4. From another Kali terminal, test whether the server offers password or keyboard-interactive authentication.

~~~bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive -o BatchMode=yes labadmin@192.168.77.20
~~~

Expect a permission error with **publickey** as the offered authentication method. Confirm a separate key-based login still succeeds. If a change blocks your connection, use the Ubuntu console to correct the snippet, validate it again, and reload SSH.

At the Ubuntu console, allow SSH from Kali's lab IP before enabling UFW. The default inbound policy blocks other incoming connections, including the demo service.

~~~bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.77.10 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
~~~

These rules assume a fresh VM with no existing broad allow rule. If **ufw status** lists an existing general SSH rule, review and remove that broad rule if it applies to this lab before verifying the source restriction.

## 6. Verify and document the results

1. While the Python demo service is still running, rerun **nmap -sT -p 22,8080 192.168.77.20** from Kali. Expect SSH to remain open from Kali and 8080 to show as filtered. On Ubuntu, **sudo ss -lntp** should still show 8080 listening. Together, those observations distinguish the firewall blocking access from the service having stopped.
2. From Kali, confirm a fresh key-based SSH session works and rerun the password-authentication check.
3. Stop the HTTP server with Ctrl+C in its Ubuntu terminal. Run **sudo ss -lntp** again and confirm port 8080 is no longer listening locally.
4. Run **sudo lynis audit system** again on Ubuntu and compare its relevant recommendations to the first run. Use **sudo journalctl -u ssh -n 20 --no-pager** to review SSH connection logs. Save short excerpts you can safely share.

### Observed results

| Check | Before | After | Evidence |
| --- | --- | --- | --- |
| Kali connectivity and SSH access | Three ping replies with 0% packet loss. SSH returned `labadmin` and `ubuntu-lab`. | A fresh key-based SSH connection from Kali ran a command on Ubuntu with UFW active. | Ping, SSH session and remote `ss` output |
| Password authentication | `passwordauthentication yes` | `passwordauthentication no` and `kbdinteractiveauthentication no` after validation. A fresh key login worked, and a connection with public-key authentication disabled on the client returned `Permission denied (publickey)`. | Effective SSH settings and both client-side authentication tests |
| Direct root SSH access | `permitrootlogin prohibit-password` | `permitrootlogin no` | Effective SSH settings |
| Inbound firewall rules | UFW inactive | UFW active. Default deny incoming, allow outgoing. TCP port 22 allowed from `192.168.77.10`. | `ufw status verbose` and fresh SSH session |
| Simulated HTTP exposure | Nmap reported 8080 closed in the initial scan. | Nmap reported 8080 filtered from Kali. Ubuntu reported `LISTEN` on `192.168.77.20:8080` with the demo service running. Port 22 remained open from Kali. | Nmap TCP connect scan and remote `ss` output |
| Local configuration audit | No pre-change Lynis score recorded | Lynis 3.1.6 ran 257 tests, reported a hardening index of 64, and detected the firewall. | Post-hardening `lynis audit system` summary |

The initial Nmap scan showed port 8080 closed. The firewall test then confirmed that the lab client saw 8080 as filtered while Ubuntu had an active listener. The two observations together distinguish a running service blocked by the firewall from a port with no service listening.

Selected terminal output from the lab:

~~~text
UFW: Status: active
UFW: 22/tcp  ALLOW IN  192.168.77.10
Ubuntu listener: 192.168.77.20:8080  LISTEN
Kali Nmap result: 22/tcp open, 8080/tcp filtered
SSH password-only retest: Permission denied (publickey).
Lynis: Hardening index: 64. Tests performed: 257. Firewall detected.
~~~

Lynis did not detect intrusion software or a malware scanner. It also reported that its end-of-life database had no entry for this Ubuntu release. The index records a single post-hardening audit, so improvement is documented through the individual SSH and firewall tests.

## 7. Publish the project on GitHub

1. Keep VM images, private keys, passwords, and raw audit logs outside the repository.
2. In GitHub, [create a repository](https://github.com/new) under your account called **cybersecurity-virtual-lab**. Choose Public if you want recruiters to open it directly. Leave the GitHub README, .gitignore, and license options unchecked so the remote is empty.
3. In Windows PowerShell, open the folder with this README. If the folder is not already a repository, run **git init -b main**. Review the staged files before committing.

~~~powershell
git add -- README.md .gitignore
git diff --cached
git commit -m "Document cybersecurity virtual lab"
git remote add origin https://github.com/thamsanqatambo/cybersecurity-virtual-lab.git
git push -u origin main
~~~

Use your own verified GitHub remote if the account or repository name differs. If an origin already exists, review it with **git remote -v** before adding or changing it. Complete GitHub sign-in in the browser if Git prompts you. Open the repository page and confirm the README and results are visible. Use that page URL in your résumé.

## References

- [VirtualBox networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- [Import a prebuilt Kali image](https://www.kali.org/docs/virtualization/import-premade-virtualbox/)
- [Ubuntu OpenSSH documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu firewall documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [Publishing an existing project on GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
