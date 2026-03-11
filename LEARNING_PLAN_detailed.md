
# Kubernetes実践学習プラン（詳細コマンド追記版）

元の学習プランの意図はそのままにして、各「やること」「ハンズオン課題」「仕上げ課題」ごとに、実際に叩くコマンドと確認観点を追記した版です。

この版は **macOS + Homebrew + OrbStack（または Docker Desktop / Colima）+ kind + kubectl** を前提にしています。Ingress は **cloud-provider-kind** を使う流れで統一しています。`kubectl top` と HPA を扱うために **metrics-server** の導入手順も追加しています。

---

## 目的

ローカル環境だけで、Kubernetesを「触れる」レベルではなく、仕事で最低限回せるレベルまで引き上げる。

このプランの到達点は以下。

- Pod / Deployment / Service / Ingress / ConfigMap / Secret / Job / CronJob / HPA の役割を説明できる
- `kubectl` で基本的な調査、デバッグ、更新、ロールバックができる
- YAML を読んで構成の意図を把握し、自分で修正できる
- ローカルクラスタ上でアプリをデプロイし、障害を再現して切り分けできる
- 「開発者としてKubernetesを使う」「運用で困る点を見つける」という実務感覚を持つ

---

## 前提

対象者は Linux コマンドと Docker の基本を知っている想定。

ローカルで使うもの:

- OrbStack または Docker Desktop または Colima
- `kind`
- `kubectl`
- `kustomize`
- `helm`
- `cloud-provider-kind`
- `metrics-server`
- 1つ以上のサンプルアプリ

推奨は `kind`。軽く、クラスタを作り直しやすく、学習と検証に向いている。

---

## macOS 前提の環境構築

このプランは macOS 上で完結させる前提で進める。

- パッケージ管理は Homebrew を使う
- コンテナ実行基盤は `OrbStack`、`Docker Desktop`、`Colima` のいずれかを使う
- Kubernetes 学習用クラスタは `kind` を使う
- macOS では Linux ネイティブ環境と違い、OrbStack / Docker Desktop / Colima の起動確認を毎回意識する

### macOS での推奨構成

仕事に近い学習を優先するなら、まずは以下のどれかでよい。

- 第一候補: `OrbStack` + `kind`
- 手軽さ優先: `Docker Desktop` + `kind`
- 軽さ優先: `Colima` + `Docker CLI` + `kind`

この学習プランでは `kind` を軸に進める。OrbStack を使っているならそれをそのまま使ってよい。`docker info` が通ることだけ確認すればよい。

### 事前確認コマンド

まず、ターミナルで以下を確認する。

```bash
uname -sm
sw_vers
```
コマンドの意味:
- `uname -sm` は現在の OS カーネル名と CPU アーキテクチャを表示する。macOS で Intel か Apple Silicon かを確認するための基本コマンド。
- `sw_vers` は macOS のバージョン情報を表示する。環境依存の問題を切り分けるときの前提確認になる。


確認ポイント:

- Intel Mac なら `x86_64`
- Apple Silicon Mac なら `arm64`
- `sw_vers` で macOS バージョンを確認する
- 何かトラブルがあったときに、この2つの出力をメモしておくと切り分けしやすい

### Homebrew の準備

Homebrew 未導入ならインストールする。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
コマンドの意味:
- Homebrew の公式インストーラスクリプトを取得して `bash` で実行する。Homebrew 本体を未導入の macOS に入れるためのコマンド。


導入後は確認する。

```bash
brew --version
brew doctor
```
コマンドの意味:
- `brew --version` は Homebrew 自体のバージョンを確認する。インストール後に Homebrew が正常に入ったかを見る。
- `brew doctor` は Homebrew 環境の診断を行う。PATH や権限、壊れたリンクなど、後でインストール不良の原因になりそうな点を事前に洗い出す。


`brew doctor` で致命的な警告が出ていないことを確認する。

### 学習に必要なツールのインストール

```bash
brew install kubectl kind helm kustomize cloud-provider-kind
brew install --cask orbstack
```
コマンドの意味:
- `brew install kubectl kind helm kustomize cloud-provider-kind` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。
- `brew install --cask orbstack` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。


Colima を使う場合は追加で以下。

```bash
brew install colima docker
```
コマンドの意味:
- `brew install colima docker` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。


インストール確認:

```bash
kubectl version --client
kind version
helm version
kustomize version
cloud-provider-kind --help | head -n 5
docker version
```
コマンドの意味:
- `kubectl version --client` は `kubectl` クライアントのバージョンだけを表示する。CLI 自体が入っているかの確認用。
- `kind version` は kind コマンドのバージョンを表示する。ローカルクラスタ作成ツールが使える状態かを見る。
- `helm version` は Helm CLI のバージョンを表示する。Chart を扱う前の存在確認になる。
- `kustomize version` は kustomize のバージョンを表示する。overlay ベースの設定管理を始める前の確認。
- `cloud-provider-kind --help | head -n 5` は `cloud-provider-kind` のヘルプ先頭だけを表示する。コマンドが実行可能かを軽く確かめる目的。
- `docker version` は Docker クライアントとサーバーのバージョンを表示する。Engine と通信できているかの確認にもなる。


### OrbStack を使う場合

1. OrbStack を起動する
2. 初回セットアップを完了する
3. Docker Engine が使えることを確認する

確認コマンド:

```bash
docker info
docker run --rm hello-world
```
コマンドの意味:
- `docker info` は Docker Engine の状態や接続先、ランタイム情報を表示する。コンテナ基盤が起動しているかを最初に確認する代表的なコマンド。
- `docker run --rm hello-world` は動作確認用の最小コンテナを起動する。`--rm` は終了後にコンテナを自動削除する指定で、Engine が正常に動くかを手早く試せる。


### Docker Desktop を使う場合

1. Docker Desktop を起動する
2. 初回セットアップを完了する
3. Docker Engine が使えることを確認する

確認コマンド:

```bash
docker info
docker run --rm hello-world
```
コマンドの意味:
- `docker info` は Docker Engine の状態や接続先、ランタイム情報を表示する。コンテナ基盤が起動しているかを最初に確認する代表的なコマンド。
- `docker run --rm hello-world` は動作確認用の最小コンテナを起動する。`--rm` は終了後にコンテナを自動削除する指定で、Engine が正常に動くかを手早く試せる。


### Colima を使う場合

```bash
colima start --cpu 4 --memory 8 --disk 40
docker info
docker run --rm hello-world
```
コマンドの意味:
- `colima start --cpu 4 --memory 8 --disk 40` は Colima 仮想マシンを起動し、CPU- メモリ- ディスク容量も一緒に指定する。Docker 互換ランタイムの土台を立ち上げる操作。
- `docker info` は Docker Engine の状態や接続先、ランタイム情報を表示する。コンテナ基盤が起動しているかを最初に確認する代表的なコマンド。
- `docker run --rm hello-world` は動作確認用の最小コンテナを起動する。`--rm` は終了後にコンテナを自動削除する指定で、Engine が正常に動くかを手早く試せる。


`kind` を使う前に、必ず `docker info` が通る状態にする。

---

## 学習用リポジトリの初期化

この学習プランは Git 管理前提なので、最初に作業ディレクトリを作る。

```bash
mkdir -p ~/work/k8s-practice
cd ~/work/k8s-practice
git init
mkdir -p manifests/phase1 manifests/phase2 manifests/phase3 manifests/phase4
mkdir -p kustomize/base kustomize/overlays/dev kustomize/overlays/staging
mkdir -p helm apps notes scripts
touch README.md
```
コマンドの意味:
- `mkdir -p ~/work/k8s-practice` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `cd ~/work/k8s-practice` は作業ディレクトリを移動する。以後のファイル生成や `git init` の対象場所を揃えるために使う。
- `git init` は現在のディレクトリを Git リポジトリとして初期化する。学習中のマニフェストやメモを履歴管理できるようにする。
- `mkdir -p manifests/phase1 manifests/phase2 manifests/phase3 manifests/phase4` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `mkdir -p kustomize/base kustomize/overlays/dev kustomize/overlays/staging` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `mkdir -p helm apps notes scripts` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `touch README.md` は空ファイルを作る。すでに存在する場合は更新時刻だけを更新するので、ひな形作成に向いている。


最初のコミットを作る。

```bash
git add .
git commit -m "chore: initialize kubernetes practice repository"
```
コマンドの意味:
- `git add .` は現在のディレクトリ以下の変更をすべてステージする。最初のコミットに含めるファイルを Git に登録する操作。
- `git commit -m "chore: initialize kubernetes practice repository"` はステージ済み変更をコミットする。`-m` でコミットメッセージをその場で指定している。


---

## 学習用クラスタの作成

最初のクラスタはこれで十分。

### 1. kind クラスタを作る

```bash
kind create cluster --name local-dev
kubectl cluster-info --context kind-local-dev
kubectl get nodes -o wide
kubectl get namespaces
```
コマンドの意味:
- `kind create cluster --name local-dev` は kind で名前付きローカル Kubernetes クラスタを作成する。以後の `kubectl` 操作先になる control-plane ノードもここで立ち上がる。
- `kubectl cluster-info --context kind-local-dev` は指定コンテキストの API サーバーや CoreDNS など、クラスタの基本接続先情報を表示する。`kubectl` がそのクラスタへ到達できるかの確認用。
- `kubectl get nodes -o wide` は Node 一覧を詳細表示する。`Ready` 状態や内部 IP、OS、コンテナランタイムなどを確認できる。
- `kubectl get namespaces` はクラスタ内の Namespace 一覧を表示する。デフォルトで何があり、学習用 Namespace をどこに作るか把握するための基本確認。


### 2. `cloud-provider-kind` を別ターミナルで起動する

Ingress と LoadBalancer をローカルで扱うため、別ターミナルを開いて次を実行する。

```bash
sudo cloud-provider-kind
```
コマンドの意味:
- `sudo cloud-provider-kind` は kind クラスタ向けの簡易クラウドプロバイダ実装を管理者権限で起動する。`LoadBalancer` や Ingress に外向き IP を割り当てる補助役。


学習中はこのプロセスを落とさずに残す。

### 3. クラスタを削除するとき

```bash
kind delete cluster --name local-dev
```
コマンドの意味:
- `kind delete cluster --name local-dev` は指定した kind クラスタを削除する。クラスタ状態を一気に初期化したいときの片付けコマンド。


### 4. 問題が起きたときのログ回収

```bash
kind export logs ./kind-logs-local-dev --name local-dev
```
コマンドの意味:
- `kind export logs ./kind-logs-local-dev --name local-dev` はクラスタ関連コンテナのログや設定断片をローカルディレクトリへ書き出す。トラブル時に後からまとめて確認するためのログ収集。


---

## 学習のたびに最初に確認すること

macOS では「Kubernetes が壊れた」のではなく「OrbStack / Docker Desktop / Colima が起動していない」だけのことが多い。毎回これを先に確認する。

```bash
docker info
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```
コマンドの意味:
- `docker info` は Docker Engine の状態や接続先、ランタイム情報を表示する。コンテナ基盤が起動しているかを最初に確認する代表的なコマンド。
- `kubectl config current-context` は今 `kubectl` が向いているコンテキスト名を表示する。誤って別クラスタを操作しないための重要な確認。
- `kubectl get nodes` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。
- `kubectl get pods -A` は全 Namespace の Pod を一覧表示する。クラスタ全体が生きているか、システム Pod も含めて広く確認したいときに使う。


期待結果:

- `docker info` が成功する
- current-context が `kind-local-dev`
- Node が `Ready`
- `kubectl get pods -A` がタイムアウトせず返る

---

## 学習方針

- 毎回「読む」より先に「作る」
- 1トピックごとに必ず壊す
- 1トピックごとに必ず `kubectl` で調べる
- 仕組みの理解と、障害対応の手順をセットで覚える
- 学習成果はすべて Git 管理する

---

## 全体スケジュール

8週間、週4〜6時間を想定。

---

## Phase 1: 基礎操作と観察力をつける（1-2週）

### 目標

- クラスタ、Node、Namespace、Pod、Service の関係を掴む
- `kubectl get/describe/logs/exec/port-forward` を迷わず使えるようにする

### やること

#### 1. `kind` でローカルクラスタを作る

すでに未作成なら作る。

```bash
kind create cluster --name local-dev
kubectl cluster-info --context kind-local-dev
kubectl get nodes -o wide
```
コマンドの意味:
- `kind create cluster --name local-dev` は kind で名前付きローカル Kubernetes クラスタを作成する。以後の `kubectl` 操作先になる control-plane ノードもここで立ち上がる。
- `kubectl cluster-info --context kind-local-dev` は指定コンテキストの API サーバーや CoreDNS など、クラスタの基本接続先情報を表示する。`kubectl` がそのクラスタへ到達できるかの確認用。
- `kubectl get nodes -o wide` は Node 一覧を詳細表示する。`Ready` 状態や内部 IP、OS、コンテナランタイムなどを確認できる。


