執筆メモ: 章立てと各章の内容
===

執筆者用のメモです。各章で書く内容の計画と、章をまたぐ方針をまとめています。書き進めながら随時更新します。

## 全体の方針

- **主題はReconciliationループ**。2章で示した考え方を各章で使い、15章で「自分で書く」ところに戻って締める。
- **対象バージョンを明記する**。DRAなど変化中の機能を扱うため、本の冒頭で対象とするKubernetesのバージョンを書く。
- **拡張ポイントは、それが必要になるテーマの章で紹介する**。独立した「拡張ポイント」の章で一から説明するのではなく、14章で全体像として整理し直す。
- **本文は、ノードにVMを使う環境を想定して書く**。読者が使うのは、クラウドのマネージドKubernetesのような、ノードがVMのクラスターだと想定する。kindに固有の手順（`docker exec`でノードに入るなど）や、kindに固有の出力（kindnet、cgroupの階層の名前など）に頼った説明はしない。ノードの中を調べるときは、`kubectl debug node/...`のように、どの環境でも使える方法を使う。
- **動作確認は、執筆中はkind、最後の見直しはクラウドで行う**。各章の執筆中のコマンドの確認や出力の取得は、kindで行ってよい。すべての章を書き終えたあとの最後の見直しで、クラウドのディストリビューション（EKS、GKE、AKSなど）を使って全章のコマンドを通しで検証し、出力と文章を修正する。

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
> - 14章で全体像を整理します。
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
- 拡張ポイント: kube-schedulerを差し替えられること（6章、14章への伏線）
- クラウド: マネージドなコントロールプレーンとcloud-controller-manager。cloud-controller-managerは「外部システムを操作するコントローラー」の代表例として、本全体の伏線になる

#### 3章 Kubernetesオブジェクトの基本構造（既存、約24p）

- GVK（グループ、バージョン、種類）、metadata（名前、Namespace、ラベル、アノテーション）
- spec、status、conditions
- 構造を意識してDeployment、ReplicaSet、Podを読む
- 拡張ポイント: CRDで独自のkindを追加できること（15章への伏線）
- クラウド: クラウドのリソースもKubernetesのオブジェクトとして表現されること（ServiceのLB、Nodeのラベルやprovider ID）
- 後の章の伏線: conditions（5章のReadiness Gate）、metadataのfinalizersとownerReferences（15章）

### 第2部 Podの仕組み

趣旨: Podへのディープダイブ。Podは何でできているか（4章）、どう始まりどう終わるか（5章）、どこでどれだけのリソースを使って動くか（6章）を順に見る。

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
  - cgroup: limitsの実体を簡単に。詳細は12章（マルチテナンシー）に譲る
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

#### 5章 Podのライフサイクル（約20p）

- phaseとconditions
- initコンテナとネイティブサイドカー
- Probe（startup、liveness、readiness）
- ライフサイクルフックと終了処理（SIGTERM、preStop、猶予期間）
  - Serviceから外れるタイミングとの競合を予告する（7章で回収）
- restartPolicyとCrashLoopBackOff
- Readiness Gateの仕組み（8章で回収）
- サイドカーが自動で注入される現象を紹介する（11章で種明かし）
- 拡張ポイント: Readiness Gate
- クラウド: スポットインスタンスの中断とGraceful Node Shutdown

#### 6章 スケジューリングとリソース（約20p）

狙い: 「このPodはなぜこのノードで動くのか」を軸に、Podの視点で書く。

- requests/limits、QoSクラス、OOMとeviction
- kube-schedulerの動き（候補の絞り込みと採点）
- nodeSelectorとaffinity、taintとtoleration、topology spread
- priorityとpreemption
- Scheduling Gate
- 拡張ポイント: Scheduling Frameworkのプラグイン、Scheduling Gate
- クラウド: ノードプールとインスタンスタイプ、ゾーン分散、スポットインスタンスの使い分け

### 第3部 ネットワーク

趣旨: 動いているPodにどうやってアクセスするかを扱う。4章の「Podを作り直すとIPアドレスが変わる」という性質から、Serviceが必要な理由につなげる。

#### 7章 クラスター内ネットワーク（約25p）

