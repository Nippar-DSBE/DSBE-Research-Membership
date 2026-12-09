# DSBE Research Membership 日本語案内

**One membership. Two products.**

**月額25 USD — ソースコード・研究開発アップデート**

DSBE Research Membershipは、Design Studio Butterfly Effectが独自に研究開発するソフトウェアのソースコード会員制度です。

3D Gaussian Splatting、空間コンピューティング、AIを活用したクリエイティブツールの研究開発を行っています。

現在、以下の2製品を提供しています。

- DSBE Splat Editor
- Spatial Modeling for Apple Vision Pro

[DSBE Research Membershipに加入する（月額25 USD）](https://github.com/sponsors/Nippar-DSBE)

GitHub SponsorsによるPrivate Repositoryへの自動招待設定は完了しています。実際の会員による加入からアクセスまでの一連の動作確認は未実施です。

既存無料OSSは無料・既存ライセンスのままです。

[English](README.md) ·
[会員条件](MEMBERSHIP.md) ·
[商用ライセンス全文](DSBE-COMMERCIAL-LICENSE.md) ·
[特定商取引法に基づく表記](LEGAL_DISCLOSURE.md) ·
[継続課金・解約・返金](CANCELLATION-AND-REFUNDS.md) ·
[既知の制限事項](KNOWN_LIMITATIONS.md)

---

## 01 — DSBE Splat Editor

3D Gaussian Splattingデータを編集するための研究開発ソフトウェアです。

開発者、研究者、プロフェッショナルクリエイターを対象とし、Gaussian Splattingデータのクリーニング、物体選択、色調補正、欠損領域の補完などの機能を提供します。

### デモ動画



https://github.com/user-attachments/assets/00f5dfe4-e522-4053-ad1d-e729b8eae530

>

### 主な機能

- PLYインポート・エクスポート
- 選択・削除
- Undo / Redo
- Floater Cleanup
- Smart Cleanup（密度・孤立点フィルター）
- Connected Component Cleanup（接続グループ解析）
- Shadow Correction（影・色調補正）
- AI Object Selection（AI物体選択）
- Multi-View Selection（複数視点による選択）
- Volumetric Selection / Refinement（空間的な選択・調整）
- Automatic Surface Repair（表面補完）

### 確認環境

- Windows 11 Home
- NVIDIA GeForce RTX 5080 / VRAM 16GB
- RAM 64GB
- Chrome
- Node.js
- Python / PyTorch / CUDA（AI選択機能）

通常の編集機能にはPythonのAIバックエンドは不要です。
AI物体選択にはローカルCUDAバックエンドを使用します。

上記は確認環境であり、最低動作要件ではありません。
AMD・Intel GPU、macOS、Linux、より少ないVRAMでの動作は保証していません。

詳細な確認環境は[英語版README](README.md)をご確認ください。

### 注意事項

AI Object Selection / Multi-View / Volumetricは実験的な機能です。
精度・速度・Volumetric範囲の最適化を予定していますが、時期は保証しません。

Automatic Surface Repairは周囲または手動参照Gaussianの属性による概ね平面の補完で、生成AIによる完全な背景復元ではありません。

---

## 02 — Spatial Modeling

**Apple Vision Pro向けネイティブ空間モデリングソフトウェア**

SwiftUI、RealityKit、SolidCoreを使用し、空間内で3Dモデルを直接操作・編集するための研究開発ソフトウェアです。

Mesh ModeとCAD Modeを搭載し、ポリゴンメッシュとCAD形状の両方を扱うことができます。

**現在の会員向けリリース：v0.2.0**

### デモ動画

<

https://github.com/user-attachments/assets/c6eb00ab-6227-4cb2-8c1e-24e38a4a5a42

>

### 主な機能

- visionOSネイティブアプリケーション
- Mesh Mode / CAD Mode
- Box / Sphere / Cylinder / Cone
- Object / Vertex / Edge / Face編集
- Gaze & Pinchによる直接操作
- 外部3Dモデルの編集
- 対応形状のMesh・CAD相互変換
- CAD Boolean演算
- CAD Face Push/Pull
- オブジェクトの移動・回転・拡大縮小
- Undo / Redo
- GLBインポート・エクスポート（Mesh Mode）
- STLエクスポート（Mesh / CAD Mode）
- Solid / Solid + Wireframe / Wireframe表示
- メッシュ解析・Adaptive Wireframe
- Tripo AIによる3Dモデル生成
- 生成モデルのローカル保存・再インポート
- Smart Mesh（実験的機能）
- Direct Touch（実験的機能）

### Generate. Grab. Edit.

Tripoを使用してテキストから3Dモデルを生成し、Apple Vision Proの空間内で直接編集できます。

生成されたオリジナルモデルはローカルに保存され、再インポートできます。

**Tripoの利用には利用者自身のAPIキーが必要です。**
Tripo APIの利用料金はMembership料金に含まれません。

### 開発・利用環境

- Apple Vision Pro
- macOS
- Xcode
- SwiftUI
- RealityKit
- SolidCore（Rust）

ソースコードでの提供となります。
Xcodeを使用したビルド・実機へのインストールが必要です。
App Storeで配布する完成済みアプリではありません。

### 注意事項

- Smart MeshとDirect Touchは実験的な機能です。
- 高密度メッシュでは選択精度や編集性能が低下する場合があります。
- AI生成モデルのトポロジー品質は一定ではありません。
- 非対応または安全に処理できないGLBは読み込みを拒否する場合があります。
- CAD編集・変換には対応形状の制限があります。
- すべてのモデル・操作方法・表示方式の組み合わせを実機検証したものではありません。
- GLBインポート修正後のエクスポート・再インポートの一連の実機検証は今後の課題です。

### 無料OSS版

初期バージョンのSpatial Modeling v0.1.0は、引き続きMITライセンスで無料公開しています。

[Spatial Modeling — 無料OSS版](https://github.com/Nippar-DSBE/Spatial-Modeling)

---

## DSBE Research Membership

**月額25 USDで2製品のソースコードにアクセスできます。**

- DSBE Splat Editor
- Spatial Modeling
- 提供済みの製品ドキュメント
- 会員期間中に提供される研究開発アップデート
- 適用ライセンスの範囲内での商用利用
- ソースコードの内部改変
- AIを活用した機能追加

両製品は開発者、研究者、プロフェッショナルクリエイター向けの実験的な研究開発ソフトウェアです。

[GitHub Sponsorsから加入する](https://github.com/sponsors/Nippar-DSBE)

## 利用条件・商用利用

商用業務、改変、AIによる機能追加、制作成果物の販売・受託制作を、適用ライセンスの範囲内で許可します。

取得済み版は退会後もライセンス範囲で継続利用できます。
退会後はPrivate Repositoryおよび今後のアップデートへのアクセスが終了します。

DSBE独自ソースの無断配布・転売は不可です。
外部製品・サービスへのDSBE独自コードの組込みは別途許諾が必要です。
既存MITライセンスおよび上流OSSの権利は制限しません。

法人所属でも、DSBE独自ソースへアクセスする開発者ごとにライセンスを取得し、各自の個人GitHubアカウントで会員になります。

法人Organization名義の支援は、社員への自動招待やライセンス席を付与しません。
共有ログインや未許諾者への独自ソース提供は禁止です。

## 加入方法

1. 会員条件、商用ライセンス、特定商取引法に基づく表記、解約・返金条件を確認してください。
2. 開発者本人の個人GitHubアカウントでログインしてください。
3. GitHub Sponsorsの月額25 USDのMembershipを選択してください。
4. 継続課金額、請求日、手数料・税金などを確認し、決済してください。
5. Private Repositoryへの招待を承認してください。
6. 各製品のソースコードおよびドキュメントをご利用ください。

DSBEが定める最低契約期間はありません。
解約はGitHub Sponsorsから行ってください。
外部サービスの利用料金は別途必要となる場合があります。

詳細は[継続課金・解約・返金条件](CANCELLATION-AND-REFUNDS.md)をご確認ください。

## 提供時期

通常はGitHub Sponsorsによる決済後、自動招待を通じて提供します。

自動招待に問題が発生した場合は、決済後3営業日以内のアクセス提供を目標とします。
ソースコードの利用には利用者による招待承認が必要です。

招待が届かない場合はdsbe2023@gmail.comへお問い合わせください。

3営業日は対応目標であり、確約した提供期限ではありません。

## 利用規約・法定表示

- [会員条件](MEMBERSHIP.md)
- [商用ライセンス全文](DSBE-COMMERCIAL-LICENSE.md)
- [特定商取引法に基づく表記](LEGAL_DISCLOSURE.md)
- [継続課金・解約・返金](CANCELLATION-AND-REFUNDS.md)
- [既知の制限事項](KNOWN_LIMITATIONS.md)

製品ごとのライセンス適用範囲および第三者ライセンスは、各製品のソースコード配布物に含まれます。

## サポート・お問い合わせ

個別技術サポート・全GPU/OS動作・特定用途への適合・将来の機能提供時期は保証しません。

問い合わせ：dsbe2023@gmail.com

Design Studio Butterfly Effect（個人事業）

正式氏名・住所・電話番号の請求開示については法定表示ページを確認し、申込判断前に必要情報を受領してください。

この公開Repositoryは製品紹介、デモ動画、会員条件の案内を目的としています。
製品のソースコード、モデル、顧客データ、実行バイナリは含まれません。

---

**Design Studio Butterfly Effect**

Independent Research & Development

3D Gaussian Splatting / Spatial Computing / AI-powered Creative Tools
