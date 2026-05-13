# CLAUDE.md — k8s

## 概要

Kubernetes 学習資料と `hello-server` サンプルマニフェスト集。ローカル kind クラスタで動作確認する前提。

## ローカル環境セットアップ

```bash
brew install docker colima lima kubectl kind
kind create cluster --image=kindest/node:v1.29.0
kubectl cluster-info --context kind-kind
```

## サンプルの適用と削除

```bash
# hello-server 全マニフェストを適用
kubectl apply -f k8s/hello-server/

# 個別に試す場合
kubectl apply -f k8s/hello-server/<manifest>.yaml

# 削除
kubectl delete -f k8s/hello-server/

# クラスタ削除
kind delete cluster
```