- Kubernetesのネットワークモデル（すべてのPodが互いに通信できる）
- CNIによるPodへのIP割り当て（4章のpauseコンテナの回収）
- Service、EndpointSlice、kube-proxy
- クラスター内DNS
- readinessとEndpointSliceの関係、終了時の競合（5章の回収）
- 拡張ポイント: CNI
- クラウド: VPCネイティブなCNI（PodのIPがVPCのIPになる）と、オーバーレイ方式との違い

#### 8章 クラスター外との通信とNetwork Policy（約20p）

- NodePortと `type: LoadBalancer`
- IngressとGateway API
- Egress（外部への通信、NAT、Egress Gateway）
- Network Policy（実装はCNIによって決まる）
- 拡張ポイント: IngressやGateway APIを実装するコントローラー
- クラウド: cloud-controller-managerによるLBの作成。LBのコントローラーがReadiness Gateを使い、LBに登録されるまでPodをReadyにしない例（5章の回収。ローリングアップデートで新しいPodがLBに登録される前に古いPodが消える問題を防ぐ）

### 第4部 ストレージとデバイス

趣旨: Podの外にあるものを要求し、割り当ててもらう仕組みを扱う。9章で「要求と実体を分けて、紐付ける」形を説明し、10章で同じ形がGPUなどのデバイスにも使われていることを示す。どちらもスケジューリング（6章）が前提になるが、間にネットワークの部が入るので、各章の冒頭で6章を短く振り返る。

#### 9章 ストレージ（約15p）

- Volume、PV、PVC、StorageClass、動的プロビジョニング
- CSIの流れ（作成 → アタッチ → マウント）を、Reconciliationループの観点で追う
- `WaitForFirstConsumer` によるスケジューラーとの連携
- StatefulSet（安定したID、volumeClaimTemplates）。安定したIDは、Headless ServiceとクラスターDNSで実現される（7章が前提）
- 拡張ポイント: CSI
  - ストレージ周りの拡張ポイントを必ず取り上げる。CSIドライバーで対応するストレージを増やせること、ドライバーが受け持つ範囲（ボリュームの作成、ノードへのアタッチ、マウント）、StorageClassでドライバーを選ぶことを説明する。4章のボリュームの節で「第9章で紹介する」と予告している
- クラウド: ブロックストレージとゾーン制約、ファイルストレージ

#### 10章 デバイス（約10p）

- Device Plugin: GPUを個数で数える仕組みとその限界（属性で選べない、共有や分割ができない）
- DRA: ResourceClaim、DeviceClass、ResourceSlice
  - 下のストレージとの対応表で説明する（9章の回収）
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

### 第5部 アクセス制御とマルチテナンシー

#### 11章 APIへのアクセス制御（約20p）

- kube-apiserverがリクエストを処理する順番
  - 認証 → 認可 → Mutating Admission → スキーマ検証 → Validating Admission → etcdへ保存
- 認証: ユーザー（証明書、OIDC）とServiceAccount（トークン）
- 認可: RBAC（Role、ClusterRole、Binding、集約ClusterRole）
- Admission
  - 組み込みのプラグイン（ServiceAccount、LimitRanger、DefaultStorageClass）。普段のPodも気付かないうちに書き換えられていることを示す
  - Mutating/Validating Webhook、CELで書けるAdmissionPolicy、Pod Security Admission
  - 「書き換えてから検証する」順番の意味
  - Admissionは書き込みのときに1回だけ動き、Reconciliationループではない。Webhookの設定を変えても既存のPodは書き換わらない。マニフェストとクラスター上の内容がずれ、GitOpsの差分にも出る
- サイドカー自動注入の種明かし（5章の回収）
- Webhookを実際に書くハンズオンは15章に回す
- 拡張ポイント: 認証Webhook、認可Webhook、Admission Webhook
- クラウド: クラウドIAMとの認証連携、Workload Identity

#### 12章 マルチテナンシー（約15p）

狙い: これまでの章で出てきた道具を組み合わせる。

- Namespaceで分けるか、クラスターで分けるか
- RBACによる権限の分離、ResourceQuotaとLimitRange
- Network Policyによる通信の分離（仕組みは8章、ここでは使い方に絞る）
- taintとノードプールによるノードの分離
- Admissionによるポリシーの強制（ラベルやnodeSelectorの付与など）
- リソース制限の仕組み（4章で簡単に触れたcgroupの詳細。Podとコンテナのcgroupの階層、QoSクラス、limitsを超えたときの振る舞い）。6章のrequests/limitsとの分担は、6章を書くときに整理する
- クラウド: クラスターを分けた場合のコストと運用、テナントごとのノードプール

