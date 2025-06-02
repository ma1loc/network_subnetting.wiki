## What is the switch?
**< Switch icon >**
<p align="center">
  <img src="https://github.com/user-attachments/assets/8c3bb1fc-712a-48a9-90b2-49089712d515" width="400"/>
</p>

The switch is a physical device that looks like this in the real world:   
<p align="center">
  <img src="https://github.com/user-attachments/assets/35ec730d-8afc-439a-8cc9-983f8e4004dc" width="600"/>
</p>

## What is the Data Link Layer (Layer 2)?
Layer 2 of the OSI model is responsible for **node-to-node delivery** of data. It ensures that data is **properly formatted into frames**, manages **MAC addressing**, and controls **how devices access the physical medium** (like Ethernet).

- Handles: **Framing**, **MAC addresses**, **Error detection**, **Flow control**
- Devices that operate here: **Switches**, **NICs**, and **bridges**


A switch is a physical device that operates mainly at Layer 2 (the Data Link Layer) of the OSI model—not the physical layer. It uses MAC addresses to forward data between devices in a Local Area Network (LAN).

Just like IP packets have a source and destination IP address, Ethernet frames have a source and destination MAC address.

Unlike IP addresses, which can change depending on the network, MAC addresses are unique and assigned by the device manufacturer (like Intel, Samsung, etc.). These addresses are used by switches to determine where to forward network traffic.

> NOTE: Each RJ45 port on a switch is called an interface, and each port has a unique port number, but all ports on a basic switch share the same MAC address, not unique ones.
Port number: Yes, each port on a switch has its own port number (e.g., Port 1, Port 2...).

MAC address:
- In managed switches, each port may have its own MAC address.  
- In unmanaged/basic switches, usually only one MAC address is used for the whole device.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/710eb162-cebb-42cd-9755-801c77508b3a" width="600"/>
</p>

> This is a weird NIC card in the picture looks like  
>  It can be wireless and wired  

Each device uses a Network Interface Card (NIC) to connect to a network—whether it’s a Local Area Network (LAN) or a global network like the internet.

Every NIC has a MAC address, which is a unique physical address assigned by the manufacturer. This address helps identify the device on the network.

While it is possible to change the MAC address temporarily through software (a process called MAC spoofing), the original physical MAC address is hardcoded into the hardware and cannot be fully changed.
If you want to change your MAC address, you can use this script that I built. Check it out [Here](https://github.com/ma1loc/mac_addr_changer)

## The MAC address format looks like this


![pngegg-Photoroom](https://github.com/user-attachments/assets/207cf9e5-ee2c-41c3-80ef-ac8def032e24)


> summary: "A MAC address represents your identity on a network, like a fingerprint for your device on both the internet and local LAN."  

## Type of the networks?

There are three old network infrastructures: bus topology, ring Topology, and we will skip it (not used anymore).  

The most used these days is the **star topology** and an extended-star topology in the LAN:  

<h3 align="center">Star topology</h3>

> Picture from -> [Here](https://blog.boson.com/bid/87993/back-to-the-basics-networks-and-topologies)
<p align="center">
  <img src="https://github.com/user-attachments/assets/926e051f-e4c0-41f6-a5d2-db493d9c8beb" width="600"/>
</p>


A **star topology** is the most common network layout used in **home** and **office** environments.  
It is typically implemented with **unshielded twisted-pair (UTP)** Ethernet cables, but can also use **fiber-optic** or **coaxial** cables.

In this design, **all devices connect to a central device**, such as a **hub** or a **switch**.  
When one device sends data, it first travels to the central device, which then forwards it to the intended recipient.  
Unlike bus or ring topologies, data does **not** need to pass through other nodes.


** Advantages **:
- **Better performance** – data avoids unnecessary nodes.
- **Fault-tolerant** – if one device or cable fails, the rest still work.

** Disadvantage **:
- **Single point of failure** – if the central hub or switch goes down, the entire network stops working.

<h3 align="center">Extended-Star Topology</h3>

> Picture from -> [Here](https://blog.boson.com/bid/87993/back-to-the-basics-networks-and-topologies)
<p align="center">
  <img src="https://github.com/user-attachments/assets/65c8f919-d5df-4ad7-ae77-d3d248c6137b" width="600"/>
</p>

An extended-star topology builds on the traditional star topology by allowing connections over greater distances. It does this by adding repeaters or additional networking devices between the central switch and the end nodes.

This setup is especially useful in larger physical environments, like big corporate offices, where signal degradation could be an issue over long distances.

While adding extra devices introduces more potential points of failure, the design still makes it relatively easy to identify and isolate problems. If one segment goes down, devices on other segments can still communicate. However, just like in a regular star topology, if the central device fails, the entire network will be affected, and no communication will be possible.

> there's other topology like; mesh, full-mesh, and more you can find it [Here](https://blog.boson.com/bid/87993/back-to-the-basics-networks-and-topologies)

### MAC Address Table (a.k.a. Forwarding Table)

Switches keep a small table in memory called a **MAC address table**.  
It maps **MAC addresses** to specific **ports**.

When a frame arrives:
1. The switch looks at the **source MAC** and **learns** which port it's on.
2. It checks the **destination MAC**:
   - If found: forwards frame to the correct port.
   - If not found: **floods** the frame to all ports except the one it came from.


### Ethernet Frame Structure:
