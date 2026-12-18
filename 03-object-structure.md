Kubernetesオブジェクトの基本構造
===

前章では、コントローラーがオブジェクトをあるべき状態として参照し、Reconciliationループを回していることを見てきました。そこでは、オブジェクトの中身にはあまり踏み込みませんでした。本章では、オブジェクトそのものの形に目を向けます。

Kubernetesのオブジェクトの多くは、種類が違っても共通の骨組みを持っています。骨組みを知っていれば、初めて見るオブジェクトのYAMLでも、どこに何が書いてあるのかの見当がつきます。本章では、この骨組みを1つずつ見たあと、前章でも登場したDeployment、ReplicaSet、Podを読み直し、YAMLを一目見てさまざまな意味を想像し、感じ取る感覚をつかみます。

<p align="center">
  <img src="images/03-dont-think-feel.jpg" alt="指を1本立てて語りかけるブルース・リー" width="240"><br>
  かんがえるな。感じろ！
</p>


## オブジェクトの全体像

前章と同じdeployment.yamlを使います。前章のDeploymentが残っている場合は、`kubectl delete -f deployment.yaml`で削除してから、改めて適用してください。前章の途中でイメージを`nginx:1.28`に書き換えていた場合は、`nginx:1.27`に戻しておきます。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
```

```bash
kubectl apply -f deployment.yaml
```

```
deployment.apps/nginx created
```

適用したDeploymentを、`-o yaml`をつけて取り出してみます。

```bash
kubectl get deployment nginx -o yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"nginx","namespace":"default"},"spec":{...}}
  creationTimestamp: "2026-12-10T05:12:34Z"
  generation: 1
  name: nginx
  namespace: default
  resourceVersion: "4321"
  uid: 6b0f3c2e-8d1a-4f5b-9c7e-2a4d6e8f0b13
spec:
  progressDeadlineSeconds: 600
  replicas: 3
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: nginx
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx:1.27
        imagePullPolicy: IfNotPresent
        name: nginx
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
status:
  availableReplicas: 3
  conditions:
  - lastTransitionTime: "2026-12-10T05:12:41Z"
    lastUpdateTime: "2026-12-10T05:12:41Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2026-12-10T05:12:34Z"
    lastUpdateTime: "2026-12-10T05:12:41Z"
    message: ReplicaSet "nginx-7c79c4bf97" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 1
  readyReplicas: 3
  replicas: 3
  terminatingReplicas: 0
  updatedReplicas: 3
```

`last-applied-configuration`の値は長いので、一部を`...`で省略しています。また、表示される項目は、Kubernetesのバージョンによって多少異なります。

manifestファイルに書いたのは17行でしたが、取り出したオブジェクトはその何倍もの長さになっています。ただ、一番外側の項目に注目すると、`apiVersion`、`kind`、`metadata`、`spec`、`status`の5つしかありません。この5つが、ほとんどのKubernetesオブジェクトに共通する骨組みです。

![オブジェクトの一番外側にある5つの項目。apiVersionとkindは何の種類のオブジェクトかを、metadataは名前や目印などオブジェクトを識別したり整理したりするための情報を、specはあるべき状態を、statusは実際の状態の記録を表す。specは主に利用者が書き、statusはコントローラーが書く](images/03-object-structure.svg)

増えた項目には、Kubernetesが書き足したものが2種類あります。1つは、`metadata`の`uid`や`creationTimestamp`、そして`status`のように、オブジェクトを管理するために記録された情報です。もう1つは、`spec`の`strategy`や`imagePullPolicy`のように、manifestファイルで省略した項目に補われた既定値です。私たちがmanifestファイルに書いていたのは、オブジェクトの一部だったわけです。

ここからは、この5つの項目を順に見ていきます。


## apiVersionとkind

`apiVersion`と`kind`は、そのオブジェクトが何の種類なのかを表します。

`kind`は、DeploymentやPodといったオブジェクトの種類の名前です。`apiVersion`は、その種類が属するグループと、APIのバージョンを`グループ/バージョン`の形で表します。Deploymentの`apps/v1`は、`apps`グループの`v1`という意味です。

この3つの組み合わせを、Group、Version、Kindの頭文字をとってGVKと呼びます。KubernetesはGVKで、オブジェクトの種類を一意に区別しています。

| オブジェクト | apiVersion | グループ | バージョン | kind |
|---|---|---|---|---|
| Deployment | `apps/v1` | `apps` | `v1` | `Deployment` |
| ReplicaSet | `apps/v1` | `apps` | `v1` | `ReplicaSet` |
| Pod | `v1` | （core） | `v1` | `Pod` |

Podの`apiVersion`は、グループ名のない`v1`だけです。Podのように、Kubernetesの初期からある基本的な種類は、グループ名を持たない「core」グループに属しています。

### グループとバージョン

グループは、関連する種類をまとめる単位です。`apps`グループには、DeploymentやReplicaSetのように、アプリを動かすための種類がまとめられています。

バージョンは、そのAPIの成熟度を表します。`v1`のように数字だけのものは安定版で、`v1beta1`や`v1alpha1`のように`beta`や`alpha`がつくものは、まだ仕様が変わる可能性のある版です。同じ種類のオブジェクトでも、機能が追加されたり整理されたりする過程で、新しいバージョンが用意されることがあります。

### コラム: Ingressのbetaが外れるまで

betaの版が長く使われ続けた例として、Ingressがあります。Ingressは、クラスターの外から来たHTTPのリクエストを、どのPodに振り分けるかを表すオブジェクトです。

Ingressは、2015年11月のKubernetes 1.1で、`extensions/v1beta1`というbeta版として登場しました。その後、`networking.k8s.io/v1beta1`（1.14）を経て、安定版の`networking.k8s.io/v1`になったのは、2020年8月のKubernetes 1.19です。betaが外れるまでに、5年近くかかったことになります。

この間、Ingressはbeta版のまま、多くのクラスターの本番環境で使われていました。そのため、v1になったときの変更は、多くの利用者に影響しました。グループが`extensions`から`networking.k8s.io`に変わっただけでなく、項目の構造も変わっています。たとえば、リクエストを振り分ける先のServiceの書き方は、次のように変わりました。

```yaml
# extensions/v1beta1
backend:
  serviceName: web
  servicePort: 80
