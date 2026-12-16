Podの実体
===

第2章では、kube-schedulerがPodにノードを割り当てたあと、そのノードのkubeletが「コンテナ・ランタイムを通じてコンテナを起動する」と説明しました。本章では、この一文の中で起きていることを、さらに下のレイヤーまで掘り下げます。

`kubectl get pods`で表示されるPodは、kube-apiserverが保持しているデータです。では、そのPodはノードの上では何として存在しているのでしょうか。本章では、kubeletがノードの上にPodを作り上げるまでの過程を順に追いながら、Podがどのような性質を持ち、それがLinuxのどのような仕組みで実現されているのかを見ていきます。

なお、Podが起動してから終了するまでの段階や、コンテナの再起動、ヘルスチェックといったライフサイクルの話題は、次の第5章で扱います。本章では、Podを形づくる仕組みに焦点を当てます。


## kubeletとPodの同期

まず、第2章で見たノードでの連鎖をおさらいします。

1. ReplicaSetコントローラーなどがPodのオブジェクトを作る
2. kube-schedulerが、Podを動かすノードを決めて、Podの`spec.nodeName`に書き込む
3. そのノードのkubeletが、自分のノードに割り当てられたPodに気づき、コンテナを起動する

kubeletは、すべてのノードで動くエージェントです。kube-apiserverに対して「`spec.nodeName`が自分のノードであるPod」の変更を通知するよう頼んでおき（watch）、通知を受けると仕事を始めます。

kubeletの仕事も、Reconciliationループです。kubeletにとってのあるべき状態は、自分のノードに割り当てられたPodの`spec`です。実際の状態は、そのノードで実際に動いているコンテナなどです。kubeletは、Podごとにこの2つを比べ、ずれていれば合わせる処理を繰り返しています。この処理を、Podの同期（sync）と呼びます。

同期のきっかけは、大きく3つあります。

- **Podのオブジェクトの変更**: Podが割り当てられた、削除された、といった変更を、kube-apiserverからの通知で知ります。
- **コンテナの状態の変化**: kubeletは、コンテナ・ランタイムにコンテナの一覧を定期的に問い合わせ、コンテナが止まったといった変化を検知します。第2章で見た、異常終了したコンテナの再起動は、このきっかけによるものです。
- **定期的な再同期**: 何も変化がなくても、一定の間隔でPodを同期し直します。通知の取りこぼしがあっても、いずれ状態が合うようにするためです。

> [!NOTE]
> kubeletがあるべき状態として参照するのは、kube-apiserverのPodだけではありません。ノードの決まったディレクトリ（多くの環境では`/etc/kubernetes/manifests`）に置かれたmanifestファイルも、あるべき状態として読み込みます。こうして動かすPodを、static Podと呼びます。第2章でkube-systemのPodとして表示された、kube-apiserverやetcdなどのコンポーネントの多くは、static Podとして動いています。kube-apiserverが動く前から、kubeletはkube-apiserverのPodを起動できるわけです。kubeletは、static Podの存在をkube-apiserverに知らせるため、対応するPodのオブジェクト（ミラーPod）も作ります。


## Podがノードに作られるまで

ここからは、kubeletがPodを同期するとき、ノードの上で何が起きるのかを順に見ていきます。

### 本章で使うPod

本章では、次のmanifestファイルで定義したPodを使います。第2章や第3章ではDeploymentを使いましたが、本章ではPodそのものに注目するため、Podを直接作ります。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  message: "Hello from ConfigMap"
---
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 128Mi
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  - name: writer
    image: busybox:1.37
    command:
    - sh
    - -c
    - |
      while true; do
        cat /config/message > /html/index.html
        date >> /html/index.html
        sleep 5
      done
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
      limits:
        cpu: 50m
        memory: 32Mi
    volumeMounts:
    - name: html
      mountPath: /html
    - name: config
      mountPath: /config
  volumes:
  - name: html
    emptyDir: {}
  - name: config
    configMap:
      name: web-config