確認観点:

- context が `kind-local-dev`
- node が `Ready`
- control-plane ノードが1つ見える

#### 2. `kubectl` のコンテキスト切り替え、Namespace 操作を覚える

学習用 Namespace を作る。

```bash
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
kubectl config current-context
kubectl get ns
kubectl get pods
```
コマンドの意味:
- `kubectl create namespace practice` は新しい Namespace を作る。学習対象リソースを `default` から分離し、削除や観察をしやすくするための区画分け。
- `kubectl config set-context --current --namespace=practice` は現在のコンテキストに対して既定 Namespace を設定する。以後 `-n practice` を毎回書かなくても、その Namespace を前提に操作できる。
- `kubectl config current-context` は今 `kubectl` が向いているコンテキスト名を表示する。誤って別クラスタを操作しないための重要な確認。
- `kubectl get ns` は Namespace 一覧を短縮形で表示する。作成した `practice` が存在するかを素早く見る用途。
- `kubectl get pods` は現在の Namespace にある Pod 一覧を表示する。何もないことも含めて、その Namespace が正しく選ばれているかを確認しやすい。


現在の namespace を明示的に確認したいとき:

```bash
kubectl config view --minify --output 'jsonpath={..namespace}'; echo
```
コマンドの意味:
- `kubectl config view --minify --output 'jsonpath={..namespace}'` は現在のコンテキスト設定から、実際に既定 Namespace として解決される値だけを抽出する。末尾の `echo` は改行を入れて見やすくするため。


Namespace を切り替える練習:

```bash
kubectl config set-context --current --namespace=default
kubectl get pods
kubectl config set-context --current --namespace=practice
kubectl get pods
```
コマンドの意味:
- `kubectl config set-context --current --namespace=default` は現在のコンテキストに対して既定 Namespace を設定する。以後 `-n practice` を毎回書かなくても、その Namespace を前提に操作できる。
- `kubectl get pods` は現在の Namespace にある Pod 一覧を表示する。何もないことも含めて、その Namespace が正しく選ばれているかを確認しやすい。
- `kubectl config set-context --current --namespace=practice` は現在のコンテキストに対して既定 Namespace を設定する。以後 `-n practice` を毎回書かなくても、その Namespace を前提に操作できる。
- `kubectl get pods` は現在の Namespace にある Pod 一覧を表示する。何もないことも含めて、その Namespace が正しく選ばれているかを確認しやすい。


#### 3. `nginx` と簡単な Web アプリを Pod / Deployment として動かす

単体 Pod をまず作る。

```bash
kubectl run single-nginx \
  --image=nginx:1.27 \
  --restart=Never

kubectl get pod
kubectl describe pod single-nginx
kubectl logs single-nginx
```
コマンドの意味:
- `kubectl run single-nginx  --image=nginx:1.27  --restart=Never` は単発の Pod を即席で作る。`--image` で使うコンテナイメージを指定し、`--restart=Never` で Deployment ではなく素の Pod として起動している。
- `kubectl get pod` は現在 Namespace の Pod 一覧を単数形エイリアスで表示する。単発 Pod ができたかをすぐ確認するために使っている。
- `kubectl describe pod single-nginx` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl logs single-nginx` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。


次に Deployment を作る。

```bash
kubectl create deployment web --image=nginx:1.27
kubectl get deployment
kubectl get rs
kubectl get pods -l app=web -o wide
kubectl describe deployment web
```
コマンドの意味:
- `kubectl create deployment web --image=nginx:1.27` は Deployment を即席生成する。指定イメージで Pod の望ましい状態を保ち続けるコントローラを作る操作。
- `kubectl get deployment` は現在 Namespace の Deployment 一覧を表示する。Replica 数や READY 数を見て、コントローラが意図通り作られたかを確認する。
- `kubectl get rs` は ReplicaSet 一覧を表示する。Deployment の裏でどの ReplicaSet が作られ、どれが現在 Pod を持っているかを把握できる。
- `kubectl get pods -l app=web -o wide` は `app=web` ラベルの Pod に絞って詳細表示する。Deployment が作った Pod 群をラベルセレクタで確認する例。
- `kubectl describe deployment web` は Deployment の詳細とイベントを表示する。更新戦略、現在の ReplicaSet、過去のロールアウト状況、エラーイベントを読むのに使う。


簡単な echo アプリも動かす。

```bash
kubectl create deployment echo \
  --image=hashicorp/http-echo:1.0.0 \
  -- /http-echo -text="hello from echo"

kubectl expose deployment echo --port=5678 --target-port=5678 --type=ClusterIP
kubectl get deploy,svc,pod
```
コマンドの意味:
- `kubectl create deployment echo  --image=hashicorp/http-echo:1.0.0  -- /http-echo -text="hello from echo"` は Deployment を即席生成する。指定イメージで Pod の望ましい状態を保ち続けるコントローラを作る操作。
- `kubectl expose deployment echo --port=5678 --target-port=5678 --type=ClusterIP` は既存 Deployment を前提に Service を自動作成する。`--port` は Service 側の待受ポート、`--target-port` は Pod 側の転送先ポート、`--type` は公開方式を指定する。
- `kubectl get deploy,svc,pod` は Deployment- Service- Pod をまとめて一覧表示する。関連リソースを一度に見て接続関係を把握しやすくするための短い確認コマンド。


確認する。

```bash
kubectl port-forward svc/echo 5678:5678
```
コマンドの意味:
- `kubectl port-forward svc/echo 5678:5678` はローカル PC のポートを Kubernetes リソースのポートへトンネルする。クラスタ外公開を用意していなくても、手元ブラウザや `curl` から疎通確認できる。


別ターミナルで:

```bash
curl http://127.0.0.1:5678
```
コマンドの意味:
- `curl http://127.0.0.1:5678` はローカルに port-forward された HTTP エンドポイントへリクエストを送る。レスポンス本文が返るかで、Service 経由の疎通を確認している。


#### 4. `ClusterIP` と `NodePort` の違いを確認する

`web` Deployment を Service 化する。

```bash
kubectl expose deployment web \
  --name web-clusterip \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP

kubectl expose deployment web \
  --name web-nodeport \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```
コマンドの意味:
- `kubectl expose deployment web  --name web-clusterip  --port=80  --target-port=80  --type=ClusterIP` は既存 Deployment を前提に Service を自動作成する。`--port` は Service 側の待受ポート、`--target-port` は Pod 側の転送先ポート、`--type` は公開方式を指定する。
- `kubectl expose deployment web  --name web-nodeport  --port=80  --target-port=80  --type=NodePort` は既存 Deployment を前提に Service を自動作成する。`--port` は Service 側の待受ポート、`--target-port` は Pod 側の転送先ポート、`--type` は公開方式を指定する。


確認コマンド:

```bash
kubectl get svc
kubectl describe svc web-clusterip
kubectl describe svc web-nodeport
kubectl get endpoints web-clusterip
kubectl get endpoints web-nodeport
```
コマンドの意味:
- `kubectl get svc` は Service 一覧を表示する。ClusterIP や NodePort 番号、EXTERNAL-IP の有無を確認できる。
- `kubectl describe svc web-clusterip` は Service の詳細を表示する。Selector、Port 対応、Endpoints への接続先などを読み、なぜ到達できないかを調べるのに重要。
- `kubectl describe svc web-nodeport` は Service の詳細を表示する。Selector、Port 対応、Endpoints への接続先などを読み、なぜ到達できないかを調べるのに重要。
- `kubectl get endpoints web-clusterip` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。
- `kubectl get endpoints web-nodeport` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。


ClusterIP への確認は port-forward で行う。

```bash
kubectl port-forward svc/web-clusterip 8080:80
```
コマンドの意味:
- `kubectl port-forward svc/web-clusterip 8080:80` はローカル PC のポートを Kubernetes リソースのポートへトンネルする。クラスタ外公開を用意していなくても、手元ブラウザや `curl` から疎通確認できる。


別ターミナルで:

```bash
curl -I http://127.0.0.1:8080
```
コマンドの意味:
- `curl -I http://127.0.0.1:8080` は HTTP レスポンスヘッダだけを取得する。Web サーバーが 200 系で応答しているかを本文なしで手早く確認したいときに使う。


NodePort の割り当て番号だけ見たいとき:

```bash
kubectl get svc web-nodeport -o jsonpath='{.spec.ports[0].nodePort}'; echo
```
コマンドの意味:
- `kubectl get svc web-nodeport -o jsonpath='{.spec.ports[0].nodePort}'` は Service 定義の中から NodePort 番号だけを抜き出す。ポート割り当てを簡潔に確認したいときの `jsonpath` 利用例。


補足:
- kind + macOS では NodePort を「ホストからそのまま叩く」体験は環境差が出やすい
- ここでは `NodePort` の概念と Service の差分観察を主目的にする
- 実際の外部公開確認は Phase 3 の Ingress / LoadBalancer で行う

#### 5. Pod を削除して自己回復を観察する

まず Deployment 管理下の Pod を確認する。

```bash
kubectl get pods -l app=web
```
コマンドの意味:
- `kubectl get pods -l app=web` は `app=web` ラベルの Pod だけを一覧する。削除前にどの Pod が Deployment 配下にあるかを確認する。


削除する。

```bash
kubectl delete pod -l app=web
kubectl get pods -l app=web -w
```
コマンドの意味:
- `kubectl delete pod -l app=web` はラベル一致する Pod を削除する。Deployment が desired state を保つため新しい Pod を作り直す様子を観察するための操作。
- `kubectl get pods -l app=web -w` の `-w` は watch で、状態変化を継続表示する。Pod が消えて再作成される流れをリアルタイムに追える。


見どころ:

- 古い Pod が `Terminating`
- 新しい Pod が自動生成される
- ReplicaSet / Deployment が desired state を維持している

`Ctrl+C` で watch を止める。

---

### ハンズオン課題

#### 課題1. 単体 Pod を作る

YAML でも作る。

```bash
cat > manifests/phase1/single-pod.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: single-manifest-pod
  namespace: practice
  labels:
    app: single-manifest-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
EOF
```
コマンドの意味:
- `cat > manifests/phase1/single-pod.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase1/single-pod.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用する。

```bash
kubectl apply -f manifests/phase1/single-pod.yaml
kubectl get pod single-manifest-pod
kubectl describe pod single-manifest-pod
```
コマンドの意味:
- `kubectl apply -f manifests/phase1/single-pod.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get pod single-manifest-pod` は YAML から作った Pod が存在し、現在どの状態にあるかを確認する。
- `kubectl describe pod single-manifest-pod` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。


#### 課題2. Deployment 化して Replica を 3 にする

```bash
kubectl scale deployment web --replicas=3
kubectl get deployment web
kubectl get rs
kubectl get pods -l app=web -o wide
```
コマンドの意味:
- `kubectl scale deployment web --replicas=3` は Deployment の望ましい Pod 数を 3 に変更する。Replica 数の増減がどのように反映されるかを見るための操作。
- `kubectl get deployment web` は `web` Deployment 単体の READY 数や current/available replica 数を確認する。
- `kubectl get rs` は ReplicaSet 一覧を表示する。Deployment の裏でどの ReplicaSet が作られ、どれが現在 Pod を持っているかを把握できる。
- `kubectl get pods -l app=web -o wide` は `app=web` ラベルの Pod に絞って詳細表示する。Deployment が作った Pod 群をラベルセレクタで確認する例。


YAML で確認したい場合:

```bash
kubectl get deployment web -o yaml > manifests/phase1/web-deployment-exported.yaml
```
コマンドの意味:
- `kubectl get deployment web -o yaml > manifests/phase1/web-deployment-exported.yaml` は Deployment の現在状態を YAML 形式で取得し、ローカルファイルに保存する。CLI で即席作成したものをマニフェスト化して見直すときに便利。


#### 課題3. Service 経由でアクセスする

```bash
kubectl port-forward svc/web-clusterip 8080:80
```
コマンドの意味:
- `kubectl port-forward svc/web-clusterip 8080:80` はローカル PC のポートを Kubernetes リソースのポートへトンネルする。クラスタ外公開を用意していなくても、手元ブラウザや `curl` から疎通確認できる。


別ターミナルで:

```bash
curl -I http://127.0.0.1:8080
curl http://127.0.0.1:8080 | head
```
コマンドの意味:
- `curl -I http://127.0.0.1:8080` は HTTP レスポンスヘッダだけを取得する。Web サーバーが 200 系で応答しているかを本文なしで手早く確認したいときに使う。
- `curl http://127.0.0.1:8080 | head` はローカルに port-forward された HTTP エンドポイントへリクエストを送る。レスポンス本文が返るかで、Service 経由の疎通を確認している。


