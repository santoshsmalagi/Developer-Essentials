# SSH Key Authentication: 
#### Windows + VS Code to a Linux VM  

Dec 2, 2026 · @Santosh S Malagi

This tutorial sets up key-based SSH from a Windows PC running VS Code Remote-SSH to a hosted Linux VM. The examples use the alias `myvm`, the user `youruser` and the address `203.0.113.10`; replace them with your own.

## 1. What SSH is and why you need it

SSH (Secure Shell) is the standard way to log in to and work on a computer somewhere else, over a network you don't trust. It encrypts everything between your PC and the server: commands, output, file transfers and logins.

It also verifies both ends. You prove to the server who you are, and the server proves to you that it is the real machine and not an impostor.

You need it whenever the computer you work on is remote: a hosted VM, a cloud server, a lab machine. VS Code Remote-SSH is built on it. The editor runs on Windows, while files, terminals and builds run on the VM through one SSH connection.

SSH can log you in with a password, but this tutorial uses a key pair instead. Nothing guessable crosses the network, password-guessing attacks stop working once passwords are switched off, and you connect without typing a password each time.

## 2. Key concepts

An SSH login uses two separate key pairs: **your user key**, which proves you to the server, and **the server's host key**, which proves the server to you.

### 2.1 Public and private keys

A key pair is two linked files created together by `ssh-keygen`. The **private key** can produce signatures. The **public key** can only check them.

Nobody can work out the private key from the public key, so the public key is safe to share. The private key stays on your PC and never goes anywhere else. Whoever holds a copy of it can log in as you.

### 2.2 Passphrase

A passphrase encrypts the private key file on disk. If someone copies the file, it is useless to them without the passphrase.

The passphrase never goes to the server; it only unlocks the key on your PC. The Windows `ssh-agent` can hold the unlocked key, so you type the passphrase once instead of on every connection.

### 2.3 `~/.ssh/authorized_keys` (on the server)

