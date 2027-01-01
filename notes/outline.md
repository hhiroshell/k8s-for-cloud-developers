執筆メモ: 章立てと各章の内容
===

執筆者用のメモです。各章で書く内容の計画と、章をまたぐ方針をまとめています。書き進めながら随時更新します。

## 全体の方針

- **主題はReconciliationループ**。2章で示した考え方を各章で使い、17章で「自分で書く」ところに戻って締める。
- **対象バージョンを明記する**。DRAなど変化中の機能を扱うため、本の冒頭で対象とするKubernetesのバージョンを書く。
- **拡張ポイントは、それが必要になるテーマの章で紹介する**。独立した「拡張ポイント」の章で一から説明するのではなく、16章で全体像として整理し直す。
- **本文は、ノードにVMを使う環境を想定して書く**。読者が使うのは、クラウドのマネージドKubernetesのような、ノードがVMのクラスターだと想定する。kindに固有の手順（`docker exec`でノードに入るなど）や、kindに固有の出力（kindnet、cgroupの階層の名前など）に頼った説明はしない。ノードの中を調べるときは、`kubectl debug node/...`のように、どの環境でも使える方法を使う。
- **動作確認は、執筆中はkind、最後の見直しはクラウドで行う**。各章の執筆中のコマンドの確認や出力の取得は、kindで行ってよい。すべての章を書き終えたあとの最後の見直しで、クラウドのディストリビューション（EKS、GKE、AKSなど）を使って全章のコマンドを通しで検証し、出力と文章を修正する。

### 文章の書き方

全章で、1〜4章の文章のリズムにそろえる。5章の最初の原稿は短い単文が続いて途切れがちだったので、次の点に気をつける。

- **関係のある文はつなぐ**。理由、対比、条件、結果の関係にある内容を、短い文に区切って並べない。「〜なので」「〜ですが」「〜すると」などでつなぎ、文と文の関係を読者に補わせない。
  - 避けたい例: 失敗しても、コンテナは再起動されません。代わりに、PodがReadyでなくなり、Serviceの転送先から外されます。再び成功すれば、転送先に戻ります。
  - 書き直した例: 失敗してもコンテナは再起動されず、代わりにPodがReadyでなくなってServiceの転送先から外され、再び成功すれば転送先に戻ります。
- **短い文は、要点や操作を示すところで使う**。「原因は、コンテナのログを見て調べます。」のような文まで、無理につながない。
- **つなぎすぎない**。1文に2つの説明を詰め込まない。80字を超えたら、分けられないかを見直す。
- **読点を打ちすぎない**。短い主語や副詞のあとに、機械的に読点を打たない。
- **書き終えたら、前の章と読み比べる**。1〜4章の地の文（コード、表、箇条書きを除く）は、1文の平均が47〜53字、60字を超える文が19〜27%、読点が100字あたり2.8〜3.4個。数字に合わせることが目的ではなく、大きく外れていたら読み直すための目安にする。

### 各章に置く決まった仕掛け

#### 「クラウドではどうなっているか」の節

章末（「まとめ」の直前）に、`## クラウドではどうなっているか` という見出しで置く。その章で説明した仕組みが、クラウドやマネージドKubernetesではどう実現されているかを書く。

「クラウド連携とは、Reconciliationループがクラウドのリソースにまで手を伸ばすことだ」という見方を、本全体を通して打ち出す（2章の、外部システムを操作するコントローラーの図が起点）。

#### 「拡張ポイント」の囲み

拡張ポイントが出てくる箇所に、次の形式で置く。内容は3行程度。

```markdown
> [!TIP]
> **拡張ポイント: CRI**
> - 差し替えられるもの: ...
> - インターフェース: ...
> - 16章で全体像を整理します。
```

## 章立てと各章の内容

### 第1部 Kubernetesを貫く設計思想

#### 1章 Kubernetesとコンテナ・オーケストレーション（既存、約9p）

- コンテナの特徴と広まり方、大量のコンテナを運用するときの課題
- オーケストレーションで得られるもの（宣言的な管理、自己修復、ローリングアップデート）
- クラウド: マネージドKubernetesという選択肢

#### 2章 ReconciliationループとKubernetesのアーキテクチャ（既存、約19p）

