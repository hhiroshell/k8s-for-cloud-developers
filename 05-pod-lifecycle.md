Podのライフサイクル
===

第4章では、Podがノードの上で何によって形づくられているのかを見ました。kubeletは、cgroup、ボリューム、サンドボックスを順に用意し、最後にコンテナを起動します。

しかし、コンテナのプロセスが起動したからといって、アプリがすぐに仕事を始められるわけではありません。設定の読み込みやデータベースへの接続が終わるまで、リクエストを受けられないアプリもあります。終わるときも同じです。処理中のリクエストが残っているのにプロセスを止めれば、そのリクエストは失敗します。

本章では、Podが起動してから消えるまでの間に、kubeletが何をどの順番で行うのかを見ていきます。この流れがわかると、リクエストを落とさずに起動し、終了できるPodを書けるようになります。

まず、Podの一生の全体像を図で示し、実際にPodを動かして図と見比べます。そのあと、図の左から右へと順にたどりながら、それぞれの段階を詳しく見ていきます。


## Podの一生の全体像

### 起動からリクエストを受けるまで

Podが作られてから、リクエストを受けられるようになるまでの流れは、次の図のようになります。時間は左から右へ進みます。

![Podの起動の流れ。配置と組み立てのあと、initコンテナが1つずつ順番に実行され、続いてサイドカーコンテナが起動してそのまま動き続ける。次にアプリのコンテナが起動し、ENTRYPOINTと並行してpostStartフックが実行される。postStartフックが終わるとstartup probeが始まり、成功するとreadiness probeとliveness probeが始まる。readiness probeが成功するとPodはReadyになり、Serviceからリクエストが届き始める。phaseはアプリのコンテナが起動するまでPending、その後Runningになる。Readyはreadiness probeが成功するまでFalse、その後Trueになる](images/05-pod-startup.svg)

1. **配置と組み立て**: ノードが割り当てられ、ボリュームやサンドボックスが用意されます。第4章で見た段階です。
2. **順番に準備**: initコンテナが、1つずつ順番に実行されます。サイドカーコンテナは、この段階で起動し、そのまま動き続けます。
3. **コンテナの起動**: アプリのコンテナが起動します。postStartフックが設定されていれば、並行して実行されます。
4. **起動の確認**: startup probeが、アプリの起動が終わったかどうかを繰り返し確かめます。
5. **状態の確認を続ける**: readiness probeが、リクエストを受けられるかどうかを、liveness probeが、アプリが正常に動いているかどうかを、確かめ続けます。

readiness probeが成功すると、PodはReadyという状態になります。Serviceは、複数のPodにリクエストを振り分けるためのオブジェクトです（第8章で扱います）。Serviceがリクエストを送るのは、ReadyのPodだけです。つまり、Readyになった時点が、Podが仕事を始める時点です。

### 削除の指示から消えるまで

Podを削除するときの流れは、次の図のようになります。

![Podの終了の流れ。削除の指示でdeletionTimestampが設定されると、Serviceの転送先から外す処理と、kubeletの終了処理が並行して始まる。Serviceの転送先から外れる時刻はノードごとに違い、SIGTERMとの前後も決まっていないため、しばらくはリクエストが届くことがある。kubeletはpreStopフックを実行してから、アプリのコンテナにSIGTERMを送る。アプリは処理中のリクエストを終えて自分で終了する。その後、サイドカーコンテナにSIGTERMが送られて終了する。すべて終了するとPodのオブジェクトが消える。terminationGracePeriodSecondsで決まる猶予期間はpreStopフックの時間も含み、既定では30秒。それを過ぎてもまだ動いていればSIGKILLで強制終了される](images/05-pod-termination.svg)

削除の指示を受けると、2つの処理が並行して始まります。

- **Serviceの転送先から外す処理**: 新しいリクエストがPodに届かないようにします。
- **kubeletの終了処理**: preStopフックを実行してから、コンテナにSIGTERMというシグナルを送り、終了するよう伝えます。猶予期間を過ぎてもまだ動いているコンテナは、SIGKILLで強制終了します。

注意したいのは、この2つの処理が、互いを待たずに進むことです。そのため、SIGTERMを受け取ったあとのPodに、新しいリクエストが届くこともあります。本章の後半で、この問題への備え方を説明します。

### Podを動かして確かめる