```

1つ目のオブジェクトはConfigMapです。第3章で触れたとおり、ConfigMapは設定値を保存するためのオブジェクトで、ここでは`message`というキーに文字列を入れています。

2つ目のオブジェクトがPodです。このPodには、2つのコンテナがあります。

- **nginx**: Webサーバーです。`/usr/share/nginx/html`にあるファイルを配信します。
- **writer**: 5秒ごとに、ConfigMapの`message`の内容と現在時刻を`/html/index.html`に書き込みます。

`spec.volumes`には、`html`と`config`の2つのボリュームを定義しています。`html`は、Podのために空のディレクトリを用意する`emptyDir`というボリュームで、nginxとwriterの両方がマウントしています。`config`は、ConfigMapの内容をファイルとして見せるボリュームです。つまり、writerがConfigMapの内容を読んで書いたファイルを、nginxが配信する、という構成です。

このファイルをweb.yamlという名前で保存し、クラスターに適用します。

```bash
kubectl apply -f web.yaml
```

```
configmap/web-config created
pod/web created
```

Podが動いているノードとIPアドレスは、`-o wide`をつけると表示できます。

```bash
kubectl get pod web -o wide
```

```
NAME   READY   STATUS    RESTARTS   AGE   IP           NODE          NOMINATED NODE   READINESS GATES
web    2/2     Running   0          30s   10.244.1.7   kind-worker   <none>           <none>
```

READY列の`2/2`は、2つのコンテナのうち2つが準備できていることを表します。本章の出力は一例で、IPアドレスやノードの名前などは環境によって異なります。

本章では、ノードの中の様子も見ていきます。kindで作ったクラスターでは、ノードはDockerのコンテナとして動いていて、ノードの名前とコンテナの名前が同じです。そのため、`docker exec kind-worker コマンド`の形で、ノードの中でコマンドを実行できます。kind以外の環境では、SSHなどでノードにログインして実行してください。

### 全体の流れ

kubeletがこのPodを同期するとき、ノードの上では、おおまかに次の順で準備が進みます。

![kubeletがPodを同期するときの流れ。kubelet自身が、1. Podを受け入れるかの判断、2. cgroupの作成、3. ボリュームの準備を行う。続いてCRIを通じてコンテナ・ランタイムに依頼し、4. サンドボックス（pauseコンテナ、namespace、ネットワーク）の作成、5. イメージの取得とコンテナの作成・起動を行う。最後に6. kubeletがstatusをkube-apiserverに書き込む](images/04-pod-sync-steps.svg)

1. **Podを受け入れるか判断する**: ノードのCPUやメモリにPodが収まるかなどを確かめます。
2. **cgroupを作る**: Podが使うリソースの枠を作ります。
3. **ボリュームを用意する**: Podのボリュームを、ノードのディレクトリとして用意します。
4. **サンドボックスを作る**: Podのコンテナたちが共有する環境を作ります。ネットワークの準備とIPアドレスの割り当ても、ここで行われます。
5. **コンテナを作成・起動する**: イメージを取得し、コンテナを1つずつ作成して起動します。
6. **statusを書き込む**: 観察した結果を、Podの`status`としてkube-apiserverに書き込みます。

1から3はkubelet自身が行います。4と5は、kubeletがコンテナ・ランタイムに依頼して行います。このとき使われるのが、CRI（Container Runtime Interface）という決まったインターフェースです。CRIについては、本章の後半で詳しく見ます。

1の判断は、kube-schedulerがノードを選ぶときの判断と似ています。kubeletが改めて確かめるのは、kube-schedulerの判断のあとでノードの状況が変わっていることもあるからです。また、第2章の拡張ポイントの囲みで触れたとおり、kube-scheduler以外のスケジューラーがPodを割り当てることもありますし、Podを作るときに`spec.nodeName`を直接書いておけば、スケジューラーを通らずにノードが決まります。kubeletは、自分のノードに来たPodを最後に確かめる門番の役目も担っています。

以下では、2から5を順に見ていきます。

> [!NOTE]
> この順序は、kubeletの実装の処理順に沿っています。たとえば、ボリュームの準備はサンドボックスの作成より前に行われます。ネットワークストレージのアタッチのように、ボリュームの準備には時間がかかったり失敗したりすることがあるためです。ボリュームの準備に失敗すると、Podのイベントに`FailedMount`が、サンドボックスの作成に失敗すると`FailedCreatePodSandBox`が記録されます。うまくいっているときにはこれらの段階はイベントに現れないので、第2章で見たPodのイベントには、イメージの取得（Pulling、Pulled）から先だけが表示されていました。


## cgroup: Podのリソースの枠を作る

kubeletが最初に用意するのは、Podのcgroupです。

### cgroupとは

cgroup（control group）は、プロセスをグループにまとめ、グループごとにCPUやメモリなどのリソースの使用量を制限したり、計測したりするLinuxカーネルの機能です。cgroupは木構造になっていて、親のcgroupの制限は、その下にある子のcgroupすべてにかかります。

cgroupは、ファイルシステムとして見えます。cgroup v2の環境では、`/sys/fs/cgroup`の下のディレクトリ1つが、cgroup 1つに対応します。ディレクトリの中にある`memory.max`や`cpu.max`といったファイルに値を書き込むと、そのcgroupに属するプロセスのリソースが制限されます。

### kubeletが作るcgroupの階層

kubeletは、ノードのcgroupの中に、Podのための階層を作ります。cgroupをsystemdで管理する設定の環境では、次のような形になります（一部を省略しています）。

```
/sys/fs/cgroup/
└── kubepods.slice/                                   … すべてのPod
    ├── kubepods-burstable.slice/                     … QoSクラスがBurstableのPod
    │   └── kubepods-burstable-pod8e3c1a52_....slice/ … Pod（webのPod）
    │       ├── cri-containerd-3f6e2a8b....scope/      … pauseコンテナ
    │       ├── cri-containerd-a1b2c3d4....scope/      … nginxコンテナ
    │       └── cri-containerd-9d8c7b6a....scope/      … writerコンテナ
    ├── kubepods-besteffort.slice/                    … QoSクラスがBestEffortのPod
    └── kubepods-pod....slice/                        … QoSクラスがGuaranteedのPod
```

Podのcgroupの名前には、Podの`metadata.uid`が含まれています（systemdの命名規則に合わせて、`-`は`_`に置き換えられています）。上の階層の名前は、kubeletの設定や環境によって異なります。

Podのcgroupの下には、コンテナごとのcgroupが並んでいます。Podのcgroupはkubeletが作り、コンテナのcgroupはコンテナ・ランタイムがコンテナを作るときに作ります。pauseコンテナについては、すぐあとで説明します。

QoSクラスは、Podの`resources`の書き方によってKubernetesが決める分類です。webのPodは、requestsとlimitsが異なる値なので、Burstableに分類されています。QoSクラスは、ノードのメモリが足りなくなったときに、どのPodから止めるかの判断にも使われます。QoSクラスについては第6章で詳しく扱います。

### requestsとlimitsの実体

manifestファイルの`resources`に書いた値は、最終的にcgroupの設定になります。cgroup v2では、主に次のように対応します。

| manifestファイルの項目 | cgroupのファイル | 意味 |
|---|---|---|
| `limits.memory` | `memory.max` | 使えるメモリの上限。超えるとコンテナのプロセスが強制終了される（OOM Kill） |
| `limits.cpu` | `cpu.max` | 一定の期間に使えるCPU時間の上限。超えると、次の期間まで待たされる |
| `requests.cpu` | `cpu.weight` | CPUが混み合ったときの配分の重み |

確かめてみます。cgroup v2の環境では、コンテナの中から見た`/sys/fs/cgroup`は、そのコンテナ自身のcgroupになっています。nginxコンテナの中で、`memory.max`と`cpu.max`を表示してみます。

```bash
kubectl exec web -c nginx -- cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max
```

```
134217728
20000 100000
```

`memory.max`の134217728バイトは、`limits.memory`に書いた128Miです。`cpu.max`の`20000 100000`は、100000マイクロ秒（0.1秒）ごとに20000マイクロ秒までCPUを使える、という意味です。CPU 1つの20%で、`limits.cpu`に書いた`200m`（0.2 CPU）にあたります。

kube-schedulerは、Podの`requests`を見て、そのPodが収まるノードを選びます。そして、ノードの上でその値を実際の制限に変えているのが、cgroupです。requestsとlimitsの使い分けや、メモリが足りなくなったときの振る舞いは、第6章で扱います。


## ボリューム: Podのためにディレクトリを用意する

次に、kubeletはPodのボリュームを用意します。

### ボリュームはPodに対して作られる

web.yamlをもう一度見てみます。ボリュームの定義（`volumes`）は、コンテナの定義の中ではなく、Podの`spec`の直下にありました。

```yaml
spec:
  containers:
  - name: nginx
    ...
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  - name: writer
    ...
    volumeMounts:
    - name: html
      mountPath: /html
    - name: config
      mountPath: /config
  volumes:
  - name: html
    emptyDir: {}
  - name: config
    configMap:
      name: web-config