#### 課題4. イメージタグを更新して rollout を確認する

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl get pods -l app=web
```
コマンドの意味:
- `kubectl set image deployment/web nginx=nginx:1.26` は Deployment 内コンテナのイメージを更新する。宣言を変えることで RollingUpdate を発生させ、新旧 Pod の入れ替えを試す。
- `kubectl rollout status deployment/web` は Deployment のロールアウト進行を監視し、完了するか失敗するかを待って表示する。
- `kubectl rollout history deployment/web` は過去のリビジョン履歴を表示する。どの更新が行われたかを把握し、`undo` の対象確認にも使う。
- `kubectl get pods -l app=web` は `app=web` ラベルの Pod だけを一覧する。削除前にどの Pod が Deployment 配下にあるかを確認する。


差分を見る。

```bash
kubectl describe deployment web
```
コマンドの意味:
- `kubectl describe deployment web` は Deployment の詳細とイベントを表示する。更新戦略、現在の ReplicaSet、過去のロールアウト状況、エラーイベントを読むのに使う。


#### 課題5. わざと存在しないイメージタグにして失敗を観察する

```bash
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl get pods -l app=web
kubectl describe pod -l app=web
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```
コマンドの意味:
- `kubectl set image deployment/web nginx=nginx:does-not-exist` は Deployment 内コンテナのイメージを更新する。宣言を変えることで RollingUpdate を発生させ、新旧 Pod の入れ替えを試す。
- `kubectl get pods -l app=web` は `app=web` ラベルの Pod だけを一覧する。削除前にどの Pod が Deployment 配下にあるかを確認する。
- `kubectl describe pod -l app=web` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 20` はイベントを時系列順に並べ、最後の 20 件だけを見る。イメージ取得失敗や Probe 失敗など、直近の異常を素早く拾うのに有効。


戻す。

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl get pods -l app=web
```
コマンドの意味:
- `kubectl rollout undo deployment/web` は直前の安定リビジョンへ戻す。失敗したイメージ更新や設定変更を元に戻す代表的な復旧手順。
- `kubectl rollout status deployment/web` は Deployment のロールアウト進行を監視し、完了するか失敗するかを待って表示する。
- `kubectl get pods -l app=web` は `app=web` ラベルの Pod だけを一覧する。削除前にどの Pod が Deployment 配下にあるかを確認する。


---

### この段階で言えるようにすること

- なぜ Pod を直接使うより Deployment を使うのか
- `describe` と `logs` をどの順で見るべきか
- `CrashLoopBackOff` と `ImagePullBackOff` の違い

---

## Phase 2: 設定管理とアプリ運用の基本（3-4週）

### 目標

- ConfigMap / Secret / Probe / Resource の役割を理解する
- アプリが「動く」だけでなく「運用できる」状態を意識する

### 事前準備

この Phase ではファイルベースでマニフェストを管理する。最初にサンプル用ディレクトリを作る。

```bash
mkdir -p manifests/phase2
```
コマンドの意味:
- `mkdir -p manifests/phase2` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。


### やること

#### 1. 環境変数と設定ファイルを ConfigMap で注入する

ConfigMap を作る。

```bash
cat > manifests/phase2/app-configmap.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: practice
data:
  APP_MODE: "dev"
  APP_MESSAGE: "hello from configmap"
  index.html: |
    <html>
      <body>
        <h1>hello from configmap</h1>
      </body>
    </html>
EOF
```
コマンドの意味:
- `cat > manifests/phase2/app-configmap.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase2/app-configmap.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用する。

```bash
kubectl apply -f manifests/phase2/app-configmap.yaml
kubectl get configmap app-config -o yaml
```
コマンドの意味:
- `kubectl apply -f manifests/phase2/app-configmap.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get configmap app-config -o yaml` は ConfigMap の定義内容を YAML で表示する。キー名や値、実際に保存された内容をそのまま確認できる。


#### 2. Secret を使って機微情報を分離する

Secret を作る。

```bash
cat > manifests/phase2/app-secret.yaml <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
  namespace: practice
type: Opaque
stringData:
  API_KEY: "dummy-api-key"
  DB_PASSWORD: "dummy-password"
EOF
```
コマンドの意味:
- `cat > manifests/phase2/app-secret.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase2/app-secret.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用する。

```bash
kubectl apply -f manifests/phase2/app-secret.yaml
kubectl get secret app-secret
kubectl get secret app-secret -o yaml
```
コマンドの意味:
- `kubectl apply -f manifests/phase2/app-secret.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get secret app-secret` は Secret の存在と型を一覧表示で確認する。まずは作成できたかを軽く見る段階。
- `kubectl get secret app-secret -o yaml` は Secret を YAML で表示する。`data` は base64 表現で見えるので、ConfigMap と違ってそのまま平文で保持していないことも確認できる。


#### 3. ConfigMap / Secret / Probe / Resource を含む Deployment を作る

```bash
cat > manifests/phase2/app-deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-config-demo
  namespace: practice
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-config-demo
  template:
    metadata:
      labels:
        app: app-config-demo
    spec:
      containers:
        - name: app
          image: python:3.12-alpine
          command:
            - /bin/sh
            - -c
          args:
            - |
              mkdir -p /www
              cp /config/index.html /www/index.html
              python -m http.server 8080 --directory /www
          env:
            - name: APP_MODE
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: APP_MODE
            - name: APP_MESSAGE
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: APP_MESSAGE
            - name: API_KEY
              valueFrom:
                secretKeyRef:
                  name: app-secret
                  key: API_KEY
          ports:
            - containerPort: 8080
          volumeMounts:
            - name: config-volume
              mountPath: /config
            - name: secret-volume
              mountPath: /etc/secret
              readOnly: true
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "300m"
              memory: "256Mi"
      volumes:
        - name: config-volume
          configMap:
            name: app-config
        - name: secret-volume
          secret:
            secretName: app-secret
EOF
```
コマンドの意味:
- `cat > manifests/phase2/app-deployment.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase2/app-deployment.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


Service も作る。

```bash
cat > manifests/phase2/app-service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: app-config-demo
  namespace: practice
spec:
  selector:
    app: app-config-demo
  ports:
    - port: 8080
      targetPort: 8080
      protocol: TCP
EOF
```
コマンドの意味:
- `cat > manifests/phase2/app-service.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase2/app-service.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用する。

```bash
kubectl apply -f manifests/phase2/app-deployment.yaml
kubectl apply -f manifests/phase2/app-service.yaml
kubectl rollout status deployment/app-config-demo
kubectl get pods -l app=app-config-demo
kubectl describe deployment app-config-demo
```
コマンドの意味:
- `kubectl apply -f manifests/phase2/app-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase2/app-service.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl rollout status deployment/app-config-demo` は `app-config-demo` Deployment の更新完了を待つ。ConfigMap や Secret を使う複雑な Deployment でも、まず起動完了をここで確認する。
- `kubectl get pods -l app=app-config-demo` は対象アプリの Pod だけを絞って一覧表示する。起動有無や Ready 状態の確認用。
- `kubectl describe deployment app-config-demo` は Deployment の詳細とイベントを表示する。更新戦略、現在の ReplicaSet、過去のロールアウト状況、エラーイベントを読むのに使う。


中身を確認する。

```bash
kubectl exec deploy/app-config-demo -- env | grep -E 'APP_|API_KEY'
kubectl exec deploy/app-config-demo -- ls -l /etc/secret
kubectl exec deploy/app-config-demo -- cat /etc/secret/DB_PASSWORD
```
コマンドの意味:
- `kubectl exec deploy/app-config-demo -- env | grep -E 'APP_|API_KEY'` は Pod 内で `env` を実行し、その中から設定系環境変数だけを抽出する。ConfigMap と Secret が環境変数として注入されたかを確認している。
- `kubectl exec deploy/app-config-demo -- ls -l /etc/secret` は Secret をマウントしたディレクトリの中身を Pod 内で確認する。どのキーがファイル化されたかを見る。
- `kubectl exec deploy/app-config-demo -- cat /etc/secret/DB_PASSWORD` は Secret ボリュームとして注入されたファイル内容を読む。volume マウント経由で Secret が見えているかの確認。


疎通確認:

```bash
kubectl port-forward svc/app-config-demo 8081:8080
```
コマンドの意味:
- `kubectl port-forward svc/app-config-demo 8081:8080` はローカル PC のポートを Kubernetes リソースのポートへトンネルする。クラスタ外公開を用意していなくても、手元ブラウザや `curl` から疎通確認できる。


別ターミナルで:

```bash
curl http://127.0.0.1:8081
```
コマンドの意味:
- `curl http://127.0.0.1:8081` はローカルに port-forward された HTTP エンドポイントへリクエストを送る。レスポンス本文が返るかで、Service 経由の疎通を確認している。


#### 4. Liveness / Readiness Probe を設定する

上の Deployment にすでに設定済み。状態確認:

```bash
kubectl describe pod -l app=app-config-demo
kubectl get pod -l app=app-config-demo -w
```
コマンドの意味:
- `kubectl describe pod -l app=app-config-demo` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl get pod -l app=app-config-demo -w` は対象 Pod の状態変化を watch する。Probe 失敗による Ready 変化や再起動の流れを追える。


#### 5. CPU / Memory requests / limits を設定する

上の Deployment にすでに設定済み。確認:

```bash
kubectl get pod -l app=app-config-demo -o yaml | grep -A10 resources:
```
コマンドの意味:
- `kubectl get pod -l app=app-config-demo -o yaml | grep -A10 resources:` は Pod 実体の YAML から `resources` セクション周辺だけを抜き出す。requests/limits が実際に展開されたかを確認する簡易手段。


#### 6. 失敗時の挙動を観察する

後続の課題で意図的に壊す。

---

### ハンズオン課題

#### 課題1. アプリ設定を ConfigMap で切り替える

ConfigMap を書き換える。

```bash
kubectl edit configmap app-config
```
コマンドの意味:
- `kubectl edit configmap app-config` はエディタを開いて ConfigMap をその場で編集する。学習用には手早いが、本番では Git 管理されたマニフェスト変更を優先することが多い。


たとえば `APP_MESSAGE` や `index.html` を変える。変更後に Pod を再起動して反映を見る。

```bash
kubectl rollout restart deployment/app-config-demo
kubectl rollout status deployment/app-config-demo
kubectl port-forward svc/app-config-demo 8081:8080
```
コマンドの意味:
- `kubectl rollout restart deployment/app-config-demo` は Deployment の Pod テンプレートに再起動トリガーを入れ、Pod を順次作り直す。ConfigMap の内容を再読込させたいときに使う。
- `kubectl rollout status deployment/app-config-demo` は `app-config-demo` Deployment の更新完了を待つ。ConfigMap や Secret を使う複雑な Deployment でも、まず起動完了をここで確認する。
- `kubectl port-forward svc/app-config-demo 8081:8080` はローカル PC のポートを Kubernetes リソースのポートへトンネルする。クラスタ外公開を用意していなくても、手元ブラウザや `curl` から疎通確認できる。


別ターミナルで:

```bash
curl http://127.0.0.1:8081
```
コマンドの意味:
- `curl http://127.0.0.1:8081` はローカルに port-forward された HTTP エンドポイントへリクエストを送る。レスポンス本文が返るかで、Service 経由の疎通を確認している。


#### 課題2. Secret を env と volume の両方で使う

すでに両方入っているので確認する。

env 側の確認:

```bash
kubectl exec deploy/app-config-demo -- printenv API_KEY
```
コマンドの意味:
- `kubectl exec deploy/app-config-demo -- printenv API_KEY` は Pod 内で特定の環境変数値だけを表示する。Secret の env 注入確認として最短。


volume 側の確認:

```bash
kubectl exec deploy/app-config-demo -- ls -l /etc/secret
kubectl exec deploy/app-config-demo -- cat /etc/secret/API_KEY
kubectl exec deploy/app-config-demo -- cat /etc/secret/DB_PASSWORD
```
コマンドの意味:
- `kubectl exec deploy/app-config-demo -- ls -l /etc/secret` は Secret をマウントしたディレクトリの中身を Pod 内で確認する。どのキーがファイル化されたかを見る。
- `kubectl exec deploy/app-config-demo -- cat /etc/secret/API_KEY` は Secret マウントされた `API_KEY` ファイルの内容を読む。env と volume の両経路で Secret が使えることを確認している。
- `kubectl exec deploy/app-config-demo -- cat /etc/secret/DB_PASSWORD` は Secret ボリュームとして注入されたファイル内容を読む。volume マウント経由で Secret が見えているかの確認。


#### 課題3. Readiness Probe を壊して Service から外れる挙動を確認する

Readiness の path を壊す。

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/not-found"}
  ]'