図のとおりに進むのかを、実際に確かめてみます。次のmanifestファイルは、それぞれの段階で、時刻とメッセージをログに書き出すPodです。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle
spec:
  terminationGracePeriodSeconds: 30
  initContainers:
  - name: init
    image: busybox:1.37
    command:
    - sh
    - -c
    - |
      echo "$(date +%T) init: start"
      sleep 3
      echo "$(date +%T) init: done"
  - name: sidecar
    image: busybox:1.37
    restartPolicy: Always
    command:
    - sh
    - -c
    - |
      trap 'echo "$(date +%T) sidecar: got SIGTERM"; exit 0' TERM
      echo "$(date +%T) sidecar: start"
      while true; do sleep 1; done
  containers:
  - name: app
    image: busybox:1.37
    command:
    - sh
    - -c
    - |
      trap 'echo "$(date +%T) app: got SIGTERM"; sleep 3; echo "$(date +%T) app: exit"; exit 0' TERM
      echo "$(date +%T) app: start"
      mkdir /www
      httpd -p 8080 -h /www
      sleep 8
      echo ok > /www/healthz
      echo "$(date +%T) app: initialized"
      sleep 5
      echo ok > /www/ready
      echo "$(date +%T) app: ready to serve"
      while true; do sleep 1; done
    ports:
    - containerPort: 8080
    lifecycle:
      postStart:
        exec:
          command:
          - sh
          - -c
          - |
            echo "$(date +%T) postStart: start" > /proc/1/fd/1
            sleep 3
            echo "$(date +%T) postStart: done" > /proc/1/fd/1
      preStop:
        exec:
          command:
          - sh
          - -c
          - |
            echo "$(date +%T) preStop: start" > /proc/1/fd/1
            sleep 5
            echo "$(date +%T) preStop: done" > /proc/1/fd/1
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 2
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 2
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 5
```

長いmanifestファイルですが、登場するものは、どれも図にあったものです。

- **init**: 3秒かけて準備をするふりをする、initコンテナです。
- **sidecar**: 何もせずに動き続ける、サイドカーコンテナです。initコンテナと同じ`initContainers`に書き、`restartPolicy: Always`をつけます。
- **app**: アプリのコンテナです。起動してから8秒後に`/healthz`に、さらに5秒後に`/ready`に、HTTPで応答できるようになります。時間のかかる起動処理を再現しています。
- **postStart**と**preStop**: それぞれ3秒、5秒かかる処理を実行します。フックの出力はログに残らないので、コンテナのログに表示されるように、最初のプロセスの標準出力（`/proc/1/fd/1`）に書き込んでいます。

シェルスクリプトの`trap`は、シグナルを受け取ったときに実行する処理を登録するコマンドです。appは、SIGTERMを受け取ると、3秒かけて後片付けをしてから終了します。

このファイルをlifecycle.yamlという名前で保存して適用し、すぐに`-w`（watch）をつけて、Podの変化を見てみます。

```bash
kubectl apply -f lifecycle.yaml
kubectl get pod lifecycle -w
```

```
NAME        READY   STATUS     RESTARTS   AGE
lifecycle   0/2     Init:0/2   0          0s
lifecycle   0/2     Init:0/2   0          1s
lifecycle   0/2     Init:0/2   0          1s
lifecycle   0/2     Init:1/2   0          5s
lifecycle   1/2     PodInitializing   0          5s
lifecycle   1/2     Running           0          8s
lifecycle   1/2     Running           0          14s
lifecycle   2/2     Running           0          18s
```

Podが変化するたびに、行が増えていきます。READY列が`2/2`になったら、Ctrl+Cで止めます。READY列の分母が3ではなく2なのは、実行が終わると役目を終えるinitコンテナは数えず、動き続けるsidecarとappを数えているからです。

次に、ログを見てみます。`--all-containers`は、すべてのコンテナのログを表示するオプション、`--prefix`は、どのコンテナのログかを行の先頭につけるオプションです。コンテナごとのログを時刻の順に並べるため、`sort`に渡しています。

```bash
kubectl logs lifecycle --all-containers --prefix | sort -k 2
```

```
[pod/lifecycle/init] 03:14:52 init: start
[pod/lifecycle/init] 03:14:55 init: done
[pod/lifecycle/app] 03:14:56 app: start
[pod/lifecycle/app] 03:14:56 postStart: start
[pod/lifecycle/sidecar] 03:14:56 sidecar: start
[pod/lifecycle/app] 03:14:59 postStart: done
[pod/lifecycle/app] 03:15:04 app: initialized
[pod/lifecycle/app] 03:15:09 app: ready to serve
```

initの準備が終わってから、sidecarとappが起動しています。秒の単位では同じ時刻に見えますが、起動したのはsidecarが先です。また、appの起動処理とpostStartが、並行して進んでいることもわかります。最後の`ready to serve`のあとにreadiness probeが成功し、READY列が`2/2`になりました。

続いて、Podを削除してみます。終了の様子を見るため、別のターミナルで、`-f`をつけて新しいログを表示し続けておきます。

```bash
kubectl logs -f lifecycle --all-containers --prefix --tail=0
```

元のターミナルで、Podを削除します。

```bash
kubectl delete pod lifecycle
```

ログには、次のように表示されます。

```
[pod/lifecycle/app] 03:16:41 preStop: start
[pod/lifecycle/app] 03:16:46 preStop: done
[pod/lifecycle/app] 03:16:46 app: got SIGTERM
[pod/lifecycle/app] 03:16:49 app: exit
[pod/lifecycle/sidecar] 03:16:50 sidecar: got SIGTERM
```

preStopが終わってからappにSIGTERMが届き、appが終了してからsidecarにSIGTERMが届いています。図のとおりの順番です。

ここからは、それぞれの段階を順に見ていきます。


## Podの状態の読み方

流れを追う前に、Podの状態がどこに、どのように記録されるのかを整理しておきます。Podがうまく動かないときに、どの段階で止まっているのかを見分けるためにも必要な知識です。

### phaseとコンテナの状態

第3章で見たとおり、Podの`status.phase`は、Podがおおまかにどの段階にあるかを表します。

| phase | 意味 |
|---|---|
| `Pending` | Podは作られたが、まだコンテナの準備ができていない。ノードの割り当てを待っている間や、イメージの取得中、initコンテナの実行中も含む |
| `Running` | ノードが決まり、すべてのコンテナが作られた。少なくとも1つのコンテナが、動いているか、起動または再起動の途中にある |
| `Succeeded` | すべてのコンテナが正常に終了し、再起動されない |
| `Failed` | すべてのコンテナが終了し、少なくとも1つが失敗で終わった。再起動されない |
| `Unknown` | ノードと通信できないなどの理由で、状態がわからない |

phaseは、あくまでもPod全体の大まかな要約です。コンテナごとの様子は、`status.containerStatuses`に記録されます。コンテナの状態は、次の3つのいずれかです。

- **Waiting**: 起動を待っている状態です。イメージの取得中や、再起動までの待ち時間などが当てはまります。`reason`に理由が書かれます。
- **Running**: 動いている状態です。postStartフックがある場合は、フックが終わってからこの状態になります。
- **Terminated**: 終了した状態です。終了コードと、開始と終了の時刻が記録されます。

コンテナが再起動すると、1つ前のコンテナの記録が`lastState`に残ります。コンテナが再起動を繰り返しているときに、前回どのように終わったのかを調べる手がかりになります。

### conditions

phaseより細かく、どこまで進んだのかを教えてくれるのが、`status.conditions`です。先ほどのPodが動いているときに、`conditions`を時刻とともに表示すると、次のようになります。

```bash
kubectl get pod lifecycle -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.lastTransitionTime}{"\n"}{end}'
```

```
PodReadyToStartContainers	True	2027-01-01T03:14:52Z
Initialized	True	2027-01-01T03:14:56Z
Ready	True	2027-01-01T03:15:09Z
ContainersReady	True	2027-01-01T03:15:09Z
PodScheduled	True	2027-01-01T03:14:51Z
```

`lastTransitionTime`の順に並べ替えると、起動の流れがそのまま現れます。

| 順番 | type | `"True"`になるとき |
|---|---|---|
| 1 | `PodScheduled` | Podにノードが割り当てられた |
| 2 | `PodReadyToStartContainers` | ボリュームやサンドボックスが用意され、コンテナを起動できるようになった |
| 3 | `Initialized` | initコンテナがすべて完了した |
| 4 | `ContainersReady` | すべてのコンテナの準備ができた |
| 5 | `Ready` | Podがリクエストを受けられる |

どこまでが`"True"`になっているかを見れば、どの段階で止まっているのかがわかります。最後の`ContainersReady`と`Ready`は、多くの場合、同時に変わります。この2つが分かれている理由は、Readiness Gateのところで説明します。

### STATUS列はphaseではない

`kubectl get pods`のSTATUS列には、`Init:0/2`、`PodInitializing`、`Terminating`、`CrashLoopBackOff`など、phaseの一覧にはない値が表示されます。STATUS列は、`kubectl get pods`で読みやすいように、phase、コンテナの状態、`metadata.deletionTimestamp`などから組み立てた表示用の値だからです。

| STATUS列 | 実際の状態 |
|---|---|
| `Init:1/2` | phaseは`Pending`。2つのうち1つのinitコンテナが完了している |
| `PodInitializing` | phaseは`Pending`。initコンテナが完了し、アプリのコンテナの起動を待っている |
| `CrashLoopBackOff` | phaseは多くの場合`Running`。コンテナが終了を繰り返し、次の再起動を待っている |
| `Terminating` | phaseは`Running`などのまま。削除の指示を受けて、終了処理をしている |

STATUS列は、人がひと目で様子をつかむための表示です。スクリプトやプログラムから状態を判断するときは、STATUS列の文字列ではなく、`conditions`やコンテナの状態を使います。


## コンテナが起動する順番

### initコンテナ

initコンテナは、アプリのコンテナより先に実行されるコンテナです。Podの`spec.initContainers`に書きます。設定ファイルの生成、ボリュームへのデータの取得、依存するサービスが使えるようになるまでの待ち合わせなど、アプリが起動する前に済ませておきたい処理に使います。

initコンテナは、書いた順に1つずつ実行され、前のコンテナが正常に終了してから、次のコンテナが始まります。すべて終わるまで、アプリのコンテナは起動しません。アプリとは別のイメージを使えるので、準備にしか使わないツールを、アプリのイメージに入れずに済みます。準備した結果は、第4章で見た`emptyDir`などのボリュームを通じて、アプリのコンテナに渡します。

initコンテナが失敗すると、kubeletは、成功するまで実行し直します（Podの`restartPolicy`が`Never`の場合は、Podが失敗で終わります）。わざと失敗するinitコンテナのあるPodで、確かめてみます。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-fail
spec:
  initContainers:
  - name: init
    image: busybox:1.37
    command: ["sh", "-c", "exit 1"]
  containers:
  - name: nginx
    image: nginx:1.27
```

