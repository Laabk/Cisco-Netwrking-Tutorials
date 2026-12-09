# 🌐 Branch Office Network Design: VLANs, Wireless & Inter-VLAN Routing in Cisco Packet Tracer

> A small-branch network for the fictional **XYZ Company**, built with one Cisco router, one Cisco switch, three VLANs, and wireless access for every department.

---

## 📖 The Story (a.k.a. the Brief)

XYZ Company is a fast-growing food buying and selling business based in Eastern Australia, with over 2 million customers globally. They're opening a new branch near the village of **Bonalbo**, and the branch network has to run **separately from the HQ network**.

![Project brief](images/brief.JPG)
*The scenario given to me: the requirements are listed a) to f) in the image above.*

The requirements, in plain English:

| # | Requirement | How I handled it |
|---|-------------|------------------|
| a | One router and one switch, all Cisco | **Router0 (2911)** and **Switch0 (2960-24TT)** |
| b | 3 departments: Admin/IT, Finance/HR, Customer Service/Reception | Three colour-coded zones in the topology |
| c | Each department in a different VLAN | VLAN 10, VLAN 20, VLAN 30 |
| d | Wireless for every department | One Access Point per department |
| e | Hosts get IPv4 addresses automatically | DHCP |
| f | All departments can talk to each other | Inter-VLAN routing via the router |

The ISP gave us the base network **192.168.1.0**, and my job was to carve it up sensibly.

---

## 🗺️ The Topology

![Network topology](images/topology.JPG)
*The full design in Packet Tracer: one router, one switch in the middle, three VLAN zones around it.*

Everything hangs off **Switch0** in the centre, and **Router0** sits above it, connecting the VLANs together.

### Department breakdown

| Department | Colour | VLAN | Subnet | Wired / wireless devices |
|-----------|--------|------|--------|--------------------------|
| **Admin/IT** | 🔵 Blue | 10 | `192.168.1.0/26` | PC0, Printer0, Access Point0 |
| **Finance/HR** | 🟠 Orange | 20 | `192.168.1.64/26` | PC1, Printer1, Access Point2 |
| **Customer Service/Reception** | 🟡 Yellow | 30 | `192.168.1.128/26` | PC2, Printer2, Access Point1 |

Wireless clients (Laptop0, Laptop1, Smartphone0, Smartphone1) are shown outside the circles, connected to the access points with the dotted lines.

---

## 🧮 Subnetting: Why `/26`?

