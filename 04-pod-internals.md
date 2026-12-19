Podの実体
===

第2章では、kube-schedulerがPodにノードを割り当てたあと、そのノードのkubeletが「コンテナ・ランタイムを通じてコンテナを起動する」と説明しました。本章では、この一文の中で起きていることを、さらに下のレイヤーまで掘り下げます。

`kubectl get pods`で表示されるPodは、kube-apiserverが保持しているデータです。では、そのPodは、ノードの上では何として存在しているのでしょうか。

本章では、まずPodを動かして、その様子を観察します。次に、ノードの上でPodを形づくっている部品の全体像を示し、部品ごとに、観察した振る舞いがどのような仕組みで実現されているのかを見ていきます。そこからPodの性質を整理したあと、最後に、kubeletがそれらの部品をどのような順番で組み立てていくのかを追います。

なお、Podが起動してから終了するまでの段階や、コンテナの再起動、ヘルスチェックといったライフサイクルの話題は、次の第5章で扱います。本章では、Podを形づくる仕組みに焦点を当てます。


## Podを動かしてみる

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
        echo "<h1>$(cat /config/message)</h1>" > /html/index.html
        echo "<p>$(date)</p>" >> /html/index.html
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

1つ目のオブジェクトはConfigMapです。ConfigMapは、設定値をキーと値の組で保存するためのオブジェクトです。アプリの設定を、コンテナのイメージとは別に管理したいときに使います。ここでは、`message`というキーに文字列を入れています。

2つ目のオブジェクトがPodです。このPodには、2つのコンテナがあります。

- **nginx**: Webサーバーです。コンテナの中の`/usr/share/nginx/html`にあるファイルを配信します。
- **writer**: 5秒ごとに、ConfigMapの`message`の内容と現在時刻を、HTMLとしてコンテナの中の`/html/index.html`に書き込みます。

`spec.volumes`には、`html`と`config`の2つのボリュームを定義しています。`html`は、Podのために空のディレクトリを用意する`emptyDir`というボリュームで、nginxとwriterの両方がマウントしています。`config`は、ConfigMapの内容をファイルとして見せるボリュームで、writerがマウントしています。つまり、writerがConfigMapの内容を読んで書いたファイルを、nginxが配信する、という構成です。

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
NAME   READY   STATUS    RESTARTS   AGE     IP           NODE          NOMINATED NODE   READINESS GATES
web    2/2     Running   0          60s     10.244.1.2   kind-worker   <none>           <none>
```

READY列の`2/2`は、2つのコンテナのうち2つが準備できていることを表します。本章の出力は一例で、IPアドレスやノードの名前などは環境によって異なります。

### ブラウザで見る

このPodのnginxに、ブラウザからアクセスしてみます。`kubectl port-forward`を使うと、手元のPCのポートへの通信を、Podのポートに転送できます。

```bash
kubectl port-forward pod/web 8080:80
```

```
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

このコマンドを実行したまま、ブラウザで`http://localhost:8080`を開きます。