```

```yaml
# networking.k8s.io/v1
backend:
  service:
    name: web
    port:
      number: 80
```

同じIngressという種類でも、バージョンが違えば書ける項目が違うのです。古いbeta版のAPIは2021年8月のKubernetes 1.22で削除され、`apiVersion: extensions/v1beta1`のまま書かれたmanifestファイルは適用できなくなりました。こうした経験もあって、Kubernetes 1.24からは、新しく追加されるbeta版のAPIは既定で無効になっています。

また、Ingressの`spec`で書ける項目は少なかったため、細かな設定はIngressの実装ごとに独自のアノテーションで書く、という使い方が広まりました。こうした限界を踏まえて、より表現力のある後継として、Gateway API（`gateway.networking.k8s.io`グループ）が作られています。

### GVKとAPIのパス

前章の最後では、`kubectl get --raw`でkube-apiserverのAPIを直接呼び出し、Podの一覧を取得しました。そこで使ったパスも、GVKと対応しています。Deploymentを取得するパスと並べてみます。

```
/api/v1/namespaces/default/pods                    （coreグループのPod）
/apis/apps/v1/namespaces/default/deployments/nginx （appsグループのDeployment）
```

coreグループの種類は`/api/バージョン`の下に、それ以外のグループの種類は`/apis/グループ/バージョン`の下に置かれています。パスの最後のほうにある`pods`や`deployments`は、種類の名前を小文字の複数形にしたものです。kubectlは、`kubectl get deployments`と指定された種類を、こうしたパスに読み替えてAPIを呼び出しています。

クラスターで使える種類は、`kubectl api-resources`で一覧できます。次の例は、出力の一部を抜き出したものです。

```bash
kubectl api-resources
```

```
NAME          SHORTNAMES   APIVERSION   NAMESPACED   KIND
namespaces    ns           v1           false        Namespace
nodes         no           v1           false        Node
pods          po           v1           true         Pod
...
deployments   deploy       apps/v1      true         Deployment
replicasets   rs           apps/v1      true         ReplicaSet
...
```

SHORTNAMES列は、kubectlで使える省略名です。`kubectl get deploy`は、`kubectl get deployments`と同じ意味になります。NAMESPACED列は、すぐあとで説明します。

前章で紹介したKubernetesを拡張するOSSの多くは、独自のグループで新しい種類のオブジェクトを追加します。それらも、同じようにGVKで区別され、`kubectl api-resources`の一覧に加わります。

> [!TIP]
> **拡張ポイント: CustomResourceDefinition（CRD）**
> - 付け足せるもの: 新しい種類のオブジェクト（GVK）。追加した種類も、組み込みの種類と同じく`apiVersion`、`kind`、`metadata`、`spec`、`status`の骨組みを持ち、kubectlで読み書きできます。
> - インターフェース: CustomResourceDefinitionというオブジェクト。これを作成すると、kube-apiserverがその種類のAPIを提供するようになります。独自のAPIサーバーをkube-apiserverの後ろにつなぐ方法（Aggregation Layer）もあります。
> - CRDは第14章で、拡張ポイントの全体像は第13章で扱います。


## metadata: 名前とNamespace

`metadata`には、オブジェクトを識別したり整理したりするための情報が入ります。まずは、オブジェクトを指し示すための名前とNamespaceを見ていきます。

### 名前とNamespaceでオブジェクトを特定する

`metadata.name`は、オブジェクトの名前です。`metadata.namespace`は、そのオブジェクトが属するNamespaceです。前章でも少し触れたとおり、Namespaceは、オブジェクトを分けて管理するための区切りです。

同じ種類のオブジェクトの名前は、同じNamespaceの中で重複できません。逆にいえば、Namespaceが違えば同じ名前をつけられます。たとえば、開発チームごとにNamespaceを分ければ、それぞれのチームが`nginx`という名前のDeploymentを作れます。オブジェクトは、種類、Namespace、名前の3つで特定されます。

manifestファイルにNamespaceを書かなかった場合は、`default`というNamespaceに作られます。先ほどのDeploymentの`metadata.namespace`が`default`になっていたのは、このためです。クラスターにあるNamespaceは、次のコマンドで確認できます。

```bash
kubectl get namespaces
```

```
NAME              STATUS   AGE
default           Active   3d
kube-node-lease   Active   3d
kube-public       Active   3d
kube-system       Active   3d
```

クラスターによっては、このほかのNamespaceも表示されます。たとえばkindで作ったクラスターには、`local-path-storage`というNamespaceもあります。

前章で見たように、`kube-system`にはKubernetes自身のコンポーネントのPodが置かれています。kubectlで`default`以外のNamespaceを扱うときは、`-n kube-system`のように`-n`オプションでNamespaceを指定します。

### Namespaceに属さないオブジェクト

すべてのオブジェクトがNamespaceに属するわけではありません。先ほどの`kubectl api-resources`のNAMESPACED列が`false`になっていたNodeやNamespaceは、どのNamespaceにも属さず、クラスター全体で1つの名前を持ちます。Nodeはクラスターを構成するサーバーそのものを表し、特定のチームのものではないためです。Namespace自身がNamespaceに属さないのも、同じ理由です。

### 自動でつけられる名前

前章では、ReplicaSetやPodの名前の末尾に、Kubernetesが自動でつけた英数字があることを紹介しました。Podの`metadata`を見ると、その仕組みがわかります。

```bash
kubectl get pods
```

```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-7c79c4bf97-4m6tz   1/1     Running   0          5m
nginx-7c79c4bf97-b9xqp   1/1     Running   0          5m
nginx-7c79c4bf97-h2c8w   1/1     Running   0          5m
```

```bash
kubectl get pod nginx-7c79c4bf97-4m6tz -o yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  ...
  generateName: nginx-7c79c4bf97-
  ...
  name: nginx-7c79c4bf97-4m6tz
  ...