- Reconciliationループの性質、ループの連鎖、DeploymentとReplicaSet
- ノードでコンテナが動くまでの連鎖、アーキテクチャ
- 拡張ポイント: kube-schedulerを差し替えられること（6章、16章への伏線）
- クラウド: マネージドなコントロールプレーンとcloud-controller-manager。cloud-controller-managerは「外部システムを操作するコントローラー」の代表例として、本全体の伏線になる

#### 3章 Kubernetesオブジェクトの基本構造（既存、約24p）

- GVK（グループ、バージョン、種類）、metadata（名前、Namespace、ラベル、アノテーション）
- spec、status、conditions
- 構造を意識してDeployment、ReplicaSet、Podを読む
- 拡張ポイント: CRDで独自のkindを追加できること（17章への伏線）
- クラウド: クラウドのリソースもKubernetesのオブジェクトとして表現されること（ServiceのLB、Nodeのラベルやprovider ID）
- 後の章の伏線: conditions（5章のReadiness Gate）、metadataのfinalizersとownerReferences（17章）

### 第2部 Podの仕組み

趣旨: Podへのディープダイブ。Podは何でできているか（4章）、どう始まりどう終わるか（5章）、どこでどれだけのリソースを使って動くか（6章）を順に見て、最後に、Podが止まることにどう備えるか（7章）でまとめる。

#### 4章 Podの実体（ドラフト済み）

狙い: 2章の「ノードでの連鎖」を、さらに下のレイヤーまで掘り下げる。Node上にワークロードの実態としてのPodが作られるまでの過程を追いながら、Podの性質と、それがどう実現されているかを理解する。ライフサイクルは5章に回し、仕組みに焦点を当てる。

構成の方針: 結論（動いているPodと構成図）を先に見せ、構成要素ごとに種明かしをしてから、最後に時系列で組み立て直す。

- Podを動かしてみる: manifestを適用し、port-forwardでブラウザから見る。ConfigMapの書き換え、localhostでの通信、ホスト名を観察する
- Podの構成図: 構成要素（ボリューム、ConfigMapのボリューム、サンドボックス、eth0と仮想NIC、cgroup）と、観察した振る舞いの対応
- 構成要素ごとの仕組み
  - ボリューム: VolumeはPodに対して作られ（manifestではspec直下）、複数のコンテナがマウントできる
  - ConfigMapの同期: kubeletがボリュームとして中身を同期する（kubelet内のReconciliationの例）
  - サンドボックスとnamespace: pauseコンテナと、Pod内で共有されるnamespace
  - PodのIPアドレス: CNIによる仮想NICの作成とIPの割り当て
  - cgroup: limitsの実体を簡単に。詳細は14章（マルチテナンシー）に譲る
- Podの性質の整理 → 一つのホストのような振る舞い
  - IPは一つ（Multusは扱わない）
  - Volumeは複数コンテナで共有
  - 作成、削除のライフサイクルの単位（ライフサイクルが異なるワークロードを一つのPodに入れてはいけない）
- kubeletがPodを作るまで
  - kubeletの役割と、Podを同期するループ（static Podも紹介）
  - 組み立ての順番（受け入れの判断 → cgroup → ボリューム → サンドボックス → コンテナ → status）。構成図に番号を重ねた図で示す
  - イベントで確かめる。存在しないConfigMapを参照するPodでFailedMountを起こし、ボリュームの準備が先に行われることと、kubeletが試し続けることを見せる
  - CRIとコンテナランタイム（containerd、shim、OCIランタイム、RuntimeClass）
- 拡張ポイント: CRI
- クラウド: ノード＝クラウドのVM、ノードイメージ、ノードを意識しない実行形態（Autopilot、Auto Mode、Fargate、Virtual Kubelet）

#### 5章 Podのライフサイクル（ドラフト済み）

狙い: Podが作られてから消えるまでに、kubeletが何をどの順番で行うかを理解し、リクエストを落とさずに起動、終了できるPodを書けるようになる。

構成の方針: 起動と終了の全体像を図で先に見せ、あとの節は図の左から右へ順に説明する。

- Podの一生の全体像
  - 起動からリクエストを受けるまで（図1）、削除の指示から消えるまで（図2）。図の内容は下の「全体像の図」を参照
  - 各段階で時刻をログに出すPodを動かし、図と見比べる
- Podの状態の読み方
  - phaseとコンテナの状態（Waiting、Running、Terminated）
  - conditions（PodScheduled → Initialized → ContainersReady → Ready）
  - `kubectl get pods` のSTATUS列はphaseではない（CrashLoopBackOffやTerminatingはkubectlの表示）
- コンテナが起動する順番
  - initコンテナ
  - サイドカーコンテナ（`initContainers` に `restartPolicy: Always` を付けて書く、ネイティブサイドカー）
  - postStartフック: ENTRYPOINTとの実行順は保証されない。失敗するとコンテナが停止される
  - 準備の処理をどこに書くか（initコンテナ、ENTRYPOINT、postStartの使い分け）
  - サイドカーが自動で注入される現象を紹介する（12章で種明かし）
- Probe
  - kubeletが定期的に確かめる仕組み、方式（HTTP、TCP、gRPC、exec）と主な設定項目
  - startup probe
  - readiness probeとReady
  - Readiness Gateの仕組み（9章で回収）
  - liveness probe
  - 設計で気をつけること（livenessで外部の依存先を確かめない、など）
- コンテナの再起動
  - restartPolicyとCrashLoopBackOff
  - コンテナの再起動（kubeletのループ）とPodの作り直し（ReplicaSetのループ）の違い。2章のループの連鎖とつなげる
  - 補足: コンテナ単位の再起動ルール（1.35からbeta）
- Podの終了
  - 終了のきっかけは、ここでは例を挙げるだけにする。停止のシナリオの整理と対策は7章で扱う。この章は、1つのPodが終了する手順に絞る
  - 削除は「あるべき状態」の変更であること。`metadata.deletionTimestamp` が設定されたことにkubeletが気づいて、終了処理を始める（17章のFinalizerへの伏線）
  - SIGTERM、猶予期間（`terminationGracePeriodSeconds`）、SIGKILL
  - アプリがSIGTERMを受け取れない場合（PID 1とシェル経由の起動）。補足: manifestでの停止シグナルの指定（1.38からbeta）
  - preStopフックと、Serviceから外れるタイミングとの競合を予告する（8章で回収）。補足: preStopの `sleep`（1.34でstable）
  - サイドカーが終了する順番（通常のコンテナがすべて止まってから、定義と逆の順）
- 拡張ポイント: Readiness Gate
- クラウド
  - スポットインスタンスの中断と、それをPodの終了処理につなげる仕組み（Graceful Node Shutdown、予告を受けた退避）。予告の時間やマネージドサービスごとの設定は変わりやすいので、最後の見直しで確認し直す

全体像の図:

- 図1（起動）
  - 左から、配置と組み立て（4章。帯だけにする）、initコンテナ、コンテナの起動とpostStart、startup probe、readiness probeとliveness probe、の順に並べる
  - サイドカーは、initコンテナの段階で起動し、そのまま動き続ける矢印で描く
  - startup probeが成功してから、readiness probeとliveness probeが始まる
  - Readyの位置を強調する。Readyは、全コンテナのreadinessとReadiness Gateがそろった時点
  - 下にphaseとReadyの帯を足し、次の節への導入にする
- 図2（終了）
  - `deletionTimestamp` の設定を起点に、「kubeletの終了処理」と「Serviceの転送先から外す処理」を並行する2本の流れとして描く
  - Serviceから外れる時点は、幅のある帯で描く。反映の時刻はノードごとに違い、SIGTERMとの前後も決まっていない。この競合が図の要点
  - 猶予期間はpreStopの時間も含む。SIGTERMのあとに自分で終了する流れを主にし、SIGKILLは「まだ動いていれば」とする

この章で扱わないもの:

- drainとPodDisruptionBudget、停止シナリオごとの対策: 7章で扱う
- エフェメラルコンテナ: 付録の `kubectl debug` で扱う
- Podを作り直さないリソース変更（1.35でstable）: 6章か15章で扱う。どちらにするかは、6章を書くときに決める

#### 6章 スケジューリングとリソース（約20p）