![ブラウザでhttp://localhost:8080を開くと、「Hello from ConfigMap」という見出しと、現在時刻が表示されている](images/04-browser.png)

ConfigMapに書いた文字列と、現在時刻が表示されました。数秒待ってから再読み込みすると、時刻が変わります。writerが5秒ごとにファイルを書き直しているからです。

ブラウザの代わりに、別のターミナルから`curl`で確かめることもできます。

```bash
curl http://localhost:8080
```

```
<h1>Hello from ConfigMap</h1>
<p>Fri Dec 18 05:21:10 UTC 2026</p>
```

### ConfigMapを書き換えてみる

ConfigMapの内容を書き換えてみます。

```bash
kubectl patch configmap web-config -p '{"data":{"message":"Hello again"}}'
```

```
configmap/web-config patched
```

すぐには変わりませんが、1分ほど待ってからブラウザを再読み込みすると、表示が変わります。

![ConfigMapを書き換えてから1分ほど待ってブラウザを再読み込みすると、見出しが「Hello again」に変わっている](images/04-browser-updated.png)

`curl`でも確かめてみます。

```bash
curl http://localhost:8080
```

```
<h1>Hello again</h1>
<p>Fri Dec 18 05:21:56 UTC 2026</p>
```

Podを作り直していないのに、ConfigMapの新しい内容が表示されました。

ただし、これはKubernetesだけの働きによるものではありません。次の2つの働きが組み合わさった結果です。

- **Kubernetesの働き**: ConfigMapの新しい内容を、writerのコンテナの中のファイル（`/config/message`）に反映する
- **アプリの働き**: writerが、5秒ごとにそのファイルを読み直してHTMLを書き直し、nginxが、リクエストのたびにそのHTMLのファイルを読んで返す

前者の仕組みは、本章の後半で詳しく見ます。後者は、このPodのアプリの作りによるものです。起動したときに一度だけ設定を読むアプリであれば、ファイルが書き換わっても、表示は変わりません。

### Podの中から見る

最後に、Podの中も少しのぞいてみます。使うのは`kubectl exec`です。`kubectl exec`は、Podのコンテナの中でコマンドを実行するコマンドで、`kubectl exec Pod名 -c コンテナ名 -- コマンド`の形で使います。`--`のあとに、コンテナの中で実行したいコマンドを書きます。webのPodのようにコンテナが2つ以上あるPodでは、`-c`で、どのコンテナの中で実行するかを指定します。

次のコマンドは、writerのコンテナの中で`wget`を実行し、`http://localhost`にHTTPのリクエストを送ります。`wget`はbusyboxのイメージに入っているコマンドで、`-qO-`は、受け取った内容を画面に表示するオプションです。

```bash
kubectl exec web -c writer -- wget -qO- http://localhost
```

```
<h1>Hello again</h1>
<p>Fri Dec 18 05:22:41 UTC 2026</p>
```

writerのコンテナでは、Webサーバーは動いていません。それでも、`localhost`へのリクエストに、nginxが応答しています。

次は、nginxとwriterのそれぞれのコンテナの中で`hostname`を実行して、ホスト名を表示してみます。

```bash
kubectl exec web -c nginx -- hostname
kubectl exec web -c writer -- hostname
```

```
web
web
```

どちらのコンテナでも、ホスト名はPodの名前と同じ`web`になっています。

### 観察できたこと

ここまでで、次のような振る舞いを観察できました。

1. writerが書いたファイルを、別のコンテナのnginxが配信している
2. ConfigMapを書き換えると、Podを作り直さなくても表示が変わる（writerがファイルを読み直していることと組み合わさった結果）
3. writerのコンテナから`localhost`にアクセスすると、別のコンテナのnginxに届く
4. 2つのコンテナのホスト名が同じ

nginxとwriterは、それぞれ別のイメージから作った別のコンテナです。それなのに、ファイルを共有し、`localhost`で通信し、同じホスト名を名乗っています。まるで、1台のサーバーの上で動く2つのプロセスのようです。

ブラウザからは見えませんが、manifestファイルの`resources`に書いたCPUやメモリの制限も、それぞれのコンテナに効いています。

これらの振る舞いは、どのような仕組みで実現されているのでしょうか。


## Podの構成

ノードの上では、webのPodは次のような部品でできています。

![ノードの上のPodの構成。Podのcgroupの中に、pauseコンテナと、nginxとwriterの2つのコンテナがある。pauseコンテナがnetwork、IPC、UTSのnamespaceを保ち、2つのコンテナはそこに加わっている。networkのnamespaceにはIPアドレス10.244.1.2のeth0があり、仮想NICのペアでノードとつながっている。ノードのディレクトリに用意されたhtmlボリュームとconfigボリュームが、それぞれのコンテナにマウントされている。kubeletがconfigボリュームの中身をConfigMapと同期している](images/04-pod-anatomy.svg)

図の部品と、その実体、それによって実現されている振る舞いをまとめると、次のようになります。

| 部品 | 実体 | 実現している振る舞い |
|---|---|---|
| ボリューム | kubeletがノードに用意したディレクトリ | 1. ファイルの共有 |
| ConfigMapのボリューム | kubeletがノードに用意したディレクトリで、kubeletが中身を同期し続ける | 2. ConfigMapの変更の反映 |
| サンドボックス（pauseコンテナ） | Linuxのnamespaceを保ち続けるコンテナ | 3. `localhost`での通信、4. 同じホスト名 |
| eth0と仮想NIC | CNIプラグインが作った仮想的なネットワークインターフェース | PodのIPアドレス |
| cgroup | Linuxカーネルのリソース制限の仕組み | CPUやメモリの制限 |

ここで注目したいのは、ノードの上に「Pod」という名前のプロセスやVMがあるわけではない、ということです。Podの実体は、Linuxカーネルの機能であるnamespaceとcgroup、ノードのディレクトリ、そして仮想的なネットワークインターフェースを組み合わせて作られた、コンテナの入れ物です。

ここからは、これらの部品を1つずつ見ていきます。

### ノードの中を調べる準備

本章では、ノードの中の様子も確かめます。ノードの中でコマンドを実行するには、SSHでノードにログインする方法のほかに、`kubectl debug`を使う方法があります。SSHの設定がいらないので、ここでは`kubectl debug`を使います。

`kubectl debug node/ノード名`は、指定したノードに、ノードを調べるためのPodを作り、そのコンテナのシェルにつなぎます。このPodでは、ノードのファイルシステム全体が、コンテナの中の`/host`にマウントされます。webのPodが動いているノード（ここではkind-worker）を指定して、実行してみます。

```bash
kubectl debug node/kind-worker -it --profile=sysadmin --image=busybox:1.37
```

```
Creating debugging pod node-debugger-kind-worker-l5lsz with container debugger on node kind-worker.
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
/ #
```

`--profile=sysadmin`は、ノードを調べるのに必要な強い権限をPodに与える指定です。2行目のメッセージのとおり、このシェルでの操作と出力はコンテナのログに残るので、パスワードなどを入力しないよう注意してください。シェルが表示されたら、`chroot /host`を実行します。`chroot`は、指定したディレクトリをルートディレクトリとみなしてシェルを起動し直すコマンドです。これで、ノードにログインしたのと同じように、ノードのファイルやコマンドを使えるようになります。

```
/ # chroot /host
```

本章では、このシェルで実行するコマンドを、先頭に`# ノードで実行`と書いて区別します。そのほかのコマンドは、これまでどおり手元のPCで実行します。このシェルは、別のターミナルで開いたままにしておくと便利です。調べ終わったら、`exit`を2回実行してシェルを抜けます。シェルを抜けても、作られたPodは`Completed`の状態で残るので、削除しておきます。Podの名前は、`kubectl debug`を実行したときのメッセージや、`kubectl get pods`で確かめられます。

```bash
kubectl delete pod node-debugger-kind-worker-l5lsz
```


## ボリューム: ファイルを共有できるのはなぜか

最初の疑問は、writerが書いたファイルを、なぜ別のコンテナのnginxが配信できるのか、です。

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

ボリュームは、コンテナではなく、Podに対して作られます。各コンテナは、`volumeMounts`で、Podのボリュームのどれを、自分のファイルシステムのどこにマウントするかを指定します。同じボリュームを、コンテナごとに違う場所にマウントしてもかまいません。webのPodでは、`html`ボリュームを、nginxは自分のコンテナの中の`/usr/share/nginx/html`に、writerは自分のコンテナの中の`/html`にマウントしています。

### ノードのディレクトリとして用意される

kubeletは、Podのボリュームを、ノードの`/var/lib/kubelet/pods/PodのUID/volumes`の下に用意します。webのPodのUIDを調べて、ノードの中で見てみます。

```bash
kubectl get pod web -o jsonpath='{.metadata.uid}{"\n"}'
```

```
88ffae00-adfb-4ac2-800c-ea7ab60f752d
```

```bash
# ノードで実行
ls /var/lib/kubelet/pods/88ffae00-adfb-4ac2-800c-ea7ab60f752d/volumes
```

```
kubernetes.io~configmap
kubernetes.io~empty-dir
kubernetes.io~projected
```

ボリュームの種類ごとにディレクトリが分かれていて、その下に、ボリュームの名前のディレクトリがあります。たとえば`html`ボリュームの実体は、`kubernetes.io~empty-dir/html`というディレクトリです。

`kubernetes.io~projected`は、web.yamlには書いていないボリュームです。これは、Podの中からkube-apiserverにアクセスするための認証情報（ServiceAccountのトークン）を置くボリュームで、Kubernetesが自動で追加したものです。第3章で、manifestファイルに書いたのはオブジェクトの一部にすぎないことを見ましたが、Podの`spec.volumes`にも、私たちが書いていないボリュームが加わっています。この仕組みは、第10章で扱います。

用意されたディレクトリは、コンテナを作るときに、各コンテナの`mountPath`の場所にマウントされます。nginxとwriterは、ノードの同じディレクトリを、それぞれ自分のファイルシステムの別の場所から見ているわけです。そのため、writerが自分のコンテナの中の`/html/index.html`に書いたファイルは、nginxのコンテナからは`/usr/share/nginx/html/index.html`として見えます。これが、1つ目の振る舞いの種明かしです。

裏を返すと、ボリューム以外のファイルは共有されません。コンテナのファイルシステムは、それぞれのイメージの中身をもとに、コンテナごとに作られます。nginxのコンテナからは、busyboxのイメージに入っているファイルは見えません。

`emptyDir`のボリュームは、Podがノードに作られたときに空の状態で用意され、Podが削除されると一緒に削除されます。コンテナが再起動しても、中のファイルは残ります。

> [!NOTE]
> ボリュームの準備をしているのは、kubeletの中のボリュームマネージャーという部品です。ボリュームマネージャーは、「ノードのPodが必要としているボリューム」をあるべき状態、「実際にマウントされているボリューム」を実際の状態として、Reconciliationループを回しています。Podがノードに来れば足りないボリュームをマウントし、Podが削除されれば要らなくなったボリュームをアンマウントします。

> [!NOTE]
> 本章で使った`emptyDir`やConfigMapのボリュームは、ノードのディレクトリを用意するだけで使えます。一方、クラウドのブロックストレージのように、ネットワークの先にあるストレージをボリュームとして使うこともできます。この場合は、ディレクトリを用意する前に、ストレージをノードに接続（アタッチ）する手順が加わります。こうしたボリュームの扱いは、第7章で扱います。


## ConfigMapの同期: 表示が変わったのはなぜか

2つ目の疑問は、ConfigMapを書き換えると、Podを作り直さなくても表示が変わったのはなぜか、です。

### kubeletがファイルを書いている

`config`ボリュームの中身は、ConfigMapの内容です。ConfigMapのキーがファイル名に、値がファイルの中身になります。writerのコンテナの中で、`config`ボリュームをマウントした`/config`を見てみます。

```bash
kubectl exec web -c writer -- ls -la /config
```

```
total 12
drwxrwxrwx    3 root     root          4096 Dec 18 05:21 .
drwxr-xr-x    1 root     root          4096 Dec 18 05:20 ..
drwxr-xr-x    2 root     root          4096 Dec 18 05:21 ..2026_12_18_05_21_53.2307500214
lrwxrwxrwx    1 root     root            32 Dec 18 05:21 ..data -> ..2026_12_18_05_21_53.2307500214
lrwxrwxrwx    1 root     root            14 Dec 18 05:19 message -> ..data/message
```

`message`というファイルがありますが、これはシンボリックリンクで、`..data`を経由して、時刻のついたディレクトリの中のファイルを指しています。

ConfigMapの内容をファイルにしているのは、kubeletです。kubeletは、kube-apiserverからConfigMapの内容を取得し、ボリュームのディレクトリにファイルとして書き込みます。そして、ConfigMapが更新されると、その内容をファイルにも反映します。

このとき、kubeletは新しい内容を別のディレクトリに書き込んでから、`..data`のリンク先を一度に切り替えます。上の出力で、`message`のリンクはPodを作ったときの時刻（05:19）のままですが、時刻のついたディレクトリと`..data`は、ConfigMapを書き換えたあとの時刻（05:21）になっています。切り替わったのは`..data`のリンク先だけだということがわかります。こうすることで、コンテナからは、古い内容と新しい内容が混ざった中途半端な状態が見えないようになっています。

### kubeletの中のReconciliationループ

ここでは、ConfigMapがあるべき状態、ボリュームの中のファイルが実際の状態です。kubeletは、この2つがずれていることに気づき、ファイルを書き換えて合わせています。kubeletの中でも、小さなReconciliationループが回っているのです。

反映までに時間がかかったのは、kubeletがConfigMapの内容をキャッシュしていて、Podを定期的に確認し直すタイミングでファイルを更新するためです（この定期的な確認は、本章の最後でもう一度取り上げます）。どのくらい待つかは、kubeletの設定によって変わります。

Secretも、同じ仕組みでボリュームとしてマウントできます。Secretは、パスワードやトークンのような機密情報を保存するためのオブジェクトです。Secretの中身は、ノードのディスクに残らないよう、メモリ上のファイルシステム（tmpfs）に書き込まれます。

### アプリが読み直すかどうか

Kubernetesがしてくれるのは、ここまでです。つまり、ConfigMapの内容を、コンテナから見えるファイルに反映するところまでです。そのファイルをいつ読むかは、アプリしだいです。

webのPodで表示が変わったのは、writerが5秒ごとに`/config/message`を読み直し、HTMLを書き直していたからです。さらに、nginxは、リクエストを受けるたびにHTMLのファイルを読んで返しています。このように、ファイルを読み直す作りのアプリであれば、ConfigMapの変更が、Podを作り直さなくても反映されます。一方、起動したときに一度だけ設定を読むアプリでは、ファイルが書き換わっても動作は変わりません。設定を反映するには、アプリに読み直させる仕組みを用意するか、Podを作り直す必要があります。

これで、2つ目の振る舞いの種明かしができました。Kubernetes（kubelet）がファイルを同期し、アプリがそれを読み直す、という2つの働きの組み合わせだったわけです。

### ファイルが更新されない場合

そもそも、ConfigMapの変更がファイルに反映されない使い方もあります。

- **環境変数として渡した内容は更新されない**: ConfigMapやSecretの内容は、`env`や`envFrom`で環境変数として渡すこともできます。環境変数はコンテナを起動するときに決まるので、あとからConfigMapを更新しても反映されません。
- **`subPath`でマウントしたファイルは更新されない**: ボリュームの一部だけをマウントする`subPath`を使った場合も、更新は反映されません。


## サンドボックスとnamespace: localhostで届くのはなぜか

3つ目と4つ目の疑問は、writerのコンテナから`localhost`にアクセスすると別のコンテナのnginxに届くのはなぜか、2つのコンテナのホスト名が同じなのはなぜか、です。これを理解するために、まずLinuxのnamespaceを紹介します。

### Linuxのnamespace

namespaceは、プロセスから見えるシステムのリソースを、一定の範囲に区切るLinuxカーネルの機能です。プロセスは、自分が入っているnamespaceの範囲のリソースだけを見て、使うことができます。同じnamespaceに入っているプロセス同士は同じリソースを見ますが、別のnamespaceに入っているプロセスには、それぞれ別のリソースが見えます。namespaceには、区切るリソースの種類ごとに、次のようなものがあります。

| namespace | 区切るもの |
|---|---|
| network | ネットワークインターフェース、IPアドレス、ポート、ルーティングテーブル |
| mount | ファイルシステムのマウントの構成 |
| PID | プロセスID（プロセスの一覧） |
| IPC | 共有メモリなどのプロセス間通信 |
| UTS | ホスト名 |
| user | ユーザーIDとグループID |
| cgroup | cgroupの階層の見え方 |

コンテナの正体は、namespaceで見える範囲を区切られ、cgroup（後で説明します）でリソースを制限されたプロセスです。たとえば、コンテナの中で`ps`を実行しても、自分のコンテナのプロセスしか見えないのは、PIDのnamespaceが切り離されているからです。

> [!NOTE]
> Linuxのnamespaceと、第3章で紹介したKubernetesのNamespaceは、名前が同じですがまったく別のものです。KubernetesのNamespaceは、オブジェクトを分けて管理するための区切りで、Linuxカーネルとは関係ありません。本章では、Linuxのものを小文字で「namespace」と書いて区別します。

### 共有されるnamespaceと、されないnamespace

Podのコンテナが、どのnamespaceを共有しているのかを確かめてみます。Linuxでは、プロセスが入っているnamespaceを、`/proc/プロセスID/ns`というディレクトリで確かめられます。このディレクトリには、namespaceの種類ごとのリンクがあり、リンク先の`[]`の中の数字が同じなら、同じnamespaceです。nginxとwriterのそれぞれのコンテナの中で、`ls`を実行して、`/proc/self/ns`を表示してみます。`/proc/self`は、`ls`自身のプロセスを指すので、コンテナの中のプロセスが入っているnamespaceがわかります。

```bash
kubectl exec web -c nginx -- ls -l /proc/self/ns
```

```
total 0
lrwxrwxrwx 1 root root 0 Dec 18 05:22 cgroup -> cgroup:[4026532989]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 ipc -> ipc:[4026532985]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 mnt -> mnt:[4026532987]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 net -> net:[4026532921]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 pid -> pid:[4026532988]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 pid_for_children -> pid:[4026532988]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 time -> time:[4026531834]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 time_for_children -> time:[4026531834]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 user -> user:[4026532458]
lrwxrwxrwx 1 root root 0 Dec 18 05:22 uts -> uts:[4026532984]
```

```bash
kubectl exec web -c writer -- ls -l /proc/self/ns
```

```
total 0
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 cgroup -> cgroup:[4026532992]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 ipc -> ipc:[4026532985]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 mnt -> mnt:[4026532990]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 net -> net:[4026532921]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 pid -> pid:[4026532991]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 pid_for_children -> pid:[4026532991]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 time -> time:[4026531834]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 time_for_children -> time:[4026531834]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 user -> user:[4026532458]
lrwxrwxrwx    1 root     root             0 Dec 18 05:22 uts -> uts:[4026532984]
```

network（`net`）、IPC、UTSは同じ数字で、mount（`mnt`）、PID、cgroupは違う数字になっています（`pid_for_children`と`time_for_children`は、そのプロセスがこれから作る子プロセスが入るnamespaceです）。userとtimeも同じ数字ですが、これはPodのためのnamespaceではなく、ノードのnamespaceをそのまま使っているためです。Podのコンテナに関係するものをまとめると、次のようになります。

| namespace | Podのコンテナ間で | 結果 |
|---|---|---|
| network | 共有する | 同じIPアドレスとポートを使い、`localhost`で通信できる |
| UTS | 共有する | 同じホスト名になる |
| IPC | 共有する | 共有メモリなどでプロセス間通信ができる |
| mount | 共有しない | ファイルシステムはコンテナごとに別。ボリュームだけを共有する |
| PID | 共有しない（設定で共有できる） | ほかのコンテナのプロセスは見えない |
| cgroup | 共有しない | コンテナからは、自分のcgroupだけが見える（後で確かめます） |

nginxとwriterは、同じnetworkのnamespaceにいます。`localhost`も、そのnamespaceの中のネットワークインターフェースです。そのため、writerが`localhost`の80番ポートに送ったリクエストは、同じnamespaceで80番ポートを待ち受けているnginxに届きます。同じように、UTSのnamespaceを共有しているので、ホスト名も同じです。Podのホスト名には、Podの名前が使われます。これが、3つ目と4つ目の振る舞いの種明かしです。

一方、mountのnamespaceは共有していないので、ファイルシステムはコンテナごとに別です。前の節で見たように、ボリュームだけが、ノードのディレクトリをそれぞれのコンテナにマウントすることで共有されています。

PIDのnamespaceは、Podの`spec.shareProcessNamespace`を`true`にすると、Podのコンテナで共有できます。この場合、あるコンテナから、ほかのコンテナのプロセスを見たり、シグナルを送ったりできるようになります。また、Podの`spec.hostUsers`を`false`にすると、Podごとに専用のuserのnamespaceが作られ、コンテナの中のrootユーザーを、ノードでは権限のないユーザーに対応づけられます。

### pauseコンテナ

では、nginxとwriterが入っている共有のnamespaceは、いつ、どのように作られたのでしょうか。

namespaceは、プロセスを起動するときに一緒に作られ、そこに入っているプロセスがいる間だけ存在します。また、あとから起動するプロセスを、すでにあるnamespaceに入れることもできます。

Podのコンテナが共有する環境を、サンドボックスと呼びます。Linuxで一般的に使われるcontainerdやCRI-Oといったコンテナ・ランタイムは、サンドボックスを作るとき、pauseコンテナという小さなコンテナを起動します。pauseコンテナは、起動すると何もせずに眠り続けるだけのプログラムです。このpauseコンテナを起動するときに、Podのためのnetwork、IPC、UTSのnamespaceが作られます。そのあと作られるPodのコンテナは、自分用のnamespaceを作る代わりに、pauseコンテナが入っているnamespaceに加わります。

pauseコンテナは、`kubectl`からは見えません。ノードの中で`crictl`というツールを使うと、その存在を確かめられます。`crictl`は、コンテナ・ランタイムを直接操作するためのCLIツールで、多くの環境のノードにあらかじめ入っています。まず、サンドボックスの一覧を表示します。

```bash
# ノードで実行
crictl pods --name web
```

```
POD ID              CREATED             STATE               NAME                NAMESPACE           ATTEMPT             RUNTIME
f5702deb0c286       3 minutes ago       Ready               web                 default             0                   (default)
```

次に、このサンドボックスで動いているコンテナの一覧です。

```bash
# ノードで実行
crictl ps --pod f5702deb0c286
```

```
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                 NAMESPACE
1f3dd0c6b4927       6829467b9c16a       2 minutes ago       Running             writer              0                   f5702deb0c286       web                 default
b0ca353990795       1e5f3c5b981a9       2 minutes ago       Running             nginx               0                   f5702deb0c286       web                 default
```

コンテナの一覧には、nginxとwriterしか表示されません。pauseコンテナは、コンテナではなく、サンドボックスそのものとして扱われているためです。ノードのプロセスを見ると、pauseのプロセスが動いていることがわかります。

```bash
# ノードで実行
pgrep -a pause
```

```
372 /pause
379 /pause
739 /pause
1321 /pause
```

このノードでは、webのPodのほかに、kube-proxyのPod、CNIプラグインのPod、そしてノードを調べるために作ったPodが動いています。ノードで動いているPodの数だけ、pauseのプロセスがあり、このうちの1つが、webのPodのものです。

### なぜpauseコンテナが必要なのか

namespaceを保つためだけに、何もしないコンテナを動かすのは、回りくどく感じるかもしれません。最初のアプリのコンテナと一緒にnamespaceを作り、残りのコンテナをそこに加えればよさそうにも思えます。

pauseコンテナが必要なのは、Podの中のコンテナは、止まったり再起動したりすることがあるからです。アプリのコンテナと一緒にnamespaceを作ると、namespaceの寿命が、そのコンテナに左右されてしまいます。たとえば、Podのコンテナがすべて止まると、namespaceも消えてしまいます。作り直したnamespaceには、新しいIPアドレスが割り当てられることになります。何もせず眠り続けるだけのpauseコンテナであれば、止まることはまずありません。

pauseコンテナがnamespaceを保ち続けるおかげで、アプリのコンテナが異常終了して再起動しても、PodのIPアドレスは変わりません。namespaceを保つ役目と、アプリを動かす役目を別のコンテナに分けることで、Podという入れ物を、中のコンテナの都合から切り離しているのです。

`shareProcessNamespace`でPIDのnamespaceを共有した場合は、pauseコンテナがPIDの1番になります。そして、親を失ったプロセスを引き取って後始末をする、Linuxの1番のプロセスとしての役目も担います。

> [!NOTE]
> pauseコンテナは、サンドボックスの実装のひとつです。Kubernetesがコンテナ・ランタイムに求めているのは「Podのコンテナが共有する環境を作る」ことだけで、それをどう実現するかはコンテナ・ランタイムに任されています。たとえば、本章の後半で紹介するKata Containersでは、サンドボックスは軽量なVMとして作られます。


## PodのIPアドレス: ネットワークの準備

サンドボックスのnetworkのnamespaceには、PodのIPアドレスを持つネットワークインターフェースがあります。

### Podの中と外から見る

PodのIPアドレスは、Podの中からは`eth0`のアドレスとして見えます。writerのコンテナで確かめてみます。

```bash
kubectl exec web -c writer -- ip addr show eth0
```

```
2: eth0@if3: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue qlen 1000
    link/ether 16:68:0b:42:01:f6 brd ff:ff:ff:ff:ff:ff
    inet 10.244.1.2/24 brd 10.244.1.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::1468:bff:fe42:1f6/64 scope link 
       valid_lft forever preferred_lft forever
```

`kubectl get pod -o wide`で見たのと同じ`10.244.1.2`が割り当てられています。nginxのコンテナで同じコマンドを実行しても、同じ`eth0`が見えます。2つのコンテナは、pauseコンテナが保っている1つのnetworkのnamespaceを共有しているからです。

ノード側には、Podの`eth0`と対になる仮想的なネットワークインターフェースがあります。

```bash
# ノードで実行
ip -br link
```

```
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
eth0@if7         UP             3e:6d:08:f5:18:ea <BROADCAST,MULTICAST,UP,LOWER_UP> 
veth13a087e8@if2 UP             1a:b1:57:76:bf:53 <BROADCAST,MULTICAST,UP,LOWER_UP> 
```

`veth`で始まるものが、webのPodとつながる仮想的なネットワークインターフェースです。`eth0`は、ノード自身のネットワークインターフェースです。

このノードでは4つのPodが動いていますが、`veth`は1つしかありません。kube-proxyのPodや、このクラスターのCNIプラグインのPodは、`spec.hostNetwork`を`true`にして、ノードのnetworkのnamespaceをそのまま使っているためです。ノードのネットワークを設定するのが仕事なので、Pod専用のネットワークを持たないのです。ノードを調べるために作ったPodも、同じようにノードのnetworkのnamespaceを使っています。こうしたPodでも、サンドボックス（pauseコンテナ）は作られます。

### CNIプラグインによるネットワークの準備

pauseコンテナのnetworkのnamespaceは、作られた直後は空っぽで、外と通信できるネットワークインターフェースがありません。そこで、コンテナ・ランタイムは、サンドボックスを作るときに、CNI（Container Network Interface）プラグインというプログラムを呼び出して、ネットワークの準備を任せます。CNIプラグインは、主に次のことをします。

1. 仮想的なネットワークインターフェース（仮想NIC）のペアを作る。このペアは、片方に送ったデータがもう片方から出てくる、仮想的なケーブルのような働きをする
2. ペアの片方をPodのnamespaceに移して`eth0`とし、もう片方をノード側に残す
3. Podの`eth0`にIPアドレスを割り当て、通信の経路（ルーティング）を設定する

ノード側に残った片方が、先ほど見た`veth`で始まるインターフェースです。

PodのIPアドレスは、多くの環境では、ノードごとに割り当てられたアドレスの範囲から選ばれます。ノードに割り当てられた範囲は、Nodeオブジェクトの`spec.podCIDR`で確認できます。

```bash
kubectl get node kind-worker -o jsonpath='{.spec.podCIDR}{"\n"}'
```

```
10.244.1.0/24
```

ネットワークの準備が終わると、コンテナ・ランタイムはサンドボックスのIPアドレスをkubeletに返し、kubeletがPodの`status.podIP`に書き込みます。`kubectl get pod -o wide`のIP列に表示されていたのは、この値です。

なお、CNIプラグインを呼び出しているのは、kubeletではなく、コンテナ・ランタイムです。どのCNIプラグインを使い、Pod同士の通信をどう実現するかは、クラスターによって異なります。Kubernetesのネットワークの仕組みと、拡張ポイントとしてのCNIは、第8章で詳しく扱います。


## cgroup: リソースの制限

最後の部品は、ブラウザからは見えなかった、CPUやメモリの制限を実現しているcgroupです。

cgroup（control group）は、プロセスをグループにまとめ、グループごとにCPUやメモリなどのリソースの使用量を制限したり、計測したりするLinuxカーネルの機能です。cgroupは木構造になっていて、親のcgroupの制限は、その下にある子のcgroupすべてにかかります。

kubeletは、Podごとにcgroupを作ります。その下に、pauseコンテナを含むコンテナごとのcgroupが作られます。そして、manifestファイルの`resources`に書いた`limits`は、コンテナのcgroupの設定になります。

確かめてみます。cgroupは、`/sys/fs/cgroup`の下のファイルとして見えます。cgroup v2の環境では、コンテナの中から見た`/sys/fs/cgroup`は、そのコンテナ自身のcgroupです。nginxのコンテナの中で、メモリの上限を表す`memory.max`と、CPUの上限を表す`cpu.max`を表示してみます。

```bash
kubectl exec web -c nginx -- cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.max
```

```
134217728
20000 100000
```

`memory.max`の134217728バイトは、`limits.memory`に書いた128Miです。nginxのプロセスがこれを超えてメモリを使おうとすると、強制終了されます。`cpu.max`の`20000 100000`は、100000マイクロ秒（0.1秒）ごとに20000マイクロ秒までCPUを使える、という意味です。CPU 1つの20%で、`limits.cpu`に書いた`200m`（0.2 CPU）にあたります。

Podのcgroupには、Podのコンテナのlimitsの合計が設定されます。コンテナごとの制限に加えて、Pod全体にも枠がはめられているわけです。

もう一方の`requests`は、kube-schedulerがPodを動かすノードを選ぶときに使われます。これは第6章で扱います。また、Podの`resources`の書き方による分類（QoSクラス）や、制限を超えたときの振る舞いなど、リソース制限の詳しい仕組みは、1つのクラスターを複数のチームやアプリで分け合うときに重要になる話題です。第11章のマルチテナンシーの中で、改めて詳しく扱います。


## Podの性質: 1つのホストのように振る舞う

ここまで、Podを形づくる部品を1つずつ見てきました。これらの仕組みから導かれるPodの性質を整理します。

Kubernetesのドキュメントでは、Podを「論理的なホスト」にたとえています。Podを1台の小さなサーバー（あるいはVM）、Podのコンテナをその上で動くプロセスと考えると、Podの性質の多くが理解しやすくなります。本章の最初に観察した振る舞いも、まさに1台のサーバーの上の2つのプロセスのようでした。

### IPアドレスはPodに1つ

Podのコンテナは、1つのnetworkのnamespaceを共有しているので、IPアドレスはPodに1つです。1台のサーバーの上のプロセスと同じように、次のような性質があります。

- Podの外からは、Podの中のどのコンテナにも、同じIPアドレスでアクセスする。どのコンテナに届くかは、ポート番号で決まる
- Podのコンテナ同士は、`localhost`で通信できる
- 同じポート番号を、Podの中の2つのコンテナで同時に使うことはできない

> [!NOTE]
> Multusのように、Podに複数のネットワークインターフェースをつけられるCNIプラグインもあります。この場合はPodに複数のIPアドレスがつきますが、それでもネットワークインターフェースを持つ単位はPodで、コンテナごとに別のIPアドレスを持つわけではありません。本書では、こうした特別な構成は扱いません。

### ボリュームはPodのコンテナで共有する

ボリュームはPodに対して作られ、Podのどのコンテナからもマウントできます。1台のサーバーのディスクを、その上のプロセスが共有しているのと似ています。

ただし、1台のサーバーとは違う点もあります。mountのnamespaceはコンテナごとに分かれているので、ボリューム以外のファイルシステムは、コンテナごとに別です。コンテナの間でファイルを受け渡したいときは、ボリュームを使います。また、ボリューム以外の場所に書いたファイルは、コンテナが再起動すると失われます。再起動したコンテナのファイルシステムは、イメージの中身から新しく用意し直されるためです。

### Podはライフサイクルの単位

Podは、作成と削除の単位でもあります。

- Podのコンテナは、必ず同じノードで動く。kube-schedulerは、Podのコンテナすべてのrequestsを合計して、Podを丸ごと1つのノードに割り当てる
- Podのコンテナは、一緒に作られ、一緒に削除される。`emptyDir`のボリュームも、Podと一緒に作られ、Podと一緒に削除される
- Podを作り直すと、新しいPodには新しいIPアドレスが割り当てられる
- ReplicaSetがPodを増やすときは、Podが丸ごと増える。Podの中の一部のコンテナだけを増やすことはできない

一方、Podの中でコンテナが再起動しても、Podそのものは変わりません。pauseコンテナがnamespaceを保ち続けるので、IPアドレスは変わらず、`emptyDir`のボリュームの中身も残ります。

この性質から、ライフサイクルの異なるワークロードを、1つのPodに入れてはいけないことがわかります。たとえば、Webアプリとデータベースを1つのPodに入れたとします。Webアプリへのリクエストが増えたのでPodを3つに増やすと、データベースも3つに増えてしまいます。Webアプリのイメージを更新するためにPodを作り直すと、データベースも作り直されます。Webアプリとデータベースは、増やすタイミングも、更新するタイミングも違います。このような場合は、別々のPod（を管理するDeploymentなど）に分け、ネットワーク越しに通信させます。

逆に、1つのPodにまとめるのが向いているのは、いつも一緒に動き、一緒に増え、一緒に消えるべきコンテナです。本章のwebのPodのように、ボリュームでファイルを受け渡すコンテナや、メインのアプリの通信を中継するプロキシ、アプリのログを集めて送るエージェントなどが典型です。メインのアプリを補助するこうしたコンテナを、サイドカーと呼びます。サイドカーについては、第5章で改めて扱います。

1つのPodにまとめるか迷ったときは、次のように考えるとよいでしょう。

- 同じノードで動かなければならないか（`localhost`での通信やファイルの共有が必要か）
- 一緒に増やしたり減らしたりしてよいか
- 一緒に作り直してよいか

すべてに「はい」と答えられなければ、Podを分けるのが基本です。


## kubeletがPodを作るまで

ここまでで、Podがどのような部品でできているかを見てきました。最後に、kubeletがこれらの部品を、どのような順番で組み立てていくのかを追います。

### kubeletのReconciliationループ

まず、第2章で見たノードでの連鎖をおさらいします。

1. ReplicaSetコントローラーなどがPodのオブジェクトを作る
2. kube-schedulerが、Podを動かすノードを決めて、Podの`spec.nodeName`に書き込む
3. そのノードのkubeletが、自分のノードに割り当てられたPodに気づき、コンテナを起動する

kubeletは、kube-apiserverに対して「`spec.nodeName`が自分のノードであるPod」の変更を通知するよう頼んでおき（watch）、通知を受けると仕事を始めます。

kubeletの仕事も、Reconciliationループです。kubeletにとってのあるべき状態は、自分のノードに割り当てられたPodの`spec`です。実際の状態は、本章で見てきた部品、つまりノードの上のcgroup、ボリューム、サンドボックス、コンテナです。kubeletは、Podごとにこの2つを比べ、ずれていれば合わせる処理を繰り返しています。

kubeletがこのループを回すきっかけは、大きく3つあります。

- **Podのオブジェクトの変更**: Podが割り当てられた、削除された、といった変更を、kube-apiserverからの通知で知ります。
- **コンテナの状態の変化**: kubeletは、コンテナ・ランタイムにコンテナの一覧を定期的に問い合わせ、コンテナが止まったといった変化を検知します。第2章で見た、異常終了したコンテナの再起動は、このきっかけによるものです。
- **定期的な確認**: 何も変化がなくても、一定の間隔でPodを確認し直します。通知の取りこぼしがあっても、いずれ状態が合うようにするためです。ConfigMapの内容がボリュームに反映されたのも、この定期的な確認のタイミングでした。

> [!NOTE]
> kubeletがあるべき状態として参照するのは、kube-apiserverのPodだけではありません。ノードの決まったディレクトリ（多くの環境では`/etc/kubernetes/manifests`）に置かれたmanifestファイルも、あるべき状態として読み込みます。こうして動かすPodを、static Podと呼びます。第2章でkube-systemのPodとして表示された、kube-apiserverやetcdなどのコンポーネントの多くは、static Podとして動いています。kube-apiserverが動く前から、kubeletはkube-apiserverのPodを起動できるわけです。kubeletは、static Podの存在をkube-apiserverに知らせるため、対応するPodのオブジェクト（ミラーPod）も作ります。

### 組み立ての順番

kubeletがPodのReconciliationループを回すとき、部品はおおまかに次の順で組み立てられます。図の番号は、下の手順の番号に対応しています。

![Podの構成図に、組み立ての順番を重ねた図。kubeletが、1. Podを受け入れるかの判断、2. Podのcgroupの作成、3. ボリュームの準備を行う。続いてCRIを通じてコンテナ・ランタイムに依頼し、4. サンドボックス（pauseコンテナ、namespace、eth0）の作成、5. イメージの取得とコンテナの作成・起動を行う。最後に6. kubeletがstatusをkube-apiserverに書き込む](images/04-pod-build-steps.svg)

1. **Podを受け入れるか判断する**: ノードのCPUやメモリにPodが収まるかなどを確かめます。
2. **cgroupを作る**: Podのcgroupを作ります。
3. **ボリュームを用意する**: ボリュームのディレクトリを用意し、ConfigMapなどの中身を書き込みます。
4. **サンドボックスを作る**: pauseコンテナを起動してnamespaceを用意し、CNIプラグインでネットワークを準備します。
5. **コンテナを作成・起動する**: イメージを取得し、`spec.containers`に書かれたコンテナを1つずつ作成して起動します。
6. **statusを書き込む**: 観察した結果を、Podの`status`としてkube-apiserverに書き込みます。

1から3はkubelet自身が行います。4と5は、kubeletがコンテナ・ランタイムに依頼して行います。このとき使われるのが、CRI（Container Runtime Interface）という決まったインターフェースです。CRIについては、この節の最後で詳しく見ます。

第2章で見たとおり、kube-schedulerは、リソースに空きのあるノードを選んでPodを割り当てます。それでもkubeletが1で改めて確かめるのは、ノードが選ばれたあとで、ノードの状況が変わっていることもあるからです。kube-schedulerがノードを選ぶ仕組みは、第6章で扱います。また、第2章の拡張ポイントの囲みで触れたとおり、kube-scheduler以外のスケジューラーがPodを割り当てることもありますし、Podを作るときに`spec.nodeName`を直接書いておけば、スケジューラーを通らずにノードが決まります。kubeletは、自分のノードに来たPodを最後に確かめる門番の役目も担っています。

5では、コンテナごとに、イメージの取得、コンテナの作成、コンテナの起動の3つを行います。コンテナを作成するとき、コンテナ・ランタイムは、本章で見てきた部品を次のように組み合わせます。

- **namespace**: network、IPC、UTSはサンドボックスのものに加わり、mountとPIDは自分用のものを作ります。
- **ファイルシステム**: イメージの中身を、そのコンテナのルートファイルシステムにします。そこに、3で用意したボリュームのディレクトリを、`mountPath`の場所にマウントします。
- **cgroup**: 2で作ったPodのcgroupの下に、コンテナのcgroupを作り、`resources`に書いたlimitsなどを設定します。

なお、Podの`spec.initContainers`に、アプリのコンテナより先に実行しておくコンテナ（initコンテナ）を書いた場合は、アプリのコンテナを作る前に、initコンテナを1つずつ実行して完了を待ちます。initコンテナを含め、コンテナが起動する順番や、起動してから終了するまでの流れは、第5章で扱います。

6では、コンテナの状態やIPアドレスなどを、Podの`status`として書き込みます。第3章で見た`status.containerStatuses`や`status.podIP`は、こうして書き込まれたものです。これで、`kubectl get pods`のSTATUS列が`Running`になります。`status`には、コンテナのIDも記録されています。

```bash
kubectl get pod web -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.containerID}{"\n"}{end}'
```

```
nginx	containerd://b0ca35399079558edb52ba239426f42fb132f6c9fc05aa1d9af34d90ce40f6fb
writer	containerd://1f3dd0c6b4927deb0e1753a5c15d5e74f3675f7b978a4753d47d08db6fd10a2e
```

`containerd://`のあとの値は、`crictl ps`で表示されたコンテナのIDと一致します。Podの`status`は、kubeletがコンテナ・ランタイムに問い合わせた結果を書き留めたものだということが、ここからもわかります。

### イベントで確かめる

組み立ての様子は、Podのイベントからも確かめられます。

```bash
kubectl describe pod web
```

```
...
Events:
  Type    Reason     Age    From               Message
  ----    ------     ----   ----               -------
  Normal  Scheduled  3m14s  default-scheduler  Successfully assigned default/web to kind-worker
  Normal  Pulling    3m14s  kubelet            spec.containers{nginx}: Pulling image "nginx:1.27"
  Normal  Pulled     2m27s  kubelet            spec.containers{nginx}: Successfully pulled image "nginx:1.27" in 46.557s (46.557s including waiting). Image size: 72406859 bytes.
  Normal  Created    2m27s  kubelet            spec.containers{nginx}: Container created
  Normal  Started    2m27s  kubelet            spec.containers{nginx}: Container started
  Normal  Pulling    2m27s  kubelet            spec.containers{writer}: Pulling image "busybox:1.37"
  Normal  Pulled     2m15s  kubelet            spec.containers{writer}: Successfully pulled image "busybox:1.37" in 11.771s (11.771s including waiting). Image size: 2221436 bytes.
  Normal  Created    2m15s  kubelet            spec.containers{writer}: Container created
  Normal  Started    2m14s  kubelet            spec.containers{writer}: Container started
```

kube-scheduler（default-scheduler）がノードを割り当てたあと、kubeletが、nginx、writerの順に、イメージの取得（Pulling、Pulled）、コンテナの作成（Created）、起動（Started）を進めたことがわかります。Messageの先頭の`spec.containers{nginx}`は、どのコンテナについてのイベントかを表しています。nginxのコンテナが起動してから、writerのイメージの取得が始まっていることから、手順の5で、コンテナを1つずつ作成して起動していることが読み取れます。

一方、手順の1から4は、イベントに現れていません。これらの段階は、うまくいったときにはイベントを記録しないためです。ただし、失敗したときには記録されます。わざと失敗させて確かめてみます。次のmanifestファイルは、存在しないConfigMap（missing-config）をボリュームとしてマウントするPodです。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    volumeMounts:
    - name: config
      mountPath: /config
  volumes:
  - name: config
    configMap:
      name: missing-config
```

このファイルをbroken.yamlという名前で保存して適用し、しばらく待ってからPodの様子を見てみます。

```bash
kubectl apply -f broken.yaml
kubectl get pod broken
```

```
NAME     READY   STATUS              RESTARTS   AGE
broken   0/1     ContainerCreating   0          30s
```

STATUSが`ContainerCreating`のまま進みません。イベントを見てみます。

```bash
kubectl describe pod broken
```

```
...
Events:
  Type     Reason       Age                From               Message
  ----     ------       ----               ----               -------
  Normal   Scheduled    29s                default-scheduler  Successfully assigned default/broken to kind-worker
  Warning  FailedMount  13s (x6 over 29s)  kubelet            MountVolume.SetUp failed for volume "config" : configmap "missing-config" not found
```

kubeletが、`config`ボリュームの準備（手順の3）に失敗したことを示す`FailedMount`が記録されています。そして、イメージの取得（Pulling）から先のイベントは、1つもありません。ボリュームの準備が終わるまで、kubeletはサンドボックスの作成にもコンテナの作成にも進まないのです。

ここで、足りないConfigMapを作ってみます。

```bash
kubectl create configmap missing-config --from-literal=message=hello
```

```
configmap/missing-config created
```

しばらく待ってからPodの様子を見ると、`Running`になっています。

```bash
kubectl get pod broken
```

```
NAME     READY   STATUS    RESTARTS   AGE
broken   1/1     Running   0          2m18s
```

```bash
kubectl describe pod broken
```

```
...
Events:
  Type     Reason       Age                  From               Message
  ----     ------       ----                 ----               -------
  Normal   Scheduled    2m17s                default-scheduler  Successfully assigned default/broken to kind-worker
  Warning  FailedMount  73s (x8 over 2m17s)  kubelet            MountVolume.SetUp failed for volume "config" : configmap "missing-config" not found
  Normal   Pulled       3s                   kubelet            spec.containers{nginx}: Container image "nginx:1.27" already present on machine and can be accessed by the pod
  Normal   Created      3s                   kubelet            spec.containers{nginx}: Container created
  Normal   Started      3s                   kubelet            spec.containers{nginx}: Container started
```

`FailedMount`の`(x8 over 2m17s)`は、同じイベントが2分17秒の間に8回記録されたという意味です。kubeletは、ボリュームの準備に失敗したあとも、あきらめずに試し続けていました。ConfigMapが作られると、次の試みでボリュームの準備が終わり、その先の手順に進みました。失敗が続くと、kubeletは試す間隔を少しずつ延ばしていくので、ConfigMapを作ってからPodが動き出すまでには、数十秒かかることがあります。nginxのイメージはwebのPodのために取得済みだったので、今回は取得せずに済んでいます（`already present on machine`）。失敗しても、次のループで続きから再開する、というReconciliationループの性質が、ここでも表れています。

確かめ終わったら、broken.yamlのPodと、追加したConfigMapは削除しておきます。

```bash
kubectl delete -f broken.yaml
kubectl delete configmap missing-config
```

サンドボックスの作成に失敗したときは、`FailedCreatePodSandBox`というイベントが記録されます。CNIプラグインの準備ができていないノードなどで見かけることがあります。Podが`ContainerCreating`のまま進まないときは、イベントを見れば、どの手順で止まっているのかの手がかりが得られます。

### CRIとコンテナ・ランタイム

ここまで、kubeletがCRIを通じてコンテナ・ランタイムに依頼する、と書いてきました。最後に、kubeletの下にあるレイヤーを整理します。

![kubeletからコンテナまでのレイヤー。kubeletはCRI（Unixソケット経由のgRPC）でcontainerdなどの高レベルランタイムに依頼する。高レベルランタイムはイメージやサンドボックスを管理し、ネットワークの準備をCNIプラグインに任せる。コンテナの起動は、shimを介してruncなどのOCIランタイムに任せる。OCIランタイムは、Linuxカーネルのnamespaceとcgroupを使ってコンテナのプロセスを作る](images/04-cri-layers.svg)

#### CRI: kubeletとコンテナ・ランタイムの約束事

CRI（Container Runtime Interface）は、kubeletとコンテナ・ランタイムの間のインターフェースです。gRPCというRPCの仕組みで定義されていて、kubeletは、ノードのUnixソケット（containerdなら`/run/containerd/containerd.sock`）を通じてコンテナ・ランタイムを呼び出します。

CRIには、大きく2つのサービスがあります。

| サービス | 主な操作 |
|---|---|
| RuntimeService | サンドボックスの作成・停止・削除（`RunPodSandbox`など）、コンテナの作成・起動・停止・削除（`CreateContainer`、`StartContainer`など）、状態の取得、コンテナの中でのコマンドの実行、ポートの転送 |
| ImageService | イメージの取得（`PullImage`）、一覧、削除 |

組み立ての手順の4と5は、CRIの操作に対応しています。サンドボックスの作成は`RunPodSandbox`、イメージの取得は`PullImage`、コンテナの作成と起動は`CreateContainer`と`StartContainer`です。本章の最初に使った`kubectl exec`や`kubectl port-forward`も、kube-apiserverを経由してkubeletに届き、kubeletがCRIを通じてコンテナ・ランタイムに依頼することで実現されています。

kubeletは、CRIの操作を呼び出すだけで、その先でコンテナ・ランタイムがどう動いているかは知りません。本章で使った`crictl`も、kubeletと同じCRIを呼び出すクライアントです。`crictl pods`でサンドボックスとコンテナが別々に一覧されたのは、CRIがサンドボックスとコンテナを別のものとして扱っているからです。

#### 高レベルランタイムとOCIランタイム

一口にコンテナ・ランタイムといっても、実際には役割の異なる2つのレイヤーに分かれています。

- **高レベルランタイム**: kubeletからCRIで依頼を受けて、イメージの取得と保管、サンドボックスとコンテナの管理を行います。CNIプラグインを呼び出してネットワークを準備するのも、このレイヤーです。containerdやCRI-Oがこれにあたります。
- **OCIランタイム（低レベルランタイム）**: 実際にnamespaceとcgroupを作り、コンテナのプロセスを起動します。代表的なものがruncです。

2つのレイヤーの間の約束事を決めているのが、OCI（Open Container Initiative）の仕様です。OCIは、コンテナのイメージの形式（Image Specification）や、コンテナを実行するときの設定の形式（Runtime Specification）を標準として定めています。高レベルランタイムは、イメージを展開したファイルシステムと、namespaceやcgroup、マウントなどの設定を書いたファイル（`config.json`）を用意し、OCIランタイムを呼び出します。OCIランタイムは、その設定どおりにコンテナのプロセスを作ります。

containerdの場合、OCIランタイムとの間にはshimというプロセスが入ります。runcは、コンテナのプロセスを起動したら終了してしまいます。そのあと、コンテナのプロセスを見守り、終了したことをcontainerdに伝えるのがshimの役目です。shimがいるおかげで、containerd自身を再起動しても、動いているコンテナは止まりません。

まとめると、kubeletがPodを作るときの依頼は、次のように伝わっていきます。

1. kubeletが、CRIでcontainerdに依頼する
2. containerdが、イメージやネットワークを準備し、shimを介してruncに依頼する
3. runcが、Linuxカーネルの機能を使って、namespaceとcgroupに囲まれたプロセスを起動する

> [!NOTE]
> かつてのKubernetesは、Dockerを使ってコンテナを動かすのが一般的でした。Dockerは、CRIが作られる前からあったため、kubeletの中にDockerとCRIを仲介するdockershimという部品が組み込まれていました。dockershimはKubernetes 1.24で削除され、現在はCRIに対応したcontainerdやCRI-Oを使うのが一般的です。Dockerで作ったイメージは、OCIの形式に沿っているので、そのまま使えます。

#### RuntimeClass: Podごとにランタイムを選ぶ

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

- ノードの上に「Pod」という名前のプロセスやVMがあるわけではありません。Podの実体は、namespace、cgroup、ノードのディレクトリ、仮想的なネットワークインターフェースを組み合わせた、コンテナの入れ物です。
- ボリュームはPodに対して作られ、ノードのディレクトリとして用意されたものが、各コンテナにマウントされます。ConfigMapとSecretのボリュームの中身は、kubeletが同期し続けます。
- Podのコンテナは、pauseコンテナが保っているnetwork、IPC、UTSのnamespaceを共有します。そのため、同じIPアドレスとホスト名を持ち、`localhost`で通信できます。PodのIPアドレスは、コンテナ・ランタイムから呼び出されたCNIプラグインが割り当てます。
- manifestファイルの`resources`に書いた`limits`は、コンテナとPodのcgroupの設定になります。
- Podは1つのホストのように振る舞います。IPアドレスは1つで、ボリュームはコンテナで共有し、作成と削除の単位になります。ライフサイクルの異なるワークロードは、別のPodに分けます。
- kubeletは、自分のノードに割り当てられたPodをあるべき状態として、受け入れの判断、cgroup、ボリューム、サンドボックス、コンテナの順に組み立てます。サンドボックスとコンテナは、CRIを通じてコンテナ・ランタイムに依頼します。
- CRIの先では、containerdなどの高レベルランタイムと、runcなどのOCIランタイムが役割を分担しています。RuntimeClassを使うと、Podごとにランタイムを選べます。
- クラウドでは、ノードはノードイメージから作られるVMです。ノードを意識しない実行形態でも、Podの性質は変わりません。