```
コマンドの意味:
- `kubectl patch deployment app-config-demo  --type='json'  -p='[` は Deployment に対して部分更新をかける。ここでは JSON Patch で Probe の path だけを差し替え、わざと壊す／戻す練習をしている。
- `{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/not-found"}` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `]'` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。


観察する。

```bash
kubectl rollout status deployment/app-config-demo
kubectl get pods -l app=app-config-demo
kubectl describe pod -l app=app-config-demo
kubectl get endpoints app-config-demo -o yaml
kubectl get endpoints app-config-demo -o yaml
```
コマンドの意味:
- `kubectl rollout status deployment/app-config-demo` は `app-config-demo` Deployment の更新完了を待つ。ConfigMap や Secret を使う複雑な Deployment でも、まず起動完了をここで確認する。
- `kubectl get pods -l app=app-config-demo` は対象アプリの Pod だけを絞って一覧表示する。起動有無や Ready 状態の確認用。
- `kubectl describe pod -l app=app-config-demo` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl get endpoints app-config-demo -o yaml` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。


見どころ:

- Pod 自体は Running でも Ready にならない
- Endpoints から Pod が外れる
- Service 経由の疎通が失敗する

元に戻す。

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}
  ]'

kubectl rollout status deployment/app-config-demo
kubectl get endpoints app-config-demo
```
コマンドの意味:
- `kubectl patch deployment app-config-demo  --type='json'  -p='[` は Deployment に対して部分更新をかける。ここでは JSON Patch で Probe の path だけを差し替え、わざと壊す／戻す練習をしている。
- `{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `]'` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `kubectl rollout status deployment/app-config-demo` は `app-config-demo` Deployment の更新完了を待つ。ConfigMap や Secret を使う複雑な Deployment でも、まず起動完了をここで確認する。
- `kubectl get endpoints app-config-demo` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。


#### 課題4. Memory limit を低くして OOM を再現する

専用 Pod を作る。

```bash
cat > manifests/phase2/oom-pod.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
  namespace: practice
spec:
  containers:
    - name: oom-demo
      image: python:3.12-alpine
      command:
        - /bin/sh
        - -c
      args:
        - |
          python - <<'PY'
          x = []
          while True:
              x.append('x' * 1024 * 1024)
          PY
      resources:
        requests:
          memory: "32Mi"
          cpu: "100m"
        limits:
          memory: "64Mi"
          cpu: "200m"
EOF
```
コマンドの意味:
- `cat > manifests/phase2/oom-pod.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase2/oom-pod.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用して観察する。

```bash
kubectl apply -f manifests/phase2/oom-pod.yaml
kubectl get pod oom-demo -w
kubectl describe pod oom-demo
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```
コマンドの意味:
- `kubectl apply -f manifests/phase2/oom-pod.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get pod oom-demo -w` は `oom-demo` Pod の状態推移を watch する。再起動や `CrashLoopBackOff` への遷移が見やすい。
- `kubectl describe pod oom-demo` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 20` はイベントを時系列順に並べ、最後の 20 件だけを見る。イメージ取得失敗や Probe 失敗など、直近の異常を素早く拾うのに有効。


期待される観察:

- `OOMKilled`
- 再起動回数が増える
- `Last State: Terminated` に OOM の痕跡が出る

不要になったら削除。

```bash
kubectl delete pod oom-demo
```
コマンドの意味:
- `kubectl delete pod oom-demo` は再現用の単発 Pod を削除して片付ける。Deployment 管理下ではないので消したらそのまま終わる。


---

### この段階で言えるようにすること

- Readiness と Liveness の使い分け
- Secret を Git に直書きしない理由
- requests / limits がスケジューリングと安定性にどう効くか

---

## Phase 3: 実務っぽいデプロイと更新（5-6週）

### 目標

- 複数マニフェストを整理し、環境差分を管理できる
- 安全な更新、ロールバック、テンプレート化の考え方を持つ

### やること

#### 1. `kustomize` で base / overlays を分ける

まず base を作る。

```bash
mkdir -p kustomize/base
cat > kustomize/base/deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: practice
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
EOF
```
コマンドの意味:
- `mkdir -p kustomize/base` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `cat > kustomize/base/deployment.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `kustomize/base/deployment.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


```bash
cat > kustomize/base/service.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: webapp
  namespace: practice
spec:
  selector:
    app: webapp
  ports:
    - port: 80
      targetPort: 80
EOF
```
コマンドの意味:
- `cat > kustomize/base/service.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `kustomize/base/service.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


```bash
cat > kustomize/base/kustomization.yaml <<'EOF'
resources:
  - deployment.yaml
  - service.yaml
EOF
```
コマンドの意味:
- `cat > kustomize/base/kustomization.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `kustomize/base/kustomization.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


dev overlay:

```bash
mkdir -p kustomize/overlays/dev
cat > kustomize/overlays/dev/kustomization.yaml <<'EOF'
namespace: practice
resources:
  - ../../base
images:
  - name: nginx
    newName: nginx
    newTag: "1.27"
replicas:
  - name: webapp
    count: 1
commonLabels:
  env: dev
configMapGenerator:
  - name: webapp-env
    literals:
      - APP_ENV=dev
EOF
```
コマンドの意味:
- `mkdir -p kustomize/overlays/dev` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `cat > kustomize/overlays/dev/kustomization.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `kustomize/overlays/dev/kustomization.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


staging overlay:

```bash
mkdir -p kustomize/overlays/staging
cat > kustomize/overlays/staging/kustomization.yaml <<'EOF'
namespace: practice
resources:
  - ../../base
images:
  - name: nginx
    newName: nginx
    newTag: "1.26"
replicas:
  - name: webapp
    count: 2
commonLabels:
  env: staging
configMapGenerator:
  - name: webapp-env
    literals:
      - APP_ENV=staging
EOF
```
コマンドの意味:
- `mkdir -p kustomize/overlays/staging` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `cat > kustomize/overlays/staging/kustomization.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `kustomize/overlays/staging/kustomization.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


レンダリングして確認:

```bash
kustomize build kustomize/overlays/dev
kustomize build kustomize/overlays/staging
```
コマンドの意味:
- `kustomize build kustomize/overlays/dev` は kustomization をレンダリングし、最終的に Kubernetes へ送られる YAML を標準出力に表示する。適用前に差分やマージ結果を確認するために使う。
- `kustomize build kustomize/overlays/staging` は kustomization をレンダリングし、最終的に Kubernetes へ送られる YAML を標準出力に表示する。適用前に差分やマージ結果を確認するために使う。


適用:

```bash
kubectl apply -k kustomize/overlays/dev
kubectl get deploy,svc,pod -l app=webapp
```
コマンドの意味:
- `kubectl apply -k kustomize/overlays/dev` は kustomize ディレクトリをそのまま Kubernetes に適用する。base と overlay の合成結果を直接クラスタへ反映する操作。
- `kubectl get deploy,svc,pod -l app=webapp` は `webapp` 関連の主要リソースだけをまとめて確認する。overlay 適用結果の観察に向いている。


#### 2. `helm` で values による差し替えを体験する

Chart を作る。

```bash
helm create helm/webapp
tree helm/webapp
```
コマンドの意味:
- `helm create helm/webapp` は Helm のひな形 Chart を生成する。`templates/`, `values.yaml`, `Chart.yaml` などの基本構成が一式できる。
- `tree helm/webapp` はディレクトリ構造を木構造で表示する。生成された Helm Chart の全体像をざっと把握するのに使う。


まずテンプレート結果を確認する。

```bash
helm template practice-web helm/webapp --namespace practice | head -n 80
```
コマンドの意味:
- `helm template practice-web helm/webapp --namespace practice | head -n 80` は Helm Chart をクラスタへ送らず、values を反映したマニフェストだけをレンダリング表示する。テンプレート結果の確認用。


簡易値でインストールする。

```bash
helm upgrade --install practice-web helm/webapp \
  --namespace practice \
  --create-namespace \
  --set replicaCount=2 \
  --set image.repository=nginx \
  --set image.tag=1.27
```
コマンドの意味:
- `helm upgrade --install practice-web helm/webapp  --namespace practice  --create-namespace  --set replicaCount=2  --set image.repository=nginx  --set image.tag=1.27` は Release がなければインストールし、あれば更新する。Helm 運用の基本コマンドで、`--set` で一時的な値上書きもしている。


確認:

```bash
helm list -n practice
kubectl get deploy,svc,pod -n practice
```
コマンドの意味:
- `helm list -n practice` は `practice` Namespace の Helm Release 一覧を表示する。今どの Release が管理対象として入っているかを見る。
- `kubectl get deploy,svc,pod -n practice` は `practice` Namespace に限定して主要リソースを一覧表示する。Helm 反映結果の確認。


値を変えて再適用する。

```bash
helm upgrade practice-web helm/webapp \
  --namespace practice \
  --set replicaCount=1 \
  --set image.repository=nginx \
  --set image.tag=1.26
```
コマンドの意味:
- `helm upgrade practice-web helm/webapp  --namespace practice  --set replicaCount=1  --set image.repository=nginx  --set image.tag=1.26` は既存 Release `practice-web` を更新する。values の変更だけで Replica 数やタグがどう変わるかを確認する練習。


#### 3. RollingUpdate と rollout history / undo を使う

更新する。

```bash
kubectl set image deployment/webapp nginx=nginx:1.26
kubectl rollout status deployment/webapp
kubectl rollout history deployment/webapp
kubectl get rs
```
コマンドの意味:
- `kubectl set image deployment/webapp nginx=nginx:1.26` は `webapp` Deployment のコンテナイメージを更新する。RollingUpdate の挙動観察用。
- `kubectl rollout status deployment/webapp` は `webapp` のロールアウト完了を待つ。失敗するとタイムアウトや進行停止が見える。
- `kubectl rollout history deployment/webapp` は `webapp` のリビジョン履歴を表示する。更新が積み上がっているか、戻す対象が何かを見る。
- `kubectl get rs` は ReplicaSet 一覧を表示する。Deployment の裏でどの ReplicaSet が作られ、どれが現在 Pod を持っているかを把握できる。


失敗させて戻す。

```bash
kubectl set image deployment/webapp nginx=nginx:notfound
kubectl rollout status deployment/webapp --timeout=60s
kubectl describe deployment webapp
kubectl get events --sort-by=.lastTimestamp | tail -n 20
kubectl rollout undo deployment/webapp
kubectl rollout status deployment/webapp
```
コマンドの意味:
- `kubectl set image deployment/webapp nginx=nginx:notfound` は `webapp` Deployment のコンテナイメージを更新する。RollingUpdate の挙動観察用。
- `kubectl rollout status deployment/webapp --timeout=60s` は `webapp` の更新完了を最大 60 秒まで待つ。壊れたイメージでハングしたときに延々待たないよう制限している。
- `kubectl describe deployment webapp` は Deployment の詳細とイベントを表示する。更新戦略、現在の ReplicaSet、過去のロールアウト状況、エラーイベントを読むのに使う。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 20` はイベントを時系列順に並べ、最後の 20 件だけを見る。イメージ取得失敗や Probe 失敗など、直近の異常を素早く拾うのに有効。
- `kubectl rollout undo deployment/webapp` は `webapp` を直前の安定版へ戻す。失敗リリースをすぐに退避する操作。
- `kubectl rollout status deployment/webapp` は `webapp` のロールアウト完了を待つ。失敗するとタイムアウトや進行停止が見える。


#### 4. Ingress を立ててローカルルーティングする

まず `cloud-provider-kind` をまだ起動していなければ起動する。

```bash
sudo cloud-provider-kind
```
コマンドの意味:
- `sudo cloud-provider-kind` は kind クラスタ向けの簡易クラウドプロバイダ実装を管理者権限で起動する。`LoadBalancer` や Ingress に外向き IP を割り当てる補助役。


次にルーティング対象の 2 Deployment を作る。

```bash
cat > manifests/phase3/api-deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: practice
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:1.0.0
          args:
            - "-text=api response"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: practice
spec:
  selector:
    app: api
  ports:
    - port: 5678
      targetPort: 5678
EOF
```
コマンドの意味:
- `cat > manifests/phase3/api-deployment.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase3/api-deployment.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


```bash
cat > manifests/phase3/web-deployment.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: practice
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-simple
  template:
    metadata:
      labels:
        app: web-simple
    spec:
      containers:
        - name: web
          image: hashicorp/http-echo:1.0.0
          args:
            - "-text=web response"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: practice
spec:
  selector:
    app: web-simple
  ports:
    - port: 5678
      targetPort: 5678
EOF
```
コマンドの意味:
- `cat > manifests/phase3/web-deployment.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase3/web-deployment.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


```bash
cat > manifests/phase3/ingress.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: practice
spec:
  rules:
    - http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 5678
          - path: /web
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 5678
EOF
```
コマンドの意味:
- `cat > manifests/phase3/ingress.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase3/ingress.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用:

