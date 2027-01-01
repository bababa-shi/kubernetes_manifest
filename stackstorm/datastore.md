1. Credentialを定義したJSONファイルを作成
```yaml: cred.yaml
---
- name: discord_webhook_url
  value: https://...
```

2. 以下のコマンドを実行し、Credentialをデータストアにロード
```bash
st2 key load cred.yaml
```

## Vault (VSO) で st2 auth を管理する場合（A案: rollout restart で自動 login + register）

1. Vault KV (v2) に認証情報を登録（例: `kv/stackstorm`）
```bash
vault kv put kv/stackstorm username='st2admin' password='<ST2_PASSWORD>'
```

2. Vault policy / Kubernetes auth role を作成（SAは既存 chart SA `stackstorm-ha` を流用）
```hcl
# stackstorm-policy.hcl
path "kv/data/stackstorm" {
  capabilities = ["read"]
}
```

```bash
vault policy write stackstorm stackstorm-policy.hcl

vault write auth/kubernetes/role/stackstorm \
  bound_service_account_names=stackstorm-ha \
  bound_service_account_namespaces=stackstorm \
  policies=stackstorm \
  ttl=24h
```

3. Kubernetes 側
- `kubernetes_manifest/stackstorm/secret.yaml`（VaultConnection/VaultAuth/VaultStaticSecret）を適用
- VSO が `Secret/stackstorm-auth` を生成（`ST2_AUTH_USERNAME` / `ST2_AUTH_PASSWORD`）
- Helm values (`values.yaml`) は `st2.existingAuthSecret: stackstorm-auth` を参照
- `st2actionrunner.postStartScript` が起動時に `st2 login ... --password ...` → `st2ctl reload --register-all` を実行

※ `secret.yaml` の Vault アドレス（`http://vault.vault.svc.cluster.local:8200`）はクラスタの正しい値に合わせて確認してください。
