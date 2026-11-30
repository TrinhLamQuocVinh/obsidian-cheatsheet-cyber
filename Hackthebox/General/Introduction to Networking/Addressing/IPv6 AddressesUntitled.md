|**Features**|**IPv4**|**IPv6**|
|---|---|---|
|Bit length|32-bit|128 bit|
|OSI layer|Network Layer|Network Layer|
|Adressing range|~ 4.3 billion|~ 340 undecillion|
|Representation|Decimal|Hexadecimal|
|Prefix notation|10.10.10.0/24|fe80::dd80:b1a9:6687:2d3b/64|
|Dynamic addressing|DHCP|SLAAC / DHCPv6|
|IPsec|Optional|Mandatory|
There are three different types of IPv6 addresses:

|**Type**|**Description**|
|---|---|
|`Unicast`|Addresses for a single interface.|
|`Anycast`|Addresses for multiple interfaces, where only one of them receives the packet.|
|`Multicast`|Addresses for multiple interfaces, where all receive the same packet.|
## Hexadecimal System

|**Decimal**|**Hex**|**Binary**|
|---|---|---|
|1|1|0001|
|2|2|0010|
|3|3|0011|
|4|4|0100|
|5|5|0101|
|6|6|0110|
|7|7|0111|
|8|8|1000|
|9|9|1001|
|10|A|1010|
|11|B|1011|
|12|C|1100|
|13|D|1101|
|14|E|1110|
|15|F|1111|

| **Representation** | **1st Octet** | **2nd Octet** | **3rd Octet** | **4th Octet** |
| ------------------ | ------------- | ------------- | ------------- | ------------- |
| Binary             | 1100 0000     | 1010 1000     | 0000 1100     | 1010 0000     |
| `Hex`              | `C0`          | `A8`          | `0C`          | `A0`          |
| Decimal            | 192           | 168           | 12            | 160           |

An IPv6 address can look like this:

- Full IPv6: `fe80:0000:0000:0000:dd80:b1a9:6687:2d3b/64`
- Short IPv6: `fe80::dd80:b1a9:6687:2d3b/64`

An IPv6 address consists of two parts:

- `Network Prefix` (network part)
- `Interface Identifier` also called `Suffix` (host part)