### 第6部 自動化と拡張

#### 13章 メトリクスとオートスケーリング（約25p）

狙い: 人の代わりにメトリクスを見て、specを書き換えるコントローラーを扱う。これまでの章では人がspecを書いていたので、一段上がる章になる。

- メトリクスの流れ: kubelet → metrics-server → Metrics API（Aggregation Layer。`metrics.k8s.io` を例にすると動機付けしやすい）
- kube-state-metricsとPrometheus（オブジェクトのspec/statusがメトリクスになる。3章とつながる）
- HPA（使用率はrequestsを基準に計算する。6章が前提）、VPA
- カスタムメトリクスと外部メトリクス（KEDAなど）
- Cluster Autoscaler、Karpenter
- 山場の図: 2章の「Reconciliationループの連鎖」を、クラスター全体とクラウドにまで広げる
  - metrics-server → Metrics API → HPA → `Deployment.spec.replicas` を書き換え → ReplicaSet → Pod（Pending） → Cluster Autoscaler → クラウドAPIでノード追加 → kube-schedulerが配置
- 拡張ポイント: Aggregation Layer、カスタム/外部メトリクスのAPI
- クラウド: ノードの追加はクラウドAPIの呼び出しであること。スケールにかかる時間とコスト

#### 14章 拡張ポイントの全体像（約18p）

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
| APIを増やす | CRD、Aggregation Layer | 13、15 |
| 書き込みに介入する | Mutating/Validating Admission | 11 |
| 認証・認可をつなぐ | 認証Webhook、認可Webhook | 11 |
| 判断を差し替える | Schedulerプラグイン、オートスケーラー | 6、13 |
| ノードの実装を差し替える | CRI、CNI、CSI、Device Plugin、DRA | 4、7、9、10 |
| 処理の進行に条件を足す | Scheduling Gate、Readiness Gate、Finalizer | 5、6、15 |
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
  - 中心にあるカスタムコントローラーを掘り下げる、として15章に入る

#### 15章 カスタムコントローラーとCRD（約25p）

- CRD（スキーマ、バージョン、statusサブリソース）
- コントローラーの実装（informer、work queue、controller-runtime）
  - 2章のReconciliationループを自分で書く
- FinalizerとownerReferences（3章の回収）
- defaulting webhookとvalidation webhook（kubebuilder）
  - Webhookで書き換えるか、コントローラーで直し続けるか、という設計判断
- Operatorパターン
- クラウド: クラウドのリソースをCRDで管理する（Crossplane、ACKなど）
- 締めくくり: Reconciliationループに戻る

### 付録

#### 監視とトラブルシューティング（約10p）

- Events、ログ、`kubectl describe` と `kubectl debug`
- よく見る状態の読み方（Pending、CrashLoopBackOff、ImagePullBackOff）

## 章をまたぐ伏線と回収

| 伏線 | 回収 |
|---|---|
| 2章 外部システムを操作するコントローラー | 各章のクラウドの節、14章のcloud-controller-manager |
| 3章 conditions | 5章のReadiness Gate、14章のゲート系の分類 |
| 3章 metadataのfinalizers、ownerReferences | 15章 |
| 4章 cgroup | 6章のrequests/limits、12章のリソース制限、13章のHPA |
| 4章 ネットワークの先にあるストレージのアタッチと、ストレージの拡張ポイント | 9章のCSI |
| 4章 pauseコンテナ | 7章のCNI |
| 5章 終了処理の競合 | 7章のEndpointSlice |
| 5章 Readiness Gate | 8章のLBとの連携 |
| 5章 サイドカーの自動注入 | 11章のMutating Admission |
| 9章 要求と実体を分けて紐付ける形（PVCとPV） | 10章のDRA |

## 分量の見込み

一般的な技術書の組版（1ページ40字×34行前後）で換算した見込み。

- 本文: 約285ページ（1〜3章で約52ページ、4〜15章で約233ページ）
- 付録: 約10ページ
- 前付けと後付けを含めて: 約300ページ

250〜280ページに抑えたい場合の調整案:

- 7章と8章をまとめる（約−15p）。一番影響の少ない削り方
- 12章を11章の後半に吸収する（約−5p）