狙い: 「このPodはなぜこのノードで動くのか」を軸に、Podの視点で書く。

- requests/limits、QoSクラス、OOMとノードのリソース不足によるeviction（仕組みまで。対策は7章）
- kube-schedulerの動き（候補の絞り込みと採点）
- nodeSelectorとaffinity、taintとtoleration、topology spread
- priorityとpreemption（仕組みまで。対策は7章）
- Scheduling Gate
- 拡張ポイント: Scheduling Frameworkのプラグイン、Scheduling Gate
- クラウド: ノードプールとインスタンスタイプ、ゾーン分散、スポットインスタンスの使い分け

#### 7章 Podの停止に備える（約15p）

狙い: Podはいずれ止まるという前提で、何が原因でどう止まるかを見分け、サービスを止めない構成にできるようになる。5章（終了処理）と6章（リソース、優先度、分散配置）の内容を組み合わせる、第2部のまとめの章。

用語の方針: 「ハードニング」は、`securityContext` などのセキュリティ強化を指すことが多いので、この章では使わない。セキュリティの意味のハードニングは13章で扱う。

- Podが止まるシナリオの全体像（下の表を本文用に整える）。次の3つの観点で整理する
  - コンテナの再起動か、Podの消失か
  - 終了処理（preStop、SIGTERM、猶予期間）は行われるか
  - 計画的な停止か、突発的な停止か。PDBが効く範囲の説明につなげる
- コンテナが再起動するシナリオ
  - liveness probeの失敗。終了処理は行われるが、Podの削除ではないので、先にServiceから外す処理は始まらない
  - OOM Kill。終了処理なしで強制終了される
- Podが失われるシナリオ
  - ローリングアップデート、スケールイン
  - API経由のeviction（drainなど）
  - プリエンプション
  - ノードのリソース不足によるeviction。API経由のevictionとは別の仕組みであることを強調する
  - ノードの障害、スポットインスタンスの中断（中断時の終了処理は5章）
- PodDisruptionBudget（PDB）
  - Eviction APIとPDB。drainして、退避が拒否される（429）様子と、`ALLOWED DISRUPTIONS` の変化を見る
  - PDBもReconciliationループで動くこと。コントローラーがReadyのPodを数えて、`status.disruptionsAllowed` を更新する。readiness probe（5章）が前提になる
  - PDBが効かない場面: Podの直接の削除、ローリングアップデート、ノードのリソース不足によるeviction、ノードの障害。プリエンプションでは努力目標
  - drainが終わらなくなる設定: `maxUnavailable: 0`、レプリカ数と同じ `minAvailable`、壊れてReadyにならないPod（`unhealthyPodEvictionPolicy: AlwaysAllow` で避けられる）
- 止まっても困らない構成にする
  - 複数のレプリカと、ノードやゾーンへの分散（6章のtopology spreadの回収）
  - Deploymentの `maxUnavailable` と `maxSurge`、readiness probe
  - requestsを実際の使用量に合わせる、守りたいPodのPriorityClassを上げる
  - 終了処理の実装（5章の回収）。Serviceから外れるタイミングとの競合は8章に譲る
  - 確認のためのチェックリスト
- 拡張ポイント: なし
- クラウド: ノードの自動更新、ノードの集約による縮小、ゾーン障害。自動更新がPDBをどこまで待つかはサービスごとに違うので、執筆時に確認する

停止シナリオの表:

| シナリオ | 止まるもの | 終了処理 | PDB | 主な対策 |
|---|---|---|---|---|
| ローリングアップデート、スケールイン | Pod | あり | 効かない | `maxUnavailable` と `maxSurge`（更新時）、readiness probe、終了処理の実装 |
| liveness probeの失敗 | コンテナ | あり | 対象外 | Probeを適切に設定し、誤検知を防ぐ |
| OOM Kill | コンテナ | なし | 対象外 | メモリの使用量とlimitsを調整する |
| API経由のeviction（drainなど） | Pod | あり | 効く | PDB |
| プリエンプション | Pod | あり | 努力目標 | PriorityClass、PDB |
| ノードのリソース不足によるeviction | Pod | 既定ではなし | 効かない | requestsを実際の使用量に合わせる、PriorityClass |
| ノードの障害 | Pod | なし | 効かない | 複数のレプリカ、ノードやゾーンへの分散 |
| スポットインスタンスの中断 | Pod | 設定と猶予時間による | 場合による | 分散、短い時間で終わる終了処理 |