```bash
kubectl apply -f manifests/phase3/api-deployment.yaml
kubectl apply -f manifests/phase3/web-deployment.yaml
kubectl apply -f manifests/phase3/ingress.yaml
kubectl get deploy,svc,ingress
```
コマンドの意味:
- `kubectl apply -f manifests/phase3/api-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase3/web-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase3/ingress.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get deploy,svc,ingress` は Ingress 導入時に関係する主要リソースをまとめて一覧する。ルーティング対象と入口がそろったか確認する。


Ingress の IP を取得:

```bash
INGRESS_IP=$(kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "$INGRESS_IP"
```
コマンドの意味:
- `INGRESS_IP=$(...)` はコマンド置換で、括弧内の実行結果をシェル変数 `INGRESS_IP` に入れる。ここでは後続の `curl` などで再利用しやすくしている。中でやっていることは次の通り。`kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}'` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。
- `echo "$INGRESS_IP"` は値や文字列を標準出力に表示する。直前に取得した変数や `jsonpath` の結果が意図どおりかを目視確認するために使っている。


疎通確認:

```bash
curl "http://${INGRESS_IP}/api"
curl "http://${INGRESS_IP}/web"
```
コマンドの意味:
- `curl "http://${INGRESS_IP}/api"` は Ingress に割り当てられた IP の `/api` パスへリクエストを送り、`api` Service に正しく振り分けられるかを確認する。
- `curl "http://${INGRESS_IP}/web"` は Ingress の `/web` パスへリクエストを送り、`web` Service へルーティングされるかを確認する。


---

### ハンズオン課題

#### 課題1. `dev` と `staging` の差分を `kustomize` で管理する

```bash
kubectl delete deployment webapp --ignore-not-found
kubectl delete service webapp --ignore-not-found

kubectl apply -k kustomize/overlays/dev
kubectl get deploy webapp -o yaml | grep -A5 replicas:
kubectl get pods -l app=webapp --show-labels

kubectl delete -k kustomize/overlays/dev
kubectl apply -k kustomize/overlays/staging
kubectl get deploy webapp -o yaml | grep -A5 replicas:
kubectl get pods -l app=webapp --show-labels
```
コマンドの意味:
- `kubectl delete deployment webapp --ignore-not-found` は `webapp` Deployment を削除する。`--ignore-not-found` により、まだ存在しなくてもエラーにしない。
- `kubectl delete service webapp --ignore-not-found` は `webapp` Service を削除して状態をリセットする。存在しない場合も失敗扱いにしない。
- `kubectl apply -k kustomize/overlays/dev` は kustomize ディレクトリをそのまま Kubernetes に適用する。base と overlay の合成結果を直接クラスタへ反映する操作。
- `kubectl get deploy webapp -o yaml | grep -A5 replicas:` は Deployment YAML から replica 数周辺を抜き出す。overlay ごとのスケール差分を確認する簡易方法。
- `kubectl get pods -l app=webapp --show-labels` は Pod 一覧にラベル列も付けて表示する。`env=dev` など overlay 由来のラベルが乗ったかを確認できる。
- `kubectl delete -k kustomize/overlays/dev` は kustomization のレンダリング結果に対応するリソースをまとめて削除する。overlay 切り替え前の掃除に便利。
- `kubectl apply -k kustomize/overlays/staging` は kustomize ディレクトリをそのまま Kubernetes に適用する。base と overlay の合成結果を直接クラスタへ反映する操作。
- `kubectl get deploy webapp -o yaml | grep -A5 replicas:` は Deployment YAML から replica 数周辺を抜き出す。overlay ごとのスケール差分を確認する簡易方法。
- `kubectl get pods -l app=webapp --show-labels` は Pod 一覧にラベル列も付けて表示する。`env=dev` など overlay 由来のラベルが乗ったかを確認できる。


#### 課題2. Replica 数、タグ、環境変数を環境ごとに変える

kustomization を編集し、以下を切り替える。

- `replicas`
- `images.newTag`
- `configMapGenerator` の値

変更後に反映確認:

```bash
kubectl apply -k kustomize/overlays/dev
kubectl get deploy webapp -o yaml
kubectl get configmap
```
コマンドの意味:
- `kubectl apply -k kustomize/overlays/dev` は kustomize ディレクトリをそのまま Kubernetes に適用する。base と overlay の合成結果を直接クラスタへ反映する操作。
- `kubectl get deploy webapp -o yaml` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。
- `kubectl get configmap` は ConfigMap 一覧を表示する。kustomize の `configMapGenerator` が生成した名前付き ConfigMap の存在確認に使う。


#### 課題3. 壊れたリリースを `rollout undo` で戻す

```bash
kubectl set image deployment/webapp nginx=nginx:bad-tag
kubectl rollout status deployment/webapp --timeout=60s
kubectl describe deployment/webapp
kubectl rollout undo deployment/webapp
kubectl rollout status deployment/webapp
```
コマンドの意味:
- `kubectl set image deployment/webapp nginx=nginx:bad-tag` は `webapp` Deployment のコンテナイメージを更新する。RollingUpdate の挙動観察用。
- `kubectl rollout status deployment/webapp --timeout=60s` は `webapp` の更新完了を最大 60 秒まで待つ。壊れたイメージでハングしたときに延々待たないよう制限している。
- `kubectl describe deployment/webapp` は対象リソースの詳細状態とイベントを表示する。`get` では見えない失敗理由や内部状態を確認するための調査コマンド。
- `kubectl rollout undo deployment/webapp` は `webapp` を直前の安定版へ戻す。失敗リリースをすぐに退避する操作。
- `kubectl rollout status deployment/webapp` は `webapp` のロールアウト完了を待つ。失敗するとタイムアウトや進行停止が見える。


#### 課題4. Ingress で `/api` と `/web` を別 Service に振り分ける

すでに作成済み。確認する。

```bash
kubectl describe ingress app-ingress
kubectl get ingress app-ingress -o yaml
INGRESS_IP=$(kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl "http://${INGRESS_IP}/api"
curl "http://${INGRESS_IP}/web"
```
コマンドの意味:
- `kubectl describe ingress app-ingress` は Ingress のルールやバックエンド Service、イベントを詳細表示する。ルーティング設定ミスを調べるときに見る。
- `kubectl get ingress app-ingress -o yaml` は Ingress 定義全体を YAML で表示する。ルール、path、backend の対応をそのまま確認できる。
- `INGRESS_IP=$(...)` はコマンド置換で、括弧内の実行結果をシェル変数 `INGRESS_IP` に入れる。ここでは後続の `curl` などで再利用しやすくしている。中でやっていることは次の通り。`kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}'` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。
- `curl "http://${INGRESS_IP}/api"` は Ingress に割り当てられた IP の `/api` パスへリクエストを送り、`api` Service に正しく振り分けられるかを確認する。
- `curl "http://${INGRESS_IP}/web"` は Ingress の `/web` パスへリクエストを送り、`web` Service へルーティングされるかを確認する。


壊して直す練習:

```bash
kubectl edit ingress app-ingress
```
コマンドの意味:
- `kubectl edit ingress app-ingress` は Ingress をその場で編集する。学習では、あえて service 名を壊して挙動差を見るために使っている。


`service.name` をわざと間違える。反映後:

```bash
kubectl describe ingress app-ingress
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```
コマンドの意味:
- `kubectl describe ingress app-ingress` は Ingress のルールやバックエンド Service、イベントを詳細表示する。ルーティング設定ミスを調べるときに見る。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 20` はイベントを時系列順に並べ、最後の 20 件だけを見る。イメージ取得失敗や Probe 失敗など、直近の異常を素早く拾うのに有効。


直したら再確認。

---

### この段階で言えるようにすること

- 生 YAML 管理がつらくなる理由
- `kustomize` と `helm` の使い分け
- RollingUpdate 中に何を監視するか

---

## Phase 4: バッチ、スケール、障害対応（7-8週）

### 目標

- Web アプリ以外のワークロードを扱う
- 障害時の見方と復旧手順を持つ

### 事前準備: metrics-server の導入

`kubectl top` と HPA のために metrics-server を入れる。

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl rollout status deployment/metrics-server -n kube-system
kubectl get apiservices | grep metrics
kubectl top nodes
kubectl top pods -A
```
コマンドの意味:
- `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl rollout status deployment/metrics-server -n kube-system` は system Namespace に入る metrics-server の起動完了を待つ。
- `kubectl get apiservices | grep metrics` は APIService 一覧から metrics 系エントリだけを抜き出す。metrics API が登録されたかの確認。
- `kubectl top nodes` は各 Node の CPU- メモリ使用量を表示する。metrics-server が正しく動いているかの実用的な確認にもなる。
- `kubectl top pods -A` は全 Namespace の Pod 使用量を表示する。負荷試験や OOM/CPU 圧迫の観察に使う。


環境によっては kind のテスト用途で `--kubelet-insecure-tls` が必要になることがある。その場合は以下でパッチする。

```bash
kubectl patch deployment metrics-server -n kube-system \
  --type='json' \
  -p='[
    {"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}
  ]'

kubectl rollout status deployment/metrics-server -n kube-system
kubectl top nodes
```
コマンドの意味:
- `kubectl patch deployment metrics-server -n kube-system  --type='json'  -p='[` は metrics-server Deployment の引数だけを部分変更する。kind 環境で kubelet 証明書検証に失敗する場合の学習用回避策として `--kubelet-insecure-tls` を追加している。
- `{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `]'` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `kubectl rollout status deployment/metrics-server -n kube-system` は system Namespace に入る metrics-server の起動完了を待つ。
- `kubectl top nodes` は各 Node の CPU- メモリ使用量を表示する。metrics-server が正しく動いているかの実用的な確認にもなる。


### やること

#### 1. Job / CronJob を動かす

Job を作る。

```bash
cat > manifests/phase4/job.yaml <<'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
  namespace: practice
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: hello
          image: busybox:1.36
          command:
            - /bin/sh
            - -c
            - date; echo "hello from job"; sleep 5
  backoffLimit: 1
EOF
```
コマンドの意味:
- `cat > manifests/phase4/job.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase4/job.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用と確認:

```bash
kubectl apply -f manifests/phase4/job.yaml
kubectl get jobs
kubectl get pods --selector=job-name=hello-job
kubectl logs job/hello-job
kubectl describe job hello-job
```
コマンドの意味:
- `kubectl apply -f manifests/phase4/job.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get jobs` は Job 一覧を表示する。単発バッチが完了したか、失敗したか、成功回数はいくつかを見る。
- `kubectl get pods --selector=job-name=hello-job` は `hello-job` が生成した Pod だけを selector で絞って見る。Job 本体と実行 Pod の関係を追うため。
- `kubectl logs job/hello-job` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。
- `kubectl describe job hello-job` は Job の実行回数、完了状況、失敗再試行回数、イベントを表示する。


CronJob を作る。

```bash
cat > manifests/phase4/cronjob.yaml <<'EOF'
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-cron
  namespace: practice
spec:
  schedule: "*/2 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: hello
              image: busybox:1.36
              command:
                - /bin/sh
                - -c
                - date; echo "hello from cronjob"
EOF
```
コマンドの意味:
- `cat > manifests/phase4/cronjob.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase4/cronjob.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用と確認:

```bash
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl get cronjob
kubectl get jobs --watch
```
コマンドの意味:
- `kubectl apply -f manifests/phase4/cronjob.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get cronjob` は CronJob 一覧を表示する。スケジュール定義が入ったかを確認する。
- `kubectl get jobs --watch` は Job 一覧を watch し続ける。CronJob から新しい Job が定期的に生まれる様子を見るのに向いている。


数分待ってから:

```bash
kubectl get jobs
kubectl get pods
kubectl logs -l job-name=$(kubectl get jobs -o jsonpath='{.items[0].metadata.name}')
```
コマンドの意味:
- `kubectl get jobs` は Job 一覧を表示する。単発バッチが完了したか、失敗したか、成功回数はいくつかを見る。
- `kubectl get pods` は現在の Namespace にある Pod 一覧を表示する。何もないことも含めて、その Namespace が正しく選ばれているかを確認しやすい。
- `kubectl logs -l job-name=$(kubectl get jobs -o jsonpath='{.items[0].metadata.name}')` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。


#### 2. HPA を試す

HPA 用 Deployment を作る。

```bash
cat > manifests/phase4/hpa-demo.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo
  namespace: practice
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hpa-demo
  template:
    metadata:
      labels:
        app: hpa-demo
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
            limits:
              cpu: 500m
---
apiVersion: v1
kind: Service
metadata:
  name: hpa-demo
  namespace: practice
spec:
  selector:
    app: hpa-demo
  ports:
    - port: 80
      targetPort: 80
EOF
```
コマンドの意味:
- `cat > manifests/phase4/hpa-demo.yaml <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `manifests/phase4/hpa-demo.yaml` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


適用する。

```bash
kubectl apply -f manifests/phase4/hpa-demo.yaml
kubectl autoscale deployment hpa-demo \
  --cpu-percent=50 \
  --min=1 \
  --max=10