```

ボリュームは、コンテナではなく、Podに対して作られます。各コンテナは、`volumeMounts`で、Podのボリュームのどれを、自分のファイルシステムのどこにマウントするかを指定します。同じボリュームを、コンテナごとに違う場所にマウントしてもかまいません。webのPodでは、`html`ボリュームを、nginxは`/usr/share/nginx/html`に、writerは`/html`にマウントしています。

### ノードのディレクトリとして用意される

kubeletは、Podのボリュームを、ノードの`/var/lib/kubelet/pods/PodのUID/volumes`の下に用意します。webのPodのUIDを調べて、ノードの中で見てみます。

```bash
kubectl get pod web -o jsonpath='{.metadata.uid}{"\n"}'
```

```
8e3c1a52-6f0b-4d7a-9c21-5b8e4f7a3d10
```

```bash
docker exec kind-worker ls /var/lib/kubelet/pods/8e3c1a52-6f0b-4d7a-9c21-5b8e4f7a3d10/volumes
```

```
kubernetes.io~configmap
kubernetes.io~empty-dir
kubernetes.io~projected
```

ボリュームの種類ごとにディレクトリが分かれていて、その下に、ボリュームの名前のディレクトリがあります。たとえば`html`ボリュームの実体は、`kubernetes.io~empty-dir/html`というディレクトリです。

`kubernetes.io~projected`は、web.yamlには書いていないボリュームです。これは、Podの中からkube-apiserverにアクセスするための認証情報（ServiceAccountのトークン）を置くボリュームで、Kubernetesが自動で追加したものです。第3章で、manifestファイルに書いたのはオブジェクトの一部にすぎないことを見ましたが、Podの`spec.volumes`にも、私たちが書いていないボリュームが加わっています。この仕組みは、第10章で扱います。

用意されたディレクトリは、コンテナを作るときに、コンテナ・ランタイムが各コンテナの`mountPath`にマウントします。nginxとwriterは、ノードの同じディレクトリを、それぞれ自分のファイルシステムの別の場所から見ているわけです。そのため、writerが`/html/index.html`に書いたファイルは、nginxからは`/usr/share/nginx/html/index.html`として見えます。

nginxは同じPodの中で動いているので、writerからは`localhost`でアクセスできます（理由はすぐあとで説明します）。writerのコンテナの中から、nginxにリクエストを送ってみます。

```bash
kubectl exec web -c writer -- wget -qO- http://localhost
```

```
Hello from ConfigMap
Wed Dec 16 01:24:10 UTC 2026
```

writerが書いたファイルを、nginxが配信していることがわかります。

`emptyDir`のボリュームは、Podがノードに作られたときに空の状態で用意され、Podが削除されると一緒に削除されます。コンテナが再起動しても、中のファイルは残ります。

### ConfigMapとSecretの中身を同期し続ける

`config`ボリュームの中身は、ConfigMapの内容です。ConfigMapのキーがファイル名に、値がファイルの中身になります。writerのコンテナの中で、`/config`を見てみます。

```bash
kubectl exec web -c writer -- ls -la /config
```

```
total 0
drwxrwxrwx    3 root     root            80 Dec 16 01:23 .
drwxr-xr-x    1 root     root          4096 Dec 16 01:23 ..
drwxr-xr-x    2 root     root            60 Dec 16 01:23 ..2026_12_16_01_23_45.2716823190
lrwxrwxrwx    1 root     root            32 Dec 16 01:23 ..data -> ..2026_12_16_01_23_45.2716823190
lrwxrwxrwx    1 root     root            14 Dec 16 01:23 message -> ..data/message
```

`message`というファイルがありますが、これはシンボリックリンクで、`..data`を経由して、時刻のついたディレクトリの中のファイルを指しています。この少し変わった構造には、理由があります。

ConfigMapの内容をファイルにしているのは、kubeletです。kubeletは、kube-apiserverからConfigMapの内容を取得し、ボリュームのディレクトリにファイルとして書き込みます。そして、ConfigMapが更新されると、その内容をファイルにも反映します。このとき、新しい内容を別のディレクトリに書き込んでから、`..data`のリンク先を一度に切り替えます。こうすることで、コンテナからは、古い内容と新しい内容が混ざった中途半端な状態が見えないようになっています。

ConfigMapを更新してみます。

```bash
kubectl patch configmap web-config -p '{"data":{"message":"Hello again"}}'
```

```
configmap/web-config patched
```

すぐには変わりませんが、1分ほど待ってから、もう一度nginxにリクエストを送ってみます。

```bash
kubectl exec web -c writer -- wget -qO- http://localhost
```

```
Hello again
Wed Dec 16 01:26:35 UTC 2026
```

Podを作り直していないのに、ConfigMapの新しい内容が反映されました。ここでは、ConfigMapがあるべき状態、ボリュームの中のファイルが実際の状態です。kubeletは、この2つがずれていることに気づき、ファイルを書き換えて合わせています。kubeletの中でも、小さなReconciliationループが回っているのです。

反映までに時間がかかるのは、kubeletがConfigMapの内容をキャッシュしていて、Podの定期的な同期のタイミングでファイルを更新するためです。どのくらい待つかは、kubeletの設定によって変わります。

Secretも、同じ仕組みでボリュームとしてマウントできます。Secretは、パスワードやトークンのような機密情報を保存するためのオブジェクトです。Secretの中身は、ノードのディスクに残らないよう、メモリ上のファイルシステム（tmpfs）に書き込まれます。

ConfigMapやSecretの内容を使うときは、次の点に注意が必要です。

- **ファイルが更新されても、アプリが読み直すとは限らない**: writerのように毎回ファイルを読み直すアプリなら、新しい内容がそのまま反映されます。起動時に一度だけ設定を読むアプリでは、ファイルが変わっても動作は変わりません。
- **環境変数として渡した内容は更新されない**: ConfigMapやSecretの内容は、`env`や`envFrom`で環境変数として渡すこともできます。環境変数はコンテナを起動するときに決まるので、あとからConfigMapを更新しても反映されません。
- **`subPath`でマウントしたファイルは更新されない**: ボリュームの一部だけをマウントする`subPath`を使った場合も、更新は反映されません。

> [!NOTE]
> ボリュームの準備をしているのは、kubeletの中のボリュームマネージャーという部品です。ボリュームマネージャーは、「ノードのPodが必要としているボリューム」をあるべき状態、「実際にマウントされているボリューム」を実際の状態として、Reconciliationループを回しています。Podがノードに来れば足りないボリュームをマウントし、Podが削除されれば要らなくなったボリュームをアンマウントします。ネットワーク越しのストレージをノードにアタッチしてマウントする流れは、第7章で扱います。


## サンドボックス: Podのコンテナが共有する環境

ここまでは、kubelet自身が準備を進めてきました。ここからは、kubeletがCRIを通じて、コンテナ・ランタイムに依頼します。最初に依頼するのは、Podのサンドボックスの作成です。

サンドボックスとは、Podのコンテナたちが共有する、隔離された環境のことです。Podのコンテナは、それぞれ別のコンテナでありながら、同じIPアドレスを持ち、`localhost`で通信できます。これを実現しているのが、サンドボックスです。

### Linuxのnamespace

サンドボックスを理解するために、まずLinuxのnamespaceを紹介します。

namespaceは、プロセスから見えるリソースを、ほかのプロセスから切り離すLinuxカーネルの機能です。同じnamespaceにいるプロセス同士は同じリソースを見ますが、違うnamespaceにいるプロセスからは、それぞれ別のリソースが見えます。namespaceには、切り離すリソースの種類ごとに、次のようなものがあります。

| namespace | 切り離すもの |
|---|---|
| network | ネットワークインターフェース、IPアドレス、ポート、ルーティングテーブル |
| mount | ファイルシステムのマウントの構成 |
| PID | プロセスID（プロセスの一覧） |
| IPC | 共有メモリなどのプロセス間通信 |
| UTS | ホスト名 |
| user | ユーザーIDとグループID |
| cgroup | cgroupの階層の見え方 |

コンテナの正体は、namespaceで周りから切り離され、cgroupでリソースを制限されたプロセスです。たとえば、コンテナの中で`ps`を実行しても、自分のコンテナのプロセスしか見えないのは、PIDのnamespaceが切り離されているからです。

> [!NOTE]
> Linuxのnamespaceと、第3章で紹介したKubernetesのNamespaceは、名前が同じですがまったく別のものです。KubernetesのNamespaceは、オブジェクトを分けて管理するための区切りで、Linuxカーネルとは関係ありません。本章では、Linuxのものを小文字で「namespace」と書いて区別します。

### pauseコンテナ

Podのコンテナが同じIPアドレスを持てるのは、同じnetworkのnamespaceに入っているからです。では、そのnamespaceは誰が持っているのでしょうか。

Linuxで一般的に使われるcontainerdやCRI-Oといったコンテナ・ランタイムは、サンドボックスを作るとき、pauseコンテナという小さなコンテナを起動します。pauseコンテナは、起動すると何もせずに眠り続けるだけのプログラムです。ただし、自分用のnetwork、IPC、UTSのnamespaceを持っています。そのあと作られるPodのコンテナは、自分用のnamespaceを作る代わりに、pauseコンテナのnamespaceに加わります。

CRIでは、サンドボックスとコンテナは別のものとして扱われます。ノードの中で`crictl`というツールを使うと、それぞれを一覧できます。`crictl`は、CRIを通じてコンテナ・ランタイムを操作するためのCLIツールで、kindのノードにはあらかじめ入っています。まず、サンドボックスの一覧です。

```bash
docker exec kind-worker crictl pods --name web
```

```
POD ID          CREATED         STATE   NAME   NAMESPACE   ATTEMPT   RUNTIME
3f6e2a8b1c4d9   5 minutes ago   Ready   web    default     0         (default)
```

次に、このサンドボックスで動いているコンテナの一覧です。

```bash
docker exec kind-worker crictl ps --pod 3f6e2a8b1c4d9
```

```
CONTAINER       IMAGE           CREATED         STATE     NAME     ATTEMPT   POD ID          POD
9d8c7b6a5f4e3   8a5e6f7d9c0b1   5 minutes ago   Running   writer   0         3f6e2a8b1c4d9   web
a1b2c3d4e5f60   2c7d1e9f3a4b5   5 minutes ago   Running   nginx    0         3f6e2a8b1c4d9   web
```

コンテナの一覧には、nginxとwriterしか表示されません。pauseコンテナは、サンドボックスそのものとして扱われているためです。ノードのプロセスを見ると、pauseのプロセスが動いていることがわかります。

```bash
docker exec kind-worker pgrep -a pause
```

```
512 /pause
547 /pause
2318 /pause
```

ノードで動いているPodの数だけ、pauseのプロセスがあります。このうちの1つが、webのPodのものです。

### 共有されるnamespaceと、されないnamespace

Podのコンテナが、どのnamespaceを共有しているのかを確かめてみます。プロセスが属しているnamespaceは、`/proc/プロセスID/ns`の下に、namespaceの種類ごとのリンクとして表れます。リンク先の`[]`の中の数字が同じなら、同じnamespaceです。nginxとwriterのそれぞれのコンテナで、`ls`を実行してみます（`/proc/self`は、`ls`自身のプロセスを指します）。

```bash
kubectl exec web -c nginx -- ls -l /proc/self/ns
```

```
...
lrwxrwxrwx 1 root root 0 Dec 16 01:30 ipc -> ipc:[4026532611]
lrwxrwxrwx 1 root root 0 Dec 16 01:30 mnt -> mnt:[4026532678]
lrwxrwxrwx 1 root root 0 Dec 16 01:30 net -> net:[4026532614]
lrwxrwxrwx 1 root root 0 Dec 16 01:30 pid -> pid:[4026532680]
...
lrwxrwxrwx 1 root root 0 Dec 16 01:30 uts -> uts:[4026532610]
```

```bash
kubectl exec web -c writer -- ls -l /proc/self/ns
```

```
...
lrwxrwxrwx    1 root     root             0 Dec 16 01:30 ipc -> ipc:[4026532611]
lrwxrwxrwx    1 root     root             0 Dec 16 01:30 mnt -> mnt:[4026532682]
lrwxrwxrwx    1 root     root             0 Dec 16 01:30 net -> net:[4026532614]
lrwxrwxrwx    1 root     root             0 Dec 16 01:30 pid -> pid:[4026532684]
...
lrwxrwxrwx    1 root     root             0 Dec 16 01:30 uts -> uts:[4026532610]
```

network（`net`）、IPC、UTSは同じ数字で、mount（`mnt`）とPIDは違う数字になっています。まとめると、次のようになります。

| namespace | Podのコンテナ間で | 結果 |
|---|---|---|
| network | 共有する | 同じIPアドレスとポートを使い、`localhost`で通信できる |
| UTS | 共有する | 同じホスト名になる |
| IPC | 共有する | 共有メモリなどでプロセス間通信ができる |
| mount | 共有しない | ファイルシステムはコンテナごとに別。ボリュームだけを共有する |
| PID | 共有しない（設定で共有できる） | ほかのコンテナのプロセスは見えない |

UTSのnamespaceを共有しているので、どちらのコンテナでもホスト名は同じです。Podのホスト名には、Podの名前が使われます。

```bash
kubectl exec web -c nginx -- hostname
```

```
web
```

PIDのnamespaceは、Podの`spec.shareProcessNamespace`を`true`にすると、Podのコンテナで共有できます。この場合、あるコンテナから、ほかのコンテナのプロセスを見たり、シグナルを送ったりできるようになります。また、pauseコンテナがPIDの1番になり、親を失ったプロセスを引き取って後始末をする、Linuxの1番のプロセスとしての役目も担います。

### なぜpauseコンテナが必要なのか

namespaceを持つためだけに、何もしないコンテナを動かすのは、回りくどく感じるかもしれません。最初のアプリのコンテナにnamespaceを持たせ、残りのコンテナをそこに加えればよさそうにも思えます。

pauseコンテナが必要なのは、Podの中のコンテナは、止まったり再起動したりすることがあるからです。namespaceを持っているコンテナが止まると、そのnamespaceを共有するほかのコンテナまで影響を受けてしまいます。何もせず眠り続けるだけのpauseコンテナであれば、止まることはまずありません。

pauseコンテナがnamespaceを持ち続けるおかげで、アプリのコンテナが異常終了して再起動しても、PodのIPアドレスは変わりません。namespaceの持ち主と、アプリを動かすコンテナを分けることで、Podという入れ物を、中のコンテナの都合から切り離しているのです。

> [!NOTE]
> pauseコンテナは、サンドボックスの実装のひとつです。CRIが決めているのは「Podのコンテナが共有する環境を作る」ことだけで、それをどう実現するかはコンテナ・ランタイムに任されています。たとえば、後で紹介するKata Containersでは、サンドボックスは軽量なVMとして作られます。


## PodのIPアドレス: ネットワークの準備

サンドボックスを作るとき、コンテナ・ランタイムは、Podのネットワークも準備します。

### CNIプラグインによるネットワークの準備

pauseコンテナのnetworkのnamespaceは、作られた直後は空っぽで、外と通信できるネットワークインターフェースがありません。そこで、コンテナ・ランタイムは、CNI（Container Network Interface）プラグインというプログラムを呼び出して、ネットワークの準備を任せます。CNIプラグインは、主に次のことをします。

1. 仮想的なネットワークインターフェース（仮想NIC）のペアを作る。このペアは、片方に送ったデータがもう片方から出てくる、仮想的なケーブルのような働きをする
2. ペアの片方をPodのnamespaceに移して`eth0`とし、もう片方をノード側に残す
3. Podの`eth0`にIPアドレスを割り当て、通信の経路（ルーティング）を設定する

PodのIPアドレスは、多くの環境では、ノードごとに割り当てられたアドレスの範囲から選ばれます。ノードに割り当てられた範囲は、Nodeオブジェクトの`spec.podCIDR`で確認できます。

```bash
kubectl get node kind-worker -o jsonpath='{.spec.podCIDR}{"\n"}'
```

```
10.244.1.0/24
```

ネットワークの準備が終わると、コンテナ・ランタイムはサンドボックスのIPアドレスをkubeletに返し、kubeletがPodの`status.podIP`に書き込みます。`kubectl get pod -o wide`のIP列に表示されていたのは、この値です。

### Podの中と外から見る

PodのIPアドレスは、Podの中からは`eth0`のアドレスとして見えます。writerのコンテナで確かめてみます。

```bash
kubectl exec web -c writer -- ip addr show eth0
```

```
2: eth0@if9: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue qlen 1000
    link/ether 3a:5f:0c:91:2e:7b brd ff:ff:ff:ff:ff:ff
    inet 10.244.1.7/24 brd 10.244.1.255 scope global eth0
       valid_lft forever preferred_lft forever