`authorized_keys` is a plain text file in the home folder of the Linux account you log in as. Each line is one public key that is allowed to log in to that account:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI...(long base64 string)... my-windows-pc
```

A line has three parts: the key type, the key itself, and a comment (the `-C` text you gave `ssh-keygen`). Adding a line grants that key access; deleting the line revokes it. One line per client PC is normal.

The server ignores the file if its permissions are too loose. `~/.ssh` must be `700`, `authorized_keys` must be `600`, and both must be owned by that user.

### 2.4 Host key and `known_hosts`

The server has its own key pair, the **host key**. The VM generates it automatically on first boot and keeps it under `/etc/ssh/`.

> **"Host key" and "the remote host's public key" usually mean the same thing:** the public half of the server's host key pair, `/etc/ssh/ssh_host_ed25519_key.pub`. Its private half, `/etc/ssh/ssh_host_ed25519_key`, never leaves the server.

On your first connection, SSH saves the host's public key in `known_hosts` on your PC. On every later connection, it checks that the server still holds the matching private host key and warns loudly if the key has changed.

Don't mix up the two public keys. The one **you put on** the server, in `authorized_keys`, is yours and identifies you. The host key is the server's and identifies the server.

### 2.5 SSH config on the client

`C:\Users\<you>\.ssh\config` is a text file on your PC with named `Host` entries. Each entry bundles an address, a username, a port and a key file under a short alias.

With it, `ssh myvm` connects without any extra options, and VS Code Remote-SSH lists `myvm` as a host you can pick. Part 3 of the setup explains each setting.

## 3. Where each file lives

Each machine keeps its own private key and a copy of the other side's public key. No private key ever crosses the network.

| File | Location | Machine |
| --- | --- | --- |
| Private key | `C:\Users\<you>\.ssh\myvm_ed25519` | 🪟 Windows only |
| Public key (original) | `C:\Users\<you>\.ssh\myvm_ed25519.pub` | 🪟 Windows |
| Public key (installed) | `~/.ssh/authorized_keys` | 🐧 Linux VM |
| SSH client config | `C:\Users\<you>\.ssh\config` | 🪟 Windows |
| SSH server config | `/etc/ssh/sshd_config` | 🐧 Linux VM |
| Host private key | `/etc/ssh/ssh_host_ed25519_key` | 🐧 Linux VM only |
| Host public key (original) | `/etc/ssh/ssh_host_ed25519_key.pub` | 🐧 Linux VM |
| Host public key (saved copy) | `C:\Users\<you>\.ssh\known_hosts` | 🪟 Windows |

The diagram shows the two key pairs and which way each public key travels. Private keys have a red border.

```mermaid
flowchart LR
    subgraph WIN["🪟 Windows PC (client)"]
        CFG["SSH client config<br/>C:\Users\you\.ssh\config"]
        UPRIV["Your PRIVATE key<br/>C:\Users\you\.ssh\myvm_ed25519"]
        UPUB["Your public key<br/>C:\Users\you\.ssh\myvm_ed25519.pub"]
        KH["known_hosts<br/>C:\Users\you\.ssh\known_hosts"]
    end

    subgraph VM["🐧 Linux VM (server)"]
        AK["authorized_keys<br/>~/.ssh/authorized_keys"]
        HPUB["Host public key<br/>/etc/ssh/ssh_host_ed25519_key.pub"]
        HPRIV["Host PRIVATE key<br/>/etc/ssh/ssh_host_ed25519_key"]
        SCFG["SSH server config<br/>/etc/ssh/sshd_config"]
    end

    CFG -->|"IdentityFile<br/>points to"| UPRIV
    UPRIV -.-|"your<br/>key pair"| UPUB
    UPUB -->|"copied once<br/>(setup part 2)"| AK
    KH ---|"copy saved on<br/>first connect"| HPUB
    HPUB -.-|"host<br/>key pair"| HPRIV
    AK ~~~ SCFG

    classDef secret stroke:#c0392b,stroke-width:3px
    class UPRIV,HPRIV secret
```

Dotted lines join the two halves of a key pair. Solid lines show a public key copied to the other machine, or the config pointing at the key it uses.

## 4. Setting up the connection

The setup has four parts, and only part 2 touches the VM. Every command block is labelled with where it runs: **🪟 WINDOWS** (PowerShell on your PC), **🐧 LINUX VM** (bash on the server) or **🧩 VS CODE**.

```mermaid
flowchart TB
    subgraph WIN["🪟 Windows PC"]
        P1["1. Create a key pair<br/>ssh-keygen"]
        P3["3. Add a Host entry<br/>~/.ssh/config"]
        T["Test<br/>ssh myvm"]
        P4["4. Point VS Code at the entry<br/>Remote-SSH: Connect to Host"]
    end
    subgraph VM["🐧 Linux VM"]
        P2["2. Public key added to<br/>~/.ssh/authorized_keys"]
    end
    P1 -->|"copy the .pub file"| P2
    P2 --> P3
    P3 --> T
    T --> P4
