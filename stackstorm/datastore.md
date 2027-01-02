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

1. Vault KV (v2) に認証情報を登録（既存キー名 `username` / `password` を利用）
```bash
vault kv put kv/stackstorm \
  username='st2admin' \
  password='<ST2_PASSWORD>'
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
- VSO が Vault の `username` / `password` を読み、`Secret/stackstorm-auth` に `ST2_AUTH_USERNAME` / `ST2_AUTH_PASSWORD` として同期
- Helm values (`values.yaml`) は `st2.existingAuthSecret: stackstorm-auth` を参照
- `st2actionrunner.postStartScript` は起動時に `my-workflows` pack の配置（clone/pull）のみを行う（高速化のため）
- Helm hook Job（`jobs.extra_hooks: register-my-workflows`, post-install/post-upgrade）が `st2 login` → `st2-register-content ... --register-all --register-pack=/opt/stackstorm/packs/my-workflows` を実行して登録する

※ `secret.yaml` の Vault アドレスはクラスタの正しい値に合わせて確認してください（この環境では `https://vault-active.vault.svc.cluster.local:8200` を設定済み）。
※ 以前の壊れた Secret が残る場合は、再適用後に `kubectl -n stackstorm delete secret stackstorm-auth` で削除すると VSO が再同期します。