kubectl get hpa
kubectl get deploy hpa-demo
```
コマンドの意味:
- `kubectl apply -f manifests/phase4/hpa-demo.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl autoscale deployment hpa-demo  --cpu-percent=50  --min=1  --max=10` は `hpa-demo` Deployment に対する HorizontalPodAutoscaler を作成する。CPU 使用率 50% を目標に、Pod 数を 1〜10 の範囲で自動調整させる。
- `kubectl get hpa` は HPA 一覧を表示する。現在の目標値、実測値、MIN/MAX、REPLICAS をまとめて確認できる。
- `kubectl get deploy hpa-demo` は HPA 対象 Deployment の現在 replica 数を見る。HPA によるスケール結果の確認。


負荷生成 Pod を作る。

```bash
kubectl run -i --tty load-generator \
  --rm \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh
```
コマンドの意味:
- `kubectl run -i --tty load-generator  --rm  --image=busybox:1.36  --restart=Never  -- /bin/sh` は対話モード付きの一時 Pod `load-generator` を起動する。`--rm` なので終了時に自動削除され、そこから手動で負荷発生ループを実行する。


起動したシェルの中で:

```bash
while true; do wget -q -O- http://hpa-demo; done
```
コマンドの意味:
- `while true; do wget -q -O- http://hpa-demo; done` は無限ループで `hpa-demo` に HTTP リクエストを送り続け、CPU 使用率を上げて HPA がスケールする条件を作る。`-q` は進捗表示を消し、`-O-` はレスポンスを標準出力に流す指定。


別ターミナルで監視:

```bash
kubectl get hpa hpa-demo -w
kubectl get deployment hpa-demo -w
kubectl top pods -l app=hpa-demo
```
コマンドの意味:
- `kubectl get hpa hpa-demo -w` は特定 HPA を watch し、CPU 指標や replica 数の変化をリアルタイムで追う。
- `kubectl get deployment hpa-demo -w` は HPA の判断に応じて Deployment の replica 数が増減する様子を watch する。
- `kubectl top pods -l app=hpa-demo` は HPA 対象 Pod だけの CPU- メモリ使用量を表示する。実測負荷とスケール判断の対応を確認する。


負荷を止めるには load-generator 側で `Ctrl+C`、その後 `exit`。

#### 3. Node 障害や Pod 障害を模した訓練をする

Pod 障害:

```bash
kubectl delete pod -l app=hpa-demo
kubectl get pods -l app=hpa-demo -w
```
コマンドの意味:
- `kubectl delete pod -l app=hpa-demo` は HPA 対象 Pod を削除する。Deployment が自己回復させる様子を観察するための障害擬似再現。
- `kubectl get pods -l app=hpa-demo -w` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。


Node 情報の見方:

```bash
kubectl get nodes -o wide
kubectl describe node
```
コマンドの意味:
- `kubectl get nodes -o wide` は Node 一覧を詳細表示する。`Ready` 状態や内部 IP、OS、コンテナランタイムなどを確認できる。
- `kubectl describe node` は Node 詳細を表示する。Capacity/Allocatable、条件、割り当て済み Pod、イベントなどを読み、ノード側問題を調べる。


kind では本物のクラウド障害は起こせないが、ノード状態確認の癖をつける。

#### 4. `kubectl top` や Events を使って状況把握する

```bash
kubectl top nodes
kubectl top pods -A
kubectl get events --sort-by=.lastTimestamp | tail -n 30
```
コマンドの意味:
- `kubectl top nodes` は各 Node の CPU- メモリ使用量を表示する。metrics-server が正しく動いているかの実用的な確認にもなる。
- `kubectl top pods -A` は全 Namespace の Pod 使用量を表示する。負荷試験や OOM/CPU 圧迫の観察に使う。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 30` は直近 30 件のイベントを時系列で見る。障害演習ではまずこれで全体の異常を拾う癖をつける。


---

### ハンズオン課題

#### 課題1. 定期バッチを CronJob で実行する

```bash
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl get cronjob
kubectl get jobs --watch
```
コマンドの意味:
- `kubectl apply -f manifests/phase4/cronjob.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get cronjob` は CronJob 一覧を表示する。スケジュール定義が入ったかを確認する。
- `kubectl get jobs --watch` は Job 一覧を watch し続ける。CronJob から新しい Job が定期的に生まれる様子を見るのに向いている。


過去実行履歴を見たいとき:

```bash
kubectl describe cronjob hello-cron
kubectl get jobs
kubectl get pods --selector=job-name
```
コマンドの意味:
- `kubectl describe cronjob hello-cron` は対象リソースの詳細状態とイベントを表示する。`get` では見えない失敗理由や内部状態を確認するための調査コマンド。
- `kubectl get jobs` は Job 一覧を表示する。単発バッチが完了したか、失敗したか、成功回数はいくつかを見る。
- `kubectl get pods --selector=job-name` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。


#### 課題2. 負荷生成して HPA を観察する

metrics-server が動作していることを確認してから実施。

```bash
kubectl top pods -A
kubectl get hpa
kubectl get deployment hpa-demo
```
コマンドの意味:
- `kubectl top pods -A` は全 Namespace の Pod 使用量を表示する。負荷試験や OOM/CPU 圧迫の観察に使う。
- `kubectl get hpa` は HPA 一覧を表示する。現在の目標値、実測値、MIN/MAX、REPLICAS をまとめて確認できる。
- `kubectl get deployment hpa-demo` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。


負荷生成後の観察:

```bash
kubectl get hpa hpa-demo -w
kubectl get deployment hpa-demo -w
kubectl top pods -l app=hpa-demo
```
コマンドの意味:
- `kubectl get hpa hpa-demo -w` は特定 HPA を watch し、CPU 指標や replica 数の変化をリアルタイムで追う。
- `kubectl get deployment hpa-demo -w` は HPA の判断に応じて Deployment の replica 数が増減する様子を watch する。
- `kubectl top pods -l app=hpa-demo` は HPA 対象 Pod だけの CPU- メモリ使用量を表示する。実測負荷とスケール判断の対応を確認する。


#### 課題3. Pod を強制削除して復旧を見る

```bash
kubectl get pods -l app=hpa-demo
kubectl delete pod -l app=hpa-demo --grace-period=0 --force
kubectl get pods -l app=hpa-demo -w
```
コマンドの意味:
- `kubectl get pods -l app=hpa-demo` は対象 Pod 群の現状確認。強制削除前に何が存在するかを見る。
- `kubectl delete pod -l app=hpa-demo --grace-period=0 --force` は猶予なく Pod を強制削除する。通常終了処理を待たずに消すので、急な障害や強制復旧の挙動を見る練習になる。
- `kubectl get pods -l app=hpa-demo -w` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。


#### 課題4. ラベル不一致で Service 到達不能を作り、原因を特定する

Service selector を壊す。

```bash
kubectl patch service hpa-demo \
  --type='merge' \
  -p='{"spec":{"selector":{"app":"wrong-label"}}}'
```
コマンドの意味:
- `kubectl patch service hpa-demo  --type='merge'  -p='{"spec":{"selector":{"app":"wrong-label"}}}'` は Service の selector だけを部分変更する。わざと間違ったラベルにして Endpoints が空になる状態を作り、到達不能を再現している。


確認:

```bash
kubectl get svc hpa-demo -o yaml
kubectl get endpoints hpa-demo -o yaml
kubectl describe svc hpa-demo
```
コマンドの意味:
- `kubectl get svc hpa-demo -o yaml` は Service 定義全体を見て selector や port 設定を確認する。
- `kubectl get endpoints hpa-demo -o yaml` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。
- `kubectl describe svc hpa-demo` は Service の詳細を表示する。Selector、Port 対応、Endpoints への接続先などを読み、なぜ到達できないかを調べるのに重要。


戻す。

```bash
kubectl patch service hpa-demo \
  --type='merge' \
  -p='{"spec":{"selector":{"app":"hpa-demo"}}}'
kubectl get endpoints hpa-demo
```
コマンドの意味:
- `kubectl patch service hpa-demo  --type='merge'  -p='{"spec":{"selector":{"app":"hpa-demo"}}}'` は Service の selector だけを部分変更する。わざと間違ったラベルにして Endpoints が空になる状態を作り、到達不能を再現している。
- `kubectl get endpoints hpa-demo` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。


#### 課題5. Probe 設定ミス、イメージ不正、環境変数欠落の3種類を切り分ける

1つずつやる。

Probe 設定ミス:

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/bad"}
  ]'
kubectl describe pod -l app=app-config-demo
```
コマンドの意味:
- `kubectl patch deployment app-config-demo  --type='json'  -p='[` は Deployment に対して部分更新をかける。ここでは JSON Patch で Probe の path だけを差し替え、わざと壊す／戻す練習をしている。
- `{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/bad"}` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `]'` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `kubectl describe pod -l app=app-config-demo` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。


イメージ不正:

```bash
kubectl set image deployment/app-config-demo app=python:notfound
kubectl get pods -l app=app-config-demo
kubectl describe pod -l app=app-config-demo
kubectl rollout undo deployment/app-config-demo
```
コマンドの意味:
- `kubectl set image deployment/app-config-demo app=python:notfound` は `app-config-demo` Deployment のコンテナイメージを壊れた値に更新する。`ImagePullBackOff` の再現用。
- `kubectl get pods -l app=app-config-demo` は対象アプリの Pod だけを絞って一覧表示する。起動有無や Ready 状態の確認用。
- `kubectl describe pod -l app=app-config-demo` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl rollout undo deployment/app-config-demo` は `app-config-demo` の直前状態へロールバックする。壊したイメージを元へ戻す復旧手順。


環境変数欠落を作るため Secret 参照先を壊す:

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/env/2/valueFrom/secretKeyRef/key","value":"NOT_EXIST"}
  ]'
kubectl describe pod -l app=app-config-demo
```
コマンドの意味:
- `kubectl patch deployment app-config-demo  --type='json'  -p='[` は Deployment に対して部分更新をかける。ここでは JSON Patch で Probe の path だけを差し替え、わざと壊す／戻す練習をしている。
- `{"op":"replace","path":"/spec/template/spec/containers/0/env/2/valueFrom/secretKeyRef/key","value":"NOT_EXIST"}` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `]'` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `kubectl describe pod -l app=app-config-demo` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。


戻す:

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/env/2/valueFrom/secretKeyRef/key","value":"API_KEY"}
  ]'
kubectl rollout restart deployment/app-config-demo
kubectl rollout status deployment/app-config-demo
```
コマンドの意味:
- `kubectl patch deployment app-config-demo  --type='json'  -p='[` は Deployment に対して部分更新をかける。ここでは JSON Patch で Probe の path だけを差し替え、わざと壊す／戻す練習をしている。
- `{"op":"replace","path":"/spec/template/spec/containers/0/env/2/valueFrom/secretKeyRef/key","value":"API_KEY"}` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `]'` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `kubectl rollout restart deployment/app-config-demo` は Deployment の Pod テンプレートに再起動トリガーを入れ、Pod を順次作り直す。ConfigMap の内容を再読込させたいときに使う。
- `kubectl rollout status deployment/app-config-demo` は `app-config-demo` Deployment の更新完了を待つ。ConfigMap や Secret を使う複雑な Deployment でも、まず起動完了をここで確認する。


---

### この段階で言えるようにすること

- まず何から確認するか
- Events, logs, describe の使い分け
- アプリ不具合と Kubernetes 設定不備の見分け方

---

## 毎週の進め方

各週は以下の型で進める。

1. 30分: その週のテーマを確認
2. 90分: 構築
3. 60分: 意図的に壊す
4. 30分: 調査メモを書く
5. 30分: 最小構成から作り直す

学習効果を上げるため、毎回以下を残す。

- 何を作ったか
- 何を壊したか
- どう調べたか
- 何が根本原因だったか
- 次回ならどう早く直せるか

記録テンプレートも置いておくと良い。