```

`metadata.generateName`は、名前の前半だけを指定する項目です。`generateName`を指定してオブジェクトを作ると、Kubernetesが末尾にランダムな英数字をつけて、重複しない名前を決めます。ReplicaSetコントローラーは、同じ中身のPodをいくつも作るので、この仕組みを使っています。

一方、ReplicaSetの名前の末尾（`7c79c4bf97`）は、ランダムな文字列ではありません。これは、Podのテンプレートの内容から計算した値です。詳しくは、本章の後半で見ていきます。

### uid

`metadata.uid`は、オブジェクトを作ったときにKubernetesが割り当てる、クラスター全体で一意なIDです。

名前とは違い、`uid`は再利用されません。Deploymentを削除して同じ名前で作り直すと、名前は同じでも`uid`は変わります。Kubernetesにとっては、別のオブジェクトだからです。前章で見た`metadata.ownerReferences`で親を記録するときも、名前だけでなく`uid`が使われています。同じ名前の別のオブジェクトを、親と取り違えないようにするためです。


## metadata: ラベルとアノテーション

`metadata`には、オブジェクトに任意の情報をつけるための項目が2つあります。ラベルとアノテーションです。どちらも`キー: 値`の形で書きますが、役割が異なります。

### ラベル

ラベル（`metadata.labels`）は、オブジェクトを選び出すための目印です。

Podにつけられたラベルは、`--show-labels`をつけると表示できます。

```bash
kubectl get pods --show-labels
```

```
NAME                     READY   STATUS    RESTARTS   AGE   LABELS
nginx-7c79c4bf97-4m6tz   1/1     Running   0          5m    app=nginx,pod-template-hash=7c79c4bf97
nginx-7c79c4bf97-b9xqp   1/1     Running   0          5m    app=nginx,pod-template-hash=7c79c4bf97
nginx-7c79c4bf97-h2c8w   1/1     Running   0          5m    app=nginx,pod-template-hash=7c79c4bf97
```

`app=nginx`は、deployment.yamlの`template`に書いたラベルです。`pod-template-hash=7c79c4bf97`は、私たちが書いていないラベルで、本章の後半で取り上げます。

ラベルを使うと、条件に合うオブジェクトだけを選び出せます。この条件を、ラベルセレクターと呼びます。kubectlでは`-l`オプションでラベルセレクターを指定します。

```bash
kubectl get pods -l app=nginx
```

選び出す仕組みは、人がkubectlで使うだけのものではありません。むしろ大事なのは、コントローラーがほかのオブジェクトを見つけるときに使っていることです。deployment.yamlの`spec.selector`も、ラベルセレクターです。このことも、本章の後半で詳しく見ます。

ラベルのキーと値には、文字数や使える文字に制限があります。値は63文字以内で、英数字と`-`、`_`、`.`しか使えません。選び出すための短い目印、と考えるとよいでしょう。

キーには、`app.kubernetes.io/name`のように、`/`の前にドメイン名の形のプレフィックスをつけられます。プレフィックスは、ラベルをつけたツールや組織を表し、ほかのツールのラベルとキーがぶつかるのを防ぎます。`kubernetes.io/`や`k8s.io/`で終わるプレフィックスは、Kubernetes自身が使うために予約されています。また、`app.kubernetes.io/name`、`app.kubernetes.io/version`のように、アプリを表すために推奨されているラベルもあります。

### アノテーション

アノテーション（`metadata.annotations`）は、オブジェクトを選び出すためには使わない、付加的な情報です。ラベルセレクターのように、アノテーションで条件を指定してオブジェクトを選ぶことはできません。その代わり、値の長さや使える文字の制限がゆるく、JSONのような構造を持ったデータでも入れられます。

本章の最初に取り出したDeploymentには、私たちが書いていないアノテーションが2つついていました。

- **`kubectl.kubernetes.io/last-applied-configuration`**: `kubectl apply`が、適用したmanifestファイルの内容をJSONで記録したものです。次に`kubectl apply`したとき、kubectlはこれと新しいmanifestファイルを比べて、manifestファイルから消された項目を見つけます。
- **`deployment.kubernetes.io/revision`**: Deploymentコントローラーが、何回目の変更かを記録したものです。このアノテーションはReplicaSetにもつけられ、前章で紹介した`kubectl rollout undo`は、これを手がかりに戻す先のReplicaSetを見つけています。

このように、アノテーションは、ツールやコントローラーが自分の仕事のためにオブジェクトにメモを残す場所としてよく使われます。人が説明や連絡先を書いておく場所としても使えます。

ラベルとアノテーションの使い分けは、次のように考えるとよいでしょう。

| | ラベル | アノテーション |
|---|---|---|
| 目的 | オブジェクトを選び出す | 付加的な情報を残す |
| ラベルセレクターでの指定 | できる | できない |
| 値 | 63文字以内の短い文字列 | 長い文字列や構造を持ったデータも入れられる |
| 例 | `app: nginx` | `kubectl.kubernetes.io/last-applied-configuration` |


## specとstatus

最後は、`spec`と`status`です。

### spec: あるべき状態

`spec`には、あるべき状態を書きます。前章では、コントローラーが担当するオブジェクトをあるべき状態として参照する、と説明しました。より正確にいうと、あるべき状態が書かれているのは、オブジェクトの`spec`です。

`spec`に書ける項目は、オブジェクトの種類ごとに異なります。Deploymentであれば、Podの数（`replicas`）や、作るPodの中身（`template`）などです。

`spec`は、主に利用者が書く場所です。ただし、コントローラーが書き込むこともあります。前章で見たkube-schedulerは、Podを動かすノードを決めて、Podの`spec.nodeName`に書き込んでいました。Podにとって「どのノードで動くか」はあるべき状態の一部であり、それを決めるのがkube-schedulerの役目だからです。

### status: 実際の状態の記録

`status`は、実際の状態を、利用者がわかるように記録したものです。担当のコントローラーが、観察した結果を書き込みます。

ここで注意したいのは、`status`は実際の状態そのものではない、ということです。たとえば、Podの実際の状態は、ノードで動いているコンテナそのものです。Podの`status`は、kubeletがそのコンテナの様子を観察し、利用者が読める形で書き留めたものにすぎません。コントローラーがあるべき状態と比べる相手は、`status`ではなく、実際の状態のほうです。

利用者にとって、`status`は、Reconciliationループがうまく進んでいるかを知るための窓口になります。先ほどのDeploymentの`status`からは、Podが3つ用意され（`replicas: 3`）、3つとも使える状態にある（`availableReplicas: 3`）ことが読み取れます。`kubectl get deployments`のREADY列やAVAILABLE列も、この`status`の値を表示したものです。

### conditions

`status`の中でも、多くの種類のオブジェクトに共通して使われるのが、`conditions`です。`conditions`は、オブジェクトの状態を、いくつかの観点ごとに記録したリストです。

先ほどのDeploymentの`conditions`には、`type`が`Available`と`Progressing`の2つがありました。それぞれの要素は、次の項目でできています。

| 項目 | 意味 | 例 |
|---|---|---|
| `type` | どの観点の状態か | `Available`（使える状態か） |
| `status` | その観点が成り立っているか（`"True"`、`"False"`、`"Unknown"`） | `"True"` |
| `reason` | そうなっている理由を表す短い識別子 | `MinimumReplicasAvailable` |
| `message` | 人が読むための説明 | `Deployment has minimum availability.` |
| `lastTransitionTime` | `status`が最後に変わった時刻 | `2026-12-10T05:12:41Z` |

`type`ごとに`status`が`"True"`かどうかを見れば、オブジェクトがどういう状態にあるかがわかります。うまく動いていないときは、`reason`や`message`に手がかりが書かれていることがよくあります。`kubectl describe`で表示されるConditionsの欄も、この内容です。

> [!TIP]
> **拡張ポイント: Readiness Gate**
> - 付け足せるもの: PodをReady（リクエストを受けられる状態）とみなす条件。Podの`spec.readinessGates`に独自の`type`を書いておくと、その`type`の`condition`が`"True"`になるまで、kubeletはPodをReadyにしません。
> - インターフェース: Podの`status.conditions`。外部のコントローラーが、独自の`type`の`condition`を書き込みます。
> - Readiness Gateは第5章で、拡張ポイントの全体像は第13章で扱います。

### specやstatusを持たないオブジェクト

オブジェクトの多くは`spec`と`status`を持ちますが、すべてではありません。たとえば、設定値を保存するためのConfigMapには、`spec`の代わりに`data`という項目があり、`status`はありません。ConfigMapは、コントローラーがReconciliationループで実現する「あるべき状態」ではなく、ほかのオブジェクトから参照されるデータそのものだからです。

### コラム: generationとobservedGeneration

本章の最初に取り出したDeploymentには、`metadata.generation`と`status.observedGeneration`という、よく似た名前の項目がありました。この2つを比べると、コントローラーが最新の`spec`を処理し終えたかどうかがわかります。

- **`metadata.generation`**: `spec`が変更されるたびに、kube-apiserverが1つずつ増やす番号です。
- **`status.observedGeneration`**: コントローラーが最後に処理した`spec`の`generation`です。コントローラーが`status`を更新するときに書き込みます。

deployment.yamlのイメージを`nginx:1.28`に書き換えて適用した直後は、`generation`が2に増えますが、`observedGeneration`はまだ1のままかもしれません。この間、`status`に書かれているのは、古い`spec`に対して観察した結果です。Deploymentコントローラーが新しい`spec`を処理すると、`observedGeneration`も2になります。

```bash
kubectl get deployment nginx -o jsonpath='{.metadata.generation} {.status.observedGeneration}{"\n"}'
```

```
2 2
```

2つの値がそろっていれば、`status`は最新の`spec`を踏まえた記録だと判断できます。`kubectl rollout status`のように、アップデートの完了を待つコマンドも、この2つを比べたうえで`status`を確認しています。


## 構造を意識してDeployment、ReplicaSet、Podを読む

オブジェクトの骨組みがわかったところで、前章で登場したDeployment、ReplicaSet、Podを、骨組みを意識しながら読み直してみます。

### 関係のおさらい

前章では、Deploymentを適用すると、DeploymentコントローラーがReplicaSetを作り、ReplicaSetコントローラーがPodを作ることを見ました。

![左側に上からDeploymentコントローラーとReplicaSetコントローラー、右側に上からDeployment、ReplicaSet、Podを並べ、DeploymentコントローラーがDeploymentを参照してReplicaSetを作成し、ReplicaSetコントローラーがReplicaSetを参照してPodを作成する様子](images/02-controller-chain.svg)

ここからは、一番小さな単位であるPodから順に、ReplicaSet、Deploymentと読み進めていきます。

### Podを読む

まずはPodです。先ほどのPodを、主な部分に絞って表示します。

```bash
kubectl get pod nginx-7c79c4bf97-4m6tz -o yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  ...
  generateName: nginx-7c79c4bf97-
  ...
  labels:
    app: nginx
    pod-template-hash: 7c79c4bf97
  name: nginx-7c79c4bf97-4m6tz
  namespace: default
  ownerReferences:
  - apiVersion: apps/v1
    blockOwnerDeletion: true
    controller: true
    kind: ReplicaSet
    name: nginx-7c79c4bf97
    uid: 0e9a4d1c-3b7f-4a2e-9d5c-8f1b6a2e7c40
  ...