```

`kubectl get pod -o wide`で見たのと同じ`10.244.1.7`が割り当てられています。nginxのコンテナで同じコマンドを実行しても、同じ`eth0`が見えます。2つのコンテナは、pauseコンテナの持つ1つのnetworkのnamespaceを共有しているからです。writerから`localhost`でnginxにアクセスできたのも、このためです。

ノード側には、ペアのもう片方の仮想NICがあります。

```bash
docker exec kind-worker ip -br link
```

```
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
veth1a2b3c4d@if2 UP             6e:21:9a:4c:b0:1f <BROADCAST,MULTICAST,UP,LOWER_UP>
veth5e6f7a8b@if2 UP             d2:7c:13:58:e9:a4 <BROADCAST,MULTICAST,UP,LOWER_UP>
eth0@if8         UP             02:42:ac:12:00:03 <BROADCAST,MULTICAST,UP,LOWER_UP>
veth9c0d1e2f@if2 UP             b6:3e:85:f0:27:6d <BROADCAST,MULTICAST,UP,LOWER_UP>
```

`veth`で始まるものが、Podとつながる仮想NICです。ノードで動いているPodの数だけあります。

なお、CNIプラグインを呼び出しているのは、kubeletではなく、コンテナ・ランタイムです。kubeletは、CRIでサンドボックスの作成を依頼し、その結果としてIPアドレスを受け取るだけです。どのCNIプラグインを使い、Pod同士の通信をどう実現するかは、クラスターによって異なります。Kubernetesのネットワークの仕組みと、拡張ポイントとしてのCNIは、第8章で詳しく扱います。


## コンテナの作成と起動

サンドボックスができたら、いよいよアプリのコンテナを作ります。kubeletは、Podの`spec.containers`に書かれたコンテナごとに、CRIを通じて次の3つをコンテナ・ランタイムに依頼します。

1. **イメージの取得**: コンテナのイメージがノードになければ、レジストリから取得します。第2章で見たPodのイベントの`Pulling`と`Pulled`が、この段階です。
2. **コンテナの作成**: イメージ、実行するコマンド、環境変数、マウントするボリューム、cgroupに設定するリソースの制限などを指定して、コンテナを作ります。このとき、どのサンドボックスに属するかも指定します。イベントの`Created`が、この段階です。
3. **コンテナの起動**: 作成したコンテナのプロセスを起動します。イベントの`Started`が、この段階です。

コンテナを作るとき、コンテナ・ランタイムは、次のように環境を組み立てます。

- **namespace**: network、IPC、UTSはサンドボックスのものに加わり、mountとPIDは自分用のものを作ります。
- **ファイルシステム**: イメージの中身を、そのコンテナのルートファイルシステムにします。そこに、ボリュームのディレクトリを`mountPath`の場所にマウントします。
- **cgroup**: Podのcgroupの下に、コンテナのcgroupを作り、`resources`に書いたlimitsなどを設定します。

コンテナが起動したら、kubeletは、コンテナの状態やIPアドレスなどを、Podの`status`としてkube-apiserverに書き込みます。第3章で見た`status.containerStatuses`や`status.podIP`は、こうして書き込まれたものです。これで、`kubectl get pods`のSTATUS列が`Running`になります。

コンテナのIDも、`status`に記録されています。

```bash
kubectl get pod web -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.containerID}{"\n"}{end}'
```

```
nginx	containerd://a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f90
writer	containerd://9d8c7b6a5f4e3d2c1b0a99887766554433221100ffeeddccbbaa998877665544
```

`containerd://`のあとの値は、先ほど`crictl ps`で表示されたコンテナのIDと一致します。Podの`status`は、kubeletがコンテナ・ランタイムに問い合わせた結果を書き留めたものだということが、ここからもわかります。