このファイルをinit-fail.yamlという名前で保存して適用し、しばらく待ってから様子を見ます。

```bash
kubectl apply -f init-fail.yaml
kubectl get pod init-fail
```

```
NAME        READY   STATUS       RESTARTS      AGE
init-fail   0/1     Init:Error   4 (69s ago)   108s
```

2分近くたっても、nginxは起動していません。RESTARTS列から、initコンテナが4回実行し直されたことがわかります。

initコンテナは、失敗すれば何度も実行されますし、Podが作り直されたときにも実行されます。何度実行しても同じ結果になるように、つまり冪等に書いておく必要があります。

### サイドカーコンテナ

第4章で、メインのアプリを補助するコンテナをサイドカーと呼ぶと説明しました。ログを集めるエージェントや、通信を中継するプロキシなどです。

サイドカーは、`containers`にアプリのコンテナと並べて書くこともできます。しかし、この書き方には、順番の問題があります。

- アプリが起動したときに、プロキシがまだ起動しておらず、通信に失敗することがある
- Podが終了するときに、プロキシが先に終了してしまい、アプリが処理の途中で通信できなくなることがある
- 処理が終わると終了するPod（Jobなど）で、アプリが終わってもサイドカーが動き続け、Podがいつまでも完了しない

これらを解決するのが、`initContainers`に`restartPolicy: Always`をつけて書く、サイドカーコンテナです。Kubernetes 1.29から既定で使えるようになり、1.33で正式な機能（stable）になりました。ネイティブサイドカーと呼ばれることもあります。

```yaml
  initContainers:
  - name: sidecar
    image: busybox:1.37
    restartPolicy: Always
```

initコンテナと同じ場所に書きますが、終了するのを待たずに次へ進み、そのまま動き続けます。startup probeを設定した場合は、それが成功してから次へ進みます。これによって、次の順番が守られます。

- **起動**: サイドカーが起動してから、アプリのコンテナが起動する
- **終了**: アプリのコンテナがすべて終了してから、サイドカーが終了する
- **完了**: アプリのコンテナがすべて終了すれば、サイドカーが動いていてもPodは完了する

`restartPolicy: Always`という書き方は、サイドカーが途中で終了したら、Podの`restartPolicy`に関係なく再起動することも表しています。

### postStartフック

コンテナには、決まったタイミングで処理を実行するライフサイクルフックを設定できます。起動時に実行されるのがpostStartフック、終了時に実行されるのがpreStopフックです。preStopフックは、Podの終了のところで説明します。

postStartフックは、コンテナが作られた直後に実行されます。名前からは、アプリが起動し終わったあとに実行されるように思えますが、そうではありません。コンテナのENTRYPOINT（最初のプロセス）と並行して実行され、どちらが先に進むかは保証されません。先ほどのログでも、`app: start`と`postStart: start`が同じ時刻に記録されていました。

postStartフックには、次の性質があります。

- **終わるまで、コンテナはRunningの状態にならない**。先ほどの`kubectl get pod -w`で、STATUSが`Running`になったのは、コンテナが起動してから3秒後、postStartが終わってからでした。startup probeなどのProbeが始まるのも、postStartフックが終わったあとです。
- **失敗すると、コンテナが停止される**。停止されたコンテナは、`restartPolicy`に従って再起動します。

失敗したときの様子を見てみます。次のPodのpostStartフックは、必ず失敗します。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: poststart-fail
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    lifecycle:
      postStart:
        exec:
          command: ["sh", "-c", "exit 1"]
```

このファイルをpoststart-fail.yamlという名前で保存して適用し、イベントを見てみます。

```bash
kubectl apply -f poststart-fail.yaml
kubectl describe pod poststart-fail
```

```
...
Events:
  Type     Reason               Age   From               Message
  ----     ------               ----  ----               -------
  Normal   Scheduled            20s   default-scheduler  Successfully assigned default/poststart-fail to kind-worker
  Normal   Pulled               20s   kubelet            spec.containers{nginx}: Container image "nginx:1.27" already present on machine and can be accessed by the pod
  Normal   Created              19s   kubelet            spec.containers{nginx}: Container created
  Normal   Started              19s   kubelet            spec.containers{nginx}: Container started
  Warning  FailedPostStartHook  19s   kubelet            spec.containers{nginx}: PostStartHook failed
  Normal   Killing              19s   kubelet            spec.containers{nginx}: FailedPostStartHook