```

### Part 1: Create a key pair on your PC

Generate the keys on Windows, so the private key is created where it will stay.

**🪟 WINDOWS**

```powershell
ssh -V                                   # confirms the OpenSSH client is installed
mkdir $env:USERPROFILE\.ssh -Force
ssh-keygen -t ed25519 -C "my-windows-pc" -f $env:USERPROFILE\.ssh\myvm_ed25519
```

- `-t ed25519` picks a modern, short, fast key type. Use `-t rsa -b 4096` only if the server is too old for Ed25519.
- `-C` is a comment that labels the key in `authorized_keys`.
- `-f` sets the file name. You get `myvm_ed25519` (private) and `myvm_ed25519.pub` (public).
- Enter a passphrase when asked.

If `ssh -V` is not recognised, install the client from an **admin** PowerShell: `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`.

### Part 2: Put the public key on the server

The goal is one new line in `~/.ssh/authorized_keys` for the account you will log in as. Use one of the two options.

**Option A: the VM still accepts password logins**

**🪟 WINDOWS** (runs on your PC, logs in to the VM and does the setup there)

```powershell
type $env:USERPROFILE\.ssh\myvm_ed25519.pub | ssh youruser@203.0.113.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**Option B: the VM only accepts keys (use your provider's web console)**

**🪟 WINDOWS**: copy the public key to the clipboard.

```powershell
Get-Content $env:USERPROFILE\.ssh\myvm_ed25519.pub | Set-Clipboard
```

**🐧 LINUX VM**: in the console, logged in as the user you will connect as.

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys        # paste the key as ONE line, then Ctrl+O, Enter, Ctrl+X
chmod 600 ~/.ssh/authorized_keys
```

Many providers also have an "SSH keys" setting where you can paste the public key instead.

### Part 3: Add a Host entry to your SSH config

**🧩 VS CODE** (the file is on Windows): press **F1**, run **Remote-SSH: Open SSH Configuration File...** and pick `C:\Users\<you>\.ssh\config`. Add:

```text
Host myvm
    HostName 203.0.113.10
    User youruser
    Port 22
    IdentityFile ~/.ssh/myvm_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
```

| Setting | What it does |
| --- | --- |
| `Host` | The alias you type (`ssh myvm`) and pick in VS Code |
| `HostName` | The VM's real IP address or DNS name |
| `User` | The Linux account whose `authorized_keys` holds your key |
| `Port` | The SSH port on the VM, 22 unless changed |
| `IdentityFile` | Path to your private key; `~` means `C:\Users\<you>` on Windows |
| `IdentitiesOnly` | Offers only this key, avoiding "Too many authentication failures" |
| `ServerAliveInterval` | Sends a keep-alive every 60 seconds so idle sessions don't drop |

Test it before opening VS Code; errors are easier to read in a terminal.

**🪟 WINDOWS**

```powershell
ssh myvm          # add -v to see which key is offered and why it fails
```

The first time, SSH shows the VM's host key fingerprint and asks whether to trust it. To check that it is really your VM, compare it with the server's own fingerprint:

**🐧 LINUX VM** (through the provider's console)

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### Part 4: Point VS Code at the entry

**🧩 VS CODE**

1. Install the **Remote - SSH** extension (publisher: Microsoft).
2. Press **F1** and run **Remote-SSH: Connect to Host...**, or use the Remote Explorer sidebar.
3. Pick **myvm**, and choose **Linux** if asked for the platform.
4. Wait while VS Code installs its server into `~/.vscode-server` on the VM; this happens on the first connection only.
5. Use **File > Open Folder** to open a folder on the VM.

## 5. What happens when you connect

Every connection runs two checks in order. First the server proves who it is with its host key; then you prove who you are with your key pair.

```mermaid
sequenceDiagram
    participant W as 🪟 Windows PC (ssh or VS Code)
    participant V as 🐧 Linux VM (sshd)

    rect rgba(127, 127, 127, 0.12)
    Note over W,V: Check 1 - the server proves who it is (host key)
    W->>V: Connect to port 22
    V->>W: Host public key + signature made with the host PRIVATE key
    W->>W: Is this host key in known_hosts, and does the signature check out?
    Note over W: First connection only - you are asked to trust the key, then it is saved
    end

    rect rgba(127, 127, 127, 0.12)
    Note over W,V: Check 2 - you prove who you are (your key)
    W->>V: Log me in as youruser with this public key
    V->>V: Is this key in ~/.ssh/authorized_keys?
    V-->>W: Yes - prove you hold the matching private key
    W->>W: Unlock the private key (passphrase or ssh-agent) and sign data unique to this session
    W->>V: Signature
    V->>V: Check the signature with the public key on file
    V-->>W: Access granted - shell or VS Code Server starts
    end
```

Check 2, step by step:

1. Your Windows PC tells the server which public key it wants to use.
2. The server checks whether that key is in `~/.ssh/authorized_keys`.
3. Your PC uses the private key to sign a piece of data that is unique to this connection.
4. The server checks that signature with the public key it has on file. A valid signature means the other end holds the matching private key, so you're let in.

### 5.1 A new signature on every connection

> **Every time you connect, your PC signs fresh data with your private key, and the server verifies that signature with your public key.** Nothing from an earlier login is reused.

```mermaid
flowchart LR
    subgraph WIN["🪟 Windows PC"]
        D1["Session data<br/>(new for every connection)"] --> S["Sign with your<br/>PRIVATE key"]
        S --> SIG["Signature"]
    end
    subgraph VM["🐧 Linux VM"]
        D2["The same session data<br/>(the server knows it too)"] --> V["Verify with your public key<br/>from authorized_keys"]
        V -->|"valid"| OK["Logged in"]
        V -->|"invalid"| NO["Rejected"]
    end
    SIG -->|"only the signature<br/>crosses the network"| V

    classDef secret stroke:#c0392b,stroke-width:3px
    class S secret
```

A common misconception is that the server compares your signature with a stored "public signature". It doesn't. How it actually works:

- **The public key is not a signature.** It is the tool for checking signatures made by the matching private key.
- **The server never makes a signature to compare against.** It can't, because only the private key can sign. Instead it runs a verify step on three inputs: the session data, your signature and your public key. The result is simply valid or invalid.
- **The signed data changes every time.** It includes an identifier from this connection's key exchange that both sides know, so each login's signature is different and a recorded one can't be replayed.
- **Only the signature crosses the network.** The private key and the passphrase never leave your PC.

## 6. Troubleshooting and hardening

Most failures come down to file permissions, the wrong `User`, or a closed port 22. Run `ssh -v myvm` on Windows first; its output names the problem.

| Symptom | Where to fix | Fix |
| --- | --- | --- |
| `ssh` is not recognised | 🪟 Windows (admin) | `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0` |
| "UNPROTECTED PRIVATE KEY FILE" | 🪟 Windows | `icacls $key /inheritance:r`, then `icacls $key /grant:r "$($env:USERNAME):(R)"`, with `$key` set to the key's path |
| Still asks for a password, or "Permission denied (publickey)" | 🐧 Linux VM | `chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/authorized_keys`, `chmod go-w ~`; check `User` matches; read `sudo journalctl -u ssh -e` (`-u sshd` on RHEL-family) |
| Connection times out | Provider dashboard, 🐧 Linux VM | Open TCP 22 in the provider's firewall or security group; `sudo ufw allow OpenSSH` if ufw is on |
| "REMOTE HOST IDENTIFICATION HAS CHANGED" | 🪟 Windows | Only if you rebuilt the VM: `ssh-keygen -R 203.0.113.10`, then connect again. Otherwise stop and investigate |
| VS Code hangs on "Setting up SSH host" | 🧩 VS Code, 🐧 Linux VM | Set `"remote.SSH.showLoginTerminal": true` to see prompts; delete `~/.vscode-server` on the VM and retry |

### 6.1 Type the passphrase once

**🪟 WINDOWS** (admin PowerShell, one time)

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

**🪟 WINDOWS** (normal PowerShell)

```powershell
ssh-add $env:USERPROFILE\.ssh\myvm_ed25519
```

The Windows agent keeps the key across reboots, so VS Code stops asking for the passphrase.

### 6.2 Turn off password logins

Do this only after key login works. Keep your current session open and test from a new window before you close it.

**🐧 LINUX VM**

```bash
sudo nano /etc/ssh/sshd_config                                # set: PasswordAuthentication no
sudo grep -r PasswordAuthentication /etc/ssh/sshd_config.d/   # a "yes" here overrides the main file; change it to "no"
sudo sshd -t && sudo systemctl restart ssh                     # service is "sshd" on RHEL, Fedora, Rocky
```
