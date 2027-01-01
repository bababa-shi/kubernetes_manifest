# Secret
### PATH
* **kv/stackstorm**
### Attribute
* username
    * StackStorm のログインユーザー名（例: `st2admin`）
* password
    * StackStorm のログインパスワード
    * VSO が `Secret/stackstorm-auth` に `ST2_AUTH_USERNAME` / `ST2_AUTH_PASSWORD` として同期し、`st2.existingAuthSecret` と actionrunner の `postStartScript`（`st2 login`）で使用

# Vault
### policy
```hcl:vault-policy.hcl
path "kv/data/stackstorm"{
    capabilities = ["read", "list"]
}
```

### role
```json:role.json
{
    "description": "vault write auth/kubernetes/role/stackstorm",
    "bound_service_account_names": "stackstorm-ha",
    "bound_service_account_namespaces":"stackstorm",
    "policies":"stackstorm",
    "ttl":"24h"
}
```
