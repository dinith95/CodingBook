## Managed identities 

- identity is created for azure application ( eg: VM , Function )
- that identitity is like user in AD
- roles and permissions can be assigned to the managed identity 
    eg : Contributor role for SQL server can be assigned to managed identity created for VM 

### System assigned managed identity 

- bounds to the resource 
    eg: if managed identity is created for VM , once the VM is removed identity is also removed 

- cannot be assigned to another resource. 
    eg: managed identity created for *VM01* cannot be assgned to *VM02* . 

### manual attached managed identity 

- not bounded to resource , can be assigned to multiple resources. 
- also called *user-assigned* managed identity ; created as its own resource 

### system assigned vs user assigned 

| | System-assigned | User-assigned |
|---|---|---|
| **Created** | Switched on for a resource | As its own resource |
| **Used by** | Only that resource | One or more resources |
| **Deleted** | With the resource | Only when you delete it |
| **Supports federated credentials** | No | Yes |

### how it works 

1. enable a managed identity on the resource ( eg: Function App ) 
2. assign the identity a role on the target 
    eg: *Storage Blob Data Reader* on a storage account 
3. code requests a short-lived token from azure and uses it - no keys in code or settings 
    eg: in python `DefaultAzureCredential()` does this 

### client id vs object id 

- **client id** : which identity to sign in as ( eg: `AZURE_CLIENT_ID` ) 
- **object ( principal ) id** : which identity a role is assigned to 
- same identity , two different GUIDs 

> client id 

- how the identity introduces itself when requesting a token ( like a username ) 
- needed when a resource has more than one user-assigned identity ; not needed for system assigned 
- token claim : `appid` / `azp` 

```python
ManagedIdentityCredential(client_id="<client-id>")
# or set AZURE_CLIENT_ID and use DefaultAzureCredential()
```

> object ( principal ) id 

- id of the identity's service principal record in the tenant - permissions attach to it 
- used for role assignments , Key Vault access policies , Graph lookups 
- token claim : `oid` 

```bash
az role assignment create --assignee-object-id <object-id> \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" --scope <storage-account-id>
```

> where to find 

- system assigned : resource → **Identity** blade shows only the object ( principal ) id 
- user-assigned : identity → **Overview** shows both 

> app registration mix-up 

- app registration has 3 ids : application ( client ) id , app object id , service principal object id ( under **Enterprise applications** ) 
- role assignments need the **service principal** object id - using the app object id gives "role assigned but access denied" 
- managed identities have only a service principal , so no mix-up 

### gotchas 

- no permissions by default - only what the assigned roles allow 
- only system assigned identities in the portal picker ? user-assigned one not created yet , or wrong type / subscription selected 
- app registrations never appear in the managed identity list - search under *User, group, or service principal* 
- federated subject must match exactly 
    eg: `repo:<owner>/<repo>:ref:refs/heads/main` 
- only works with services that accept Entra ID sign-in ; for other APIs keep the key in Key Vault and read it with the identity 
- rule of thumb : separate identities for separate jobs 
    eg: user-assigned one for GitHub to *deploy* the app , app's system assigned one for what it accesses *while running* 

full notes in [azure-managed-identity-notes.md](./azure-managed-identity-notes.md) 
    