執筆時に注意する点:

- ノードのリソース不足によるevictionは、既定のハードしきい値では猶予なしで強制終了される。管理者がソフトしきい値と猶予の上限を設定した場合だけ、その範囲で猶予がある
- kubeletがevictionの順番に使うのは、使用量がrequestsを超えているか、Podの優先度、超過の度合い。QoSクラスは順番の目安であり、直接は使われない
- ノードの障害では、既定で、異常の検知からPodの退避が始まるまで5分かかる（自動で付くtolerationの `tolerationSeconds: 300`）

### 第3部 ネットワーク

趣旨: 動いているPodにどうやってアクセスするかを扱う。4章の「Podを作り直すとIPアドレスが変わる」という性質から、Serviceが必要な理由につなげる。

#### 8章 クラスター内ネットワーク（約25p）

- Kubernetesのネットワークモデル（すべてのPodが互いに通信できる）
- CNIによるPodへのIP割り当て（4章のpauseコンテナの回収）
- Service、EndpointSlice、kube-proxy
- クラスター内DNS
- readinessとEndpointSliceの関係、終了時の競合（5章の回収）
- 拡張ポイント: CNI
- クラウド: VPCネイティブなCNI（PodのIPがVPCのIPになる）と、オーバーレイ方式との違い

#### 9章 クラスター外との通信とNetwork Policy（約20p）

- NodePortと `type: LoadBalancer`
- IngressとGateway API
- Egress（外部への通信、NAT、Egress Gateway）
- Network Policy（実装はCNIによって決まる）
- 拡張ポイント: IngressやGateway APIを実装するコントローラー
- クラウド: cloud-controller-managerによるLBの作成。LBのコントローラーがReadiness Gateを使い、LBに登録されるまでPodをReadyにしない例（5章の回収。ローリングアップデートで新しいPodがLBに登録される前に古いPodが消える問題を防ぐ）

### 第4部 ストレージとデバイス

趣旨: Podの外にあるものを要求し、割り当ててもらう仕組みを扱う。10章で「要求と実体を分けて、紐付ける」形を説明し、11章で同じ形がGPUなどのデバイスにも使われていることを示す。どちらもスケジューリング（6章）が前提になるが、間にネットワークの部が入るので、各章の冒頭で6章を短く振り返る。

#### 10章 ストレージ（約15p）

- Volume、PV、PVC、StorageClass、動的プロビジョニング
- CSIの流れ（作成 → アタッチ → マウント）を、Reconciliationループの観点で追う
- `WaitForFirstConsumer` によるスケジューラーとの連携
- StatefulSet（安定したID、volumeClaimTemplates）。安定したIDは、Headless ServiceとクラスターDNSで実現される（8章が前提）
- 拡張ポイント: CSI
  - ストレージ周りの拡張ポイントを必ず取り上げる。CSIドライバーで対応するストレージを増やせること、ドライバーが受け持つ範囲（ボリュームの作成、ノードへのアタッチ、マウント）、StorageClassでドライバーを選ぶことを説明する。4章のボリュームの節で「第10章で紹介する」と予告している
- クラウド: ブロックストレージとゾーン制約、ファイルストレージ

#### 11章 デバイス（約10p）

- Device Plugin: GPUを個数で数える仕組みとその限界（属性で選べない、共有や分割ができない）
- DRA: ResourceClaim、DeviceClass、ResourceSlice
  - 下のストレージとの対応表で説明する（10章の回収）
  - ストレージはPVを動的に作れるが、デバイスはノードにあるものを割り当てるだけ。そのためスケジューラーが割り当てを決める
- 拡張ポイント: Device Plugin、DRA
- クラウド: GPUインスタンス

