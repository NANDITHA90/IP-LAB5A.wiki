# ARP

### **1)** Ethernet Frame containing the HTTP GET Message.

- ![image](https://github.com/NANDITHA90/IP-LAB5A/assets/85455463/f72b87d4-5068-4745-8577-fdbaee498f73)
- ![image](https://github.com/NANDITHA90/IP-LAB5A/assets/85455463/ca2637de-cbd4-4e43-8b06-55ef7e24b843)

- **a)** 48-bit Ethernet address of Computer : **00:d0:59:a9:3d:68**  **(Source: AmbitMic_a9:3d:68 (00:d0:59:a9:3d:68))**
- **b)** 48-bit Destination address in the Ethernet frame : **00:06:25:da:af:73** **(Destination: LinksysG_da:af:73 (00:06:25:da:af:73))**
  - This address is not the ethernet address of gaia.cs.umass.edu.
  - Destination: LinksysG_da:af:73 (00:06:25:da:af:73) which is the address of the Linksys Router, which is the link used to get off the subnet.
- **c)** Hexadecimal Value for the Two-Byte Frame type field : **Type: IPv4 (0x0800)**
  - This corresponds to the **IP protocol** .
  - The frame type filed indicates that the next layer above IP – the layer to which the payload of the Ethernet frame will be passed – is **IP**.

### **2)** Ethernet Frame containing the First Byte of the HTTP Response Message.

- **a)** Ethernet Source Address : **00:d0:59:a9:3d:68**
- **b)** Destination Address (Ethernet Frame) : **00:06:25:da:af:73** **(LinksysG_da:af:73 (00:06:25:da:af:73))**
  - Ethernet address of my computer : **NO**
- **c)**  Hexadecimal Value for the Two-Byte Frame type field : **Type: IPv4 (0x0800)**
  - This corresponds to the **IP protocol** .
  - The frame type filed indicates that the next layer above IP – the layer to which the payload of the Ethernet frame will be passed – is **IP**.
- ![image](https://github.com/NANDITHA90/IP-LAB5A/assets/85455463/a992777f-6ae2-4bda-91ce-84a816049917)

### **3)** ARP **Request** Packets

- **a)** Hexadecimal Values for the Source and Destination Addresses
  - Source : Source: AmbitMic_a9:3d:68 **(00:d0:59:a9:3d:68)**
  - Destination : Destination: Broadcast **(ff:ff:ff:ff:ff:ff)**
- **b)** Hexadecimal Value for the Two-Byte Frame type field : Type: ARP (0x0806)
- **c)** Bytes from the very beginning of the Ethernet frame the ARP opcode field begin : **20 Bytes**
- **d)** Value of the Opcode field : Opcode: request (**1**)
- **e)** The ARP message contain the IP address of the sender ? : **YES**, the ARP message contains the IP address 192.168.1.105 of the Sender.
  - **Sender IP address: 192.168.1.105**
  - ![image](https://github.com/NANDITHA90/IP-LAB5A/assets/85455463/4e798be5-5e3f-4274-bdfd-3d5973dcbf1e)
- **f)** The Ethernet address of the machine whose corresponding IP address is being queried : 
  - The field “Target MAC address” is set to **00:00:00:00:00:00** to question the machine whose corresponding IP address (192.168.1.1) is being queried.

### **4)** ARP **Reply** Packets
  - ![image](https://github.com/NANDITHA90/IP-LAB5A/assets/85455463/482685bf-3eb2-4486-9e8b-975eba25cc50)

- **a)** Bytes from the very beginning of the Ethernet frame the ARP opcode field begin : **20 Bytes**
- **b)** Value of the Opcode field : Opcode: reply (**2**)
- **c)** The IP address of the machine having the Ethernet address whose corresponding IP address is being queried : 
  - The **ANSWER** to the earlier ARP request appears in the ”Sender MAC address” field, which contains the Ethernet address 00:06:25:da:af:73 for the sender with IP address 192.168.1.1 .
- **d)** Hexadecimal Values for the Source and Destination Addresses
  - Source : Source: AmbitMic_a9:3d:68 **(00:06:25:da:af:73)**
  - Destination : Destination: Broadcast **(00:d0:59:a9:3d:68)**
- **e)** There is yet another computer on this network, as indicated by packet 6 –another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?
  - There is **no reply** in this trace, because we are not at the machine that has sent the request. 
  - The ARP request is broadcast, but the ARP reply is sent back directly to the sender’s Ethernet address.