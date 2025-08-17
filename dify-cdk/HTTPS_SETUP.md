# Dify HTTPS対応ガイド

## 前提条件

- EKSクラスターが稼働中
- カスタムドメイン（例: dify.tatsu.com）が設定済み
- DNS管理サービス（Squarespace、お名前.com等）へのアクセス権限

## HTTPS対応手順

### 1. ACM証明書の作成

#### AWS CLIで証明書を作成
```bash
aws acm request-certificate \
  --domain-name dify.tatsu.com \
  --validation-method DNS \
  --region ap-northeast-1
```

#### 証明書ARNを取得
```bash
aws acm list-certificates --query 'CertificateSummaryList[?DomainName==`dify.tatsu.com`].CertificateArn' --output text
```

### 2. DNS検証レコードの設定

#### 検証レコード情報を取得
```bash
aws acm describe-certificate \
  --certificate-arn <certificate-arn> \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord'
```

#### DNS管理サービスで設定
**Squarespaceの場合:**
1. Settings → Domains → Advanced DNS Settings
2. Custom Records で以下を追加:
   - **名前**: `_ca47dc33ea5664bccbc37f914ab79ea9.dify`
   - **タイプ**: `CNAME`
   - **値**: `_e2868a2106a95856d724e716ea31f0f3.xlfgrmvvlj.acm-validations.aws.`

#### 証明書発行の確認
```bash
# 証明書状態確認（ISSUED になるまで待機）
aws acm describe-certificate \
  --certificate-arn <certificate-arn> \
  --query 'Certificate.Status'
```

### 3. Ingress設定の更新

#### 現在のIngress設定を確認
```bash
kubectl get ingress dify -n dify -o yaml
```

#### HTTPS設定を追加
```bash
# ACM証明書とHTTPS設定を追加
kubectl annotate ingress dify -n dify \
  alb.ingress.kubernetes.io/certificate-arn=<certificate-arn> \
  alb.ingress.kubernetes.io/listen-ports='[{"HTTP": 80}, {"HTTPS": 443}]' \
  alb.ingress.kubernetes.io/ssl-redirect=443 \
  --overwrite
```

#### 設定確認
```bash
kubectl get ingress dify -n dify -o jsonpath='{.metadata.annotations}' | jq .
```

### 4. 環境変数の更新

#### Frontend環境変数をHTTPSに更新
```bash
DOMAIN_URL="https://dify.tatsu.com"

kubectl set env deployment/dify-frontend -n dify \
  CONSOLE_API_URL=$DOMAIN_URL \
  APP_API_URL=$DOMAIN_URL \
  SERVICE_API_URL=$DOMAIN_URL \
  CONSOLE_WEB_URL=$DOMAIN_URL \
  APP_WEB_URL=$DOMAIN_URL
```

#### API環境変数をHTTPSに更新
```bash
kubectl set env deployment/dify-api -n dify \
  CONSOLE_API_URL=$DOMAIN_URL \
  APP_API_URL=$DOMAIN_URL \
  SERVICE_API_URL=$DOMAIN_URL \
  CONSOLE_WEB_URL=$DOMAIN_URL \
  APP_WEB_URL=$DOMAIN_URL
```

### 5. デプロイメントの再起動と確認

#### 再起動完了を待機
```bash
kubectl rollout status deployment/dify-frontend -n dify --timeout=300s
kubectl rollout status deployment/dify-api -n dify --timeout=300s
```

#### HTTPS接続テスト
```bash
# API動作確認
curl -s https://dify.tatsu.com/console/api/setup

# SSL証明書確認
curl -vI https://dify.tatsu.com 2>&1 | grep -E "(SSL|TLS|certificate)"
```

## 設定内容まとめ

### 必要なDNSレコード（2つ）

#### 1. ACM証明書検証用
- **名前**: `_ca47dc33ea5664bccbc37f914ab79ea9.dify`
- **タイプ**: `CNAME`
- **値**: `_e2868a2106a95856d724e716ea31f0f3.xlfgrmvvlj.acm-validations.aws.`

#### 2. サービス用
- **名前**: `dify`
- **タイプ**: `CNAME`
- **値**: `k8s-dify-dify-a861a85e44-1130157269.ap-northeast-1.elb.amazonaws.com`

### Ingressアノテーション
```yaml
alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-northeast-1:471112942057:certificate/41104433-a2a7-44c0-9ad4-4f2773ed2d76
alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
alb.ingress.kubernetes.io/ssl-redirect: "443"
```

## トラブルシューティング

### 証明書がPENDING状態の場合
```bash
# DNS検証レコードの確認
nslookup -type=CNAME _ca47dc33ea5664bccbc37f914ab79ea9.dify.tatsu.com

# DNS伝播確認
dig _ca47dc33ea5664bccbc37f914ab79ea9.dify.tatsu.com CNAME
```

### HTTPS接続エラーの場合
```bash
# ALB設定確認
aws elbv2 describe-listeners \
  --load-balancer-arn $(aws elbv2 describe-load-balancers --query 'LoadBalancers[?contains(LoadBalancerName, `k8s-dify`)].LoadBalancerArn' --output text)

# Ingress設定確認
kubectl describe ingress dify -n dify
```

### 環境変数が反映されない場合
```bash
# 現在の環境変数確認
kubectl exec -n dify $(kubectl get pods -n dify -l app.kubernetes.io/component=frontend -o jsonpath='{.items[0].metadata.name}') -- env | grep -E "(API|WEB_URL)"

# 強制再起動
kubectl rollout restart deployment/dify-frontend -n dify
kubectl rollout restart deployment/dify-api -n dify
```

## セキュリティ設定

### HTTPからHTTPSへの自動リダイレクト
- `alb.ingress.kubernetes.io/ssl-redirect=443` により自動設定
- HTTP（ポート80）へのアクセスは自動的にHTTPS（ポート443）にリダイレクト

### SSL/TLS設定
- **プロトコル**: TLS 1.2以上
- **証明書**: AWS Certificate Manager（ACM）管理
- **暗号化**: ALBレベルでSSL終端

## 完了確認

✅ **ACM証明書**: ISSUED状態  
✅ **DNS設定**: 検証レコード + サービスレコード  
✅ **Ingress**: HTTPS リスナー + SSL リダイレクト  
✅ **環境変数**: 全URLをHTTPSに更新  
✅ **動作確認**: `https://dify.tatsu.com` でアクセス可能  

## 注意事項

1. **証明書の自動更新**: ACM証明書は自動更新されます
2. **DNS伝播時間**: 設定後5-30分で反映
3. **キャッシュクリア**: ブラウザキャッシュをクリアして確認
4. **Mixed Content**: 全てのリソースがHTTPS経由であることを確認