| 役割 | ストレージ | デバイス（DRA） |
|---|---|---|
| Podからの要求 | PersistentVolumeClaim | ResourceClaim |
| 種類の定義 | StorageClass | DeviceClass |
| 実体の情報 | PersistentVolume | ResourceSlice（ドライバーが公開する） |
| ドライバー | CSIドライバー | DRAドライバー |
| 割り当てを決めるもの | PVコントローラー、provisioner | kube-scheduler |
| ノードでの準備 | kubelet → CSI（ステージングとマウント） | kubelet → DRAドライバー（CDIでデバイスを注入） |

### 第5部 セキュリティとマルチテナンシー

趣旨: 誰が何をできるかを決め（12章）、1つのPodを守り（13章）、テナント同士を分ける（14章）、の順に見る。

#### 12章 APIへのアクセス制御（約20p）

- kube-apiserverがリクエストを処理する順番
  - 認証 → 認可 → Mutating Admission → スキーマ検証 → Validating Admission → etcdへ保存
- 認証: ユーザー（証明書、OIDC）とServiceAccount（トークン）
- 認可: RBAC（Role、ClusterRole、Binding、集約ClusterRole）
- Admission
  - 組み込みのプラグイン（ServiceAccount、LimitRanger、DefaultStorageClass）。普段のPodも気付かないうちに書き換えられていることを示す
  - Mutating/Validating Webhook、CELで書けるAdmissionPolicy。Pod Security AdmissionはAdmissionの一例として名前だけ出し、詳細は13章で扱う
  - 「書き換えてから検証する」順番の意味
  - Admissionは書き込みのときに1回だけ動き、Reconciliationループではない。Webhookの設定を変えても既存のPodは書き換わらない。マニフェストとクラスター上の内容がずれ、GitOpsの差分にも出る
- サイドカー自動注入の種明かし（5章の回収）
- Webhookを実際に書くハンズオンは17章に回す
- 拡張ポイント: 認証Webhook、認可Webhook、Admission Webhook
- クラウド: クラウドIAMとの認証連携、Workload Identity

#### 13章 Podのハードニング（約20p）

狙い: コンテナに侵入されても被害が広がらないPodを書けるようになり、それをクラスター全体で守らせる方法を理解する。

構成の方針: 最初に何も対策していないPodを見せ、「侵入されたら何ができるか」を1つずつ塞いでいく。4章の「コンテナの実体は、namespaceとcgroupで区切られたLinuxのプロセス」という説明の続きとして、「その区切りをどう強くするか」を書く。

- 侵入されたPodから何ができるか: 既定のままのPodに入って確かめる（rootで動いている、ファイルを書き換えられる、ServiceAccountのトークンが置かれている、どこへでも通信できる）
- コンテナの権限を絞る（`securityContext`）
  - rootで動かさない（`runAsNonRoot`、`runAsUser`）
  - capabilityと権限昇格（`capabilities.drop: ["ALL"]`、`allowPrivilegeEscalation: false`、`privileged` を避ける）
  - 読み取り専用のファイルシステム（`readOnlyRootFilesystem`。書き込みが必要な場所には `emptyDir` を使う）
  - seccompとAppArmor
  - userのnamespace（`hostUsers: false`。1.36でstable）とRuntimeClass（4章の回収）
- Podに渡すものを減らす
  - ServiceAccountのトークン: 専用のServiceAccountを使い、不要なら `automountServiceAccountToken: false` にする（12章の回収）
  - Secretの扱い: base64は暗号化ではない。RBACで読める人を絞る。外部のシークレット管理サービスとの連携
  - 通信先を絞る: Network Policyで既定を拒否にする（9章の回収）
- イメージを信頼できるものにする: 最小のイメージ、ダイジェスト指定、スキャン、署名と検証
- 守らせる仕組み
  - Pod Security Standards（Privileged、Baseline、Restricted）
  - Pod Security Admission: Namespaceのラベルで適用する（enforce、audit、warn）。enforceはPodにだけ効くので、違反していてもDeploymentは作成でき、Podだけが作られない
  - 足りない分をポリシーで補う（AdmissionPolicy、Webhook。12章の回収）
- チェックリスト（まとめに置く）
- 拡張ポイント: なし（イメージの署名の検証などは、12章のAdmission Webhookの使い道として紹介する）
- クラウド
  - 責任の分担: マネージドKubernetesで、クラウド側が守る範囲と自分で守る範囲
  - ノードのメタデータサービス: Podから届くと、ノードに付いたクラウドの権限を奪われるおそれがある。通信の制限とWorkload Identity（12章）で防ぐ
  - クラスター側の設定: kube-apiserverの公開範囲、Secretの保存時の暗号化、監査ログ

