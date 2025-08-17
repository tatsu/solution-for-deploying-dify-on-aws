# EKS コスト最適化ガイド

## 停止手順（コスト削減）

### 1. アプリケーションの停止
```bash
# 全デプロイメントを0にスケールダウン
kubectl scale deployment --all --replicas=0 -n dify

# 確認
kubectl get pods -n dify
```

### 2. ノードグループの停止
```bash
# ノードグループを0にスケールダウン
aws eks update-nodegroup-config \
  --cluster-name dify-eks \
  --nodegroup-name $(aws eks list-nodegroups --cluster-name dify-eks --query 'nodegroups[0]' --output text) \
  --scaling-config minSize=0,maxSize=0,desiredSize=0

# 確認
aws eks describe-nodegroup \
  --cluster-name dify-eks \
  --nodegroup-name $(aws eks list-nodegroups --cluster-name dify-eks --query 'nodegroups[0]' --output text) \
  --query 'nodegroup.scalingConfig'
```

### 3. RDS/Redis/OpenSearchの停止（オプション）
```bash
# RDS停止（7日間まで）
aws rds stop-db-cluster --db-cluster-identifier $(aws rds describe-db-clusters --query 'DBClusters[?contains(DBClusterIdentifier, `dify`)].DBClusterIdentifier' --output text)

# ElastiCache停止は不可（削除のみ）
# OpenSearch停止は不可（削除のみ）
```

## 再開手順

### 1. RDS再開（停止していた場合）
```bash
# RDS再開
aws rds start-db-cluster --db-cluster-identifier $(aws rds describe-db-clusters --query 'DBClusters[?contains(DBClusterIdentifier, `dify`)].DBClusterIdentifier' --output text)

# 起動完了を待機
aws rds wait db-cluster-available --db-cluster-identifier $(aws rds describe-db-clusters --query 'DBClusters[?contains(DBClusterIdentifier, `dify`)].DBClusterIdentifier' --output text)
```

### 2. ノードグループの再開
```bash
# ノードグループを元のサイズに戻す
aws eks update-nodegroup-config \
  --cluster-name dify-eks \
  --nodegroup-name $(aws eks list-nodegroups --cluster-name dify-eks --query 'nodegroups[0]' --output text) \
  --scaling-config minSize=1,maxSize=3,desiredSize=2

# ノード起動完了を待機
kubectl wait --for=condition=Ready nodes --all --timeout=300s
```

### 3. アプリケーションの再開
```bash
# デプロイメントを元のレプリカ数に戻す
kubectl scale deployment dify-api --replicas=1 -n dify
kubectl scale deployment dify-frontend --replicas=1 -n dify  
kubectl scale deployment dify-worker --replicas=1 -n dify
kubectl scale deployment dify-plugin-daemon --replicas=1 -n dify

# 起動完了を待機
kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=api -n dify --timeout=300s

# 動作確認
curl -s https://dify.tatsu.com/console/api/setup
```

## 簡易スクリプト

### 停止スクリプト
```bash
#!/bin/bash
echo "🛑 Dify EKS停止開始..."

# アプリケーション停止
kubectl scale deployment --all --replicas=0 -n dify

# ノードグループ停止
NODEGROUP=$(aws eks list-nodegroups --cluster-name dify-eks --query 'nodegroups[0]' --output text)
aws eks update-nodegroup-config \
  --cluster-name dify-eks \
  --nodegroup-name $NODEGROUP \
  --scaling-config minSize=0,maxSize=0,desiredSize=0

echo "✅ 停止完了"
```

### 再開スクリプト
```bash
#!/bin/bash
echo "🚀 Dify EKS再開開始..."

# ノードグループ再開
NODEGROUP=$(aws eks list-nodegroups --cluster-name dify-eks --query 'nodegroups[0]' --output text)
aws eks update-nodegroup-config \
  --cluster-name dify-eks \
  --nodegroup-name $NODEGROUP \
  --scaling-config minSize=1,maxSize=3,desiredSize=2

# ノード起動待機
kubectl wait --for=condition=Ready nodes --all --timeout=300s

# アプリケーション再開
kubectl scale deployment dify-api --replicas=1 -n dify
kubectl scale deployment dify-frontend --replicas=1 -n dify  
kubectl scale deployment dify-worker --replicas=1 -n dify
kubectl scale deployment dify-plugin-daemon --replicas=1 -n dify

# 起動完了待機
kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=api -n dify --timeout=300s

echo "✅ 再開完了"
curl -s https://dify.tatsu.com/console/api/setup
```

## コスト削減効果

### 停止時のコスト
- **EKS Control Plane**: $0.10/時間（停止不可）
- **EC2 Instances**: $0（停止）
- **RDS**: $0（停止時）
- **Redis/OpenSearch**: 継続課金

### 推定削減額
- **1日8時間停止**: 約60-70%のコスト削減
- **週末停止**: 約30-40%のコスト削減

## 注意事項

1. **EKS Control Plane**は停止できません（常時課金）
2. **RDS**は7日間まで停止可能
3. **Redis/OpenSearch**は停止機能がありません
4. **データ永続化**はEBSボリュームで保証されます
5. **再開時間**は約5-10分程度必要です