```

nginxそのものには問題がないのに、フックが失敗したためにコンテナが止められています。フックの出力はコンテナのログに残らないので、原因を調べるときは、このようにイベントを確認します。

### 準備の処理をどこに書くか

ここまでで、起動時に処理を実行できる場所が3つ出てきました。使い分けをまとめると、次のようになります。

| 書く場所 | 実行されるタイミング | 向いている処理 |
|---|---|---|
| initコンテナ | アプリのコンテナが起動する前。終わるまでアプリは起動しない | アプリの起動前に必ず済ませたい準備、別のイメージのツールを使う準備 |
| ENTRYPOINT（アプリ自身） | アプリのプロセスの中。順番を自由に決められる | 設定の読み込み、接続の確立、キャッシュの準備 |
| postStartフック | ENTRYPOINTと並行。順番は保証されない | 起動したことを外部に知らせるなど、アプリの起動と順番が関係しない処理 |

アプリが使う前に終わっていなければならない準備を、postStartフックに書いてはいけません。準備が終わる前に、アプリが動き始めるかもしれないからです。迷ったときは、initコンテナかENTRYPOINTを選びます。

ENTRYPOINTで時間のかかる準備をする場合は、準備が終わるまでリクエストが届かないように、次に説明するProbeと組み合わせます。

### 書いた覚えのないサイドカー

クラスターによっては、作ったPodに、manifestファイルに書いていないコンテナが加わっていることがあります。たとえば、サービスメッシュのIstioを使っているクラスターでは、コンテナを1つだけ書いたPodなのに、READY列が`2/2`になることがあります。通信を中継するプロキシのサイドカーが、自動で追加されているのです。

Deploymentのコントローラーやkubeletが、コンテナを追加しているわけではありません。Podがkube-apiserverに保存される前に、内容を書き換える仕組みが働いています。この仕組みは、第12章で説明します。ここでは、実際に動いているPodの内容は、自分が書いたmanifestファイルと同じとは限らない、ということを覚えておいてください。`kubectl get pod Pod名 -o yaml`で、実際の内容を確かめられます。


## Probe: アプリの状態を確かめる

コンテナのプロセスが動いていても、アプリが仕事をできる状態とは限りません。まだ起動処理の途中かもしれませんし、デッドロックに陥って応答しなくなっているかもしれません。外から見えるのはプロセスが動いているかどうかだけなので、kubeletは、アプリに直接尋ねて確かめます。この仕組みをProbe（プローブ）と呼びます。

### kubeletが定期的に確かめる

Probeを実行するのは、Podが動いているノードのkubeletです。確かめる方法は4つあり、Probeごとに1つを選びます。

| 方法 | 確かめ方 | 成功の条件 |
|---|---|---|
| `httpGet` | PodのIPアドレスに、HTTPのGETリクエストを送る | 応答のステータスコードが200以上400未満 |
| `tcpSocket` | PodのIPアドレスの指定したポートに、TCPで接続する | 接続できる |
| `grpc` | gRPCのヘルスチェック用のAPIを呼び出す | `SERVING`が返る |
| `exec` | コンテナの中でコマンドを実行する | 終了コードが0 |

どの方法でも、次の項目で、間隔や回数を調整できます。

| 項目 | 意味 | 既定値 |
|---|---|---|
| `initialDelaySeconds` | コンテナが起動してから、最初に確かめるまでの秒数 | 0 |
| `periodSeconds` | 確かめる間隔の秒数 | 10 |
| `timeoutSeconds` | 応答を待つ秒数 | 1 |
| `failureThreshold` | 何回続けて失敗したら、失敗とみなすか | 3 |
| `successThreshold` | 何回続けて成功したら、成功とみなすか | 1 |

`exec`は、確かめるたびにコンテナの中でプロセスを作るので、間隔を短くしたりPodの数が増えたりすると、ノードの負荷になります。アプリがHTTPやgRPCで応答できるなら、そちらを使うほうが軽く済みます。

Probeには3つの種類があります。確かめ方は同じですが、結果をもとにkubeletが取る行動が違います。

| 種類 | 確かめること | 失敗したとき |
|---|---|---|
| startup probe | 起動が終わったか | コンテナを停止して再起動する |
| readiness probe | リクエストを受けられるか | PodをReadyでなくする。コンテナは止めない |
| liveness probe | 正常に動いているか | コンテナを停止して再起動する |

### startup probe

startup probeは、アプリの起動が終わったかどうかを確かめます。成功するまで、readiness probeとliveness probeは始まりません。一度成功すると、そのコンテナでは、もう実行されません。

startup probeがないと、起動に時間のかかるアプリで困ったことが起きます。起動処理の途中でliveness probeが失敗し、コンテナが再起動され、また最初から起動処理が始まる、という繰り返しになるのです。startup probeを使えば、起動中はじっくり待ち、起動が終わったあとは短い間隔で異常に気づく、という設定ができます。

lifecycleのPodでは、`periodSeconds: 2`、`failureThreshold: 30`としたので、最大で約60秒（2秒×30回）、起動を待ちます。この時間を過ぎても成功しなければ、kubeletは起動に失敗したとみなして、コンテナを再起動します。

### readiness probeとReady

readiness probeは、リクエストを受けられる状態かどうかを確かめます。失敗しても、コンテナは再起動されません。代わりに、PodがReadyでなくなり、Serviceの転送先から外されます。再び成功すれば、転送先に戻ります。readiness probeは、起動のときだけでなく、コンテナが動いている間ずっと実行されます。一時的に過負荷になったPodを、回復するまで休ませるような使い方もできます。

readiness probeを設定していないコンテナは、起動した時点で準備ができたとみなされます。起動処理の途中でもリクエストが届いてしまうので、Serviceを通してリクエストを受けるアプリでは、readiness probeを設定しておくべきです。

Readyは、Serviceのほかにも使われています。第2章で見たローリングアップデートでは、Deploymentは、新しいPodがReadyになるのを待ちながら、古いPodを減らしていきます。readiness probeがなければ、まだリクエストを受けられない新しいPodがReadyとみなされ、動いていた古いPodが先に消されてしまいます。

### Readiness Gate

PodがReadyになるのは、すべてのコンテナの準備ができたとき、つまり`ContainersReady`が`"True"`になったときです。ただし、それだけでは足りない場合があります。

たとえば、クラウドのロードバランサーが、Podに直接リクエストを送る構成を考えます。コンテナの準備ができていても、ロードバランサーへの登録が終わっていなければ、リクエストは届きません。登録が終わったかどうかは、kubeletがコンテナに尋ねてもわかりません。

そこで使うのが、Readiness Gateです。Podの`spec.readinessGates`に独自の条件を書いておくと、その条件も`"True"`になるまで、PodはReadyになりません。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gate
spec:
  readinessGates:
  - conditionType: example.com/registered
  containers:
  - name: nginx
    image: nginx:1.27
```

このファイルをgate.yamlという名前で保存し、適用して、様子を見てみます。

```bash
kubectl apply -f gate.yaml
kubectl get pod gate -o wide
```

```
NAME   READY   STATUS    RESTARTS   AGE    IP           NODE          NOMINATED NODE   READINESS GATES
gate   1/1     Running   0          108s   10.244.1.4   kind-worker   <none>           0/1
```