spec:
  containers:
  - image: nginx:1.27
    imagePullPolicy: IfNotPresent
    name: nginx
    ...
  nodeName: worker-2
  restartPolicy: Always
  ...
status:
  conditions:
  ...
  containerStatuses:
  - image: docker.io/library/nginx:1.27
    name: nginx
    ready: true
    restartCount: 0
    started: true
    state:
      running:
        startedAt: "2026-12-10T05:12:40Z"
    ...
  phase: Running
  podIP: 10.244.2.5
  ...
```

骨組みに沿って読むと、次のことがわかります。

- **`apiVersion`と`kind`**: coreグループの`v1`のPodです。
- **`metadata`**: `generateName`から名前がつけられ、`app`と`pod-template-hash`の2つのラベルを持っています。`ownerReferences`から、親がnginx-7c79c4bf97という名前のReplicaSetだとわかります。
- **`spec`**: `containers`に、動かすコンテナのイメージ（`nginx:1.27`）が書かれています。`nodeName`は、kube-schedulerが書き込んだものです。
- **`status`**: kubeletが観察した結果です。`phase`はPodがおおまかにどの段階にあるか（`Pending`、`Running`、`Succeeded`、`Failed`、`Unknown`のいずれか）を、`containerStatuses`はコンテナごとの様子を表しています。`restartCount`は、`kubectl get pods`のRESTARTS列に表示される値です。

### ReplicaSetを読む

次はReplicaSetです。

```bash
kubectl get replicaset nginx-7c79c4bf97 -o yaml
```

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  annotations:
    deployment.kubernetes.io/desired-replicas: "3"
    deployment.kubernetes.io/max-replicas: "4"
    deployment.kubernetes.io/revision: "1"
  labels:
    app: nginx
    pod-template-hash: 7c79c4bf97
  name: nginx-7c79c4bf97
  namespace: default
  ownerReferences:
  - apiVersion: apps/v1
    blockOwnerDeletion: true
    controller: true
    kind: Deployment
    name: nginx
    uid: 6b0f3c2e-8d1a-4f5b-9c7e-2a4d6e8f0b13
  ...
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
      pod-template-hash: 7c79c4bf97
  template:
    metadata:
      labels:
        app: nginx
        pod-template-hash: 7c79c4bf97
    spec:
      containers:
      - image: nginx:1.27
        imagePullPolicy: IfNotPresent
        name: nginx
        ...
status:
  availableReplicas: 3
  fullyLabeledReplicas: 3
  observedGeneration: 1
  readyReplicas: 3
  replicas: 3
  terminatingReplicas: 0
```

