# Dify 1.7.2 再デプロイガイド

## 再デプロイ手順

### 1. 通常のデプロイ
```bash
npx cdk --app "npx ts-node --prefer-ts-exts bin/dify.ts" deploy DifyStack --require-approval never
```

### 2. デプロイ後の必須作業

#### データベースマイグレーション実行
```bash
# APIポッドでマイグレーション実行
kubectl exec -n dify $(kubectl get pods -n dify -l app.kubernetes.io/component=api -o jsonpath='{.items[0].metadata.name}') -- flask db upgrade

# APIとWorkerを再起動
kubectl rollout restart deployment/dify-api -n dify
kubectl rollout restart deployment/dify-worker -n dify
```

#### 環境変数の設定
```bash
DOMAIN_URL="http://dify.tatsu.com"

kubectl set env deployment/dify-frontend -n dify \
  CONSOLE_API_URL=$DOMAIN_URL \
  APP_API_URL=$DOMAIN_URL \
  SERVICE_API_URL=$DOMAIN_URL \
  CONSOLE_WEB_URL=$DOMAIN_URL \
  APP_WEB_URL=$DOMAIN_URL \
  NEXT_PUBLIC_API_PREFIX="/console/api" \
  NEXT_PUBLIC_PUBLIC_API_PREFIX="/api"

kubectl set env deployment/dify-api -n dify \
  CONSOLE_API_URL=$DOMAIN_URL \
  APP_API_URL=$DOMAIN_URL \
  SERVICE_API_URL=$DOMAIN_URL \
  CONSOLE_WEB_URL=$DOMAIN_URL \
  APP_WEB_URL=$DOMAIN_URL
```

### 3. 確認
```bash
# デプロイメント状態確認
kubectl rollout status deployment/dify-api -n dify
kubectl rollout status deployment/dify-frontend -n dify
kubectl rollout status deployment/dify-worker -n dify

# API動作確認
curl -s http://dify.tatsu.com/console/api/setup
```

## 注意事項

- Dify 1.7.2では新しいデータベーステーブルが必要
- マイグレーション実行後は必ずAPIとWorkerの再起動が必要
- 環境変数の設定は独自ドメイン使用時に必須

## トラブルシューティング

### Internal Server Error が発生する場合
```bash
# APIログ確認
kubectl logs -n dify -l app.kubernetes.io/component=api --tail=50

# マイグレーション再実行
kubectl exec -n dify $(kubectl get pods -n dify -l app.kubernetes.io/component=api -o jsonpath='{.items[0].metadata.name}') -- flask db upgrade
```

### 環境変数が正しく設定されない場合
```bash
# 現在の環境変数確認
kubectl exec -n dify $(kubectl get pods -n dify -l app.kubernetes.io/component=frontend -o jsonpath='{.items[0].metadata.name}') -- env | grep -E "(API|WEB_URL)"

# 手動で再設定
kubectl set env deployment/dify-frontend -n dify CONSOLE_API_URL=http://dify.tatsu.com
```