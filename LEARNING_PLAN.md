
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

導入後は確認する。

```bash
brew --version
brew doctor
```

`brew doctor` で致命的な警告が出ていないことを確認する。

### 学習に必要なツールのインストール

```bash
brew install kubectl kind helm kustomize cloud-provider-kind
brew install --cask orbstack
```

Colima を使う場合は追加で以下。

```bash
brew install colima docker
```

インストール確認:

```bash
kubectl version --client
kind version
helm version
kustomize version
cloud-provider-kind --help | head -n 5
docker version
```

### OrbStack を使う場合

1. OrbStack を起動する
2. 初回セットアップを完了する
3. Docker Engine が使えることを確認する

確認コマンド:

```bash
docker info
docker run --rm hello-world
```

### Docker Desktop を使う場合

1. Docker Desktop を起動する
2. 初回セットアップを完了する
3. Docker Engine が使えることを確認する

確認コマンド:

```bash
docker info
docker run --rm hello-world
```

### Colima を使う場合

```bash
colima start --cpu 4 --memory 8 --disk 40
docker info
docker run --rm hello-world
```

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

最初のコミットを作る。

```bash
git add .
git commit -m "chore: initialize kubernetes practice repository"
```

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

### 2. `cloud-provider-kind` を別ターミナルで起動する

Ingress と LoadBalancer をローカルで扱うため、別ターミナルを開いて次を実行する。

```bash
sudo cloud-provider-kind
```

学習中はこのプロセスを落とさずに残す。

### 3. クラスタを削除するとき

```bash
kind delete cluster --name local-dev
```

### 4. 問題が起きたときのログ回収

```bash
kind export logs ./kind-logs-local-dev --name local-dev
```

---

## 学習のたびに最初に確認すること

macOS では「Kubernetes が壊れた」のではなく「OrbStack / Docker Desktop / Colima が起動していない」だけのことが多い。毎回これを先に確認する。

```bash
docker info
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```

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

現在の namespace を明示的に確認したいとき:

```bash
kubectl config view --minify --output 'jsonpath={..namespace}'; echo
```

Namespace を切り替える練習:

```bash
kubectl config set-context --current --namespace=default
kubectl get pods
kubectl config set-context --current --namespace=practice
kubectl get pods
```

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

次に Deployment を作る。

```bash
kubectl create deployment web --image=nginx:1.27
kubectl get deployment
kubectl get rs
kubectl get pods -l app=web -o wide
kubectl describe deployment web
```

簡単な echo アプリも動かす。

```bash
kubectl create deployment echo \
  --image=hashicorp/http-echo:1.0.0 \
  -- /http-echo -text="hello from echo"

kubectl expose deployment echo --port=5678 --target-port=5678 --type=ClusterIP
kubectl get deploy,svc,pod
```

確認する。

```bash
kubectl port-forward svc/echo 5678:5678
```

別ターミナルで:

```bash
curl http://127.0.0.1:5678
```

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

確認コマンド:

```bash
kubectl get svc
kubectl describe svc web-clusterip
kubectl describe svc web-nodeport
kubectl get endpoints web-clusterip
kubectl get endpoints web-nodeport
```

ClusterIP への確認は port-forward で行う。

```bash
kubectl port-forward svc/web-clusterip 8080:80
```

別ターミナルで:

```bash
curl -I http://127.0.0.1:8080
```

NodePort の割り当て番号だけ見たいとき:

```bash
kubectl get svc web-nodeport -o jsonpath='{.spec.ports[0].nodePort}'; echo
```

補足:
- kind + macOS では NodePort を「ホストからそのまま叩く」体験は環境差が出やすい
- ここでは `NodePort` の概念と Service の差分観察を主目的にする
- 実際の外部公開確認は Phase 3 の Ingress / LoadBalancer で行う

#### 5. Pod を削除して自己回復を観察する

まず Deployment 管理下の Pod を確認する。