なお、Podの`spec.initContainers`に、アプリのコンテナより先に実行しておくコンテナ（initコンテナ）を書いた場合は、アプリのコンテナを作る前に、initコンテナを1つずつ実行して完了を待ちます。initコンテナを含め、コンテナが起動する順番や、起動してから終了するまでの流れは、第5章で扱います。


## CRIとコンテナ・ランタイム

ここまで、kubeletがCRIを通じてコンテナ・ランタイムに依頼する、と書いてきました。最後に、kubeletの下にあるレイヤーを整理します。

![kubeletからコンテナまでのレイヤー。kubeletはCRI（Unixソケット経由のgRPC）でcontainerdなどの高レベルランタイムに依頼する。高レベルランタイムはイメージやサンドボックスを管理し、ネットワークの準備をCNIプラグインに任せる。コンテナの起動は、shimを介してruncなどのOCIランタイムに任せる。OCIランタイムは、Linuxカーネルのnamespaceとcgroupを使ってコンテナのプロセスを作る](images/04-cri-layers.svg)

### CRI: kubeletとコンテナ・ランタイムの約束事

CRI（Container Runtime Interface）は、kubeletとコンテナ・ランタイムの間のインターフェースです。gRPCというRPCの仕組みで定義されていて、kubeletは、ノードのUnixソケット（containerdなら`/run/containerd/containerd.sock`）を通じてコンテナ・ランタイムを呼び出します。

