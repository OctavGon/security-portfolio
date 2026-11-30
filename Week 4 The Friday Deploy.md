# The Friday Deploy

## Scenario
A intern deployed a new notification service on a Friday because they are a intern and haven't worked long a the company so they haven't learned the "No Deploy Friday" rule. I'll be tasked as if i was a senior engineer to review a the deployment. Having no written standard i will be deriving the standards of a working healthy production system to help me review.
## Environment
Live multi-user Azure training tenant, Reader access

## Investigation
## Step 1- Where did the intern deploy to? 

As we can see in the screenshot below on the production baseline the region is Central US.
<img width="1514" height="703" alt="Screenshot 2026-11-29 153353" src="https://github.com/user-attachments/assets/6d3a23b2-cf52-4757-b7e7-03ae53c26efd" />
If we check on the intern deployment we can see that the region is different. Australia East.

<img width="1511" height="624" alt="Screenshot 2026-11-29 154110" src="https://github.com/user-attachments/assets/5935f2e5-a0bd-422f-85a5-5c772afc95db" />
With this we know now that having this region from our normal deployments we'll have every call to service cross region boundaries, which leads to latency on every call for whatever is inside the resource group and egress charges on every byte coming back. So now we know that with the intern's deployment the Function every time talks to the storage, the data has to travel a physically long travel across the internet. This adds delay to requests making the the app slow and more importantly incurring unnecessary costs.  

## Step 2- How does it authenticate to what it depends on? 

We take a look at the intern app's Identity blade to look at the system/user assigned to see what it authenticates to. We see no identity attached in either System or user assigned. 
<img width="1533" height="813" alt="Screenshot 2026-11-29 162442" src="https://github.com/user-attachments/assets/5119323a-688f-43ce-948b-1d540884674b" />

On the production baseline we see that User assigned has a Identity attached. 
<img width="1509" height="818" alt="Screenshot 2026-11-29 161900" src="https://github.com/user-attachments/assets/a137a57b-ffa4-40c9-bdb6-512071de6bb9" />
Having that identity, plus a scoped role assignment int the storage account is why the production deployment has no credential to leak. The intern's app has no identity so we can assume it uses a stored secret. Stored secrets is something we avoid unless we have no other option.

## Step 3- Where does its data actually sit?

We go ahead and bring up the interns storage account and look at the containers under Data Storage on the left blade. We check for the anonymous access level column and see if anything is different. We see a blob standing out. 
<img width="2504" height="684" alt="Screenshot 2026-11-29 164603" src="https://github.com/user-attachments/assets/959b5513-39c2-4cd0-bea6-6d402229a585" />

We click on the public container and then the blob with the file inside it. We can see there's a URL that we can get.  
<img width="2494" height="1070" alt="Screenshot 2026-11-29 165642" src="https://github.com/user-attachments/assets/35073483-e55d-4e1d-b6b8-2a56f5f0ab6d" />

We copy the URL in the properties and then we go into a browser to see if we can access. 
<img width="2552" height="586" alt="Screenshot 2026-11-29 174016" src="https://github.com/user-attachments/assets/aed814f3-a7d1-448a-aff3-7d13afdeed1b" />
We see the file open with no account , no token, and no sign-in. The problem is that anyone that can scrape the web would be able to access this easily since its public. Public container is a big problem.

## Step 4- Who can reach it?

We now go back to the intern's Function app to go to the settings on the left blade where we find the networking tab and click on Enabled with no access restrictions. That means there's absolutely no restrictions  and it's set to action allow and source: Any. Also unmatched rule action traffic is set to allowed. 
<img width="1520" height="875" alt="Screenshot 2026-11-29 172642" src="https://github.com/user-attachments/assets/253c15b4-67ad-46b4-ba7b-b0a254a16486" />

If we compare it to the production one we see what it should look like. Deny everything and nothing should be inbound.
<img width="1554" height="951" alt="Screenshot 2026-11-29 172959" src="https://github.com/user-attachments/assets/d54ed7dd-4963-44aa-b059-533e2ed367f9" />
This service was built to run scheduled jobs like the production one and it never needs to answer to inbound request from anyone. The front door should never have existed.

## Step 5- What gets fixed today? 

We now have to manage the findings from the one that has to be fixed immediately. That would be a container that is sitting in the open with data open to the internet. This we saw in step 3 with the blob from the intern's storage account. 
<img width="2504" height="684" alt="Screenshot 2026-11-29 164603" src="https://github.com/user-attachments/assets/3c883b79-b362-4342-bf96-d424dbe02442" />
The rule is use for this is "Exposure beats hygiene. Active beats potential. A Wrong region costs money everyday but gets fixed the next deploy. A missing identity is more of a design flaw needing code change. A open door is bad hygiene on ana app nothing routes to yet. All three are real, and n one of them is happening right now except one which is a event already in progress and needs to be fixed asap. 


## What I learned
- That have documentation baseline is a great option to have as reference when reviewing a deployment.
- To look at the identity's of any compute review.
- If there's no identity attached that means theres a secret within stored. 