```bash
kubectl get pods -l app=web
```

削除する。

```bash
kubectl delete pod -l app=web
kubectl get pods -l app=web -w
```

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

適用する。

```bash
kubectl apply -f manifests/phase1/single-pod.yaml
kubectl get pod single-manifest-pod
kubectl describe pod single-manifest-pod
```

#### 課題2. Deployment 化して Replica を 3 にする

```bash
kubectl scale deployment web --replicas=3
kubectl get deployment web
kubectl get rs
kubectl get pods -l app=web -o wide
```

YAML で確認したい場合:

```bash
kubectl get deployment web -o yaml > manifests/phase1/web-deployment-exported.yaml
```

#### 課題3. Service 経由でアクセスする

```bash
kubectl port-forward svc/web-clusterip 8080:80
```

別ターミナルで:

```bash
curl -I http://127.0.0.1:8080
curl http://127.0.0.1:8080 | head
```

#### 課題4. イメージタグを更新して rollout を確認する

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl get pods -l app=web
```

差分を見る。

```bash
kubectl describe deployment web
```

#### 課題5. わざと存在しないイメージタグにして失敗を観察する

```bash
kubectl set image deployment/web nginx=nginx:does-not-exist
kubectl get pods -l app=web
kubectl describe pod -l app=web
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```

戻す。

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl get pods -l app=web
```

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

適用する。

```bash
kubectl apply -f manifests/phase2/app-configmap.yaml
kubectl get configmap app-config -o yaml
```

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

適用する。

```bash
kubectl apply -f manifests/phase2/app-secret.yaml
kubectl get secret app-secret
kubectl get secret app-secret -o yaml
```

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

適用する。

```bash
kubectl apply -f manifests/phase2/app-deployment.yaml
kubectl apply -f manifests/phase2/app-service.yaml
kubectl rollout status deployment/app-config-demo
kubectl get pods -l app=app-config-demo
kubectl describe deployment app-config-demo
```

中身を確認する。

```bash
kubectl exec deploy/app-config-demo -- env | grep -E 'APP_|API_KEY'
kubectl exec deploy/app-config-demo -- ls -l /etc/secret
kubectl exec deploy/app-config-demo -- cat /etc/secret/DB_PASSWORD
```

疎通確認:

```bash
kubectl port-forward svc/app-config-demo 8081:8080
```

別ターミナルで:

```bash
curl http://127.0.0.1:8081
```

#### 4. Liveness / Readiness Probe を設定する

上の Deployment にすでに設定済み。状態確認:

```bash
kubectl describe pod -l app=app-config-demo
kubectl get pod -l app=app-config-demo -w
```

#### 5. CPU / Memory requests / limits を設定する

上の Deployment にすでに設定済み。確認:

```bash
kubectl get pod -l app=app-config-demo -o yaml | grep -A10 resources:
```

#### 6. 失敗時の挙動を観察する

後続の課題で意図的に壊す。

---

### ハンズオン課題

#### 課題1. アプリ設定を ConfigMap で切り替える

ConfigMap を書き換える。

```bash
kubectl edit configmap app-config
```

たとえば `APP_MESSAGE` や `index.html` を変える。変更後に Pod を再起動して反映を見る。

```bash
kubectl rollout restart deployment/app-config-demo
kubectl rollout status deployment/app-config-demo
kubectl port-forward svc/app-config-demo 8081:8080
```

別ターミナルで:

```bash
curl http://127.0.0.1:8081
```

#### 課題2. Secret を env と volume の両方で使う

すでに両方入っているので確認する。

env 側の確認:

```bash
kubectl exec deploy/app-config-demo -- printenv API_KEY
```

volume 側の確認:

```bash
kubectl exec deploy/app-config-demo -- ls -l /etc/secret
kubectl exec deploy/app-config-demo -- cat /etc/secret/API_KEY
kubectl exec deploy/app-config-demo -- cat /etc/secret/DB_PASSWORD
```

