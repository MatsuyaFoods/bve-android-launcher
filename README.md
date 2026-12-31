# BVE Android Launcher

Winlatorをベースにした、BVE Trainsim 5 / 6 用のAndroidランチャーです。
NT RailPort（配布一時停止中）の代替として作っています。

## 方式：オーバーレイ方式

このリポジトリにはWinlator本体のソースやバイナリは入っていません。
GitHub Actionsがビルド時にWinlator本体を取得し、ここにあるBVE用の変更を重ねてAPKを作ります。

- ベース：`brunodev85/winlator-app`、コミット `6179f856dc9b16f6c632e4d9ca2691180af0d181`（Winlator 11.3系）
- ライセンス：LGPL-2.1（Winlator由来）。詳細は `THIRD_PARTY_NOTICES.md` を参照。

## BVE本体・路線データは同梱しません

BVE Trainsim本体、路線・車両・音声データ、DirectX / SlimDX / .NETのインストーラーは、このリポジトリにもAPKにも含みません。
ユーザーが公式ZIPや展開後のフォルダを用意し、アプリ側で検証・読み込む形です。

データの取り込みはZIP展開ではなく、展開後のフォルダをそのまま読む方式です。
詳しくは `docs/DATA_IMPORT.md` を参照。

## ビルド方法

GitHubにプッシュすると、`.github/workflows/build.yml` が自動で動きます。

- JDK 17、Android SDK 35、NDK 24.0.8215888、CMake 3.22.1
- `./gradlew :app:assembleDebug` でデバッグAPKを作り、Actionsの成果物として保存します（14日間）

## 対象端末・検証基準

- Xperia 1 VI / Snapdragon 8 Gen 3 / Adreno 750
- ニュートラム200系・南港ポートタウン線：50〜60fps
- 沿岸マッコイBve線：50〜60fps
- JR埼京線：30〜40fps
- 小田急小田原線：BVE5.8互換モードでテスト。7キーはメインキーボード側の7を、レバーサー「切」・ブレーキ「非常」の状態で2回押す。

## ホーム画面の流れ

BVE本体のシナリオ選択画面と同じ流れです。

1. ホーム：シナリオ一覧（路線ごとにグループ分け、サムネイル付き）
2. 詳細：一覧の下部に詳細パネル（種別、始発駅→終着駅、所要時間など）
3. 運転開始：選択すると上部に「運転開始」ボタンが出る
4. ロード：「シナリオを読み込んでいます...」画面

詳細は `docs/HOME_UX.md` を参照。