この章で名前を挙げる程度にとどめるもの: 攻撃の検知ツール、サービスメッシュによる通信の暗号化

#### 14章 マルチテナンシー（約15p）

狙い: これまでの章で出てきた道具を組み合わせて、テナント同士を分ける。1つのPodを守る方法は13章で扱う。

- Namespaceで分けるか、クラスターで分けるか
- RBACによる権限の分離、ResourceQuotaとLimitRange
- Network Policyによる通信の分離（仕組みは9章、ここでは使い方に絞る）
- taintとノードプールによるノードの分離
- Admissionによるポリシーの強制（ラベルやnodeSelectorの付与など）
- リソース制限の仕組み（4章で簡単に触れたcgroupの詳細。Podとコンテナのcgroupの階層、QoSクラス、limitsを超えたときの振る舞い）。6章のrequests/limitsとの分担は、6章を書くときに整理する
- クラウド: クラスターを分けた場合のコストと運用、テナントごとのノードプール

### 第6部 自動化と拡張

#### 15章 メトリクスとオートスケーリング（約25p）

狙い: 人の代わりにメトリクスを見て、specを書き換えるコントローラーを扱う。これまでの章では人がspecを書いていたので、一段上がる章になる。

- メトリクスの流れ: kubelet → metrics-server → Metrics API（Aggregation Layer。`metrics.k8s.io` を例にすると動機付けしやすい）
- kube-state-metricsとPrometheus（オブジェクトのspec/statusがメトリクスになる。3章とつながる）
- HPA（使用率はrequestsを基準に計算する。6章が前提）、VPA
- カスタムメトリクスと外部メトリクス（KEDAなど）
- Cluster Autoscaler、Karpenter
  - ノードを減らすときは、PDBに従ってPodを退避させる（7章の回収）
- 山場の図: 2章の「Reconciliationループの連鎖」を、クラスター全体とクラウドにまで広げる
  - metrics-server → Metrics API → HPA → `Deployment.spec.replicas` を書き換え → ReplicaSet → Pod（Pending） → Cluster Autoscaler → クラウドAPIでノード追加 → kube-schedulerが配置
- 拡張ポイント: Aggregation Layer、カスタム/外部メトリクスのAPI
- クラウド: ノードの追加はクラウドAPIの呼び出しであること。スケールにかかる時間とコスト

#### 16章 拡張ポイントの全体像（約18p）

狙い: 各章で見てきた拡張ポイントを、Kubernetesでクラウドを実装したい読者向けに一気に把握できるよう整理し直す。

- 2章のアーキテクチャ図に、拡張ポイントを重ねた地図
  - kube-apiserver: CRD、Aggregation Layer、Admission（Webhook/Policy）、認証Webhook、認可Webhook
  - コントローラー: カスタムコントローラー、cloud-controller-manager
  - kube-scheduler: Scheduling Frameworkのプラグイン
  - kubelet/ノード: CRI、CNI、CSI、Device Plugin、DRA、credential provider
  - クライアント: kubectlプラグイン
- 目的で分類する

| 目的 | 拡張手段 | 初出の章 |
|---|---|---|
| APIを増やす | CRD、Aggregation Layer | 15、17 |
| 書き込みに介入する | Mutating/Validating Admission | 12 |
| 認証・認可をつなぐ | 認証Webhook、認可Webhook | 12 |
| 判断を差し替える | Schedulerプラグイン、オートスケーラー | 6、15 |
| ノードの実装を差し替える | CRI、CNI、CSI、Device Plugin、DRA | 4、8、10、11 |
| 処理の進行に条件を足す | Scheduling Gate、Readiness Gate、Finalizer | 5、6、17 |
| クラウドとつなぐ | cloud-controller-manager | 2 |

- 「処理の進行に条件を足す」仕組みは、Podの一生（配置 → Ready → 削除）の3か所にあるゲートとして図にする

