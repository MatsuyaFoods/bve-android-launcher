# BVE Android Launcher — 代替ランチャー試作計画

## 目的
NT RailPort（配布一時停止中）の代替として、Androidスマホ1台で BVE Trainsim 5 / 6 をプレイできるランチャーを作る。
BVE本体・路線データ・Microsoftランタイムは同梱しない。ユーザーが公式ZIPを用意し、SHA-256で検証してから使う。

## 検証済み基準（Xperia 1 VI / Snapdragon 8 Gen 3 / Adreno 750）
- ニュートラム200系・南港ポートタウン線 Ver.3.1.1（BVE6、387.1MB）：50〜60fps
- 沿岸マッコイBve線（151MB、一部BveEX）：50〜60fps
- JR埼京線（cocoa、BVE6専用）：30〜40fps

合格ライン：上記2路線で50fps以上、埼京線で30fps以上を維持すること。

## ベース方針
- ベースは upstream Winlator をフォークする。GameHubはクローズドソースのため使わない。GameNativeはストア指向で重いため、参考のみ。
- フォーク対象：`brunodev85/winlator-app`（ソース、LGPL-2.1）と `brunodev85/winlator`（配布・コンポーネント）
- ピンする版：v11.3.0（2026-12-10確認）。Wine 10.10系、Box64 0.4.4、Mesa Turnip 26.2.0、DXVK 2.4.1 の系統。
- ライセンス：LGPL-2.1として扱う。改造したLGPL対象ファイルのソースを公開し、Wine/Box64/Mesa/DXVK等のライセンス表示を残す。
- packageId `com.winlator` は安易に変えない。 bundled image / native renderer が `/data/data/com.winlator/` を前提にしているため。

## データ読み込み（展開後フォルダ方式）
- ZIP展開ではなく、展開後のファイルを読み込む。ユーザーがAndroid側で整理したフォルダをそのまま使う。
- 取り込み対象：BVE本体フォルダ（公式ZIPを展開したもの）と、Scenarios配下の路線・車両・音声・プラグイン。
- BveEX対応：BveEX本体は再配布しない。ユーザーが公式セットアップ（BveEx_*_Setup.exe）でWineプレフィックス内に導入するか、展開後のBveEXフォルダを持ち込む。拡張は `C:\Users\Public\Documents\BveEx\2.0\Extensions\` に置く方式を維持する。
- 車両フォルダ内の `*.dll` / `VehiclePluginUsing.xml` など、ワンマンプラグイン類はフォルダ構造ごと保持し、コピー時に除外・改変しない。
- 取り込みは差分コピー（変更ファイルのみ）とし、重複コピーを避ける。日本語フォルダ名は警告を出しつつ、可能な限り保持する（Wine側の文字化けに注意）。
- 検証時はBveEXを追加ダウンロードしていないため、BveEX必須シナリオは別途テスト項目とする。
- ローカルにAndroid SDKはないため、GitHub Actionsでビルドする。
- JDK 17、Android SDK 34、NDK r24、CMake 3.22.1（選んだWinlatorタグの app/build.gradle に合わせて固定する）。
- `git submodule update --init --recursive` → `./gradlew :app:assembleDebug`
- 成果物は debug APK（署名は後で keystore をGitHub Secretに入れて release 化）。

## BVE6プリセット（初期値）
- コンテナ：専用64bit、Windows 10、1280×720
- グラフィック：Turnip (Adreno) 26.2.0 / A7XX系、DXVK 2.4.1（代替：2.3.1、1.10.3）
- Box64：0.4.4、Performance（落ちる場合は Intermediate → Stability）
- CPU：全コア、ビデオメモリ 4096MB、オーディオ PulseAudio、Startup Essential、FPS表示ON
- インストール順：DirectX End-User Runtime → SlimDX Runtime .NET 4.0 x64 (Jan 2012) → 公式BVE6 ZIPを検証して展開 → 路線ZIP
- 日本語：Noto Sans CJK JP / IPAex を Fonts に入れ、`LC_ALL=ja_JP.UTF-8`。インストールパスと路線フォルダ名はASCIIに限定し、日本語パスは警告する。

## BVE5プリセット（第2段階）
- 別プレフィックス必須。Box86、.NET Framework 3.5（Wine Monoを先に入れない）、DirectX End-User Runtime。
- 32bit ATSプラグイン可。BVE6では32bitプラグインは使えない（64bitのみ）。

## 改造の最小範囲（overlay / patch方式）
1. 名称・アイコン・BVEホーム画面のみ追加。既存の Containers / Shortcuts / Input Controls は「詳細（Winlator）」に残す。
2. BVE6コンテナを初回に自動生成する。
3. BVE6.exe へのショートカットを自動作成し、ホームの「運転開始」からそのショートカット起動パスを呼ぶ。
4. `BVE6.icp`（タッチ運転台プロファイル）を `input_controls/` に追加し、`index.txt` に登録する。キー配置はBVE6の実際のキーボード設定から取る（推測で決めない）。
5. 初回セットアップウィザード：公式ZIP選択 → SHA-256検証 → プレフィックスへ展開 → ランタイム導入案内。

## 検証チェックリスト
- [ ] クリーンインストールで imagefs 展開が完了する
- [ ] BVE6コンテナが作れる（Turnip + DXVK 2.4.1 + Box64 0.4.4）
- [ ] 公式BVE6 ZIPの検証・展開ができる
- [ ] SlimDX / .NET の経路が記録されている（Wine Monoか実.NETか）
- [ ] ニュートラムで50fps以上、埼京線で30fps以上
- [ ] BVE6.icp でマスコン／ブレーキ／警笛／ATS確認が操作できる
- [ ] 64bit ATSプラグインが読める、32bitは正しく拒否・警告される
- [ ] コンテナのエクスポート／インポートができる

## 未確認事項
- 選んだタグの app/build.gradle の正確な SDK / NDK 値（クローン時に固定する）
- Adreno 750向けの正確な A7XX Turnip ビルド
- BVE6の確定キーボードマップ（.icp用）
- Wine MonoでSlimDXが足りるか、実.NET 4.xが必要か