#### 課題3. Readiness Probe を壊して Service から外れる挙動を確認する

Readiness の path を壊す。

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/not-found"}
  ]'
```

観察する。

```bash
kubectl rollout status deployment/app-config-demo
kubectl get pods -l app=app-config-demo
kubectl describe pod -l app=app-config-demo
kubectl get endpoints app-config-demo -o yaml
```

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

適用して観察する。

```bash
kubectl apply -f manifests/phase2/oom-pod.yaml
kubectl get pod oom-demo -w
kubectl describe pod oom-demo
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```

期待される観察:

- `OOMKilled`
- 再起動回数が増える
- `Last State: Terminated` に OOM の痕跡が出る

不要になったら削除。

```bash
kubectl delete pod oom-demo
```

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

```bash
cat > kustomize/base/kustomization.yaml <<'EOF'
resources:
  - deployment.yaml
  - service.yaml
EOF
```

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

レンダリングして確認:

```bash
kustomize build kustomize/overlays/dev
kustomize build kustomize/overlays/staging
```

適用:

```bash
kubectl apply -k kustomize/overlays/dev
kubectl get deploy,svc,pod -l app=webapp
```

#### 2. `helm` で values による差し替えを体験する

Chart を作る。

```bash
helm create helm/webapp
tree helm/webapp
```

まずテンプレート結果を確認する。

```bash
helm template practice-web helm/webapp --namespace practice | head -n 80
```

簡易値でインストールする。

```bash
helm upgrade --install practice-web helm/webapp \
  --namespace practice \
  --create-namespace \
  --set replicaCount=2 \
  --set image.repository=nginx \
  --set image.tag=1.27
```

確認:

```bash
helm list -n practice
kubectl get deploy,svc,pod -n practice
```

値を変えて再適用する。

```bash
helm upgrade practice-web helm/webapp \
  --namespace practice \
  --set replicaCount=1 \
  --set image.repository=nginx \
  --set image.tag=1.26