CRIには、大きく2つのサービスがあります。

| サービス | 主な操作 |
|---|---|
| RuntimeService | サンドボックスの作成・停止・削除（`RunPodSandbox`など）、コンテナの作成・起動・停止・削除（`CreateContainer`、`StartContainer`など）、状態の取得、コンテナの中でのコマンドの実行 |
| ImageService | イメージの取得（`PullImage`）、一覧、削除 |

本章で見てきた流れは、CRIの操作に対応しています。サンドボックスの作成は`RunPodSandbox`、イメージの取得は`PullImage`、コンテナの作成と起動は`CreateContainer`と`StartContainer`です。`kubectl exec`でコンテナの中のコマンドを実行できるのも、kubeletがCRIを通じてコンテナ・ランタイムに依頼しているからです。

kubeletは、CRIの操作を呼び出すだけで、その先でコンテナ・ランタイムがどう動いているかは知りません。本章で使った`crictl`も、kubeletと同じCRIを呼び出すクライアントです。

### 高レベルランタイムとOCIランタイム

一口にコンテナ・ランタイムといっても、実際には役割の異なる2つのレイヤーに分かれています。

- **高レベルランタイム**: CRIを受け付け、イメージの取得と保管、サンドボックスとコンテナの管理を行います。CNIプラグインを呼び出してネットワークを準備するのも、このレイヤーです。containerdやCRI-Oがこれにあたります。
- **OCIランタイム（低レベルランタイム）**: 実際にnamespaceとcgroupを作り、コンテナのプロセスを起動します。代表的なものがruncです。

2つのレイヤーの間の約束事を決めているのが、OCI（Open Container Initiative）の仕様です。OCIは、コンテナのイメージの形式（Image Specification）や、コンテナを実行するときの設定の形式（Runtime Specification）を標準として定めています。高レベルランタイムは、イメージを展開したファイルシステムと、namespaceやcgroup、マウントなどの設定を書いたファイル（`config.json`）を用意し、OCIランタイムを呼び出します。OCIランタイムは、その設定どおりにコンテナのプロセスを作ります。

containerdの場合、OCIランタイムとの間にはshimというプロセスが入ります。runcは、コンテナのプロセスを起動したら終了してしまいます。そのあと、コンテナのプロセスを見守り、終了したことをcontainerdに伝えるのがshimの役目です。shimがいるおかげで、containerd自身を再起動しても、動いているコンテナは止まりません。

まとめると、kubeletがPodを作るときの依頼は、次のように伝わっていきます。

