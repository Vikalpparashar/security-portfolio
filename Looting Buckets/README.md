
# [LOOTING BUCKETS]

Developer asked how the app reaches customer data. Only thing they know is the connection string lives in a Key vault secret. Trace the full workflow, from the storage account that holds the data to how its exposed on the network, back to the vault the secret lives in.

## THE DATA
The first objective is to confirm the account matches what the app team said they were connecting to. Move to the target resource group, select the resource. After matching the type, redundancies.  The first thing we need to obtain is the address of the blob. Every blob in this account answers a single hostname.
we go to the JSON view in the Overview blade. We find it right there. See Fig. 1
<p align="center"><img width="1883" height="737" alt="Screenshot 2026-12-29 at 10 46 05 AM" src="https://github.com/user-attachments/assets/75878697-0c54-4421-a825-68e918e56220" /><em>Fig. 1 Blob address</em></p>



## THE KEY POSTURE
Now that we have the address, we need to check whether anyone with the account key can bypass Entra entirely. It's a risk higher than a leaked connection string. Checking Allow storage account key access. For that we open configuration blade in Setting tab. See Fig. 2

<p align="center"> <img width="1896" height="737" alt="Screenshot 2026-12-29 at 11 23 57 AM" src="https://github.com/user-attachments/assets/489c255d-0a09-4dc9-ba9d-5e9b8fef79f2" /><em>Fig. 2 Allow storage account key acess disabled</em>

So that option is disabled. 
This implies identity is the only way in. To look at the identity and more importantly what it's allowed to do: open Access control (IAM), click check access and find the managed identity which has the resource permission assigned on the storage account. See Fig. 3.

<p align="center"><img width="1883" height="737" alt="Screenshot 2026-12-29 at 11 18 50 AM" src="https://github.com/user-attachments/assets/0e838694-3e19-4c64-8216-3d0a49251db0" /><em>Fig. 3  Check Access</em>

Not only does this identity allows read access it also has write access. See Fig. 4.
<p align="center"> <img width="1896" height="737" alt="Screenshot 2026-12-29 at 11 19 31 AM" src="https://github.com/user-attachments/assets/9b18eaef-5dda-4f5c-84dc-edecdfafbd64" /><em> Fig. 4 Read write access</em></p>




## THE NETWORK
Now that we have established Identity is the only way in. Next step of the trace leads us to Networking blade. In the Security + networking tab, select Networking blade, we find public access to be Disabled (See Fig. 5.) but the private endpoint does have an entry. There is an approved private endpoint and that is how the app is meant to reach the data. through a private IP in a VNet, not over the internet.
So our address that we found in the first part of trace resolves here.  We can go to DNS Configuration in the Setting blade. See Fig. 6.

<p align="center"> <img width="1896" height="737" alt="Screenshot 2026-12-29 at 11 39 19 AM" src="https://github.com/user-attachments/assets/61f953d3-ed9a-4628-a23c-19150bc54e10" /><em> Fig. 5 Public access disabled.</em></p>

<p align="center"><img width="1896" height="737" alt="Screenshot 2026-12-29 at 12 02 28 PM" src="https://github.com/user-attachments/assets/99267e21-21d7-4461-beca-d20f4932563e" /><em> Fig. 6. FQDN resolving to Private IP</em>



## THE SECRET
Go to key vault, to objects and then to secrets we have app-db-connection secret, and we can read it's value. See Fig. 7. That is because a role called key Vault Secrets User is assigned on the vault, that allows actual values to be read. See Fig. 8.

<p align="center"><img width="1913" height="737" alt="Screenshot 2026-12-29 at 12 11 11 PM" src="https://github.com/user-attachments/assets/939b0f1c-3606-42e4-b400-9d6f9c250e34" />
<em> Fig. 7  Secrets that we keep</em></p>
<p align="center"><img width="1913" height="737" alt="Screenshot 2026-12-29 at 12 10 39 PM" src="https://github.com/user-attachments/assets/98a5adb3-fa66-446f-b16a-c0619ddc530d" />
<em>Fig. 8 key vault Secrets User</em></p>


And this is the way the app is also communicating with the storage.  It authenticates to the vault as a managed identity, calls this same secret, and gets the same value back, but safely behind the Azure fabric. Just an Entra identity, a role scoped with least privilege, and the vault's data plane via private Endpoint on a VNet.


## THE SECOND COPY

While performing the trace we come to find another account which is a backup account, and it has public access enabled. See Fig 9.
<p align="center"><img width="1913" height="737" alt="Screenshot 2026-12-29 at 12 37 19 PM" src="https://github.com/user-attachments/assets/9f0dfd53-ab4a-4573-a947-6356abf71895" /><em>Fig 9. Public Access</em>
<p align="center"><img width="1913" height="737" alt="Screenshot 2026-12-29 at 12 44 45 PM" src="https://github.com/user-attachments/assets/d537535d-2d59-4299-9007-ec570d058b11" /><em>Fig 10. Welp, Files.</em>


This public listing can be acessed by anyone on the internet https://<storage-account-name>.blob.core.windows.net/<container-name>?restype=container&comp=list 
If we access it, we find, a json file, which we can download and look through its content.