The brief gave me a single `192.168.1.0` network and three departments, so I split it into **/26** blocks (that's `255.255.255.192`):

- Each /26 gives **64 addresses** (62 usable for hosts).
- Three departments need three subnets, and a /26 gives **four** in total, so there's a spare block (`192.168.1.192/26`) for growth.
- You can see each subnet labelled right on the topology: `192.168.1.0/26`, `192.168.1.64/26` and `192.168.1.128/26`.

A branch this small will never need more than 62 hosts per department, so this keeps things tidy without wasting space.

---

## ⌨️ Configuring the Switch (and the typos that taught me things)

![Switch0 CLI](images/switch-cli.JPG)
*The Switch0 CLI where I assigned ports to VLAN 10. Yes, you can see my mistakes. 😅*

Here's what actually happened in the terminal:

1. **`int range fab0/2-4`** → `% Invalid input detected`. I typed `fab0` instead of `fa0`.
2. **`int range fa0/2-4`** → worked. ✅
3. **`switchport mode acess`** → `% Invalid input detected`. I'd misspelled `access`.
4. **`switchport mode access`** → worked. ✅
5. **`switchport access vlan 10`** → `% Access VLAN does not exist. Creating vlan 10`.

The commands that ended up working:

```
Switch(config)# interface range fa0/2-4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
```

### 💡 What I learned from this screenshot

- **The `^` marker is your friend.** The caret points exactly to where the IOS parser got confused. It was right under my typos both times.
- **IOS auto-creates VLANs.** That "Creating vlan 10" message means the VLAN didn't exist yet and the switch made it for me. It works, but a good habit is to create and **name** VLANs first (`vlan 10` → `name ADMIN-IT`) so the config is readable later.
- **`interface range` saves a lot of typing.** One command configured ports Fa0/2 to Fa0/4 at once.
- **Link state messages are normal while you're configuring.** The `%LINK-5-CHANGED` and `%LINEPROTO-5-UPDOWN` lines (for Fa0/6, Fa0/24 and Gi0/1) show interfaces going up and down as devices come online or ports are reconfigured. I learned to read these as status updates, not errors, though a port that *keeps* flapping is worth investigating.
- **A label typo is easy to miss.** In this screenshot the yellow zone is labelled "Corporate/PR", while in the main topology it reads "COR A/PR". The brief calls this department **Customer Service/Reception**, so consistent naming is something I'd tidy up. Labels matter in documentation!

---

## 🔀 How the Departments Talk to Each Other

Requirement (f) says all departments must communicate. Devices in different VLANs can't reach each other through a switch alone, because VLANs are separate broadcast domains. That's why **Router0** sits above Switch0 in the topology with a single link down to the switch.

The standard way to do this with one router and one switch is **router-on-a-stick**: the switch-to-router link is configured as a **trunk**, and the router has one sub-interface per VLAN acting as that VLAN's default gateway.

Here's a template of that config. Adjust the interface names and gateway addresses to match your own build:

```
! --- Switch0: trunk port towards the router ---
interface gi0/1
 switchport mode trunk

! --- Router0: one sub-interface per VLAN ---
interface gi0/0
 no shutdown
interface gi0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.192
interface gi0/0.20
 encapsulation dot1Q 20
 ip address 192.168.1.65 255.255.255.192
interface gi0/0.30
 encapsulation dot1Q 30
 ip address 192.168.1.129 255.255.255.192
```

> ⚠️ **Note:** The screenshots above don't show the router config, so this is the standard approach for this design. Replace it with your exact commands if they differ.

---

## 📡 Automatic Addressing (DHCP)

Requirement (e) says hosts must get IPv4 addresses automatically. Since the PCs, laptops and smartphones in the topology all need addresses, I set up one DHCP pool per VLAN on the router:

```
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.1.65 192.168.1.70
ip dhcp excluded-address 192.168.1.129 192.168.1.134

ip dhcp pool ADMIN-IT
 network 192.168.1.0 255.255.255.192
 default-router 192.168.1.1

ip dhcp pool FINANCE-HR
 network 192.168.1.64 255.255.255.192
 default-router 192.168.1.65

ip dhcp pool CUSTOMER-SERVICE
 network 192.168.1.128 255.255.255.192
 default-router 192.168.1.129
```

---

## 📶 Wireless

Every department has its own access point (Access Point0, 2 and 1 in the topology), so wireless users land in the **same VLAN as their department's wired devices**. The dotted lines in the topology show the laptops and smartphones connecting wirelessly.

---

## ✅ Testing Checklist

- [ ] Each PC gets an IP from the right subnet (check with `ipconfig`)
- [ ] `show vlan brief` on Switch0 lists VLANs 10, 20 and 30 with the right ports
- [ ] `show interfaces trunk` confirms the router link is trunking
- [ ] PC0 can ping PC1 and PC2 (inter-VLAN routing works!)
- [ ] Wireless laptops and smartphones receive addresses and can ping across VLANs

---

## 🎓 Key Takeaways

1. **Read the brief like a checklist.** Each requirement (a to f) mapped to a specific design decision.
2. **Subnet with growth in mind.** /26 blocks fit the departments and left a spare subnet.
3. **VLANs isolate, routers connect.** Separation first, then controlled communication.
4. **CLI errors are clues.** The `^` marker and the "Access VLAN does not exist" message both taught me something.
5. **Name and label things consistently**, both in the CLI and on the diagram.

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco 2911 Router, Cisco 2960-24TT Switch, Access Points, PCs, Printers, Laptops, Smartphones

---

## 📂 Repo Structure

```
.
├── README.md
├── images/
│   ├── brief.JPG
│   ├── topology.JPG
│   └── switch-cli.JPG
└── branch-network.pkt
```

Feel free to open an issue or suggest improvements. I'm still learning and always happy for feedback! 🙌
