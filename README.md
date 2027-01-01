# Kubernetes for Cloud Developers
クラウド（の）開発者のための Kubernetes 入門

## 目次

リンクのない章は執筆予定です。

### 第1部 Kubernetesを貫く設計思想

1. [Kubernetesとコンテナ・オーケストレーション](01-what-is-kubernetes.md)
2. [ReconciliationループとKubernetesのアーキテクチャ](02-basic-architecture.md)
3. [Kubernetesオブジェクトの基本構造](03-object-structure.md)

### 第2部 Podの仕組み

4. [Podの実体](04-pod-internals.md)
5. [Podのライフサイクル](05-pod-lifecycle.md)
6. スケジューリングとリソース
7. Podの停止に備える

### 第3部 ネットワーク

8. クラスター内ネットワーク
9. クラスター外との通信とNetwork Policy

### 第4部 ストレージとデバイス

10. ストレージ
11. デバイス

### 第5部 セキュリティとマルチテナンシー

12. APIへのアクセス制御
13. Podのハードニング
14. マルチテナンシー

### 第6部 自動化と拡張

15. メトリクスとオートスケーリング
16. 拡張ポイントの全体像
17. カスタムコントローラーとCRD

### 付録

- 監視とトラブルシューティング

各章で書く内容の計画は、[執筆メモ](notes/outline.md)にまとめています。

## ライセンス

© 2026 Hiroshi Hayakawa (hhiroshell)

このリポジトリの内容は、[クリエイティブ・コモンズ 表示 4.0 国際 ライセンス（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)で提供します。

ただし、`images/irasutoya/` 以下の画像は CC BY 4.0 の対象外です。これらの画像には[いらすとや](https://www.irasutoya.com/)のイラストが含まれており、その著作権はいらすとや（みふねたかし氏）にあります。再利用する場合は、いらすとやの[ご利用について](https://www.irasutoya.com/p/terms.html)に従ってください。

`images/03-dont-think-feel.jpg` も CC BY 4.0 の対象外です。この画像は 1973 年に AP 通信が配信したブルース・リーの写真で、[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Photo_of_Bruce_Lee_distributed_by_the_Associated_Press_after_his_death.jpg) で米国のパブリックドメイン（PD-US-no notice）として公開されているものを使っています。