```

#### 3. RollingUpdate と rollout history / undo を使う

更新する。

```bash
kubectl set image deployment/webapp nginx=nginx:1.26
kubectl rollout status deployment/webapp
kubectl rollout history deployment/webapp
kubectl get rs
```

失敗させて戻す。

```bash
kubectl set image deployment/webapp nginx=nginx:notfound
kubectl rollout status deployment/webapp --timeout=60s
kubectl describe deployment webapp
kubectl get events --sort-by=.lastTimestamp | tail -n 20
kubectl rollout undo deployment/webapp
kubectl rollout status deployment/webapp
```

#### 4. Ingress を立ててローカルルーティングする

まず `cloud-provider-kind` をまだ起動していなければ起動する。

```bash
sudo cloud-provider-kind
```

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

適用:

```bash
kubectl apply -f manifests/phase3/api-deployment.yaml
kubectl apply -f manifests/phase3/web-deployment.yaml
kubectl apply -f manifests/phase3/ingress.yaml
kubectl get deploy,svc,ingress
```

Ingress の IP を取得:

```bash
INGRESS_IP=$(kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "$INGRESS_IP"
```

疎通確認:

```bash
curl "http://${INGRESS_IP}/api"
curl "http://${INGRESS_IP}/web"
```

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

#### 課題3. 壊れたリリースを `rollout undo` で戻す

```bash
kubectl set image deployment/webapp nginx=nginx:bad-tag
kubectl rollout status deployment/webapp --timeout=60s
kubectl describe deployment/webapp
kubectl rollout undo deployment/webapp
kubectl rollout status deployment/webapp
```

#### 課題4. Ingress で `/api` と `/web` を別 Service に振り分ける

すでに作成済み。確認する。

```bash
kubectl describe ingress app-ingress
kubectl get ingress app-ingress -o yaml
INGRESS_IP=$(kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl "http://${INGRESS_IP}/api"
curl "http://${INGRESS_IP}/web"
```

壊して直す練習:

```bash
kubectl edit ingress app-ingress
```

`service.name` をわざと間違える。反映後:

```bash
kubectl describe ingress app-ingress
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```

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

適用と確認:

```bash
kubectl apply -f manifests/phase4/job.yaml
kubectl get jobs
kubectl get pods --selector=job-name=hello-job
kubectl logs job/hello-job
kubectl describe job hello-job
```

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

適用と確認:

```bash
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl get cronjob
kubectl get jobs --watch
```

数分待ってから:

```bash
kubectl get jobs
kubectl get pods
kubectl logs -l job-name=$(kubectl get jobs -o jsonpath='{.items[0].metadata.name}')
```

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

負荷生成 Pod を作る。

```bash
kubectl run -i --tty load-generator \
  --rm \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh
```

起動したシェルの中で:

```sh
while true; do wget -q -O- http://hpa-demo; done
```

別ターミナルで監視:

```bash
kubectl get hpa hpa-demo -w
kubectl get deployment hpa-demo -w
kubectl top pods -l app=hpa-demo
```

負荷を止めるには load-generator 側で `Ctrl+C`、その後 `exit`。

#### 3. Node 障害や Pod 障害を模した訓練をする

Pod 障害:

```bash
kubectl delete pod -l app=hpa-demo
kubectl get pods -l app=hpa-demo -w
```

Node 情報の見方:

```bash
kubectl get nodes -o wide
kubectl describe node
```

kind では本物のクラウド障害は起こせないが、ノード状態確認の癖をつける。

#### 4. `kubectl top` や Events を使って状況把握する

```bash
kubectl top nodes
kubectl top pods -A
kubectl get events --sort-by=.lastTimestamp | tail -n 30
```

---

### ハンズオン課題

#### 課題1. 定期バッチを CronJob で実行する

```bash
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl get cronjob
kubectl get jobs --watch
```

過去実行履歴を見たいとき:

```bash
kubectl describe cronjob hello-cron
kubectl get jobs
kubectl get pods --selector=job-name
```

#### 課題2. 負荷生成して HPA を観察する

metrics-server が動作していることを確認してから実施。

```bash
kubectl top pods -A
kubectl get hpa
kubectl get deployment hpa-demo
```

負荷生成後の観察:

```bash
kubectl get hpa hpa-demo -w
kubectl get deployment hpa-demo -w
kubectl top pods -l app=hpa-demo
```

#### 課題3. Pod を強制削除して復旧を見る

```bash
kubectl get pods -l app=hpa-demo
kubectl delete pod -l app=hpa-demo --grace-period=0 --force
kubectl get pods -l app=hpa-demo -w
```

#### 課題4. ラベル不一致で Service 到達不能を作り、原因を特定する

Service selector を壊す。

```bash
kubectl patch service hpa-demo \
  --type='merge' \
  -p='{"spec":{"selector":{"app":"wrong-label"}}}'
```

確認:

```bash
kubectl get svc hpa-demo -o yaml
kubectl get endpoints hpa-demo -o yaml
kubectl describe svc hpa-demo
```

戻す。

```bash
kubectl patch service hpa-demo \
  --type='merge' \
  -p='{"spec":{"selector":{"app":"hpa-demo"}}}'
kubectl get endpoints hpa-demo
```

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

イメージ不正:

```bash
kubectl set image deployment/app-config-demo app=python:notfound
kubectl get pods -l app=app-config-demo
kubectl describe pod -l app=app-config-demo
kubectl rollout undo deployment/app-config-demo
```

環境変数欠落を作るため Secret 参照先を壊す:

```bash
kubectl patch deployment app-config-demo \
  --type='json' \
  -p='[
    {"op":"replace","path":"/spec/template/spec/containers/0/env/2/valueFrom/secretKeyRef/key","value":"NOT_EXIST"}
  ]'
kubectl describe pod -l app=app-config-demo
```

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

---

## 初回セットアップ手順

この順で実行すれば、学習を開始できる。

### 1. ツールを入れる

```bash
brew install kubectl kind helm kustomize cloud-provider-kind
brew install --cask orbstack
```

### 2. OrbStack を起動する

GUI で OrbStack を起動し、`docker info` が通るまで待つ。

```bash
docker info
docker run --rm hello-world
```

### 3. kind クラスタを作る

```bash
kind create cluster --name local-dev
kubectl cluster-info --context kind-local-dev
kubectl get nodes -o wide
```

### 4. `cloud-provider-kind` を別ターミナルで起動する

```bash
sudo cloud-provider-kind
```

### 5. 学習用 Namespace を作る

```bash
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
kubectl get ns
```

### 6. 最初の Deployment を作る

```bash
kubectl create deployment web --image=nginx:1.27
kubectl get pods
kubectl get deployment
kubectl describe deployment web
```

### 7. Service を作る

```bash
kubectl expose deployment web --port=80 --target-port=80 --type=NodePort
kubectl get svc
kubectl describe svc web
```

### 8. Pod の状態を調べる

```bash
kubectl describe pod -l app=web
kubectl logs -l app=web
```

### 9. ロールアウトを試す

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
kubectl rollout history deployment/web
```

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

### 11. 自己回復を観察する

```bash
kubectl delete pod -l app=web
kubectl get pods -w
```

`Ctrl+C` で監視を止める。

### 12. 学習終了時に片付ける

Namespace だけ消す場合:

```bash
kubectl delete namespace practice
```

CronJob / Job / HPA だけ個別に消したい場合:

```bash
kubectl delete cronjob --all -n practice
kubectl delete job --all -n practice
kubectl delete hpa --all -n practice
```

クラスタごと消す場合:

```bash
kind delete cluster --name local-dev
```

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

---

## 仕上げ課題

最後に以下を一気通しでやる。

### 1. kind クラスタ作成

```bash
kind create cluster --name local-dev
```

### 2. Namespace 作成

```bash
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
```

### 3. Web / API / CronJob をデプロイ

```bash
kubectl apply -f manifests/phase3/web-deployment.yaml
kubectl apply -f manifests/phase3/api-deployment.yaml
kubectl apply -f manifests/phase4/cronjob.yaml
kubectl get deploy,svc,cronjob,pods
```

### 4. ConfigMap / Secret 適用

```bash
kubectl apply -f manifests/phase2/app-configmap.yaml
kubectl apply -f manifests/phase2/app-secret.yaml
kubectl apply -f manifests/phase2/app-deployment.yaml
kubectl apply -f manifests/phase2/app-service.yaml
```

### 5. Ingress 経由で疎通確認

```bash
sudo cloud-provider-kind
kubectl apply -f manifests/phase3/ingress.yaml
INGRESS_IP=$(kubectl get ingress app-ingress -n practice -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl "http://${INGRESS_IP}/api"
curl "http://${INGRESS_IP}/web"
```

### 6. リリース更新

```bash
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web
```

### 7. 失敗リリースのロールバック

```bash
kubectl set image deployment/web nginx=nginx:bad-tag
kubectl describe deployment/web
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```

### 8. HPA の確認

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl apply -f manifests/phase4/hpa-demo.yaml
kubectl autoscale deployment hpa-demo --cpu-percent=50 --min=1 --max=5
kubectl get hpa
```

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

### 10. まっさらな状態から 90 分以内で再現

最後にクラスタを消してもう一度最初から作る。

```bash
kind delete cluster --name local-dev
kind create cluster --name local-dev
```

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

```bash
docker info
kind create cluster --name local-dev
sudo cloud-provider-kind
```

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

最後にその内容を `notes/` に書く。

```bash
cp notes/template.md notes/$(date +%F)-first-run.md
```