1. kubeletが、CRIでcontainerdに依頼する
2. containerdが、イメージやネットワークを準備し、shimを介してruncに依頼する
3. runcが、Linuxカーネルの機能を使って、namespaceとcgroupに囲まれたプロセスを起動する

> [!NOTE]
> かつてのKubernetesは、Dockerを使ってコンテナを動かすのが一般的でした。Dockerは、CRIが作られる前からあったため、kubeletの中にDockerとCRIを仲介するdockershimという部品が組み込まれていました。dockershimはKubernetes 1.24で削除され、現在はCRIに対応したcontainerdやCRI-Oを使うのが一般的です。Dockerで作ったイメージは、OCIの形式に沿っているので、そのまま使えます。

### RuntimeClass: Podごとにランタイムを選ぶ

OCIランタイムは、runcだけではありません。たとえば、次のようなものがあります。

- **gVisor（runsc）**: コンテナのプロセスとLinuxカーネルの間に、システムコールを処理する独自のカーネルを挟み、ホストのカーネルへの攻撃を防ぎます。
- **Kata Containers**: サンドボックスを軽量なVMとして作り、その中でコンテナを動かします。Podごとにカーネルが分かれるので、VMと同じ強さで隔離できます。

信頼できないコードを動かすPodだけを、より強く隔離したいこともあります。そのようなときに使うのが、RuntimeClassです。RuntimeClassは、高レベルランタイムに設定されたランタイムの名前（ハンドラー）に、Kubernetesのオブジェクトとして名前をつけるものです。

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

Podの`spec.runtimeClassName`でRuntimeClassを指定すると、kubeletは、CRIでサンドボックスを作るときに、そのハンドラーを使うようコンテナ・ランタイムに伝えます。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: untrusted
spec:
  runtimeClassName: gvisor
  containers:
  - name: app
    image: example.com/untrusted-app:1.0