```bash
cat > notes/template.md <<'EOF'
# YYYY-MM-DD 学習メモ

## 今日やったこと

## 壊したこと

## 調べたコマンド

## 根本原因

## 次回ならどう早く直すか
EOF
```
コマンドの意味:
- `cat > notes/template.md <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `notes/template.md` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


---

## 初回セットアップ手順

この順で実行すれば、学習を開始できる。

### 1. ツールを入れる

```bash
brew install kubectl kind helm kustomize cloud-provider-kind
brew install --cask orbstack
```
コマンドの意味:
- `brew install kubectl kind helm kustomize cloud-provider-kind` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。
- `brew install --cask orbstack` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。


### 2. OrbStack を起動する

GUI で OrbStack を起動し、`docker info` が通るまで待つ。

```bash
docker info
docker run --rm hello-world
```
コマンドの意味:
- `docker info` は Docker Engine の状態や接続先、ランタイム情報を表示する。コンテナ基盤が起動しているかを最初に確認する代表的なコマンド。
- `docker run --rm hello-world` は動作確認用の最小コンテナを起動する。`--rm` は終了後にコンテナを自動削除する指定で、Engine が正常に動くかを手早く試せる。


### 3. kind クラスタを作る

```bash
kind create cluster --name local-dev
kubectl cluster-info --context kind-local-dev
kubectl get nodes -o wide
```
コマンドの意味:
- `kind create cluster --name local-dev` は kind で名前付きローカル Kubernetes クラスタを作成する。以後の `kubectl` 操作先になる control-plane ノードもここで立ち上がる。
- `kubectl cluster-info --context kind-local-dev` は指定コンテキストの API サーバーや CoreDNS など、クラスタの基本接続先情報を表示する。`kubectl` がそのクラスタへ到達できるかの確認用。
- `kubectl get nodes -o wide` は Node 一覧を詳細表示する。`Ready` 状態や内部 IP、OS、コンテナランタイムなどを確認できる。


### 4. `cloud-provider-kind` を別ターミナルで起動する

```bash
sudo cloud-provider-kind
```
コマンドの意味:
- `sudo cloud-provider-kind` は kind クラスタ向けの簡易クラウドプロバイダ実装を管理者権限で起動する。`LoadBalancer` や Ingress に外向き IP を割り当てる補助役。


### 5. 学習用 Namespace を作る

```bash
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
kubectl get ns
```
コマンドの意味:
- `kubectl create namespace practice` は新しい Namespace を作る。学習対象リソースを `default` から分離し、削除や観察をしやすくするための区画分け。
- `kubectl config set-context --current --namespace=practice` は現在のコンテキストに対して既定 Namespace を設定する。以後 `-n practice` を毎回書かなくても、その Namespace を前提に操作できる。
- `kubectl get ns` は Namespace 一覧を短縮形で表示する。作成した `practice` が存在するかを素早く見る用途。


### 6. 最初の Deployment を作る

```bash
kubectl create deployment web --image=nginx:1.27
kubectl get pods
kubectl get deployment
kubectl describe deployment web
```
コマンドの意味:
- `kubectl create deployment web --image=nginx:1.27` は Deployment を即席生成する。指定イメージで Pod の望ましい状態を保ち続けるコントローラを作る操作。
- `kubectl get pods` は現在の Namespace にある Pod 一覧を表示する。何もないことも含めて、その Namespace が正しく選ばれているかを確認しやすい。
- `kubectl get deployment` は現在 Namespace の Deployment 一覧を表示する。Replica 数や READY 数を見て、コントローラが意図通り作られたかを確認する。
- `kubectl describe deployment web` は Deployment の詳細とイベントを表示する。更新戦略、現在の ReplicaSet、過去のロールアウト状況、エラーイベントを読むのに使う。


### 7. Service を作る

```bash
kubectl expose deployment web --port=80 --target-port=80 --type=NodePort
kubectl get svc
kubectl describe svc web
```
コマンドの意味:
- `kubectl expose deployment web --port=80 --target-port=80 --type=NodePort` は既存 Deployment を前提に Service を自動作成する。`--port` は Service 側の待受ポート、`--target-port` は Pod 側の転送先ポート、`--type` は公開方式を指定する。
- `kubectl get svc` は Service 一覧を表示する。ClusterIP や NodePort 番号、EXTERNAL-IP の有無を確認できる。
- `kubectl describe svc web` は Service の詳細を表示する。Selector、Port 対応、Endpoints への接続先などを読み、なぜ到達できないかを調べるのに重要。


### 8. Pod の状態を調べる

```bash
kubectl describe pod -l app=web
kubectl logs -l app=web
```
コマンドの意味:
- `kubectl describe pod -l app=web` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl logs -l app=web` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。


### 9. ロールアウトを試す

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
kubectl rollout history deployment/web
```
コマンドの意味:
- `kubectl set image deployment/web nginx=nginx:1.26` は Deployment 内コンテナのイメージを更新する。宣言を変えることで RollingUpdate を発生させ、新旧 Pod の入れ替えを試す。
- `kubectl rollout status deployment/web` は Deployment のロールアウト進行を監視し、完了するか失敗するかを待って表示する。
- `kubectl rollout history deployment/web` は過去のリビジョン履歴を表示する。どの更新が行われたかを把握し、`undo` の対象確認にも使う。


### 10. 失敗パターンを作る

存在しないタグにして失敗を観察する。

```bash
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl get pods
kubectl describe pod -l app=web
kubectl get events --sort-by=.lastTimestamp | tail -n 20
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```
コマンドの意味:
- `kubectl set image deployment/web nginx=nginx:does-not-exist` は Deployment 内コンテナのイメージを更新する。宣言を変えることで RollingUpdate を発生させ、新旧 Pod の入れ替えを試す。
- `kubectl get pods` は現在の Namespace にある Pod 一覧を表示する。何もないことも含めて、その Namespace が正しく選ばれているかを確認しやすい。
- `kubectl describe pod -l app=web` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 20` はイベントを時系列順に並べ、最後の 20 件だけを見る。イメージ取得失敗や Probe 失敗など、直近の異常を素早く拾うのに有効。
- `kubectl rollout undo deployment/web` は直前の安定リビジョンへ戻す。失敗したイメージ更新や設定変更を元に戻す代表的な復旧手順。
- `kubectl rollout status deployment/web` は Deployment のロールアウト進行を監視し、完了するか失敗するかを待って表示する。


### 11. 自己回復を観察する

```bash
kubectl delete pod -l app=web
kubectl get pods -w
```
コマンドの意味:
- `kubectl delete pod -l app=web` はラベル一致する Pod を削除する。Deployment が desired state を保つため新しい Pod を作り直す様子を観察するための操作。
- `kubectl get pods -w` は現在 Namespace の Pod 状態全体を継続監視する。削除後の再作成や更新時の切り替わりを見る基本の watch。


`Ctrl+C` で監視を止める。

### 12. 学習終了時に片付ける

Namespace だけ消す場合:

```bash
kubectl delete namespace practice
```
コマンドの意味:
- `kubectl delete namespace practice` は学習用 Namespace ごと中のリソースをまとめて削除する。学習内容だけを掃除したいときの片付け。


CronJob / Job / HPA だけ個別に消したい場合:

```bash
kubectl delete cronjob --all -n practice
kubectl delete job --all -n practice
kubectl delete hpa --all -n practice
```
コマンドの意味:
- `kubectl delete cronjob --all -n practice` は `practice` Namespace の CronJob をすべて削除する。定期バッチだけ個別に掃除したいときの操作。
- `kubectl delete job --all -n practice` は `practice` Namespace の Job をすべて削除する。完了済みバッチの後片付け用。
- `kubectl delete hpa --all -n practice` は `practice` Namespace の HPA をすべて削除する。自動スケール設定だけをリセットしたいときに使う。


クラスタごと消す場合:

```bash
kind delete cluster --name local-dev
```
コマンドの意味:
- `kind delete cluster --name local-dev` は指定した kind クラスタを削除する。クラスタ状態を一気に初期化したいときの片付けコマンド。


---

## ローカル完結用の推奨教材構成

このリポジトリ配下に、最低でも以下を作ると学習が実務に繋がりやすい。

- `manifests/`: 生 YAML の練習
- `kustomize/`: base / overlays の練習
- `helm/`: Chart の練習
- `apps/`: サンプルアプリ
- `notes/`: 障害メモ、調査メモ
- `scripts/`: クラスタ作成、初期化、負荷試験

最初に空ファイルを用意しておく例:

```bash
mkdir -p manifests/phase1 manifests/phase2 manifests/phase3 manifests/phase4
mkdir -p kustomize/base kustomize/overlays/dev kustomize/overlays/staging
mkdir -p helm apps notes scripts
touch scripts/create-cluster.sh scripts/reset-practice.sh
chmod +x scripts/create-cluster.sh scripts/reset-practice.sh
```
コマンドの意味:
- `mkdir -p manifests/phase1 manifests/phase2 manifests/phase3 manifests/phase4` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `mkdir -p kustomize/base kustomize/overlays/dev kustomize/overlays/staging` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `mkdir -p helm apps notes scripts` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `touch scripts/create-cluster.sh scripts/reset-practice.sh` は空ファイルを作る。すでに存在する場合は更新時刻だけを更新するので、ひな形作成に向いている。
- `chmod +x scripts/create-cluster.sh scripts/reset-practice.sh` は指定スクリプトに実行権限を付ける。後で `./scripts/create-cluster.sh` のように直接起動できるようにする準備。


---

## 推奨ミニプロジェクト

### 1. 単一 Web API を Kubernetes に載せる

学ぶこと:

- Deployment
- Service
- ConfigMap
- Secret
- Probe

完成条件:

- `kubectl apply -k` で起動できる
- 設定変更で再デプロイできる
- 壊れた時に原因を特定できる

実装手順の最低ライン:

```bash
mkdir -p kustomize/base
# deployment.yaml / service.yaml / configmap.yaml / secret.yaml / kustomization.yaml を配置
kubectl apply -k kustomize/base
kubectl get all
kubectl describe deploy
kubectl logs deploy/<name>
```
コマンドの意味:
- `mkdir -p kustomize/base` は必要なディレクトリをまとめて作成する。`-p` により親ディレクトリがなくても一緒に作り、既に存在していてもエラーにしない。
- `# deployment.yaml / service.yaml / configmap.yaml / secret.yaml / kustomization.yaml を配置` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。
- `kubectl apply -k kustomize/base` は kustomize ディレクトリをそのまま Kubernetes に適用する。base と overlay の合成結果を直接クラスタへ反映する操作。
- `kubectl get all` は Pod、Service、Deployment、ReplicaSet など主要リソースをまとめて表示する。原因を広く当たりたいときの最初の俯瞰に便利。
- `kubectl describe deploy` は現在 Namespace の Deployment 一覧ではなく、各 Deployment の詳細を表示する。対象名を省くと複数出ることもあるので、素早く全体を見たいときに使う。
- `kubectl logs deploy/<name>` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。


### 2. Web + API + バッチの3要素構成を作る

学ぶこと:

- 複数 Deployment
- Ingress
- CronJob
- 名前解決
- ラベル設計

完成条件:

- 3コンポーネントが相互接続する
- 1つ壊しても他への影響を説明できる

実装順:

```bash
kubectl apply -f manifests/phase3/web-deployment.yaml
kubectl apply -f manifests/phase3/api-deployment.yaml
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl apply -f manifests/phase3/ingress.yaml
kubectl get deploy,svc,cronjob,ingress
```
コマンドの意味:
- `kubectl apply -f manifests/phase3/web-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase3/api-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase4/cronjob.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase3/ingress.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get deploy,svc,cronjob,ingress` は複数コンポーネント構成の主要入口を一括表示する。Web- API- バッチ- 入口の全体確認向け。


### 3. 障害対応演習セットを作る

学ぶこと:

- 実務で必要な初動
- 原因切り分け
- 再現と復旧

完成条件:

- 少なくとも10個の障害パターンを再現できる
- 各パターンに対して確認コマンドを即答できる

まず `notes/failure-playbook.md` を作る。

```bash
cat > notes/failure-playbook.md <<'EOF'
# failure playbook

## パターン
- image pull error
- probe failure
- selector mismatch
- wrong port
- config missing
- secret missing
- oomkilled
- crashloop
- ingress path mismatch
- namespace mismatch
EOF
```
コマンドの意味:
- `cat > notes/failure-playbook.md <<'EOF'` はヒアドキュメントを使って、このあと `EOF` までに書いた内容をそのまま `notes/failure-playbook.md` に保存する。要するに、YAML やメモ用ファイルをターミナルから直接生成している。


---

## 障害演習メニュー

ローカルで繰り返しやる価値が高いものだけに絞る。

- 存在しないイメージタグ
- Port 不一致
- Service selector 不一致
- ConfigMap キー名ミス
- Secret 未設定
- Readiness Probe の失敗
- Liveness Probe の過剰設定
- CPU / Memory limit 不適切
- Ingress の path 設定ミス
- Namespace 間の見落とし

各パターンの基本確認コマンド:

```bash
kubectl get all
kubectl get events --sort-by=.lastTimestamp | tail -n 30
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get endpoints <service-name> -o yaml
kubectl describe ingress <ingress-name>
kubectl top pods -A
```
コマンドの意味:
- `kubectl get all` は Pod、Service、Deployment、ReplicaSet など主要リソースをまとめて表示する。原因を広く当たりたいときの最初の俯瞰に便利。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 30` は直近 30 件のイベントを時系列で見る。障害演習ではまずこれで全体の異常を拾う癖をつける。
- `kubectl describe pod <pod-name>` は Pod の詳細状態を表示する。イベント、スケジュール先 Node、コンテナ状態、イメージ取得失敗や Probe 失敗など、トラブルシュートの第一歩になる情報が詰まっている。
- `kubectl logs <pod-name> --previous` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。
- `kubectl get endpoints <service-name> -o yaml` は Service が現在どの Pod IP に転送しているかを表示する。空なら selector 不一致や Ready 失敗を疑う。
- `kubectl describe ingress <ingress-name>` は Ingress ルール、backend、イベントを確認する一般形。path 設定ミスや service 名ミスを探るときに使う。
- `kubectl top pods -A` は全 Namespace の Pod 使用量を表示する。負荷試験や OOM/CPU 圧迫の観察に使う。


---

## 実務に繋げるためのチェックポイント

以下に答えられれば、学習がかなり仕事寄りになっている。

- この YAML は何を保証しようとしているか
- この障害で最初にどのコマンドを打つか
- 再起動で直る問題か、設定修正が必要な問題か
- アプリ開発者に返すべき論点か、インフラ側で閉じる論点か
- 本番に出す前に何をレビューすべきか

確認習慣として、デプロイごとに最低限これを打つ。

```bash
kubectl apply -f <manifest>
kubectl get all
kubectl describe deploy <name>
kubectl rollout status deploy/<name>
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```
コマンドの意味:
- `kubectl apply -f <manifest>` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get all` は Pod、Service、Deployment、ReplicaSet など主要リソースをまとめて表示する。原因を広く当たりたいときの最初の俯瞰に便利。
- `kubectl describe deploy <name>` は特定 Deployment の詳細を見る一般形。ロールアウト状態やイベント確認に使う。
- `kubectl rollout status deploy/<name>` は特定 Deployment のロールアウト進行を待つ一般形。更新直後の健全性確認としてよく使う。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 20` はイベントを時系列順に並べ、最後の 20 件だけを見る。イメージ取得失敗や Probe 失敗など、直近の異常を素早く拾うのに有効。


---

## 仕上げ課題

最後に以下を一気通しでやる。

### 1. kind クラスタ作成

```bash
kind create cluster --name local-dev
```
コマンドの意味:
- `kind create cluster --name local-dev` は kind で名前付きローカル Kubernetes クラスタを作成する。以後の `kubectl` 操作先になる control-plane ノードもここで立ち上がる。


### 2. Namespace 作成

```bash
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
```
コマンドの意味:
- `kubectl create namespace practice` は新しい Namespace を作る。学習対象リソースを `default` から分離し、削除や観察をしやすくするための区画分け。
- `kubectl config set-context --current --namespace=practice` は現在のコンテキストに対して既定 Namespace を設定する。以後 `-n practice` を毎回書かなくても、その Namespace を前提に操作できる。


### 3. Web / API / CronJob をデプロイ

```bash
kubectl apply -f manifests/phase3/web-deployment.yaml
kubectl apply -f manifests/phase3/api-deployment.yaml
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl get deploy,svc,cronjob,pods
```
コマンドの意味:
- `kubectl apply -f manifests/phase3/web-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase3/api-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase4/cronjob.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl get deploy,svc,cronjob,pods` は仕上げ課題で必要な主要リソースを一括確認する。デプロイ結果の俯瞰用。


### 4. ConfigMap / Secret 適用

```bash
kubectl apply -f manifests/phase2/app-configmap.yaml
kubectl apply -f manifests/phase2/app-secret.yaml
kubectl apply -f manifests/phase2/app-deployment.yaml
kubectl apply -f manifests/phase2/app-service.yaml
```
コマンドの意味:
- `kubectl apply -f manifests/phase2/app-configmap.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase2/app-secret.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase2/app-deployment.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase2/app-service.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。


### 5. Ingress 経由で疎通確認

```bash
sudo cloud-provider-kind
kubectl apply -f manifests/phase3/ingress.yaml
INGRESS_IP=$(kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl "http://${INGRESS_IP}/api"
curl "http://${INGRESS_IP}/web"
```
コマンドの意味:
- `sudo cloud-provider-kind` は kind クラスタ向けの簡易クラウドプロバイダ実装を管理者権限で起動する。`LoadBalancer` や Ingress に外向き IP を割り当てる補助役。
- `kubectl apply -f manifests/phase3/ingress.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `INGRESS_IP=$(...)` はコマンド置換で、括弧内の実行結果をシェル変数 `INGRESS_IP` に入れる。ここでは後続の `curl` などで再利用しやすくしている。中でやっていることは次の通り。`kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}'` は Kubernetes リソースを一覧または取得表示するコマンドで、現状把握の最初の入口になる。必要に応じて `-o yaml` や `-w`、ラベル指定と組み合わせて使う。
- `curl "http://${INGRESS_IP}/api"` は Ingress に割り当てられた IP の `/api` パスへリクエストを送り、`api` Service に正しく振り分けられるかを確認する。
- `curl "http://${INGRESS_IP}/web"` は Ingress の `/web` パスへリクエストを送り、`web` Service へルーティングされるかを確認する。


### 6. リリース更新

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
```
コマンドの意味:
- `kubectl set image deployment/web nginx=nginx:1.26` は Deployment 内コンテナのイメージを更新する。宣言を変えることで RollingUpdate を発生させ、新旧 Pod の入れ替えを試す。
- `kubectl rollout status deployment/web` は Deployment のロールアウト進行を監視し、完了するか失敗するかを待って表示する。


### 7. 失敗リリースのロールバック

```bash
kubectl set image deployment/web nginx=nginx:bad-tag
kubectl describe deployment/web
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```
コマンドの意味:
- `kubectl set image deployment/web nginx=nginx:bad-tag` は Deployment 内コンテナのイメージを更新する。宣言を変えることで RollingUpdate を発生させ、新旧 Pod の入れ替えを試す。
- `kubectl describe deployment/web` は `web` Deployment のイベントや progress 状態を見る。失敗更新を戻す前の原因確認。
- `kubectl rollout undo deployment/web` は直前の安定リビジョンへ戻す。失敗したイメージ更新や設定変更を元に戻す代表的な復旧手順。
- `kubectl rollout status deployment/web` は Deployment のロールアウト進行を監視し、完了するか失敗するかを待って表示する。


### 8. HPA の確認

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl apply -f manifests/phase4/hpa-demo.yaml
kubectl autoscale deployment hpa-demo --cpu-percent=50 --min=1 --max=5
kubectl get hpa
```
コマンドの意味:
- `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl apply -f manifests/phase4/hpa-demo.yaml` はファイルに書いたマニフェストを Kubernetes に適用する。新規作成にも更新にも使える、宣言的操作の基本コマンド。
- `kubectl autoscale deployment hpa-demo --cpu-percent=50 --min=1 --max=5` は `hpa-demo` Deployment に対する HorizontalPodAutoscaler を作成する。CPU 使用率 50% を目標に、Pod 数を 1〜10 の範囲で自動調整させる。
- `kubectl get hpa` は HPA 一覧を表示する。現在の目標値、実測値、MIN/MAX、REPLICAS をまとめて確認できる。


### 9. 障害を3つ混ぜて原因を切り分ける

例:

- image 不正
- selector 不一致
- readiness 不正

確認コマンド:

```bash
kubectl get all
kubectl get events --sort-by=.lastTimestamp | tail -n 30
kubectl describe pod
kubectl describe svc
kubectl describe ingress
kubectl logs --previous
```
コマンドの意味:
- `kubectl get all` は Pod、Service、Deployment、ReplicaSet など主要リソースをまとめて表示する。原因を広く当たりたいときの最初の俯瞰に便利。
- `kubectl get events --sort-by=.lastTimestamp | tail -n 30` は直近 30 件のイベントを時系列で見る。障害演習ではまずこれで全体の異常を拾う癖をつける。
- `kubectl describe pod` は現在 Namespace の Pod 詳細を見る一般形だが、実務では通常は対象名やラベルを絞って使う。イベント確認の代表コマンドとして挙げている。
- `kubectl describe svc` は Service の selector と endpoint 状態を確認する一般形。通信不良の切り分けに使う。
- `kubectl describe ingress` は Ingress ルールの確認一般形。パスや backend の向き先に問題がないかを見る。
- `kubectl logs --previous` は対象 Pod またはコンテナの標準出力- 標準エラーを表示する。アプリ内部で何が起きているかを直接確認するために使う。


### 10. まっさらな状態から 90 分以内で再現

最後にクラスタを消してもう一度最初から作る。

```bash
kind delete cluster --name local-dev
kind create cluster --name local-dev
```
コマンドの意味:
- `kind delete cluster --name local-dev` は指定した kind クラスタを削除する。クラスタ状態を一気に初期化したいときの片付けコマンド。
- `kind create cluster --name local-dev` は kind で名前付きローカル Kubernetes クラスタを作成する。以後の `kubectl` 操作先になる control-plane ノードもここで立ち上がる。


90分以内に以下まで復元できるかを測る。

- namespace
- deployment
- service
- ingress
- configmap
- secret
- cronjob
- hpa

---

## 学習完了の目安

完了判定は「知っている」ではなく「再現できる」で見る。

- クラスタを自力で作り直せる
- 主要リソースを YAML で書ける
- 典型障害を自分で作って、自分で直せる
- `kubectl` の基本操作に詰まらない
- ローカルでの検証手順を他人に渡せる

---

## 次にやるとよいこと

ローカル完結の次は、以下に進むと仕事にさらに近づく。

- CI で manifest / chart を検証する
- GitOps を試す
- Observability を追加する
- NetworkPolicy を扱う
- StatefulSet と PersistentVolume を扱う
- 実際のクラウドマネージド Kubernetes との差分を学ぶ

---

## 最初の一歩

今日すぐ始めるなら、この順がよい。

```bash
brew install kubectl kind helm kustomize cloud-provider-kind
brew install --cask orbstack
```
コマンドの意味:
- `brew install kubectl kind helm kustomize cloud-provider-kind` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。
- `brew install --cask orbstack` は Homebrew で CLI ツールをインストールする。以後の学習で使う `kubectl` や `kind` などを macOS に追加する。


```bash
docker info
kind create cluster --name local-dev
sudo cloud-provider-kind
```
コマンドの意味:
- `docker info` は Docker Engine の状態や接続先、ランタイム情報を表示する。コンテナ基盤が起動しているかを最初に確認する代表的なコマンド。
- `kind create cluster --name local-dev` は kind で名前付きローカル Kubernetes クラスタを作成する。以後の `kubectl` 操作先になる control-plane ノードもここで立ち上がる。
- `sudo cloud-provider-kind` は kind クラスタ向けの簡易クラウドプロバイダ実装を管理者権限で起動する。`LoadBalancer` や Ingress に外向き IP を割り当てる補助役。


別ターミナルで:

```bash
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
kubectl create deployment web --image=nginx:1.27
kubectl expose deployment web --port=80 --target-port=80 --type=NodePort
kubectl get all
kubectl delete pod -l app=web
kubectl get pods -w
```
コマンドの意味:
- `kubectl create namespace practice` は新しい Namespace を作る。学習対象リソースを `default` から分離し、削除や観察をしやすくするための区画分け。
- `kubectl config set-context --current --namespace=practice` は現在のコンテキストに対して既定 Namespace を設定する。以後 `-n practice` を毎回書かなくても、その Namespace を前提に操作できる。
- `kubectl create deployment web --image=nginx:1.27` は Deployment を即席生成する。指定イメージで Pod の望ましい状態を保ち続けるコントローラを作る操作。
- `kubectl expose deployment web --port=80 --target-port=80 --type=NodePort` は既存 Deployment を前提に Service を自動作成する。`--port` は Service 側の待受ポート、`--target-port` は Pod 側の転送先ポート、`--type` は公開方式を指定する。
- `kubectl get all` は Pod、Service、Deployment、ReplicaSet など主要リソースをまとめて表示する。原因を広く当たりたいときの最初の俯瞰に便利。
- `kubectl delete pod -l app=web` はラベル一致する Pod を削除する。Deployment が desired state を保つため新しい Pod を作り直す様子を観察するための操作。
- `kubectl get pods -w` は現在 Namespace の Pod 状態全体を継続監視する。削除後の再作成や更新時の切り替わりを見る基本の watch。


最後にその内容を `notes/` に書く。

```bash
cp notes/template.md notes/$(date +%F)-first-run.md
```
コマンドの意味:
- `cp notes/template.md notes/$(date +%F)-first-run.md` はこの手順の次の状態確認または設定変更のためのコマンドで、前段で作成したリソースが意図どおりかを確認する目的で使っている。

