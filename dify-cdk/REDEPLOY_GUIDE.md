# Dify 1.7.2 再デプロイガイド

## 再デプロイ手順

### 環境設定
aws configure設定が読み取れていない？
```bash
export AWS_REGION=ap-northeast-1
```

### 0. 破棄
```bash
npx cdk --app "npx ts-node --prefer-ts-exts bin/dify.ts" destroy --all --force
```

念のため、スナップショットが残っていないか確認。
```bash
# スナップショット確認
aws rds describe-db-cluster-snapshots --query 'DBClusterSnapshots[?contains(DBClusterSnapshotIdentifier, `dify`)]'

# スナップショット削除（必要に応じて）
aws rds delete-db-cluster-snapshot --db-cluster-snapshot-identifier <snapshot-id>
```

### 1. 通常のデプロイ
```bash
npx cdk --app "npx ts-node --prefer-ts-exts bin/dify.ts" deploy DifyStack --require-approval never
```

並行してデプロイする場合は、`deploy --all`にして```--concurrency n`を指定する。
推奨並列数は開発環境で`2`、テスト環境で`4`、本番環境は`1`（順次デプロイ推奨）。

### 2. デプロイ後の必須作業

#### EKSクラスターへの接続
```bash
# 1. EKSクラスター接続設定
aws eks update-kubeconfig --region ap-northeast-1 --name dify-eks

# 2. API Podの準備完了を待つ
kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=api -n dify --timeout=300s
```

#### 接続状態の確認
```bash
# クラスター接続確認
kubectl cluster-info

# 名前空間確認
kubectl get ns dify

# Pod状態確認
kubectl get pods -n dify -o wide
```

#### EKSクラスターへのアクセス権限付与

接続エラーが起きたら以下を実施する。

##### 1. EKSクラスターにアクセスエントリーを追加
```bash
# t-araiユーザーを直接EKSクラスターに追加
aws eks create-access-entry \
  --cluster-name dify-eks \
  --principal-arn arn:aws:iam::471112942057:user/t-arai \
  --region ap-northeast-1
```

##### 2. アクセスポリシーを関連付け
```bash
# cluster-adminポリシーを関連付け
aws eks associate-access-policy \
  --cluster-name dify-eks \
  --principal-arn arn:aws:iam::471112942057:user/t-arai \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster \
  --region ap-northeast-1
```

##### 3. kubeconfig更新とアクセステスト
```bash
# kubeconfig更新
aws eks update-kubeconfig --region ap-northeast-1 --name dify-eks

# アクセステスト
kubectl get pods -n dify
```

##### 4. API Podの準備完了を待つ
```bash
# API Podの準備完了を待つ
kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=api -n dify --timeout=300s
```

#### データベースマイグレーション実行
```bash
# APIポッドでマイグレーション実行
kubectl exec -n dify $(kubectl get pods -n dify -l app.kubernetes.io/component=api -o jsonpath='{.items[0].metadata.name}') -- flask db upgrade

# APIとWorkerを再起動
kubectl rollout restart deployment/dify-api -n dify
kubectl rollout restart deployment/dify-worker -n dify

# 再起動完了を待機
kubectl rollout status deployment/dify-api -n dify --timeout=300s
kubectl rollout status deployment/dify-worker -n dify --timeout=300s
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
curl -v http://dify.tatsu.com/console/api/setup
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

## ALB URLの確認方法
### CDKスタックのOutputs
```bash
   aws cloudformation describe-stacks --stack-name DifyStack --query 'Stacks[0].Outputs'
```
直接的なALB URLは出力されていないが、Ingressの説明を参照する。

### kubectl経由（推奨）
```bash
# 詳細表示
kubectl get ingress -n dify -o wide

# ALB URLのみ抽出
kubectl get ingress dify -n dify -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

### AWS CLI経由
```bash
# ELBv2で直接確認
aws elbv2 describe-load-balancers --query 'LoadBalancers[?contains(LoadBalancerName, `k8s-dify`)].DNSName' --output text
```