READY列は`1/1`です。一見、準備ができているように見えますが、右端のREADINESS GATES列は`0/1`です。READY列は準備のできたコンテナの数を表していて、PodがReadyかどうかを表しているわけではありません。`conditions`を見てみます。

```bash
kubectl get pod gate -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

```
PodReadyToStartContainers	True		
Initialized	True		
Ready	False	ReadinessGatesNotReady	corresponding condition of pod readiness gate "example.com/registered" does not exist.
ContainersReady	True		
PodScheduled	True		
```

`ContainersReady`は`True`ですが、`Ready`は`False`です。`example.com/registered`という条件が、まだ書き込まれていないためです。

実際の構成では、この条件はコントローラーが書き込みます。ここでは、代わりに手で書き込んでみます。`--subresource=status`は、オブジェクトの`status`を書き換えることを指定するオプションです。

```bash
kubectl patch pod gate --subresource=status -p '{"status":{"conditions":[{"type":"example.com/registered","status":"True"}]}}'
```

```
pod/gate patched
```

もう一度`conditions`を見ると、`Ready`も`True`になっています。

```
example.com/registered	True
PodReadyToStartContainers	True
Initialized	True
Ready	True
ContainersReady	True
PodScheduled	True
```

第3章で、`conditions`は状態を観点ごとに記録したリストだと説明しました。Readiness Gateは、その記録にほかのコントローラーが項目を足し、kubeletがそれを参照する、という形で、外部の仕組みをPodの起動の流れに組み込んでいます。

> [!TIP]
> **拡張ポイント: Readiness Gate**
> - 付け足せるもの: PodをReadyとみなす条件。クラウドのロードバランサーへの登録の完了など、Podの外の状態を条件にできます。
> - インターフェース: Podの`spec.readinessGates`に条件の名前を書き、外部のコントローラーが`status.conditions`に結果を書き込みます。
> - ロードバランサーと組み合わせた例は第9章で、拡張ポイントの全体像は第16章で扱います。

### liveness probe

liveness probeは、アプリが正常に動いているかどうかを確かめます。失敗すると、kubeletはコンテナを停止し、`restartPolicy`に従って再起動します。デッドロックのように、プロセスは動いているのに先へ進めなくなり、再起動しなければ直らない状態から立ち直るための仕組みです。

readiness probeとliveness probeが失敗したときの様子を見てみます。lifecycle.yamlのPodを作り直し、READY列が`2/2`になるまで待ってから、appのコンテナの中で動いているWebサーバー（httpd）だけを止めます。

```bash
kubectl apply -f lifecycle.yaml
kubectl wait --for=condition=Ready pod/lifecycle
kubectl exec lifecycle -c app -- killall httpd
kubectl get pod lifecycle -w
```

```
NAME        READY   STATUS    RESTARTS   AGE
lifecycle   2/2     Running   0          71s
lifecycle   1/2     Running   0          76s
lifecycle   1/2     Running   1 (3s ago)   97s
lifecycle   1/2     Running   1 (4s ago)   98s
lifecycle   1/2     Running   1 (8s ago)   102s
lifecycle   2/2     Running   1 (14s ago)   108s
```

コンテナの最初のプロセスはシェルなので、httpdが止まっても、コンテナそのものは動き続けています。Probeがなければ、誰もこの異常に気づきません。

まず、2秒ごとに確かめているreadiness probeが3回続けて失敗し、READY列が`1/2`になりました。この時点で、Podは新しいリクエストを受けなくなります。次に、5秒ごとに確かめているliveness probeが3回続けて失敗し、コンテナが再起動しました（RESTARTS列が`1`）。再起動したコンテナは、起動の流れを改めてたどり、`2/2`に戻っています。

イベントにも、失敗の理由が記録されています（一部の行を省略しています）。

```bash
kubectl describe pod lifecycle
```

```
...
Events:
  Type     Reason     Age                 From               Message
  ----     ------     ----                ----               -------
  ...
  Warning  Unhealthy  35s (x3 over 45s)   kubelet            spec.containers{app}: Liveness probe failed: Get "http://10.244.1.10:8080/healthz": dial tcp 10.244.1.10:8080: connect: connection refused
  Normal   Killing    35s                 kubelet            spec.containers{app}: Container app failed liveness probe, will be restarted
  Warning  Unhealthy  27s (x13 over 48s)  kubelet            spec.containers{app}: Readiness probe failed: Get "http://10.244.1.10:8080/ready": dial tcp 10.244.1.10:8080: connect: connection refused
  ...
```

再起動する前のコンテナのログは、`--previous`をつけると見られます。

```bash
kubectl logs lifecycle -c app --previous
```

```
...
03:16:56 app: ready to serve
03:18:04 preStop: start
03:18:09 preStop: done
03:18:10 app: got SIGTERM
03:18:13 app: exit
```

liveness probeの失敗でコンテナを止めるときも、kubeletは、preStopフックの実行とSIGTERMの送信という、終了の手順を踏んでいることがわかります。

### Probeの設計で気をつけること

Probeは、設定を誤ると、かえって障害を広げることがあります。特にliveness probeは、正常なコンテナまで再起動してしまうおそれがあるので、慎重に設計します。

- **liveness probeで、外部の依存先を確かめない**: たとえば、liveness probeの処理の中でデータベースへの接続を確かめていると、データベースが一時的に止まっただけで、すべてのPodが一斉に再起動します。再起動してもデータベースは直りませんし、データベースが復旧したときには、アプリも起動の途中です。liveness probeで確かめるのは、再起動すれば直る、そのコンテナ自身の異常に限ります。
- **readiness probeで依存先を確かめるときも、影響を考える**: すべてのPodが同じデータベースに依存していると、データベースの停止で、すべてのPodが同時にServiceから外れます。エラーの画面を返すこともできなくなるので、依存先がなくても一部の機能を提供できるアプリでは、確かめないほうがよいこともあります。
- **liveness probeには、余裕を持たせる**: 負荷が高いときやガベージコレクションの間は、応答が遅れることがあります。`timeoutSeconds`の既定値は1秒と短めです。負荷が高いときに再起動が起きると、残りのPodの負荷がさらに高まり、再起動が連鎖します。`failureThreshold`や`timeoutSeconds`に余裕を持たせ、readiness probeが先に失敗するようにしておきます。
- **liveness probeが本当に必要かを考える**: 異常が起きたらプロセスが自分で終了するアプリなら、liveness probeがなくても、次に説明する仕組みで再起動されます。

迷ったら、まずreadiness probeを設定し、起動に時間がかかるならstartup probeを足します。liveness probeは、再起動で直る異常があるとわかっているときに加えます。


## コンテナの再起動

### restartPolicy

コンテナが終了したとき、kubeletがどうするかは、Podの`spec.restartPolicy`で決まります。

| restartPolicy | 正常に終了したとき | 失敗したとき | 主な用途 |
|---|---|---|---|
| `Always`（既定） | 再起動する | 再起動する | Webアプリなど、動き続けるアプリ。DeploymentのPodは、これしか選べない |
| `OnFailure` | 再起動しない | 再起動する | 終わりのある処理（Jobなど） |
| `Never` | 再起動しない | 再起動しない | 失敗しても、同じPodでやり直したくない処理 |

正常に終了したか失敗したかは、プロセスの終了コードで判断します。0なら正常、それ以外なら失敗です。

> [!NOTE]
> Kubernetes 1.35からは、コンテナごとに再起動の条件を設定することもできます（ベータ）。コンテナの`restartPolicy`と`restartPolicyRules`に、特定の終了コードのときだけ再起動する、といったルールを書きます。

### CrashLoopBackOff

起動してもすぐに終了してしまうコンテナは、どうなるでしょうか。データベースに接続できずに終了するアプリを模したPodで、確かめてみます。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash
spec:
  containers:
  - name: app
    image: busybox:1.37
    command: ["sh", "-c", "echo 'cannot connect to database'; exit 1"]
```

