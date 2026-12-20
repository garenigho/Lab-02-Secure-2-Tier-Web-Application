[![Watch the Architecture Walkthrough on Loom](https://img.shields.io/badge/Watch%20Walkthrough-Loom-2496ED?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/c7eca987471a41da9490fce902a2babf)
# Lab 02 — Building a Secure 2-Tier Web Application
 
**Azure Virtual Network · Subnet Segmentation · Network Security Groups · IaaS · Linux VMs · SSH**
 
Builds a classic IaaS two-tier architecture: a **public** subnet holding a web server and a **private** subnet holding a database server. Network Security Groups (NSGs) and the absence of a public IP keep the database off the internet, reachable only from the web tier.
 
| | |
|---|---|
| **Author** | Garen Igho |
| **Estimated time** | 60 minutes |
| **Region** | East US |
| **Cost** | Low — two `Standard_B1s` VMs and one Standard public IP bill while they exist, so clean up when finished |
| **Tooling** | Azure Portal, a terminal with an SSH client |
 
---
 
## Table of Contents
 
- [Objective](#objective)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Lab Variables](#lab-variables)
- [Step-by-Step Instructions](#step-by-step-instructions)
- [Validation Summary](#validation-summary)
- [Security Notes](#security-notes)
- [Going Further](#going-further)
- [Troubleshooting](#troubleshooting)
- [Clean Up Resources](#clean-up-resources)
- [Key Takeaways](#key-takeaways)
 
---
 
## Objective
 
Build the network pattern behind most real-world applications: a front-end server the internet can reach, and a back-end server it cannot. You will create a Virtual Network with two subnets, deploy one Linux VM into each, and use NSGs to ensure the database tier is protected from the internet and accessible only from the web tier.
 
**What you'll practice:**
 
- Designing a VNet with public and private subnets
- Deploying VMs into specific subnets, with and without a public IP
- Reaching a private server through a "jump" via the web server
- Writing an NSG inbound rule scoped to a subnet CIDR
 
---
 
## Architecture
 
```mermaid
flowchart TB
    Internet(("Internet"))
 
    subgraph RG["Resource Group — rg-lab02-&lt;yourname&gt; (East US)"]
        subgraph VNet["VNet: vnet-lab02 — 10.0.0.0/16"]
            subgraph Pub["Public Subnet: snet-web — 10.0.1.0/24"]
                WEB["vm-web-01<br/>Ubuntu Server · Standard_B1s<br/>Public IP (Standard)<br/>Inbound: SSH 22, HTTP 80"]
            end
            subgraph Priv["Private Subnet: snet-db — 10.0.2.0/24"]
                DB["vm-db-01<br/>Ubuntu Server · Standard_B1s<br/>NO public IP<br/>Private IP: 10.0.2.4"]
            end
        end
    end
 
    Internet -- "HTTP :80 / SSH :22" --> WEB
    WEB -- "private traffic inside the VNet<br/>NSG rule: Allow-Web-Subnet (10.0.1.0/24)" --> DB
    Internet -. "BLOCKED — no public IP,<br/>no route in" .-x DB
 
    style WEB fill:#e8fcef,stroke:#2f9e44,color:#000
    style DB fill:#fce8f0,stroke:#c2255c,color:#000
    style Internet fill:#e8eefc,stroke:#3a5fcd,color:#000
```
 
**How it works:** the internet can reach only `vm-web-01`, which has a public IP in the public subnet. `vm-db-01` has no public IP, so nothing outside the VNet can address it. To administer it you SSH into the web server first and "jump" across the private network. The NSG on the database VM explicitly allows traffic from the web subnet's address range.
 
---
 
## Prerequisites
 
- [ ] Active Azure subscription
- [ ] Completed Week 2 video modules
- [ ] A terminal with an SSH client installed
 
---
 
## Lab Variables
 
| Item | Value |
|---|---|
| Resource group | `rg-lab02-[yourname]` |
| VNet name | `vnet-lab02` (`10.0.0.0/16`) |
| Subnet 1 (public) | `snet-web` — `10.0.1.0/24` |
| Subnet 2 (private) | `snet-db` — `10.0.2.0/24` |
| Web VM | `vm-web-01` |
| Database VM | `vm-db-01` |
| SSH key pair | `key-lab02` |
 
---
 
## Step-by-Step Instructions
 
### Phase 1 — The Network Foundation
 
1. Search for **Virtual networks** → **Create**.
2. **Basics:**
   - Resource group: **Create new** → `rg-lab02-[yourname]`
   - Name: `vnet-lab02`
   - Region: East US
3. **IP addresses:**
   - Address space: `10.0.0.0/16`
   - Subnet 1 — name `snet-web`, range `10.0.1.0/24`
   - Subnet 2 — name `snet-db`, range `10.0.2.0/24`
4. Click **Review + create** → **Create**.
 
### Phase 2 — Deploy the Web Server (Front End)
 
1. Search for **Virtual machines** → **Create**.
2. **Basics:**
   - Resource group: `rg-lab02-[yourname]`
   - Name: `vm-web-01`
   - Region: East US
   - Image: Ubuntu Server 20.04 LTS *(see the [image note](#security-notes) below)*
   - Size: `Standard_B1s`
   - Key pair name: `key-lab02`
   - Public inbound ports: **Allow selected ports** → **HTTP (80)** and **SSH (22)**
3. **Networking:**
   - Subnet: confirm **`snet-web`** is selected
   - Public IP: **Create new** (Standard)
4. Click **Review + create** → **Create**.
5. When prompted, **download the private key (`.pem`)** and keep it safe — you need it to SSH in.
 
### Phase 3 — Deploy the Database Server (Back End)
 
1. Create another virtual machine.
2. **Basics:**
   - Resource group: `rg-lab02-[yourname]`
   - Name: `vm-db-01`
   - Region: East US
   - Image: Ubuntu Server 20.04 LTS
   - Size: `Standard_B1s`
   - Key pair name: **Use existing key stored in Azure** → `key-lab02` (or create a new one if you lost it)
   - Public inbound ports: **Allow selected ports** → **SSH (22)**
3. **Networking — critical step:**
   - Virtual network: `vnet-lab02`
   - Subnet: change to **`snet-db`**
   - Public IP: **None** — this is a private server and must not have a public IP
4. Click **Review + create** → **Create**.
 
### Phase 4 — Validate Connectivity (The "Jump")
 
`vm-db-01` has no public IP, so you can't reach it from your home computer. Connect to the web server first, then test the path to the database.
 
1. **Get the DB server's private IP:** open the `vm-db-01` resource and copy its **Private IP address** (expected: `10.0.2.4`).
2. **SSH into the web server** using its public IP:
   ```bash
   chmod 400 key-lab02.pem          # Linux/macOS: SSH refuses keys that are too open
   ssh -i key-lab02.pem azureuser@[public-ip-of-web]
   ```
3. **Test connectivity** from inside the web server:
   ```bash
   ping 10.0.2.4
   ```
   You should see replies — proof that the two servers communicate over the private VNet. Press **Ctrl + C** to stop.
 
### Phase 5 — Configure the Firewall (NSG)
 
Right now the database VM accepts traffic from the VNet. Make the intent explicit: **only the web subnet** may talk to it.
 
1. Open `vm-db-01` → **Networking**.
2. Click its **Network Security Group** (auto-named like `vm-db-01-nsg`).
3. Click **Inbound security rules** → **+ Add**.
4. Create the "Allow Web" rule:
 
   | Setting | Value |
   |---|---|
   | Source | IP Addresses |
   | Source IP addresses/CIDR ranges | `10.0.1.0/24` (the web subnet) |
   | Source port ranges | `*` |
   | Destination | Any |
   | Service | Custom |
   | Destination port ranges | `*` (or `3306` / `5432` if a database were installed) |
   | Action | Allow |
   | Priority | `100` |
   | Name | `Allow-Web-Subnet` |
 
5. Click **Add**.
 
> Because the VM has no public IP, internet traffic can't reach it anyway. This rule makes the intended access path explicit and documented.
 
---
 
## Validation Summary
 
| Check | Expected result |
|---|---|
| `vm-db-01` Private IP | `10.0.2.4` |
| `vm-db-01` Public IP | None |
| SSH to `vm-web-01` from your computer | ✅ Succeeds |
| SSH to `vm-db-01` from your computer | ❌ Cannot connect — no public IP (this is correct) |
| `ping 10.0.2.4` from `vm-web-01` | ✅ Replies received |
| NSG rule `Allow-Web-Subnet` | Present on `vm-db-01-nsg`, priority 100, source `10.0.1.0/24` |
 
<!-- Add your screenshots here, e.g.:
![VNet with two subnets](images/vnet-subnets.png)
![vm-db-01 with no public IP](images/db-no-public-ip.png)
![Successful ping from web to db](images/ping-success.png)
![Allow-Web-Subnet NSG rule](images/nsg-rule.png)
-->
 
---
 
## Security Notes
 
A few details worth understanding — and worth raising if this lab comes up in an interview:
 
- **The `Allow-Web-Subnet` rule is mostly explicit documentation.** Azure NSGs ship with a default `AllowVnetInBound` rule that already permits traffic between resources in the same VNet. That is why `ping` works *before* Phase 5. The custom rule becomes meaningful once you tighten things further (see below).
- **The rule is broader than least privilege.** Destination port `*` lets the web tier reach every port on the database. In a real deployment, restrict it to the database port only (e.g., `3306` for MySQL, `5432` for PostgreSQL).
- **Public IP is one layer, not the only layer.** Azure's default `DenyAllInBound` rule blocks internet traffic regardless. The missing public IP is a second, independent barrier — defense in depth.
- **SSH is open to any source on the web VM.** Selecting "Allow selected ports → SSH" in the portal permits port 22 from anywhere. For anything beyond a short-lived lab, restrict the source to your own IP.
- **Image version.** The lab specifies Ubuntu Server 20.04 LTS, which reached the end of its standard support window in 2025 and may no longer be offered in the portal. Use Ubuntu Server 22.04 or 24.04 LTS if 20.04 isn't available — the steps are identical.
 
---
 
## Going Further
 
**Jump to the database VM directly from your computer** using SSH's ProxyJump option — no need to copy your key onto the web server:
 
```bash
ssh -i key-lab02.pem -J azureuser@[public-ip-of-web] azureuser@10.0.2.4
```
 
The same key authenticates both hops. Other next steps:
 
- Install a web server (e.g., `nginx`) on `vm-web-01` and browse to its public IP over HTTP
- Install MySQL or PostgreSQL on `vm-db-01` and restrict the NSG rule to the database port
- Replace the SSH jump with **Azure Bastion** for browser-based access without exposing port 22
- Rebuild the whole lab with Terraform, as in the other labs in this series
 
---
 
## Troubleshooting
 
| Issue | Cause | Fix |
|---|---|---|
| **Ping fails** | `vm-db-01` is in the wrong subnet or VNet | Confirm `vm-db-01` is in `snet-db` and both VMs are in `vnet-lab02` |
| **Can't SSH into `vm-db-01` from home** | It has no public IP — by design | SSH into `vm-web-01` first and jump from there, or use the `-J` option above |
| **SSH to `vm-web-01` fails** | Wrong public IP, key, or username | Use the web VM's public IP, the `key-lab02.pem` file, and username `azureuser` |
| **"UNPROTECTED PRIVATE KEY FILE" error** | Key file permissions too open | Run `chmod 400 key-lab02.pem` |
| **SSH times out** | Port 22 not allowed on the web VM's NSG | Add an inbound rule allowing TCP 22 on `vm-web-01-nsg` |
| **Can't SSH web → db from inside the web server** | The `.pem` key is only on your computer | Copy the key to the web server (an advanced step), or use the `-J` jump from your computer |
 
---
 
## Clean Up Resources
 
Delete the resource group to remove everything in the lab:
 
1. Go to **Resource groups** and open `rg-lab02-[yourname]`.
2. Click **Delete resource group**.
3. Type the name to confirm, then click **Delete**.
 
---
 
## Key Takeaways
 
| Concept | What it means |
|---|---|
| **IaaS** | You manage the VMs, OS, and network configuration; Azure manages the hardware |
| **Public vs. private subnet** | Whether a tier is reachable from the internet is decided by public IPs and NSG rules, not by the subnet's name |
| **Jump host (bastion pattern)** | Reach private servers by connecting through a hardened, internet-facing one |
| **NSG** | A stateful firewall evaluated by priority; lower numbers win, and default rules apply beneath yours |
| **Defense in depth** | No public IP *and* NSG rules *and* default-deny — multiple independent layers |
 
---
 
**Stack:** Azure Virtual Network · Subnets · Network Security Groups · Azure Virtual Machines (Ubuntu) · SSH · Azure Portal
 