| 仕組み | 止める処理 | 外部のコントローラーがすること |
|---|---|---|
| Scheduling Gate | スケジューリングの開始 | `spec.schedulingGates` から自分のgateを外す |
| Readiness Gate | Ready判定（Serviceへの登録） | `status.conditions` に条件を書く |
| Finalizer | 削除の完了 | 後片付けが済んだら `metadata.finalizers` から外す |

- インターフェースの形で分類する。形が違う理由（kube-apiserverから呼ぶのかkubeletから呼ぶのか、常駐させるか都度呼び出すか）も説明する
  - HTTPのWebhook: Admission、認証、認可
  - Unixソケット経由のgRPC: CRI、CSI、Device Plugin、DRA
  - バイナリの実行: CNI、credential provider
  - APIオブジェクトのフィールドやwatch: コントローラー全般、各種ゲート
- それまでの章で軽く触れただけのものを補う: 認証/認可Webhook、cloud-controller-manager、Scheduling Framework、kubectlプラグイン
- ケーススタディ: Kubernetesの上でマネージドDBサービスを作るなら、どの拡張手段を組み合わせるか
  - CRDとコントローラーを中心に、Admissionでデフォルト値とポリシー、CSIでストレージ、cloud-controller-managerでLB、RBACで権限
  - 中心にあるカスタムコントローラーを掘り下げる、として17章に入る

#### 17章 カスタムコントローラーとCRD（約25p）

- CRD（スキーマ、バージョン、statusサブリソース）
- コントローラーの実装（informer、work queue、controller-runtime）
  - 2章のReconciliationループを自分で書く
- FinalizerとownerReferences（3章の回収）
- defaulting webhookとvalidation webhook（kubebuilder）
  - Webhookで書き換えるか、コントローラーで直し続けるか、という設計判断
- Operatorパターン
- コントローラーの権限を絞る。強い権限を持ちやすいので、RBACを必要な範囲に限る（12章、13章の回収）
- クラウド: クラウドのリソースをCRDで管理する（Crossplane、ACKなど）
- 締めくくり: Reconciliationループに戻る

### 付録

#### 監視とトラブルシューティング（約10p）

- Events、ログ、`kubectl describe` と `kubectl debug`
- よく見る状態の読み方（Pending、CrashLoopBackOff、ImagePullBackOff）

## 章をまたぐ伏線と回収

| 伏線 | 回収 |
|---|---|
| 2章 外部システムを操作するコントローラー | 各章のクラウドの節、16章のcloud-controller-manager |
| 3章 conditions | 5章のPodの状態の読み方とReadiness Gate、16章のゲート系の分類 |
| 3章 metadataのfinalizers、ownerReferences | 17章 |
| 4章 cgroup | 6章のrequests/limits、14章のリソース制限、15章のHPA |
| 4章 ネットワークの先にあるストレージのアタッチと、ストレージの拡張ポイント | 10章のCSI |
| 4章 pauseコンテナ | 8章のCNI |
| 4章 userのnamespace、RuntimeClass | 13章のコンテナの権限 |
| 5章 終了処理の競合 | 8章のEndpointSlice |
| 5章 Readiness Gate | 9章のLBとの連携 |
| 5章 サイドカーの自動注入 | 12章のMutating Admission |
| 5章 `deletionTimestamp` | 17章のFinalizer |
| 5章 Podが終了する手順 | 7章の停止シナリオ |
| 6章 eviction、preemption、topology spread | 7章の停止シナリオと対策 |
| 7章 PodDisruptionBudget | 15章のCluster Autoscaler |
| 9章 Network Policy | 13章の通信先の制限、14章の通信の分離 |
| 10章 要求と実体を分けて紐付ける形（PVCとPV） | 11章のDRA |
| 12章 Admission | 13章のPod Security Admission |

## 分量の見込み

一般的な技術書の組版（1ページ40字×34行前後）で換算した見込み。

- 本文: 約320ページ（1〜3章で約52ページ、4〜17章で約268ページ）
- 付録: 約10ページ
- 前付けと後付けを含めて: 約335ページ

250〜280ページに抑えたい場合の調整案:

- 8章と9章をまとめる（約−15p）。一番影響の少ない削り方
- 14章を13章の後半に吸収する（約−5p）
