# [NETWORK LIKE AN OPERATIVE]

## TICKET
New service reaches customer-data storage account, but the app team does not understands, how? Walk through and explain the flow of information that leads to the new app sitting in workload subnet, to communicate with the Storage Account.

## Environment
- Platform: Microsoft Azure
- Cloud environment: Live multi-user Azure training tenant
- Tools: Azure Portal
- Access level: Reader (read-only)
- Scope: Assigned training tenant.

## TRACE

### HOP 1: THE VNET
1. First thing took check is the origin of traffic. So i went into the resource-group where the app is located, then to the VNet resource found two subnets there (See Fig. 1), one of appliance and one of workload, the app is in the workload subnet.
<p align="center"><img width="1862" height="908" alt="Screenshot 2026-11-28 at 6 48 15 PM" src="https://github.com/user-attachments/assets/ccdca7e0-330a-48b2-b896-9a73d0d78505" /><em>Fig. 1 VNet, the source</em></p>

### HOP 2: THE NSG
Next thing is to check is the filter, if there is an rule or combination of rule directly allowing access to the storage account, that could be a potential reason for access. Upon inspection we find the everything looks normal, Inbound rule strictly handles only HTTPS entry and denies anything else, and the outbound rule are the default ones. So nothing of interest there. See Fig 2.
<p align="center"><img width="1862" height="908" alt="Screenshot 2026-11-28 at 6 48 15 PM" src="https://github.com/user-attachments/assets/2a8c98c2-4a68-4202-96f3-bc9d6e5b5d28" /><em>NSG configured correctly.</em></p>


### HOP 3: THE ROUTE
So after confirming that the filters work properly, next step is to check the route the packet is takes after leaving the sbunet. I checked the Route Table in the resource group that the app exists in. There is a single forced-egress route present here, it take packet going for 0.0.0.0/0 (THE INTERNET) should be sent to an IP in the subnet of appliance, probably for inspection. See Fig 3. This is also an expected behavior.
<img width="1862" height="908" alt="Screenshot 2026-11-28 at 7 16 34 PM" src="https://github.com/user-attachments/assets/d6fd761a-6298-4657-8423-1559d4a4a1a2" />

### HOP 4: THE PRIVATE ENDPOINT
Next, I checked from the storage side, is there anything that forces and bypasses all the expected behavior and procedures. There is no public IP or any public access configuration. I found a Private endpoint on the storage with connection state as approved. If we look at its DNS configuration, this endpoint is sitting in the workload subnet with its own NIC and its own Private IP. Now as it is a single IP it has a mask of /32. This is the only way to access this storage. See Fig 4. 
<p align="center"><img width="1862" height="908" alt="Screenshot 2026-11-28 at 7 31 14 PM" src="https://github.com/user-attachments/assets/4d2a65cd-bd32-47d6-93ee-baf03eac11dd" /><em>Fig 4. YOU ARE THE PROBLEM, Kind Ser</em></p>


### HOP 5: THE NAME 
Now we have the Domain name the app must be using to look for the app, but how it is getting converted to the blog's IP, I looked into the private endpoint, there is a private DNS Zone. I looked into the DNS configuration of this resource zone, we find in Recordsets, an A Record, that translates the name to an IP. See Fig 5. Giving the final key to the whole puzzle.
<p align="center"><img width="1862" height="908" alt="Screenshot 2026-11-28 at 7 37 18 PM" src="https://github.com/user-attachments/assets/2c18f89c-fc37-4b01-bebe-598cf021ffb0" /><em>Fig 5. Someone has a private zone</em></p>

## ANSWER
<p align="center"><img width="5422" height="2664" alt="Blank diagram" src="https://github.com/user-attachments/assets/27701b45-75e5-4efc-9478-312f493b6d6a" /></p>
I will explain the whole flow using the above diagram.

First the app ask the Azure DNS what is the IP of Azure DNS (STEP 1) , Azure DNS checks the global record for any information (STEP 2), the Public DNS (global records) return a CNAME, an alias as the result to the query (STEP 3), The Azure DNS queries the Private DNS zone (STEP 4), the Private Record that stored an A record, returns an IP (STEP 5), Which the DNS then relays back to the App (STEP 6). Now the the App has the IP, When the App sends information over the IP, They are presented with 2 routes, one from the route table, the 0.0.0.0/0 and the other 10.A.B.C/32. The packets take the Route that is more specific (STEP 7), in our case 10.A.B.C/32 you can't be more specific than this, The packets are checked against rules from NSG (STEP 8) and given the destination is an IP that is inside the VNET, it is allowed to pass (STEP 9), from there the packets are carried on the Microsoft's backbone, so even when public access is disabled, the app is able to access storage through an approved PE connection and so the Storage accepts it.


## WHAT WOULD I FLAG
- Is the network team aware of the storage traffic bypassess inspection? Was that intended?
- If this was intended, why were the Rules not restricted to only allow access from a specific IP or group, if testing was the purpose?

## What broke / what surprised me
For the first time i can say, nothing, as I have taken Networks classes in my Bachelors, Advanced in Masters and I have CCNA certificate, for which i had to study the network traffic and bypass alot.
