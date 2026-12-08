# [Network like a Operator, replying to a Ticket asking how the service works through the network]

## Scenario
I picked up a Ticket from the ap team saying that their service can reach the customer-data storage account but they don't understand why or how. They asked if we can walk them down the network path from the workload subnet to where the storage account ends up talking to. Essentially a packet trace.
## Environment
live multi-user Azure training tenant, Reader access

## Investigation
1. We would start where the traffic would come from which would be in a VNET and the work load would be in a subnet with its own specific CIDR notation. As we know that thew VNET Private address is 10.60.0.0/16. So we go look at the VNET and look into the subnets under it in the settings well find the workload.
<img width="2501" height="957" alt="Screenshot 2026-12-07 174341" src="https://github.com/user-attachments/assets/fa14a19b-41b4-49ff-b087-9a488cce3bde" />
This tells us where the traffic would start and which level of subnet controls apply.

2. The next step we would look be the NSG which would work like a filter. We see on that the subnet has a column with a Security group name and one is assigned to the subnet. That would be where we go next to see the inbound security group rules which would give us an idea of what the network team scoped.

As we can see there is one IP allowed to reach this workload over 443.

## What broke / what surprised me 
The most credible section in the document. Dead ends, wrong guesses, the thing that took an hour. Employers know real work is messy. This section separates you from certificate collectors.

## Findings and recommendations
What you determined, plus 2 or 3 recommendations as if you were reporting to the resource owner.

## What I learned
3 to 5 bullets. At least one technical, one "what I'd do differently."