ReplicaSetの`spec`には、3つの項目があります。

- **`replicas`**: Podをいくつ動かすか
- **`selector`**: 自分が管理するPodを選び出すためのラベルセレクター
- **`template`**: 足りないときに作るPodの雛形

`metadata`の`ownerReferences`を見ると、親はnginxという名前のDeploymentで、その`uid`は本章の最初に取り出したDeploymentの`uid`と一致しています。アノテーションには、Deploymentコントローラーが残したメモが並んでいます。

`template`の中身に注目してください。`template.metadata`と`template.spec`は、先ほど読んだPodの`metadata`と`spec`によく似ています。ReplicaSetコントローラーは、この雛形をもとにPodを作っているのです。

### Deploymentを読む: Pod Template

最後に、本章の最初に取り出したDeploymentをもう一度見てみます。Deploymentの`spec`にも、`replicas`、`selector`、`template`がありました。

Deploymentの`spec.template`も、Podの雛形です。このような、ほかのオブジェクトの中に埋め込まれたPodの雛形を、Pod Templateと呼びます。Pod Templateは、Podの`metadata`と`spec`だけを取り出した形をしています。`apiVersion`と`kind`がないのは、中身が必ずPodだと決まっているからです。

Pod Templateは、Deploymentに書いたものが、ReplicaSet、Podへと受け継がれていきます。

