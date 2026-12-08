# [Network like a Operator, replying to a Ticket asking how the service works through the network]

## Scenario
I picked up a Ticket from the ap team saying that their service can reach the customer-data storage account but they don't understand why or how. They asked if we can walk them down the network path from the workload subnet to where the storage account ends up talking to. Essentially a packet trace.
## Environment
live multi-user Azure training tenant, Reader access

## Investigation
#1. We would start where the traffic would come from which would be in a VNET and the work load would be in a subnet with its own specific CIDR notation. As we know that thew VNET Private address is 10.60.0.0/16. So we go look at the VNET and look into the subnets under it in the settings well find the workload.
<img width="2501" height="957" alt="Screenshot 2026-12-07 174341" src="https://github.com/user-attachments/assets/fa14a19b-41b4-49ff-b087-9a488cce3bde" />
This tells us where the traffic would start and which level of subnet controls apply.

#2. The next step we would look be the NSG which would work like a filter. We see on that the subnet has a column with a Security group name and one is assigned to the subnet. That would be where we go next to see the inbound security group rules which would give us an idea of what the network team scoped.
<img width="2504" height="686" alt="Screenshot 2026-12-07 181526" src="https://github.com/user-attachments/assets/eec13a86-9006-44dc-8a0b-4fccd163387c" />
As we can see there is one IP allowed to reach this workload over 443.

#3. We have to find how the service with public access that is disabled is reachable from inside the VNET. Now we go and see where the packets go when they leave this subnet. As we know a subnet has a route table and it has a defined route.
<img width="2504" height="650" alt="Screenshot 2026-12-07 183139" src="https://github.com/user-attachments/assets/47a7a50a-a434-41b5-861d-003ef2f53cb0" />
The route is a single user defined route which is 0.0.0.0/0 pointed at a virtual appliance. This route is a classic forced tunnel and everything sent towards the internet must pass through this appliance for inspection. As from what i can see theres is a issue but ill check first with the Private endpoint first.

#4. Now we go look at the Private Endpoint. We will be looking at the PE of the sitting in the workload subnet. Well go into its DNS configuration under settings to see the endpoints private IP address next to the storage accounts FQDN.
<img width="2501" height="812" alt="Screenshot 2026-12-07 184638" src="https://github.com/user-attachments/assets/031b836a-f8e3-4508-965c-63978dec5fa1" />
As i saw earlier the address in the endpoint has /32 with means it beats the 0.0.0.0/0 and would make the storage bound packets slip past the forced tunnel.

#5. Next we see how the app would find a private address. The app asked for the storage account by name and DNS executed the rest. Well go into the DNS zone and look for its the record sets under DNS management. We see a Record for the storage account pointing at the IP we are familiar with.
<img width="2507" height="834" alt="Screenshot 2026-12-07 195844" src="https://github.com/user-attachments/assets/63dee465-8696-4e75-821e-014a0aaf2838" />
The private endpoint gets wired up properly, a private DNS zone answers for the storage accounts private link name and hands back the private IP instead of the public one. 

## What i would summarize to show i Ticket
Your service can connect to the storage account because its name points to a private endpoint in the workload subnet. The subnet's security rules allow this connection. Even though the route table sends normal outbound traffic through a virtual appliance, Azure uses a more specific route for the private endpoint. This means storage traffic goes directly through the private connection instead of the appliance. Public access can stay disabled because the service connects through the private network.

<img width="637" height="740" alt="Screenshot 2026-12-07 224539" src="https://github.com/user-attachments/assets/94dedbf3-acf4-4b0a-b911-a0803c8b697e" />
In this visual we see the steps we took.

## What I would i flag?
I would check with the network team to make sure storage traffic is supposed to bypass the firewall inspection and that this is documented. Having a default route through the appliance does not guarantee that all outgoing traffic passes through it.

## What I learned 
- I learned that DNS can direct a service to a storage account's private IP address instead of its public address, allowing it to communicate through a private network connection.
- I learned how NSG rules and route tables control network traffic and how a more specific route can send traffic through a Private Endpoint instead of a virtual appliance.