このファイルをcrash.yamlという名前で保存し、適用して、変化を見ます。

```bash
kubectl apply -f crash.yaml
kubectl get pod crash -w
```

```
NAME    READY   STATUS    RESTARTS   AGE
crash   0/1     Pending   0          0s
crash   0/1     ContainerCreating   0          0s
crash   0/1     ContainerCreating   0          0s
crash   1/1     Running             0          1s
crash   0/1     Error               0          2s
crash   1/1     Running             1 (1s ago)   2s
crash   0/1     Error               1 (2s ago)   3s
crash   0/1     CrashLoopBackOff    1 (15s ago)   17s
crash   1/1     Running             2 (15s ago)   17s
crash   0/1     Error               2 (16s ago)   18s
crash   0/1     CrashLoopBackOff    2 (24s ago)   41s
crash   1/1     Running             3 (24s ago)   41s
crash   0/1     Error               3 (25s ago)   42s
```

最初の再起動はすぐに行われていますが、次の再起動までは約15秒、その次までは約24秒と、間隔が延びています。kubeletは、失敗を繰り返すコンテナを、10秒、20秒、40秒と、待ち時間を倍に延ばしながら再起動します。待ち時間は最大で5分です。コンテナが10分間問題なく動き続けると、待ち時間は元に戻ります。無駄な再起動でノードに負荷をかけないための仕組みで、`CrashLoopBackOff`は、この待ち時間に入っていることを表します。STATUS列が`Error`と`CrashLoopBackOff`のどちらになるかは、見るタイミングによって変わりますが、意味は同じです。

`CrashLoopBackOff`は、エラーの原因ではなく、コンテナが終了を繰り返しているという結果を表しています。原因は、コンテナのログを見て調べます。

```bash
kubectl logs crash
```

```
cannot connect to database
```

ログに何も出ていないときは、`kubectl describe pod`で、終了コードと`Reason`を確かめます。

```
...
    State:          Terminated
      Reason:       Error
      Exit Code:    1
...
    Restart Count:  3
...
```

待ち時間があっても、kubeletは再起動をあきらめません。データベースが復旧すれば、次の再起動でアプリは動き出します。失敗しても試し続けて、あるべき状態に近づけようとする、Reconciliationループの性質の表れです。

### コンテナの再起動とPodの作り直し

ここまで見てきた再起動は、Podの中のコンテナを作り直すもので、Podそのものは変わりません。先ほどのliveness probeの例で、再起動の前後にPodのuidとIPアドレスを表示すると、どちらも同じ値になります。

```bash
kubectl get pod lifecycle -o jsonpath='{.metadata.uid} {.status.podIP}{"\n"}'
```

```
0ea954f9-7220-464e-a1e8-e35f39101f85 10.244.1.10
```

一方、第2章で見たReplicaSetは、Podが足りなくなると、新しいPodを作ります。この2つは、よく似ていますが、別のReconciliationループの働きです。

| | コンテナの再起動 | Podの作り直し |
|---|---|---|
| 行うもの | そのノードのkubelet | ReplicaSetなどのコントローラー |
| きっかけ | コンテナが終了した、liveness probeが失敗した | Podが削除された、失敗で終わった |
| あるべき状態 | Podの`spec`のとおりにコンテナが動いている | 決まった数のPodがある |
| Podの名前、uid、IPアドレス | 変わらない | 新しくなる |
| ノード | 変わらない | 別のノードになることがある |
| `emptyDir`の中身 | 残る | 失われる |
| initコンテナ | 実行し直されない | 最初から実行される |

Podは、一度ノードが割り当てられると、ほかのノードに移ることはありません。ノードが壊れたときに別のノードでアプリが動き出すのは、Podが引っ越したのではなく、コントローラーが新しいPodを作ったからです。直接作ったPodには、作り直してくれるコントローラーがいません。本章では説明のためにPodを直接作っていますが、実際のアプリでは、Deploymentなどを使います。


## Podの終了

### 終了のきっかけ

Podが終了するきっかけは、`kubectl delete`だけではありません。ローリングアップデートで古いPodが減らされるとき、スケールインするとき、メンテナンスのためにノードからPodを退避させるときにも、Podは削除されます。Kubernetesでは、Podは日常的に作られ、消えていくものです。

ここでは、1つのPodが削除されるときの手順を見ていきます。Podが止まるさまざまな状況と、それぞれへの備え方は、第7章で整理します。

### 削除は「あるべき状態」の変更

`kubectl delete`を実行しても、Podのオブジェクトは、すぐには消えません。先ほどのlifecycleのPodを削除して、終了処理の途中の様子を見てみます。`--wait=false`は、削除が終わるのを待たずにコマンドを終えるオプションです。

```bash
kubectl delete pod lifecycle --wait=false
kubectl get pod lifecycle
```

```
pod "lifecycle" deleted from default namespace
NAME        READY   STATUS        RESTARTS        AGE
lifecycle   2/2     Terminating   1 (6m20s ago)   7m54s
```

STATUSは`Terminating`ですが、コンテナはまだ2つとも動いています。このとき、Podの`metadata`には、次の2つのフィールドが加わっています。

```bash
kubectl get pod lifecycle -o jsonpath='{.metadata.deletionTimestamp}{"\n"}{.metadata.deletionGracePeriodSeconds}{"\n"}'
```

```
2027-01-01T03:25:03Z
30
```