![Deploymentのspec.templateが、pod-template-hashラベルを加えてReplicaSetのspec.templateにコピーされ、それをもとにPodのmetadataとspecが作られる様子](images/03-pod-template.svg)

1. Deploymentコントローラーは、Deploymentの`spec.template`をReplicaSetの`spec.template`にコピーします。このとき、`pod-template-hash`ラベルを書き加えます。
2. ReplicaSetコントローラーは、ReplicaSetの`spec.template`をもとに、Podの`metadata`と`spec`を作ります。

DeploymentやReplicaSetのYAMLの中に、もう1つ`metadata`と`spec`が入れ子になって出てくるのは、このためです。YAMLを読んでいて`template`という項目を見つけたら、「この下は、作られるオブジェクトの雛形だ」と考えると見通しがよくなります。

Pod Templateは、Deploymentのほかにも、Podを作るさまざまな種類のオブジェクトで使われています。たとえば、すべてのノードで1つずつPodを動かすDaemonSetや、処理が終わるまでPodを動かすJobも、`spec.template`にPod Templateを持っています。

雛形はPodのものに限りません。決まった時刻にJobを作るCronJobは、`spec.jobTemplate`にJobの雛形を持っています。データベースのように、Podごとに専用のストレージを持たせたいときに使うStatefulSetは、`spec.volumeClaimTemplates`に、Podごとに作るPersistentVolumeClaim（ストレージを要求するオブジェクト）の雛形を持っています。名前に「template」を含む項目は、雛形だと考えてよいでしょう。

Deploymentの`spec`には、ReplicaSetにはない`strategy`もありました。これは、前章で見たローリングアップデートの進め方を決める項目です。

```yaml
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
```

`maxSurge`は、アップデート中に`replicas`より何個まで多くPodを動かしてよいか、`maxUnavailable`は、何個まで使えないPodがあってよいかを表します。Podが3つの場合、`maxSurge`の25%は切り上げて1個、`maxUnavailable`の25%は切り捨てて0個です。つまり、Podを最大4つまで増やしながら、使えるPodを3つより減らさずに入れ替えていきます。ReplicaSetのアノテーションにあった`deployment.kubernetes.io/max-replicas: "4"`は、この上限です。

このアノテーションを使うのは、ReplicaSetコントローラーではなく、Deploymentコントローラーです。ローリングアップデートの最中にDeploymentの`replicas`が変更されると、Deploymentコントローラーは、増やしたり減らしたりするPodを、古いReplicaSetと新しいReplicaSetにそれぞれの大きさに比例して割り振ります。その計算で、変更前の上限がいくつだったかを知るために、このアノテーションを使っています。

