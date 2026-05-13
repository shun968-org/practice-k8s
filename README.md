# kubernetes

## クラスタと Pod の関係（概念）

コントロールプレーン、ワーカーノード、Pod、コンテナの対応関係を文章と図でまとめた。詳細は
[docs/cluster-pod-relationship.md](docs/cluster-pod-relationship.md) を参照する。

## ローカル環境の構成（ホスト・VM・コンテナ）

macOS 上では Colima が Lima 等で Linux VM を起動し、そのゲスト内で Docker Engine が動作する。

ホスト側の `docker` と `kind` は Docker API 経由で Engine を操作し、Engine が
ノード用コンテナを起動する。

各ノードコンテナは `kindest/node` に基づき、その中でコントロールプレーンや
ワーカー用コンポーネントが動く。

図ではコントロールプレーン（kube-apiserver・kube-scheduler・
kube-controller-manager）と、ワーカー側（kubelet・kube-proxy・container runtime・
ワークロード用コンテナ）を論理的に区分する。

アプリケーションが参照するコンテナイメージ（nginx 等）は、ノードイメージとは
別のレジストリアーティファクトである。

構成のソースは `diagrams/colima-kind-local.drawio` とし、プレビュー用に SVG を同梱する。

![Colima と kind を使うローカル環境におけるホスト・Linux VM・Docker・Kubernetes ノードコンテナの関係](images/colima-kind-local.svg)

## quick start

```zsh
# 各パッケージの役割は次のとおりである。
# - docker: コンテナ操作の Docker CLI。Engine は Colima が VM 内で動かす。
# - colima: Linux VM を起動し、VM 内の Docker Engine をホストから接続して使う。
# - lima: Mac 上で Linux VM を扱う基盤。Colima が内部的に利用する。
# - kubectl: Kubernetes API に対しリソースの作成・参照を行う CLI。
# - kind: Docker 上にノード用コンテナを並べローカル Kubernetes クラスタを作るツール。
brew install docker colima lima kubectl kind

# Docker 上にノードコンテナを立ち上げ、1 クラスタを作る。タグは kindest/node の実在する版に合わせる。
kind create cluster --image=kindest/node:v1.29.0

# コンテキスト kind-kind（kind のデフォルトクラスタ名 kind に対応）で API サーバ等のエンドポイントを表示する。
kubectl cluster-info --context kind-kind

# クラスタ削除
kind delete cluster
```

## 実行例（kind クラスタの作成とノード確認）

次のとおり、クラスタが無い状態から `kind create cluster` で起動し、`kubectl get nodes` で
control-plane が Ready になるまでのログ例である。

```zsh
shun@MacBook-Air k8s % kind get clusters
No kind clusters found.
shun@MacBook-Air k8s % kind create cluster --image=kindest/node:v1.29.0
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.29.0) 🖼 
 ✓ Preparing nodes 📦  
 ✓ Writing configuration 📜 
 ✓ Starting control-plane 🕹️ 
 ✓ Installing CNI 🔌 
 ✓ Installing StorageClass 💾 
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Have a nice day! 👋
shun@MacBook-Air k8s % kind get clusters
kind
shun@MacBook-Air k8s % kubectl get nodes
NAME                 STATUS   ROLES           AGE   VERSION
kind-control-plane   Ready    control-plane   33s   v1.29.0
```

## 実行例（hello-server Pod の適用と確認）

`hello-server/myapp.yaml` を適用し、default 名前空間で Pod が Running になるまでのログ例である。

```zsh
shun@MacBook-Air k8s % kubectl get pod --namespace default
No resources found in default namespace.
shun@MacBook-Air k8s % kubectl apply -f hello-server/myapp.yaml -n default
pod/myapp created
shun@MacBook-Air k8s % kubectl get pod --namespace default
NAME    READY   STATUS    RESTARTS   AGE
myapp   1/1     Running   0          7s
shun@MacBook-Air k8s %
```

NodePort をホストから試すための **kind の `extraPortMappings`** については
[hello-server/README.md](hello-server/README.md) を参照する。

## エフェメラルコンテナによるデバッグ（一時コンテナを同一 Pod に載せる）

`kubectl debug` は、既存の Pod に **エフェメラルコンテナ**（一時的なコンテナ）を追加し、
`curl` や `sh` で調査するための手段である。**常駐のサイドカー**（別コンテナとして常に動かす）
とは異なるが、同一 Pod の**ネットワーク名前空間**を共有するため、`localhost` 経由で
アプリコンテナの待受ポートにアクセスできる。

`--target` には **既存コンテナ名**（`myapp.yaml` の `hello-server`）を指定する。
ターゲットと**プロセス名前空間**を共有するため、ランタイムによってはプロセス一覧の見え方が
制限される旨のメッセージが出ることがある。

**前提:** クラスタでエフェメラルコンテナが有効であること（新しい kind クラスタでは通常問題ない）。

パスワードやトークンをシェルに貼る場合、セッションがコンテナログに残る点に注意する。

```zsh
# 一時コンテナ（curl 付き）でシェル起動。-it は --stdin --tty に相当する。
kubectl debug -it myapp --image=curlimages/curl:8.4.0 --target=hello-server -- sh

# シェル内（アプリの待受ポートはイメージ・設定に合わせる。例: 80 や 8080）
~ $ curl -s localhost:80
Hello, world!
~ $ exit
```

`kubectl` が返す `debugger-****` 名のコンテナはエフェメラルコンテナである。
終了後は自動では再起動されない。必要なら表示される `kubectl attach ...` で再接続できる。