```

ハンドラーは、あらかじめノードの高レベルランタイムに設定しておく必要があります。指定しなかったPodは、ランタイムの既定のハンドラー（多くの場合はrunc）で動きます。

> [!TIP]
> **拡張ポイント: CRI**
> - 差し替えられるもの: コンテナ・ランタイム。kubeletは、CRIを実装したものであれば、containerdでもCRI-Oでも同じように使えます。その下のOCIランタイムも、RuntimeClassでPodごとに選べます。
> - インターフェース: Unixソケット経由のgRPC（RuntimeServiceとImageService）。kubeletの設定で、接続するソケットを指定します。
> - 拡張ポイントの全体像は第13章で扱います。


## Podの性質: 1つのホストのように振る舞う

ここまで、kubeletがノードの上にPodを作り上げるまでの過程を見てきました。最後に、これらの仕組みから導かれるPodの性質を整理します。

![ノードの上のPodの構成。Podのcgroupの中に、pauseコンテナと、nginxとwriterの2つのコンテナがある。pauseコンテナはnetwork、IPC、UTSのnamespaceを持ち、2つのコンテナはそこに加わっている。networkのnamespaceにはIPアドレス10.244.1.7のeth0があり、仮想NICのペアでノードとつながっている。ノードのディレクトリに用意されたhtmlボリュームとconfigボリュームが、それぞれのコンテナにマウントされている](images/04-pod-anatomy.svg)

Kubernetesのドキュメントでは、Podを「論理的なホスト」にたとえています。Podを1台の小さなサーバー（あるいはVM）、Podのコンテナをその上で動くプロセスと考えると、Podの性質の多くが理解しやすくなります。

### IPアドレスはPodに1つ

Podのコンテナは、1つのnetworkのnamespaceを共有しているので、IPアドレスはPodに1つです。1台のサーバーの上のプロセスと同じように、次のような性質があります。

- Podの外からは、Podの中のどのコンテナにも、同じIPアドレスでアクセスする。どのコンテナに届くかは、ポート番号で決まる
- Podのコンテナ同士は、`localhost`で通信できる
- 同じポート番号を、Podの中の2つのコンテナで同時に使うことはできない

> [!NOTE]
> Multusのように、Podに複数のネットワークインターフェースをつけられるCNIプラグインもあります。この場合はPodに複数のIPアドレスがつきますが、それでもネットワークインターフェースを持つ単位はPodで、コンテナごとに別のIPアドレスを持つわけではありません。本書では、こうした特別な構成は扱いません。

### ボリュームはPodのコンテナで共有する

ボリュームはPodに対して作られ、Podのどのコンテナからもマウントできます。1台のサーバーのディスクを、その上のプロセスが共有しているのと似ています。

ただし、1台のサーバーとは違う点もあります。mountのnamespaceはコンテナごとに分かれているので、ボリューム以外のファイルシステムは、コンテナごとに別です。nginxのコンテナからは、busyboxのイメージに入っているファイルは見えません。コンテナの間でファイルを受け渡したいときは、ボリュームを使います。また、ボリューム以外の場所に書いたファイルは、コンテナが再起動すると失われます。

### Podはライフサイクルの単位

Podは、作成と削除の単位でもあります。

- Podのコンテナは、必ず同じノードで動く。kube-schedulerは、Podのコンテナすべてのrequestsを合計して、Podを丸ごと1つのノードに割り当てる
- Podのコンテナは、一緒に作られ、一緒に削除される。`emptyDir`のボリュームも、Podと一緒に作られ、Podと一緒に削除される
- Podを作り直すと、新しいPodには新しいIPアドレスが割り当てられる
- ReplicaSetがPodを増やすときは、Podが丸ごと増える。Podの中の一部のコンテナだけを増やすことはできない

一方、Podの中でコンテナが再起動しても、Podそのものは変わりません。pauseコンテナがnamespaceを持ち続けるので、IPアドレスは変わらず、`emptyDir`のボリュームの中身も残ります。

この性質から、ライフサイクルの異なるワークロードを、1つのPodに入れてはいけないことがわかります。たとえば、Webアプリとデータベースを1つのPodに入れたとします。Webアプリへのリクエストが増えたのでPodを3つに増やすと、データベースも3つに増えてしまいます。Webアプリのイメージを更新するためにPodを作り直すと、データベースも作り直されます。Webアプリとデータベースは、増やすタイミングも、更新するタイミングも違います。このような場合は、別々のPod（を管理するDeploymentなど）に分け、ネットワーク越しに通信させます。

逆に、1つのPodにまとめるのが向いているのは、いつも一緒に動き、一緒に増え、一緒に消えるべきコンテナです。本章のwebのPodのように、ボリュームでファイルを受け渡すコンテナや、メインのアプリの通信を中継するプロキシ、アプリのログを集めて送るエージェントなどが典型です。メインのアプリを補助するこうしたコンテナを、サイドカーと呼びます。サイドカーについては、第5章で改めて扱います。

1つのPodにまとめるか迷ったときは、次のように考えるとよいでしょう。

- 同じノードで動かなければならないか（`localhost`での通信やファイルの共有が必要か）
- 一緒に増やしたり減らしたりしてよいか
- 一緒に作り直してよいか

すべてに「はい」と答えられなければ、Podを分けるのが基本です。


## クラウドではどうなっているか

本章では、Podの実体が、ノードのLinuxの上に作られるcgroupやnamespace、ディレクトリだということを見てきました。クラウドのマネージドKubernetesでは、そのノードはどのように用意されているのでしょうか。

### ノードはクラウドのVM

Amazon EKS、GKE、Azure Kubernetes Service（AKS）などのマネージドサービスでは、ノードの多くはクラウドのVMです。ノードプール（EKSではノードグループ）という単位で、インスタンスタイプや台数を指定すると、クラウドがVMを作り、そのVMで動くkubeletがNodeオブジェクトを登録します。第2章で見た、cloud-controller-managerのNodeコントローラーがVMの情報をNodeオブジェクトに書き込む連携も、ここで働きます。

本章で見たcgroupもnamespaceも、そのVMのLinuxカーネルの機能です。どのインスタンスタイプのVMを選ぶかは、そのノードにどれだけのPodを載せられるかを決めることになります。この話題は、第6章で扱います。

### ノードイメージ

ノードのVMは、ノードイメージから作られます。ノードイメージは、OSに加えて、kubelet、containerdなどのコンテナ・ランタイム、CNIプラグインといった、本章で登場したノードのソフトウェアと、その設定をあらかじめ組み込んだVMのイメージです。たとえば、EKSではAmazon Linuxをもとにした最適化済みのイメージやBottlerocket、GKEではContainer-Optimized OS、AKSではUbuntuやAzure Linuxをもとにしたイメージが提供されています。

kubeletやコンテナ・ランタイムはノードイメージに含まれているので、そのバージョンも、ノードイメージで決まります。マネージドサービスでノードのKubernetesのバージョンを上げるときは、多くの場合、新しいノードイメージのVMを作り、古いVMからPodを退避させてから削除する、という入れ替えが行われます。ノードの中のソフトウェアを直接更新するのではなく、ノードごと入れ替えるのです。

### ノードを意識しない実行形態

さらに進んで、利用者がノードを意識せずにPodを動かせる実行形態もあります。

- **ノードの管理をクラウドに任せる**: GKEのAutopilotモードやEKSのAuto Modeでは、Podの要求に合わせて、クラウドがノードを作ったり削除したりします。ノードは存在し、`kubectl get nodes`でも表示されますが、その作成や設定、更新はクラウドが担います。
- **Podごとに専用の実行環境を用意する**: EKSのFargateでは、Podごとに専用の隔離された実行環境（VM）が用意されます。その中でkubeletが動き、Podごとに1つのNodeオブジェクトが登録されます。Podの境界が、そのままVMの境界になるわけです。
- **kubeletの代わりにクラウドのサービスを使う**: AKSの仮想ノードは、Virtual Kubeletという仕組みを使います。Virtual Kubeletは、kube-apiserverに対してはkubeletのように振る舞い、Nodeとして登録されます。しかし、自分に割り当てられたPodをCRIでコンテナ・ランタイムに渡す代わりに、Azure Container Instancesというコンテナ実行サービスのAPIを呼び出して、コンテナを動かします。

Virtual Kubeletは、本書の見方がよく当てはまる例です。kubeletと同じく、自分に割り当てられたPodをあるべき状態として参照しますが、調整する実際の状態は、ノードのcgroupやnamespaceではなく、クラウドのリソースです。第2章で見たとおり、Reconciliationループが扱う実際の状態が、クラウドにまで広がっているのです。

これらの実行形態では、本章で見たpauseコンテナやcgroupは、利用者からは見えないところに隠れています。それでも、IPアドレスはPodに1つ、ボリュームはPodのコンテナで共有、Podはライフサイクルの単位、という性質は変わりません。私たちが頼りにしているのは、Podという入れ物の性質であり、その実装はノードのLinuxでも、専用のVMでも、クラウドのサービスでもよいのです。ただし、実行形態によっては、DaemonSetやノードのディレクトリをマウントするボリュームが使えないといった制約があるので、使う前にドキュメントで確かめる必要があります。


## まとめ

- kubeletは、自分のノードに割り当てられたPodをあるべき状態として、ノードの上の実際の状態を合わせるReconciliationループを回しています。
- kubeletは、Podを受け入れるかを判断し、cgroupを作り、ボリュームを用意します。そのあと、CRIを通じてコンテナ・ランタイムに、サンドボックスの作成、イメージの取得、コンテナの作成と起動を依頼します。
- cgroupはPodが使うリソースの枠で、manifestファイルの`resources`に書いた値は、cgroupの設定になります。
- ボリュームはPodに対して作られ、ノードのディレクトリとして用意されたものが、各コンテナにマウントされます。ConfigMapとSecretのボリュームの中身は、kubeletが同期し続けます。
- サンドボックスの実体はpauseコンテナで、Podのコンテナはそのnetwork、IPC、UTSのnamespaceを共有します。PodのIPアドレスは、コンテナ・ランタイムから呼び出されたCNIプラグインが割り当てます。
- CRIの先では、containerdなどの高レベルランタイムと、runcなどのOCIランタイムが役割を分担しています。RuntimeClassを使うと、Podごとにランタイムを選べます。
- Podは1つのホストのように振る舞います。IPアドレスは1つで、ボリュームはコンテナで共有し、作成と削除の単位になります。ライフサイクルの異なるワークロードは、別のPodに分けます。
- クラウドでは、ノードはノードイメージから作られるVMです。ノードを意識しない実行形態でも、Podの性質は変わりません。