### ラベルで子を管理している

ReplicaSetの`selector`には、`app: nginx`と`pod-template-hash: 7c79c4bf97`の2つが書かれていました。これは、このReplicaSetが管理するのは、この2つのラベルを持つPodだ、という意味です。

ReplicaSetコントローラーがPodの数を数えるときは、このラベルセレクターに合うPodを数えています。そして、`template`のラベルは、`selector`に合うように書かれています。だから、ReplicaSetが作ったPodは、そのReplicaSetに数えられます。

![ReplicaSetのselector（app=nginx、pod-template-hash=7c79c4bf97）に合うラベルを持つPodだけが、そのReplicaSetのPodとして数えられる様子。ラベルをapp=debugに書き換えたPodは数えられない](images/03-label-selector.svg)

ラベルで数えていることは、Podのラベルを書き換えてみるとよくわかります。`kubectl label`で、Podの1つの`app`ラベルを`debug`に書き換えます。

```bash
kubectl label pod nginx-7c79c4bf97-4m6tz app=debug --overwrite
```

```
pod/nginx-7c79c4bf97-4m6tz labeled
```

Podの一覧を表示すると、Podが4つになっています。

```bash
kubectl get pods --show-labels
```

```
NAME                     READY   STATUS    RESTARTS   AGE   LABELS
nginx-7c79c4bf97-4m6tz   1/1     Running   0          10m   app=debug,pod-template-hash=7c79c4bf97
nginx-7c79c4bf97-b9xqp   1/1     Running   0          10m   app=nginx,pod-template-hash=7c79c4bf97
nginx-7c79c4bf97-h2c8w   1/1     Running   0          10m   app=nginx,pod-template-hash=7c79c4bf97
nginx-7c79c4bf97-w7kfd   1/1     Running   0          5s    app=nginx,pod-template-hash=7c79c4bf97
```

ラベルを書き換えたPodは、ReplicaSetの`selector`に合わなくなりました。ReplicaSetコントローラーから見ると、自分のPodが2つに減ったことになります。そこで、あるべき状態の3つに戻すために、新しいPodを1つ作ったのです。ReplicaSetコントローラーは、`selector`に合わなくなったPodの`ownerReferences`から自分を外すので、このPodはもうReplicaSetの子ではありません。

ラベルを書き換えたPodは、削除されずに動き続けています。この性質を使うと、調子の悪いPodをReplicaSetの管理から外し、動かしたまま調べることもできます。確認が終わったら、このPodは削除しておきます。

```bash
kubectl delete pod nginx-7c79c4bf97-4m6tz
```

### なぜpod-template-hashが必要なのか

Deploymentのdeployment.yamlには、`selector`として`app: nginx`しか書いていませんでした。それなのに、ReplicaSetの`selector`には`pod-template-hash`が加わっていました。

`pod-template-hash`の値は、DeploymentコントローラーがPod Templateの内容から計算したものです。Pod Templateが同じなら同じ値に、違えば違う値になります。ReplicaSetの名前の末尾も、この値です。

前章で見たように、ローリングアップデートの最中は、古いReplicaSetと新しいReplicaSetが同時に存在します。どちらのPodも`app: nginx`ラベルを持っているので、`app: nginx`だけで数えると、互いに相手のPodまで自分のPodとして数えてしまいます。`pod-template-hash`をラベルセレクターに加えることで、それぞれのReplicaSetは、自分のPod Templateから作られたPodだけを数えられるようになっています。

### ラベルとownerReferencesの役割

前章では、親子関係を`ownerReferences`で記録していることを見ました。本章では、ReplicaSetがラベルでPodを選び出していることを見ました。どちらも親と子を結びつけるものですが、役割が違います。

| | ラベルセレクター | ownerReferences |
|---|---|---|
| 書かれている場所 | 親の`spec.selector`と、子の`metadata.labels` | 子の`metadata.ownerReferences` |
| 主な役割 | 親が、管理する子を選び出して数える | 子が、自分の親を記録する |
| 使われる場面 | Reconciliationループで子の数を数えるとき | 親を削除したときに子もまとめて削除するとき |

ラベルは、親が子を探すための目印です。`ownerReferences`は、子がどの親のものかの記録です。ラベルを書き換えたPodの`ownerReferences`からReplicaSetが外れたように、コントローラーは、この2つが食い違わないように保っています。


## YAMLを読むときのコツ

最後に、初めて見るオブジェクトのYAMLを読むときのコツをまとめます。

1. **`apiVersion`と`kind`を見る**: 何の種類のオブジェクトかを確かめます。
2. **`metadata`の`name`と`namespace`を見る**: どのオブジェクトなのかを確かめます。ラベルや`ownerReferences`からは、ほかのオブジェクトとの関係もわかります。
3. **`spec`を読む**: どういう状態を目指しているのかを読み取ります。`template`や`jobTemplate`のように、名前に「template」を含む項目があれば、その下は作られるオブジェクトの雛形です。
4. **`status`を読む**: 実際にどうなっているのかを確かめます。うまく動いていないときは、`conditions`の`reason`と`message`が手がかりになります。