削除のリクエストを受けたkube-apiserverは、オブジェクトを消す代わりに、`deletionTimestamp`を設定します。この例で削除を指示したのは03:24:33で、`deletionTimestamp`は、その30秒後の03:25:03です。「この時刻までに終了しているべき」という期限を表しています。

`deletionTimestamp`が設定されたPodは、終了しているべきPodです。つまり、削除の指示とは、Podのあるべき状態を「動いている」から「なくなっている」に変えることです。第4章で見たとおり、kubeletは、自分のノードに割り当てられたPodの変更の通知を受け取ります。通知を受けたkubeletは、あるべき状態に合わせるために、コンテナの終了に取りかかります。すべてのコンテナが終了すると、kubeletがそのことをkube-apiserverに伝え、そこで初めて、Podのオブジェクトが消えます。

作るときも消すときも、オブジェクトに書かれたあるべき状態を見て、それぞれの担当が実際の状態を合わせていく、という形は同じです。

> [!NOTE]
> 削除のリクエストで`deletionTimestamp`を設定し、後片付けが済んでからオブジェクトを消す、という仕組みは、Pod以外のオブジェクトでも使われています。独自のコントローラーが後片付けをするときに使うFinalizerについては、第17章で扱います。

### SIGTERM、猶予期間、SIGKILL

kubeletは、次の順番でコンテナを終了させます。

1. preStopフックが設定されていれば、実行して、終わるのを待つ
2. コンテナの最初のプロセスに、SIGTERMを送る
3. 猶予期間を過ぎても動いていれば、SIGKILLで強制終了する

SIGTERMは、プロセスに終了を求めるシグナルです。受け取ったプロセスは、自分で後片付けをしてから終了できます。SIGKILLは、プロセスを強制的に終わらせるシグナルで、プロセス側で受け取って処理することはできません。

Webアプリなら、SIGTERMを受け取ったときに、次のことを行うのが基本です。このような終わり方を、グレースフルシャットダウンと呼びます。

1. 新しい接続の受け付けをやめる
2. 処理中のリクエストを最後まで処理する
3. データベースなどへの接続を閉じて、終了する

多くのWebフレームワークには、グレースフルシャットダウンの機能があります。自分で作り込む前に、使っているフレームワークの機能と、その設定を確かめてみてください。

猶予期間の長さは、Podの`spec.terminationGracePeriodSeconds`で設定します。既定値は30秒です。猶予期間は、SIGTERMを送ってからではなく、削除の指示から数え始めるので、preStopフックにかかる時間も含まれます。たとえば、preStopフックに10秒、アプリの後片付けに最大で40秒かかるなら、50秒より長く設定します。

猶予期間は、あくまでも上限です。コンテナが早く終了すれば、その時点で次に進みます。lifecycleのPodも、猶予期間は30秒ですが、約10秒で消えました。長めに設定しても、普段の終了が遅くなるわけではありません。

### アプリがSIGTERMを受け取れない場合

アプリにSIGTERMの処理を書いたのに、終了に毎回30秒かかる、ということがあります。よくある原因は、コンテナの最初のプロセスが、アプリではなくシェルになっていることです。

次の2つのPodは、どちらもメッセージを出してからnginxを起動しますが、signal-execのほうは`exec`をつけています。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: signal-shell
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    command: ["sh", "-c", "echo starting; nginx -g 'daemon off;'; echo finished"]
---
apiVersion: v1
kind: Pod
metadata:
  name: signal-exec
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    command: ["sh", "-c", "echo starting; exec nginx -g 'daemon off;'"]
```

このファイルをsignal.yamlという名前で保存して適用し、それぞれのコンテナの最初のプロセス（プロセスIDが1のプロセス、PID 1）を表示します。

```bash
kubectl apply -f signal.yaml
kubectl exec signal-shell -- sh -c "tr '\0' ' ' < /proc/1/cmdline"
kubectl exec signal-exec -- sh -c "tr '\0' ' ' < /proc/1/cmdline"
```

```
sh -c echo starting; nginx -g 'daemon off;'; echo finished
nginx: master process nginx -g daemon off;
```

signal-shellのPID 1はシェルで、nginxはその子プロセスです。signal-execでは、`exec`によってシェルがnginxに置き換わり、nginxがPID 1になっています。この2つを削除して、かかる時間を比べます。

```bash
time kubectl delete pod signal-shell
```

```
pod "signal-shell" deleted from default namespace

real	0m31.074s
...
```

```bash
time kubectl delete pod signal-exec
```

```
pod "signal-exec" deleted from default namespace

real	0m0.996s
...
```

signal-shellは、猶予期間の30秒を使い切って、SIGKILLで強制終了されました。終了のシグナルが送られるのは、PID 1だけです。シェルは、受け取ったシグナルを子プロセスに転送しないので、nginxには何も伝わりません。さらに、Linuxでは、PID 1のプロセスは特別扱いされていて、シグナルを受け取ったときの処理を自分で登録していなければ、SIGTERMを受け取っても終了しません。そのため、シェルも終了せず、猶予期間が過ぎるまで待つことになります。この間に処理していたリクエストは、途中で切れてしまいます。

対策は、アプリをPID 1で動かすことです。

- 起動用のシェルスクリプトを使うときは、最後に`exec`をつけてアプリを起動する
- Dockerfileの`CMD`や`ENTRYPOINT`は、`CMD ["app", "--port", "8080"]`のように、配列の形で書く。`CMD app --port 8080`のように書くと、シェルを通して起動される

アプリそのものがPID 1で動いていても、SIGTERMを受け取ったときの処理を登録していなければ、同じように終了しません。猶予期間を使い切っているPodがあったら、PID 1が何かと、アプリがSIGTERMを処理しているかを確かめます。

> [!NOTE]
> 送られるシグナルは、イメージの設定（Dockerfileの`STOPSIGNAL`）で変えられます。たとえば、nginxの公式イメージは、SIGQUITを指定しています。nginxは、SIGTERMを受け取るとすぐに終了し、SIGQUITを受け取ると処理中のリクエストを終えてから終了するためです。Kubernetes 1.38からは、Podのmanifestファイルの`lifecycle.stopSignal`でも指定できます（ベータ）。

### preStopフックと、Serviceから外れるタイミング

アプリがグレースフルシャットダウンをきちんと行っていても、Podの終了時にリクエストが失敗することがあります。原因は、全体像の図で見た、2つの処理が並行して進むことにあります。

Podに`deletionTimestamp`が設定されると、kubeletが終了処理を始めるのと同時に、Serviceの転送先からPodを外す処理も始まります。転送先の情報は、クラスターのすべてのノードに伝わり、それぞれのノードで反映されます。ノードの数だけ反映する場所があるので、すべてに行き渡るまでには、少し時間がかかります。一方、kubeletは、その完了を待たずにSIGTERMを送ります。

その結果、アプリが新しい接続の受け付けをやめたあとに、まだ転送先の情報が古いノードから、リクエストが届くことがあります。

これを防ぐためによく使われるのが、preStopフックで数秒待つ方法です。kubeletは、preStopフックが終わるまでSIGTERMを送りません。その間、アプリはいつもどおりリクエストを処理し続けます。転送先から外れるのを待ってから、SIGTERMを受け取るわけです。

```yaml
    lifecycle:
      preStop:
        sleep:
          seconds: 5
