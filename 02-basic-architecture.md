ReconciliationループとKubernetesのアーキテクチャ
===

前章では、Kubernetesがmanifestファイルに書かれたあるべき状態と実際の状態を比べ、ずれていれば合わせる処理を動かし続けていることを紹介しました。この仕組みはReconciliationループと呼ばれ、Kubernetesはこれを基本に設計されています。本章では、Deploymentを適用してPodができるまでの様子を手がかりに、Reconciliationループの考え方と、Kubernetesを構成するコンポーネントがこの仕組みを通じてどう連携しているのかを見ていきます。


## KubernetesでPodができるまで

Kubernetesでは、クラスター上で動かすものを「オブジェクト」という単位で扱います。たとえば、Podは1つ以上のコンテナをまとめたもので、Kubernetesでアプリを動かすときの最小単位です。Deploymentは、同じ中身のPodを指定した数だけ動かし、そのアップデートも管理するオブジェクトです。

次のmanifestファイルは、nginxのPodを3つ動かすDeploymentを定義しています。`replicas`でPodの数を、`template`で作るPodの中身を指定しています。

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

このファイルをdeployment.yamlという名前で保存し、`kubectl apply`コマンドでクラスターに適用します。kubectlは、Kubernetesを操作するためのCLIツールです。手元で試すなら、[kind](https://kind.sigs.k8s.io/)や[minikube](https://minikube.sigs.k8s.io/)を使って、PC上にクラスターを用意できます。

```bash
kubectl apply -f deployment.yaml
```

```
deployment.apps/nginx created
```

適用してしばらく待ってから、Deployment、ReplicaSet、Podの一覧を表示してみます。

```bash
kubectl get deployments,replicasets,pods
```

```
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx   3/3     3            3           30s

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-7c79c4bf97   3         3         3       30s

NAME                         READY   STATUS    RESTARTS   AGE
pod/nginx-7c79c4bf97-8zqxk   1/1     Running   0          30s
pod/nginx-7c79c4bf97-kp2lm   1/1     Running   0          30s
pod/nginx-7c79c4bf97-x5w9d   1/1     Running   0          30s
```

名前の末尾の英数字は、Kubernetesが自動でつけたものです。本章のコマンドの出力は一例で、名前の末尾やAGEなどは環境によって異なります。

Deploymentを1つ適用しただけなのに、ReplicaSetというオブジェクトと、3つのPodができています。ReplicaSetの名前はDeploymentの名前で始まり、Podの名前はReplicaSetの名前で始まっています。Deploymentを元にReplicaSetが、ReplicaSetを元にPodが作られたためです。

![kubectl applyでDeploymentを作成すると、Deploymentを元にReplicaSetが作成され、ReplicaSetを元に3つのPodが作成される様子](images/02-object-tree.svg)

この順番は、クラスターで起きたことを記録するイベントからも確かめられます。次のコマンドでは、Pod以外のオブジェクトに関するイベントを、古い順に表示しています。

```bash
kubectl get events --sort-by=.metadata.creationTimestamp --field-selector involvedObject.kind!=Pod
```

```
LAST SEEN   TYPE     REASON              OBJECT                        MESSAGE
30s         Normal   ScalingReplicaSet   deployment/nginx              Scaled up replica set nginx-7c79c4bf97 from 0 to 3
30s         Normal   SuccessfulCreate    replicaset/nginx-7c79c4bf97   Created pod: nginx-7c79c4bf97-8zqxk
30s         Normal   SuccessfulCreate    replicaset/nginx-7c79c4bf97   Created pod: nginx-7c79c4bf97-kp2lm
30s         Normal   SuccessfulCreate    replicaset/nginx-7c79c4bf97   Created pod: nginx-7c79c4bf97-x5w9d
```

まずDeploymentについて「ReplicaSetのPodの数を0から3に増やした」というイベントが記録され、続いてReplicaSetについて「Podを作成した」というイベントが3つ記録されています。

私たちが書いたのはDeploymentだけで、ReplicaSetやPodを作る手順はどこにも書いていません。それでも、Deployment、ReplicaSet、Podの順にオブジェクトが作られていきました。これらを作ったのは誰で、どのような仕組みで動いているのでしょうか。その答えが、Reconciliationループです。


## Reconciliationループ

Reconciliation（調整）ループは、与えられたあるべき状態（Desired State）を参照して、それに現実世界の状態（Actual State）が一致するように調整し続ける働きのことです。

身近な例が、エアコンの温度調節です。設定温度を24℃にすると、エアコンは室温を測って設定温度と比べ、室温が21℃なら暖房を強め、24℃に近づいたら弱めます。エアコンは、動いている間ずっとこれを繰り返しています。この例では、設定温度があるべき状態、測った室温が実際の状態です。

Reconciliationループを実行するものを、コントローラーと呼びます。エアコンの例では、エアコンそのものがコントローラーにあたります。

![コントローラーが、①実際の状態を観察し、②あるべき状態を参照して実際の状態と比較し、③差分があれば実際の状態を調整する、という3つのステップを繰り返す様子](images/02-reconciliation-loop.svg)

コントローラーは、次の3つのステップを繰り返します。

1. **観察**: 実際の状態を調べる
2. **比較**: あるべき状態と実際の状態を比べ、差分を求める
3. **調整**: 差分がなくなるように、実際の状態を変える

差分がなければ、何もせずに観察に戻ります。ループが変えるのは実際の状態だけで、あるべき状態は外から与えられます。

この仕組みには、次のような利点があります。

### 状態を保ち続けられる

Reconciliationループは、一度あるべき状態に合わせたら終わり、ではありません。観察を続けているので、何かのきっかけで実際の状態がずれても、次の観察で気づいて元に戻します。エアコンの例でいえば、窓を開けて室温が下がっても、また24℃に戻そうとします。

「コンテナが3つ動いている」をあるべき状態として与えれば、Reconciliationループはその状態を保ち続けます。コンテナが1つ止まると、実際の状態は「2つ」になってあるべき状態との差分が生まれるので、ループはコンテナを1つ起動します。前章で紹介した、停止したコンテナを自動で立ち上げ直す働き（オートヒーリング）は、この性質によるものです。

### 冪等性を自然に得られる

同じ操作を何度繰り返しても結果が変わらない性質を、冪等性と呼びます。

手続き的な処理で「コンテナを1つ起動する」と書いた場合、これを2回実行すれば、コンテナは2つになります。処理が途中で失敗して再実行するときも、どこまで進んだのかを確かめてからでないと、コンテナが余計にできてしまいます。

一方、Reconciliationループに与えるのは「コンテナが1つ動いている」というあるべき状態です。ループは実際の状態と比べて、足りない分だけを補います。すでに1つ動いていれば、ループが何回回っても何もしません。何度実行しても同じ結果になるよう、処理を作る側（Reconciliationループにおいては、あるべき状態を与える側）が工夫する必要はありません。

### 途中で失敗しても続きから再開できる

Reconciliationループは、毎回その時点の実際の状態を観察してから動きます。過去に何をしたか、どこまで進んだかを覚えておく必要はありません。

そのため、調整の途中で処理が失敗しても、次のループで改めて状態を観察し、残っている差分を埋めれば済みます。ループを動かしているプログラムが再起動した場合も同じです。リトライや途中からの再開の処理を作り込まなくても、自然に続きから再開できます。

### あるべき状態を書き換えるだけで変更できる

構成を変えたいときは、あるべき状態を書き換えるだけです。エアコンなら、設定温度を24℃から26℃に変えれば済み、暖房を何分弱めるかといった手順を考える必要はありません。

同じように、「コンテナが3つ動いている」を「5つ動いている」に書き換えれば、ループは差分の2つを起動します。前章で説明した、manifestファイルの数字を書き換えるだけでアプリを増やせる仕組みも、この性質によるものです。


## KubernetesにおけるReconciliationループ

Kubernetesの中でReconciliationループを実行しているのも、コントローラーと呼ばれるプログラムです。Kubernetesにはたくさんのコントローラーがあり、それぞれが担当するオブジェクトの種類が決まっています。ここでいう「担当する」とは、そのオブジェクトをあるべき状態として参照し、それに合うように実際の状態を変えることを意味します。たとえば、DeploymentはDeploymentコントローラーが、ReplicaSetはReplicaSetコントローラーが担当します。

KubernetesのコントローラーにおけるReconciliationループでは、調整のために操作する対象、つまり実際の状態は、大きく2つに分かれます。

- **ほかのKubernetesオブジェクト**: たとえば、DeploymentコントローラーはReplicaSetを、ReplicaSetコントローラーはPodを作成・更新・削除します。このとき、操作したオブジェクトと操作されたオブジェクトの間には親子関係ができます。
- **Kubernetesオブジェクト以外のもの**: 実際にコンテナを起動・停止する、クラウドのロードバランサーを作成する、といったように、オブジェクトではない実体を操作するコントローラーもあります。

![コントローラーが、担当するオブジェクトをあるべき状態として参照し、実際の状態であるほかのKubernetesオブジェクトを観察・調整する様子](images/02-k8s-controller-objects.svg)

![コントローラーが、担当するオブジェクトをあるべき状態として参照し、実際の状態であるコンテナやロードバランサーなど、Kubernetesオブジェクト以外のものを観察・調整する様子](images/02-k8s-controller-external.svg)

なお、この2つは排他的なものではありません。ほかのKubernetesオブジェクトとオブジェクト以外のものの両方を操作するコントローラーもあります。


## Reconciliationループの連鎖とオブジェクトの親子関係

ここまでの話を、最初に見たDeploymentの例に当てはめてみます。DeploymentからPodができるまでには、2つのコントローラーが関わっています。

- **Deploymentコントローラー**: Deploymentを参照し、その内容に合ったReplicaSetを作成・更新する
- **ReplicaSetコントローラー**: ReplicaSetを参照し、指定された数になるようにPodを作成・削除する

![左側に上からDeploymentコントローラーとReplicaSetコントローラー、右側に上からDeployment、ReplicaSet、Podを並べ、DeploymentコントローラーがDeploymentを参照してReplicaSetを作成し、ReplicaSetコントローラーがReplicaSetを参照してPodを作成する様子](images/02-controller-chain.svg)

DeploymentコントローラーにとってのReplicaSetは、実際の状態です。一方、ReplicaSetコントローラーにとっては、同じReplicaSetがあるべき状態になります。あるコントローラーが調整した結果が、次のコントローラーのあるべき状態になるわけです。こうしてReconciliationループが連鎖し、Deployment、ReplicaSet、Podの順にオブジェクトが作られていきました。

では、なぜDeploymentが直接Podを作らず、間にReplicaSetを挟んでいるのでしょうか。それぞれのコントローラーが何を実現しているのかを見てみます。

### Deployment: アップデートを管理する

Deploymentコントローラーの役割は、Podの中身が変わったときのアップデートを管理することです。

deployment.yamlのイメージを`nginx:1.27`から`nginx:1.28`に書き換えて、適用してみます。

```bash
kubectl apply -f deployment.yaml
```

```
deployment.apps/nginx configured
```

しばらく待ってからReplicaSetの一覧を表示すると、ReplicaSetが2つになっています。

```bash
kubectl get replicasets
```

```
NAME               DESIRED   CURRENT   READY   AGE
nginx-5d8f9c6b7d   3         3         3       40s
nginx-7c79c4bf97   0         0         0       10m
```

Deploymentコントローラーは、新しい中身（`nginx:1.28`）のPodを作るReplicaSetを用意し、そのPodの数を少しずつ増やしながら、古いReplicaSetのPodの数を少しずつ減らしていきます。前章で紹介したローリングアップデートは、このようにReplicaSetを入れ替えることで実現されています。

古いReplicaSetは、Podの数が0になったあとも残されます。そのため、アップデートで問題が起きたときは、次のコマンドで前のバージョンに戻せます。このときに古いReplicaSetのPodを増やし、新しいReplicaSetのPodを減らすのも、Deploymentコントローラーの役目です。

```bash
kubectl rollout undo deployment/nginx
```

### ReplicaSet: Podの数を保つ

ReplicaSetコントローラーの役割は、指定された数のPodがある状態を保つことです。

試しに、Podを1つ削除してみます。

```bash
kubectl delete pod nginx-5d8f9c6b7d-q7m2x
```

```
pod "nginx-5d8f9c6b7d-q7m2x" deleted
```

すぐにPodの一覧を表示すると、AGEの短いPodが1つできています。

```bash
kubectl get pods
```

```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-5d8f9c6b7d-2tq8n   1/1     Running   0          2m
nginx-5d8f9c6b7d-j9fxp   1/1     Running   0          5s
nginx-5d8f9c6b7d-wz4hv   1/1     Running   0          2m
```

Podが削除されると、ReplicaSetコントローラーは、実際のPodの数（2つ）があるべき状態（3つ）より少ないことに気づき、Podを1つ作成します。Reconciliationループの「状態を保ち続けられる」性質が、そのまま機能になっています。

Deploymentはアップデートを、ReplicaSetはPodの数の維持を担当する、というように役割を分けることで、それぞれのコントローラーは単純な処理に集中できます。

### オブジェクトの親子関係

コントローラーが作ったオブジェクトには、親のオブジェクトが記録されます。先ほど作り直されたPodの内容を表示し、`metadata.ownerReferences`を見てみます。`-o yaml`をつけると、オブジェクトの内容をYAML形式で表示できます。

```bash
kubectl get pod nginx-5d8f9c6b7d-j9fxp -o yaml
```

```yaml
metadata:
  ...
  ownerReferences:
  - apiVersion: apps/v1
    blockOwnerDeletion: true
    controller: true
    kind: ReplicaSet
    name: nginx-5d8f9c6b7d
    uid: 3f2b7c1e-9a4d-4e6b-8c2f-5d1a7e9b0c43
  ...
```

このPodの親が、nginx-5d8f9c6b7dという名前のReplicaSetであることがわかります。同じように、ReplicaSetには親としてDeploymentが記録されています。

親子関係が効いてくるのは、オブジェクトを削除するときです。親のオブジェクトを削除すると、Kubernetesは子のオブジェクトもまとめて削除します。Deploymentを削除すれば、子のReplicaSetも、孫のPodも削除されます。私たちはDeploymentだけを管理すればよく、ReplicaSetやPodの後始末を気にする必要はありません。

### それだけでは足りない

ここまでで、DeploymentからPodのオブジェクトが作られる流れを見てきました。しかし、これだけではまだコンテナは動きません。

`kubectl get pods`で表示されるPodは、Kubernetesのオブジェクトです。オブジェクトは、kube-apiserverというプログラムが保持しているデータにすぎません。ReplicaSetコントローラーがしたのは、「こういうPodがあるべきだ」というデータを作るところまでです。どのサーバーで、どうやってコンテナを起動するのかは、まだ決まっていません。

それでも、最初の出力でPodのSTATUSが`Running`になっていたのは、ここまでに登場していないコンポーネントが働いていたからです。


## ノードでコンテナが動くまでの連鎖

Kubernetesのクラスターを構成するサーバーを、ノードと呼びます。Podのコンテナを実際にノードで動かすまでには、さらに2つのコンポーネントが関わります。

- **kube-scheduler**: 動かすノードがまだ決まっていないPodを観察し、リソースに空きのあるノードを選んで、Podの`spec.nodeName`に書き込みます。
- **kubelet**: 各ノードで動くエージェントです。自分のノードが`spec.nodeName`に書かれたPodをあるべき状態として参照し、コンテナ・ランタイム（containerdなど）を通じてコンテナを起動します。

これらも、Reconciliationループで動いています。kube-schedulerにとってのあるべき状態は「すべてのPodの動かす先が決まっている」こと、kubeletにとっては「自分のノードに割り当てられたPodのコンテナが動いている」ことです。

> [!NOTE]
> kube-schedulerは、コントローラーとしては少し特殊な例です。ほかのコントローラーは、担当するオブジェクトをあるべき状態として参照しますが、kube-schedulerの「すべてのPodの動かす先が決まっている」というあるべき状態は、Kubernetesのオブジェクトとしてはどこにも書かれていません。kube-scheduler自身が、この状態を目指すように作られています。

> [!TIP]
> **拡張ポイント: スケジューラー**
> - 差し替えられるもの: Podを動かすノードの決め方。ノードを選ぶ判断の一部をプラグインで差し替えられるほか、Podの`spec.schedulerName`で、別のスケジューラーを選ぶこともできます。
> - インターフェース: kube-schedulerに組み込むプラグイン（Scheduling Framework）。別のスケジューラーも、kube-apiserverを通じてPodの`spec.nodeName`を書き込むだけで、kube-schedulerと同じ役目を果たせます。
> - スケジューリングは第6章で、拡張ポイントの全体像は第13章で扱います。

![DeploymentコントローラーとReplicaSetコントローラーがReplicaSetとPodを作成し、kube-schedulerがPodにノードを割り当て、そのノードのkubeletがコンテナ・ランタイムを通じてコンテナを起動する様子。上から下へ時系列に並べ、各ステップに1から5の番号を振っている](images/02-node-chain.svg)

図の流れを順に追うと、次のようになります。

1. DeploymentコントローラーがDeploymentを参照し、ReplicaSetを作成する
2. ReplicaSetコントローラーがReplicaSetを参照し、Podを作成する
3. kube-schedulerが、ノードの決まっていないPodを見つけ、ノード（worker-2）を割り当てる
4. worker-2のkubeletが、自分のノードに割り当てられたPodを見つける
5. kubeletが、コンテナ・ランタイムを通じてコンテナを起動する

後半の流れは、Podのイベントから確かめられます。`kubectl describe`は、オブジェクトの詳細を人が読みやすい形で表示するコマンドです。

```bash
kubectl describe pod nginx-5d8f9c6b7d-2tq8n
```

```
...
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  2m    default-scheduler  Successfully assigned default/nginx-5d8f9c6b7d-2tq8n to worker-2
  Normal  Pulling    2m    kubelet            Pulling image "nginx:1.28"
  Normal  Pulled     2m    kubelet            Successfully pulled image "nginx:1.28" in 2.81s (2.81s including waiting). Image size: 72192034 bytes.
  Normal  Created    2m    kubelet            Created container: nginx
  Normal  Started    2m    kubelet            Started container nginx
```

From列を見ると、ノードの割り当てをdefault-scheduler（kube-scheduler）が、イメージの取得からコンテナの起動までをkubeletが行ったことがわかります。割り当てられたノードは、Podの`spec.nodeName`からも確認できます。

```bash
kubectl get pod nginx-5d8f9c6b7d-2tq8n -o jsonpath='{.spec.nodeName}{"\n"}'
```

```
worker-2
```

kubeletもReconciliationループで動いているので、コンテナが異常終了すると、それに気づいてコンテナを再起動します。`kubectl get pods`のRESTARTS列は、この再起動の回数です。Podそのものが削除されたときはReplicaSetコントローラーがPodを作り直し、Podのコンテナが止まったときはkubeletがコンテナを起動し直します。異なる層のReconciliationループが、それぞれの持ち場で状態を保っています。


## Kubernetesのアーキテクチャ

ここまでに登場したコンポーネントを、Kubernetesのアーキテクチャ図に配置してみます。

![コントロールプレーン・ノードでkube-apiserver、etcd、DeploymentコントローラーやReplicaSetコントローラーを含むkube-controller-manager、kube-schedulerが、各ワーカー・ノードでkubelet、kube-proxy、コンテナ・ランタイム、Podが動き、kube-proxyがノードのネットワーク設定を操作している。クラスターの外のkubectlを含むすべてのコンポーネントがkube-apiserverとやりとりしている構成図](images/02-architecture.svg)

Kubernetesのクラスターは、クラスター全体を管理するコントロールプレーンと、ワークロード（アプリのPod）を動かすワーカー・ノードに分かれます。コントロールプレーンは、主にkube-apiserver、etcd、kube-controller-manager、kube-schedulerの4つのコンポーネントで構成されます。これらのコンポーネントを動かすノードを、コントロールプレーン・ノードと呼びます。

このほか、クラウド上のクラスターでは、ロードバランサーの作成などクラウド事業者のAPIと連携するコントローラーをまとめた、cloud-controller-managerもコントロールプレーンに加わります。本章では、どのクラスターにもある4つのコンポーネントを扱います。

一方、kubelet、kube-proxy、コンテナ・ランタイムは、ワーカー・ノードだけでなく、コントロールプレーン・ノードを含むすべてのノードで動くのが一般的です。図では省略していますが、コントロールプレーン・ノードでもこれらが動いています。

それぞれのコンポーネントの役割は次のとおりです。

| コンポーネント | 動く場所 | 役割 |
|---|---|---|
| kube-apiserver | コントロールプレーン・ノード | オブジェクトを保持し、ほかのコンポーネントやkubectlに読み書きのAPIを提供する |
| etcd | コントロールプレーン・ノード | オブジェクトのデータを保存するデータストア |
| kube-controller-manager | コントロールプレーン・ノード | DeploymentコントローラーやReplicaSetコントローラーなど、たくさんのコントローラーをまとめて動かす |
| kube-scheduler | コントロールプレーン・ノード | Podを動かすノードを決める |
| kubelet | すべてのノード | 自分のノードに割り当てられたPodのコンテナを、コンテナ・ランタイムを通じて動かす |
| kube-proxy | すべてのノード | Serviceへの通信がPodに届くように、ノードのネットワークを設定する |
| コンテナ・ランタイム | すべてのノード | コンテナを実際に起動・停止する（containerdなど） |

ここまでに登場したDeploymentコントローラーやReplicaSetコントローラーは、kube-controller-managerというプログラムの中で動いています。Kubernetesに組み込まれているたくさんのコントローラーは、kube-controller-managerにまとめられ、1つのプログラムとして動いています。

kube-proxyが扱うServiceは、複数のPodに1つの宛先でアクセスできるようにするオブジェクトです。kube-proxyもまた、Serviceのオブジェクトをあるべき状態として参照し、ノードのネットワーク設定（iptablesのルールなど）を実際の状態としてそれに合わせる、Reconciliationループで動いています。Serviceやネットワークの仕組みについては、後の章で詳しく解説します。

コントロールプレーンのコンポーネントの多くは、それ自体がPodとして動いています。kube-systemというNamespace（オブジェクトを分けて管理するための区切り）のPodを、動いているノードと一緒に表示してみます。

```bash
kubectl get pods -n kube-system -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName
```

```
NAME                                    NODE
coredns-668d6bf9bc-4xkqp                worker-1
coredns-668d6bf9bc-tl7wd                worker-2
etcd-control-plane                      control-plane
kube-apiserver-control-plane            control-plane
kube-controller-manager-control-plane   control-plane
kube-proxy-9w8rn                        control-plane
kube-proxy-fq2lz                        worker-1
kube-proxy-ztt6c                        worker-2
kube-scheduler-control-plane            control-plane
```

kube-apiserver、etcd、kube-controller-manager、kube-schedulerはコントロールプレーン・ノード（control-plane）で、kube-proxyはすべてのノードで動いています。corednsは、クラスター内の名前解決を行うDNSサーバーです。kubeletは一覧に出てきません。kubeletはPodを動かす側なので、Podとしては動いていないためです。多くの環境では、kubeletはsystemdのサービスなどとして、ノード上のプロセスとして動いています。ただし、kubeletを専用のコンテナとして動かすディストリビューションや、ほかのコンポーネントと1つのバイナリにまとめて動かすディストリビューションもあり、動かし方は環境によって異なります。

なお、Amazon EKSやGoogle Kubernetes Engine（GKE）などのマネージドサービスでは、コントロールプレーンはクラウド事業者が管理するため、このようには表示されません。また、ネットワーク機能を提供するPodなど、環境によってはほかのPodも表示されます。

### Reconciliationループの観点で見直す

アーキテクチャ図の矢印は、ノードの中のものとetcdへのものを除いて、すべてkube-apiserverに向かっています。コンポーネント同士が直接指示を出し合うことはありません。ここまで見てきたとおり、各コンポーネントは次のように動いています。

1. kube-apiserverからオブジェクトを読んで、あるべき状態と実際の状態を観察する
2. 差分があれば調整する。調整する対象がオブジェクトであれば、kube-apiserverを通じて書き込む

たとえば、ReplicaSetコントローラーがkube-schedulerに「このPodを配置して」と頼むことはありません。Podのオブジェクトを作るだけです。kube-schedulerは、ノードの決まっていないPodがあることに気づいて、自分の仕事をします。kubeletも同様に、自分のノードに割り当てられたPodに気づいて、自分の仕事をします。

気づくといっても、数秒おきにkube-apiserverに問い合わせているわけではありません。各コンポーネントは、自分に関係のあるオブジェクトに変更があったら通知するよう、kube-apiserverに頼んでおき、通知を受けるとすぐに動きます。この仕組みを**watch**と呼びます。DeploymentコントローラーやReplicaSetコントローラーのようなコントローラーも、kube-schedulerも、kubeletも、同じようにwatchを使っています。

各コンポーネントは、それぞれに決められた動作をするだけで、ほかのコンポーネントの存在を前提にしていません。オブジェクトを介してReconciliationループがつながり、その組み合わせで、ローリングアップデートやオートヒーリングといった機能が実現されています。前章で紹介したKubernetesを拡張するOSSの多くも、独自のコントローラーを追加することで、この仕組みに加わっています。

> [!TIP]
> **拡張ポイント: コントローラー**
> - 付け足せるもの: 独自のReconciliationループ。組み込みのコントローラーと同じように、オブジェクトをあるべき状態として参照し、実際の状態を調整するプログラムを追加できます。
> - インターフェース: kube-apiserverのAPI（オブジェクトの読み書きとwatch）。組み込みのコンポーネントと同じ方法でやりとりするので、特別な仕組みは要りません。
> - 独自のコントローラーの作り方は第14章で、拡張ポイントの全体像は第13章で扱います。

### kube-apiserverはとても重要

コンポーネント同士のやりとりは、すべてkube-apiserverを介して行われます。オブジェクトのデータはetcdに保存されますが、etcdに直接アクセスするのはkube-apiserverだけです。kube-apiserverは、Kubernetesのあらゆるやりとりの中心にいます。

そのため、kube-apiserverが止まると、どのコンポーネントもオブジェクトを読み書きできなくなります。すでに動いているコンテナはそのまま動き続けますが、manifestファイルを適用することも、削除されたPodを作り直すこともできなくなります。本番環境では、kube-apiserverを複数台で冗長化するのが一般的です。マネージドサービスでは、この冗長化もクラウド事業者が担います。

### kubectlもkube-apiserverと会話する仲間

アーキテクチャ図の上端にいるkubectlも、ほかのコンポーネントと同じく、kube-apiserverと会話しています。`kubectl apply`も`kubectl get`も、kube-apiserverのAPIを呼び出して、オブジェクトを読み書きしているだけです。

`kubectl get --raw`を使うと、kube-apiserverのAPIを直接呼び出せます。次の例では、defaultのNamespaceにあるPodの一覧を取得し、jqでそれぞれの名前を取り出しています。

```bash
kubectl get --raw /api/v1/namespaces/default/pods | jq -r '.items[].metadata.name'
```

```
nginx-5d8f9c6b7d-2tq8n
nginx-5d8f9c6b7d-j9fxp
nginx-5d8f9c6b7d-wz4hv
```

`kubectl get pods`で見たのと同じPodが返ってきます。

ふだんのkubectlのコマンドに`-v=6`をつけると、kube-apiserverのどのAPIを呼び出しているのかも表示されます。

私たちがkubectlでしているのは、あるべき状態をオブジェクトとして書き込むことです。そこから先は、コントローラーたちがReconciliationループを回し、実際の状態をあるべき状態に近づけていきます。そう考えると、kubectlを使う私たちも、コントローラーと一緒にkube-apiserver上のオブジェクトを編集している仲間の1人だといえます。


## クラウドではどうなっているか

本章のアーキテクチャの説明で、クラウド上のクラスターでは、cloud-controller-managerがコントロールプレーンに加わると書きました。cloud-controller-managerは、クラウド事業者のAPIと連携するコントローラーをまとめて動かすプログラムです。kube-controller-managerと同じように、中にいくつものコントローラーを持っています。主なものは次のとおりです。

| コントローラー | 役割 |
|---|---|
| Serviceコントローラー | `type: LoadBalancer`のServiceに合わせて、クラウドのロードバランサーを作成・更新・削除する |
| Nodeコントローラー | ノードとして使うVMの情報（ゾーンやインスタンスタイプなど）をクラウドのAPIで調べ、Nodeオブジェクトに書き込む。VMがクラウドから削除されたら、対応するNodeオブジェクトを削除する |
| Routeコントローラー | Pod宛ての通信がそのPodのノードに届くように、クラウドのネットワークの経路を設定する（環境によっては使われない） |

本章の「KubernetesにおけるReconciliationループ」では、Kubernetesオブジェクト以外のものを操作するコントローラーの例として、クラウドのロードバランサーを作成するものを挙げました。その代表が、このServiceコントローラーです。

次のように`type: LoadBalancer`を指定したServiceを作ると、Serviceコントローラーはこれをあるべき状態として参照し、クラウドのAPIを呼び出してロードバランサーを作ります。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
```

ロードバランサーができると、Serviceコントローラーはそのアドレスを、Serviceの`status`に書き込みます。

```yaml
status:
  loadBalancer:
    ingress:
    - ip: 203.0.113.10
```

Serviceの設定を変えればロードバランサーの設定が変わり、Serviceを削除すればロードバランサーも削除されます。DeploymentとReplicaSetの関係と同じく、私たちはServiceだけを管理すればよく、ロードバランサーを直接操作する必要はありません。なお、本章で使ったkindのクラスターにはcloud-controller-managerがないため、追加のツールを入れない限り、このServiceのアドレスは割り当てられないまま（`<pending>`）になります。

一方、Nodeコントローラーの連携は、逆の向きです。ノードとして使うVMを作ると、そのVMで動くkubeletがNodeオブジェクトを登録します。Nodeコントローラーは、クラウドのAPIでVMの情報を調べ、Nodeオブジェクトに書き込みます。VMがクラウドから削除されたときは、それに気づいてNodeオブジェクトを削除します。こちらは、クラウドのリソースを観察した結果を、Kubernetesのオブジェクトに反映する連携です。

EKSやGKEなどのマネージドサービスでは、cloud-controller-managerもコントロールプレーンの一部としてクラウド事業者が動かしているため、kube-systemのPodの一覧には表示されないのが一般的です。また、ロードバランサーとの連携のように、同じ役割を持つコントローラーをクラスターに別途インストールして使う環境もあります。

いずれにしても、クラウドとの連携は特別な仕組みではなく、Reconciliationループで実現されています。クラウドとの連携とは、Reconciliationループが扱う実際の状態が、クラウドのリソースにまで広がったものだと捉えられます。この見方は、以降の章でも繰り返し登場します。


## まとめ

- Reconciliationループは、あるべき状態と実際の状態を比べ、差分がなくなるように調整し続ける働きです。状態を保ち続けられるうえ、冪等性や失敗からの再開も自然に得られます。
- Kubernetesは、Reconciliationループを基本にした設計になっています。コントローラーは、担当するオブジェクトをあるべき状態として参照し、ほかのオブジェクトやオブジェクト以外のものを実際の状態として調整します。
- 各コンポーネントは、kube-apiserverと会話しながら、それぞれに決められた動作をしています。その組み合わせで、Kubernetesの機能が実現されています。
- すべてのやりとりの中心にいるkube-apiserverは、とても重要なコンポーネントです。
- クラウド上のクラスターでは、cloud-controller-managerが、ロードバランサーやVMといったクラウドのリソースを相手にReconciliationループを回しています。
