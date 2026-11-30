## IP Packet
#### IP header
|**Field**|**Description**|
|---|---|
|`Version`|Indicates which version of the IP protocol is being used|
|`Internet Header Length`|Indicates the size of the header in 32-bit words|
|`Class of Service`|Means how important the transmission of the data is|
|`Total length`|Specifies the total length of the packet in bytes|
|`Identification (ID)`|Is used to identify fragments of the packet when fragmented into smaller parts|
|`Flags`|Used to indicate fragmentation|
|`Fragment Offset`|Indicates where the current fragment is placed in the packet|
|`Time to Live`|Specifies how long the packet may remain on the network|
|`Protocol`|Specifies which protocol is used to transmit the data, such as TCP or UDP|
|`Checksum`|Is used to detect errors in the header|
|`Source/Destination`|Indicate where the packet was sent from and where it is being sent to|
|`Options`|Contain optional information for routing|
|`Padding`|Pads the packet to a full word length|
#### Network Sniffing

```sh
IP 10.129.1.100.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1337
IP 10.129.1.100.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1338
IP 10.129.1.100.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1339
IP 10.129.2.200.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1340
IP 10.129.2.200.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1341
IP 10.129.2.200.5060 > 10.129.1.1.5060: SIP, length: 1329, id 1342
```
#### IP Record-Route Field

```sh
3kjS@htb[/htb]$ ping -c 1 -R 10.129.143.158

PING 10.129.143.158 (10.129.143.158) 56(124) bytes of data.
64 bytes from 10.129.143.158: icmp_seq=1 ttl=63 time=11.7 ms
RR: 10.10.14.38
        10.129.0.1
        10.129.143.158
        10.129.143.158
        10.10.14.1
        10.10.14.38


--- 10.129.143.158 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 11.688/11.688/11.688/0.000 ms
```

| 10.10.14.38    | 10.129.0.1 | 10.129.143.158 |
| -------------- | ---------- | -------------- |
| 10.129.143.158 | 10.10.14.1 | 10.10.14.38    |
