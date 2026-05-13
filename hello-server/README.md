# hello-server サンプル

## export-mapping.yaml の `extraPortMappings`

このファイルは **kind クラスタ作成時の設定**である。control-plane のノード用
Docker コンテナと **開発ホスト（例: macOS）** の間で **TCP のポート転送**を追加する。
`service-nodeport.yaml` の `nodePort: 30599` と番号を揃えて使う。

### `extraPortMappings` の役割

kind はノードを Docker コンテナとして動かすため、**コンテナ内**で listen する
**NodePort（30599）** は、ホストからそのままでは見えない。ここで **ホストのどのポートを、
ノードコンテナのどのポートにつなげるか** を宣言する。

### 各フィールドの意味

- **containerPort**（`30599`）: **kind のノードコンテナ側**で受け取るポート。kube-proxy が
  NodePort として扱う番号と一致させる。
- **hostPort**（`30599`）: **ホスト側**で開けるポート。ブラウザや
  `curl http://127.0.0.1:30599` はここに届く。
- **listenAddress**（`127.0.0.1`）: ホストでは **ループバックのみ**で待ち受ける。
  LAN 上の他マシンからは届かない（開発向け）。
- **protocol**（`TCP`）: 転送するプロトコル。HTTP は TCP とする。

### トラフィックの流れ（要約）

開発ホストの `127.0.0.1:30599` → Docker のポート公開 → ノードコンテナの `30599` →
NodePort／kube-proxy → Service → Pod。

**NodePort 自体は Kubernetes の Service で定義**し、**ホストまで運ぶ穴**がこの
`extraPortMappings` である。

### 関連ファイル

- `service-nodeport.yaml`: `type: NodePort` と `nodePort: 30599` の定義
- 経路の図: `../diagrams/kind-nodeport-extra-port-mappings.drawio` および
  `../images/kind-nodeport-extra-port-mappings.svg`。図中に両 YAML とノード内の
  転送（kube-proxy・Service・Pod）の対応を示す。