```

`sleep`は、指定した秒数だけ待つフックです。Kubernetes 1.34で正式な機能になりました。コンテナの中で`sleep`コマンドを実行する方法と違い、シェルやコマンドの入っていない最小限のイメージでも使えます。

何秒待てばよいかは、クラスターの規模や、Serviceの手前にあるロードバランサーの設定によって変わります。ロードバランサーが転送先を外すのに、数十秒かかることもあります。待つ時間を延ばすときは、`terminationGracePeriodSeconds`も合わせて延ばします。

Serviceの転送先が、どのようにすべてのノードに伝わるのかは、第8章で詳しく見ます。

### サイドカーが終了する順番

サイドカーコンテナのあるPodでは、アプリのコンテナがすべて終了してから、サイドカーにSIGTERMが送られます。サイドカーが複数あるときは、manifestファイルに書いた順番と逆の順に、1つずつ終了します。通信を中継するプロキシやログを集めるエージェントは、アプリが最後の仕事を終えるまで動いていてくれます。

ただし、猶予期間はPod全体で1つです。アプリの終了に時間がかかると、サイドカーに残される時間は短くなります。猶予期間を使い切ると、残っているコンテナは、サイドカーも含めて強制終了されます。サイドカーの終了にかかる時間も見込んで、`terminationGracePeriodSeconds`を決めておきます。

確かめ終わったら、本章で作ったPodを削除しておきます。

```bash
kubectl delete pod lifecycle init-fail poststart-fail gate crash --ignore-not-found
```


## クラウドではどうなっているか

ここまで見てきた終了の手順は、Podを削除する時間の余裕があることが前提でした。クラウドでは、ノードのVMそのものが、短い予告のあとに止められることがあります。

### スポットインスタンスの中断

多くのクラウドは、余っている計算資源を安く使えるVMを提供しています。AWSのスポットインスタンス、Google CloudのSpot VM、AzureのSpot Virtual Machinesです。大幅に安い代わりに、クラウド側の都合で、いつでも中断されます。中断の前には予告がありますが、猶予は短く、本書の執筆時点では次のとおりです。

| クラウド | 予告から中断までの目安 |
|---|---|
| AWS | 2分 |
| Google Cloud | 最大30秒 |
| Azure | 30秒以上 |

本章で見た猶予期間の既定値は、30秒でした。Podに`terminationGracePeriodSeconds: 300`と書いてあっても、VMが30秒で止まれば、そこでおしまいです。Podの設定は、ノードのVMの寿命を延ばせません。

### ノードの停止をPodの終了処理につなげる

中断の予告を受けても、何もしなければ、VMの停止とともに、コンテナのプロセスは突然終わります。予告をPodの終了処理につなげる仕組みは、大きく2つあります。

1つ目は、kubeletのGraceful Node Shutdownです。ノードのOSがシャットダウンを始めると、kubeletがそれを検知してシャットダウンを少し待たせ、その間に、ノードの上のPodを、preStopフックやSIGTERMを含む通常の手順で終了させます。待たせる時間はkubeletの設定で決まり、既定値は0秒なので、設定しなければ働きません。マネージドサービスでは、クラウド側が設定してくれていることもあります。たとえばGKEのSpot VMでは、既定で、通常のPodに15秒、システム用のPodに15秒が割り当てられます。この場合、`terminationGracePeriodSeconds`に15秒より長い値を書いても、中断のときに使えるのは15秒までです。

2つ目は、クラウドからの予告を受け取って、ノードからPodを退避させる方法です。EKSのマネージド型ノードグループやAKSは、中断の予告を受け取ると、そのノードに新しいPodが割り当てられないようにしたうえで、ノードの上のPodを退避（削除）させます。ノードを自動で増減させるOSSのKarpenterにも、同じ機能があります。この方法でも、Podは本章で見た手順で終了します。

どちらの方法も、クラウドのVMに起きた出来事を、`deletionTimestamp`の設定やSIGTERMといった、Podの終了の手順に翻訳しています。アプリから見れば、`kubectl delete`で削除されるときも、VMが中断されるときも、届くのは同じSIGTERMです。SIGTERMを受け取ったら短い時間で終了する、という作りにしておけば、どちらの状況にも対応できます。

中断される可能性のあるノードで動かすアプリでは、次のことを心がけます。

- 終了処理を、十数秒で終わる長さにしておく
- 終わりきらなくても困らないよう、途中の状態をPodの外に保存しておく
- すべてのPodを、一度に中断される可能性のあるノードに集めない

3つ目の、Podの配置の方法は第6章で、ノードの更新やスケールインのときに一度に止まるPodの数を抑える方法は第7章で扱います。


## まとめ

- Podは、initコンテナ、サイドカーコンテナ、アプリのコンテナの順に起動し、startup probe、readiness probeの順に確かめられて、Readyになります。Serviceからリクエストが届くのは、Readyになってからです。
- phaseは大まかな要約で、`kubectl get pods`のSTATUS列は表示用の値です。どこまで進んだのかは、`conditions`とコンテナの状態で確かめます。
- postStartフックは、ENTRYPOINTと並行して実行されます。アプリの起動前に済ませたい準備は、initコンテナかENTRYPOINTに書きます。
- readiness probeが失敗したPodは、Serviceから外されます。startup probeやliveness probeが失敗したコンテナは、再起動されます。liveness probeで、外部の依存先を確かめてはいけません。
- コンテナの再起動はkubeletが、Podの作り直しはReplicaSetなどのコントローラーが行います。`CrashLoopBackOff`は、失敗を繰り返すコンテナの再起動を、間隔を空けて待っている状態です。
- Podの削除は、`deletionTimestamp`を設定して、あるべき状態を変えることです。kubeletは、preStopフック、SIGTERM、猶予期間のあとのSIGKILLの順に、コンテナを終了させます。
- アプリは、PID 1で動かし、SIGTERMを受け取って終了できるようにします。Serviceの転送先から外れる処理は並行して進むので、preStopフックで少し待ってから終了すると、リクエストを落としにくくなります。
- クラウドでは、ノードのVMが短い予告で止められることがあります。その出来事も、Podの終了の手順としてアプリに届きます。
