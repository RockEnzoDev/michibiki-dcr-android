# みちびき災危通報ビューア（Android）

屋外や通信圏外で、対応受信機から届いたみちびきの災害・危機管理通報を読みやすく表示するための単体Androidアプリです。Meshtastic公式Androidアプリ、CoT、旧コロンバ改修版に依存しません。

**v0.2はBluetooth試験版です。T1000-Eとの実機往復は未確認。端末標準の防災警報や防災無線等の代わりにはなりません。**

## 試し方

1. SenseCAP T1000-Eに対応ファームを用意し、ファーム側でL1Sと投稿先の副チャンネルを設定してください。このアプリはノードの設定を書き換えません。
2. 公式アプリなどがノードにつながっていれば切断し、このアプリで「受信機を探す」→T1000-Eを選択します。端末にペアリング確認が出たら、受信機の設定と照らし合わせて操作してください。
3. 接続中にノードが送った通報は「通報一覧を開く」に保存します。接続中と未接続は区別します。Bluetoothだけでも動作する設計で、アプリはインターネット権限を持ちません。
4. ハードが無くても「通報一覧を開く」→「表示テストを開く」で疑似通報を確認できます。

Android 12以降では「付近のデバイス」、Android 8〜11では検索時に位置情報権限が必要です。バックグラウンド・画面消灯中の受信は対象外です。

## 入力の仕様と限界

- [T1000-E向けforkの 74af928](https://github.com/qpsk1234/firmware/commit/74af92820f2ce98ea5edb00f623ce8cdfc8771da) の [L1s.h](https://github.com/qpsk1234/firmware/blob/74af92820f2ce98ea5edb00f623ce8cdfc8771da/src/gps/L1s.h) を参照。現行のMT43はノード側で日本語本文に展開されます。MT44はそのforkから届くDCX受信通知のみ表示し、本文は復号しません。
- [Meshtasticの公開BLEクライアント仕様](https://github.com/meshtastic/meshtastic-sdk/blob/main/docs/protocol.md) で設定要求、通知と読み取りを行います。チャットの送信、チャンネルやGPS設定の変更は行いません。ノード側の当該forkがLoRaへ投稿する動作は変えません。
- 現行forkの日本語テキストを対象にし、接続中のノードの識別子と一致する投稿だけを保存。長文の分割は順にそろったときだけ復元し、本文はそのまま表示。旧Base64投稿、全機種、共通の専用portnumには未対応。
- 本文には機械判定用の出典・危険度・更新IDがないため、自動で緊急警報にしません。訓練は明示し、訂正・取消は受け取った文章を残しますが、元の通報への自動ひも付けはしません。発表時刻も本文の表記から補正や推定をしません。
- 切断中にノードが受けた通報の取り戻しは未対応。地図は後工程です。
- アダプターは `DcrSource`、現在の機種向け実装は `T1000eBle`・`ForkDcr`・`MeshWire`。共通の形式が決まったら表示・保存側を保ったまま追加できます。

## ビルドとテスト

[v0.2のソース一式](./michibiki-dcr-android-source-v0.2.zip)を展開してから、JDK、Android SDK Platform 34・Build Tools 34、bash、zip/unzip を用意してください。[v0.1の表示確認版ソース](./michibiki-dcr-android-source-v0.1.zip)も保存してあります。

```sh
export ANDROID_SDK_ROOT=/path/to/android-sdk
bash scripts/test.sh
bash scripts/build.sh
```

ビルド出力は `build/michibiki-unsigned.apk`。インストールには別途テスト用の署名が必要です。ソースに署名鍵は含めません。v0.1表示版とは別にインストールできます。

テストには架空の受信データを使用しています。実際の警報は送信していません。