`spec`の項目の意味がわからないときは、`kubectl explain`で調べられます。`kubectl explain 種類.項目`の形で、項目の説明と、その下にある項目の一覧を表示します。

```bash
kubectl explain deployment.spec.strategy
```

```
GROUP:      apps
KIND:       Deployment
VERSION:    v1

FIELD: strategy <DeploymentStrategy>

DESCRIPTION:
    The deployment strategy to use to replace existing pods with new ones.
    ...

FIELDS:
  rollingUpdate	<RollingUpdateDeployment>
    Rolling update config params. Present only if DeploymentStrategyType =
    RollingUpdate.

  type	<string>
  ...
```

`kubectl explain`は、クラスターのkube-apiserverから項目の定義を取得して表示します。そのため、拡張のOSSが追加した種類のオブジェクトでも、同じように調べられます。


## クラウドではどうなっているか

クラウド上のクラスターでは、クラウドのリソースに関する情報も、本章で見た骨組みに沿ってオブジェクトに表れます。前章で紹介したcloud-controller-managerが書き込んだものを中心に、骨組みの観点から見てみます。

### Nodeのラベルとspec

次は、AWSのクラスターでのNodeオブジェクトの例です（一部）。

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    node.kubernetes.io/instance-type: m5.large
    topology.kubernetes.io/region: ap-northeast-1
    topology.kubernetes.io/zone: ap-northeast-1a
    ...
  name: ip-10-0-1-23.ap-northeast-1.compute.internal
spec:
  providerID: aws:///ap-northeast-1a/i-0123456789abcdef0
  ...
```

`metadata.labels`には、そのノードのVMのインスタンスタイプ、リージョン、ゾーンが、Kubernetesが予約しているプレフィックスつきのラベルとして書き込まれています。ラベルはオブジェクトを選び出すための目印なので、これらを使えば「特定のゾーンのノード」「GPUを積んだインスタンスタイプのノード」のように、クラウドの属性でノードを選び出せます。Podをどのノードで動かすかをこうしたラベルで指定する方法は、第6章で扱います。

`spec.providerID`は、このノードがクラウドのどのVMなのかを表すIDです。cloud-controller-managerは、このIDを手がかりにクラウドのAPIでVMを調べます。名前ではなく`uid`で親を記録していた`ownerReferences`と同じく、取り違えのない対応づけに使われています。

### Serviceのstatusとアノテーション

前章で見た`type: LoadBalancer`のServiceでは、ロードバランサーのアドレスが`status.loadBalancer`に書き込まれていました。本章で説明したとおり、`status`は実際の状態そのものではなく、その記録です。この場合の実際の状態は、クラウドにあるロードバランサーです。

ロードバランサーの細かな設定は、アノテーションで指定することがよくあります。たとえばAWSのクラスターでは、次のアノテーションをつけると、インターネットに公開しない内部向けのロードバランサーを作るよう指定できます。

```yaml
metadata:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-internal: "true"
```

Serviceの`spec`には、クラウドごとに異なる細かな設定を書く項目はありません。そのため、クラウドごとの設定は、それぞれのコントローラーが読み取るアノテーションで補われています。本章のコラムで紹介した、Ingressの細かな設定を実装ごとのアノテーションで書く使い方と同じ構図です。アノテーションのキーと書ける値はクラウドやコントローラーごとに異なるので、使っている環境のドキュメントで確かめる必要があります。

### クラウドのリソースそのものをオブジェクトにする

ここまでの例は、Kubernetesのオブジェクトにクラウドの情報が書き込まれるものでした。さらに進んで、クラウドのリソースそのものを、独自の種類のオブジェクトとして扱う方法もあります。第1章で紹介したCrossplaneのようなOSSは、データベースやストレージのバケットといったクラウドのリソースを表す種類を追加します。それらのオブジェクトの`spec`にはクラウドのリソースのあるべき状態を書き、`status`にはその記録が書き込まれます。骨組みは、本章で見たものと変わりません。こうした仕組みは、第14章で扱います。


## まとめ

- Kubernetesのオブジェクトの多くは、`apiVersion`、`kind`、`metadata`、`spec`、`status`の5つの項目でできています。
- `apiVersion`と`kind`の組み合わせ（GVK）で、オブジェクトの種類が決まります。
- `metadata`には、名前やNamespace、ラベル、アノテーションなどが入ります。ラベルはオブジェクトを選び出すための目印、アノテーションは付加的な情報です。
- `spec`はあるべき状態、`status`は実際の状態を利用者がわかるように記録したものです。
- DeploymentやReplicaSetは、Pod Templateを使ってPodの雛形を受け渡し、ラベルセレクターで管理するPodを選び出しています。
- クラウド上のクラスターでは、ゾーンやインスタンスタイプ、ロードバランサーのアドレスといったクラウドの情報も、ラベルや`status`などの骨組みに沿ってオブジェクトに書き込まれます。
