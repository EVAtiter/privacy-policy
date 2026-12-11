# Privacy Policy / プライバシーポリシー

**Last updated / 最終更新日: 2026-12-10**

This page is the privacy policy for the apps published by **EVA Titer** that are
listed in the table below.
本ページは、**EVA Titer** が公開するアプリのうち、下表に掲載したものの
プライバシーポリシーです。

> ⚠️ **Apps that are not listed below are not covered by this page.**
> Some apps have their own policy in their own support repository.
> **下表に無いアプリはこのページの対象外です。** アプリによっては、それぞれの
> サポートリポジトリに個別のポリシーがあります。

---

## Apps covered / 対象アプリ

| App / アプリ | Platform | Network / 通信 | Stored on device / 端末内に保存するもの |
|---|---|---|---|
| **EVA Calc Nixie** | macOS / iOS / iPadOS | None<br>なし | Settings (mode, display, colors; the window position on macOS); the displayed value and memory when the app quits (on iOS / iPadOS, when it goes to the background)<br>設定（モード・表示・配色。macOS 版は窓の位置も）、終了するとき（iOS / iPadOS 版は背後に回ったとき）の表示中の値とメモリ |
| **Gauge Box** | iOS / iPadOS / macOS | Only the user's own Mac paired with the app, over the local network or USB (on macOS: including the same Mac, over the local network only)<br>アプリとペアリングした利用者自身の Mac のみ（ローカルネットワークまたは USB。macOS 版は同じ Mac を含み、ローカルネットワークのみ） | Pairing keys in the Keychain; a random ID for this device; display settings; the layout and images received from the paired Mac<br>キーチェーン内のペアリングの鍵、この端末の ID（乱数）、表示の設定、ペアリングした Mac から受け取ったレイアウトと画像 |
| **Gauge Box Plus** | macOS | Only Gauge Box Station on the user's own Macs paired with the app (including the same Mac), over the local network<br>アプリとペアリングした利用者自身の Mac の Gauge Box Station のみ（同じ Mac を含む・ローカルネットワーク） | Pairing keys in the Keychain; a random ID for this app; the pages to show and each window's position, size, and display mode; the last layout received from each paired Mac<br>キーチェーン内のペアリングの鍵、このアプリの ID（乱数）、出すページとウインドウごとの位置・大きさ・表示のしかた、ペアリングした Mac ごとに最後に受け取ったレイアウト |
| **HLS Stream Player** | iOS | Only the streaming server the user enters<br>利用者が入力した配信サーバーのみ | Stream settings; user name and password in the Keychain<br>ストリームの設定、Keychain 内の ID とパスワード |

*New apps are added as rows. / 新しいアプリは行を追加します。*

---

## 日本語

### 1. 収集する情報

**本ポリシーの対象アプリは、いかなる個人情報も収集しません。**

具体的には、以下のいずれも行いません。

- ユーザーアカウントの作成・管理
- 氏名・メールアドレス・電話番号などの個人情報の取得
- 位置情報の取得
- アプリ使用状況や利用統計の収集
- 広告 ID・追跡 ID の収集
- 連絡先・カレンダー・写真などの機密データへのアクセス

### 2. 端末内に保存されるデータ

対象アプリは、設定などのデータを**利用者の端末内にのみ**保存します。何を保存するかは
アプリごとに異なるため、上の「対象アプリ」の表を参照してください。

**これらのデータが外部へ送信されることはありません。** アプリを削除すると消えます。

**認証情報（ID・パスワード）を扱うアプリでは、OS の Keychain に保存します。**
他のアプリから読み出すことはできません。

### 3. ネットワーク通信

**対象アプリは、解析・広告・利用統計の送信を目的とした通信を一切行いません。**
アップデートの確認も行いません（更新は App Store など OS の仕組み経由でのみ配信されます）。

通信を行うかどうか、行う場合の相手先はアプリごとに異なります。上の表を参照してください。
**通信を行うアプリであっても、その相手先は利用者自身が指定したサーバーや機器に限られます。**

> ⚠️ **暗号化されていない接続（http）について**
>
> 利用者がサーバーの URL を入力するアプリでは、`http://` の接続を選ぶこともできます。
> その場合、**ID とパスワードは暗号化されずに送信されます。** これは HTTP という
> 仕組みの性質であり、アプリ側で防げるものではありません。社内ネットワークや VPN の
> 内側でのみお使いください。**該当するアプリは、その旨を画面上にも表示します。**

### 4. 第三者サービス

対象アプリは、Google Analytics・Firebase をはじめとする**解析 SDK・広告 SDK を
一切利用していません。**

### 5. クラッシュ情報

**対象アプリ自身がクラッシュレポートを送信することはありません。**

ただし、端末の設定で「**App デベロッパと共有**」を有効にしている場合、Apple から
開発者へクラッシュ情報が提供されることがあります。**これは Apple が提供する仕組み**で
あり、対象アプリが送信するものではありません。共有するかどうかは、端末の
「設定 → プライバシーとセキュリティ → 解析および改善」で変更できます。

### 6. 児童のプライバシー

対象アプリは特定の年齢層を対象としたものではなく、13 歳未満の児童から意図的に
個人情報を収集することはありません。

### 7. 本ポリシーの変更

本ポリシーは予告なく改定される場合があります。変更したときは、冒頭の「最終更新日」を
更新します。

### 8. お問い合わせ

- GitHub Issues: https://github.com/EVAtiter/privacy-policy/issues

---

## English

### 1. Information We Collect

**The apps covered by this policy do not collect any personal information.**

Specifically, they do NOT:

- Create or manage user accounts
- Collect names, email addresses, phone numbers, or any other personal data
- Access location data
- Collect usage statistics or analytics
- Collect advertising or tracking identifiers
- Access sensitive data such as Contacts, Calendar, or Photos

### 2. Data Stored on the Device

The covered apps store settings and similar data **only on the user's device**.
What is stored differs per app; see the "Apps covered" table above.

**None of this data is transmitted anywhere.** It is removed when the app is deleted.

**Apps that handle credentials store them in the operating system Keychain**, where
other apps cannot read them.

### 3. Network Communication

**The covered apps never communicate for analytics, advertising, or usage
statistics.** They do not check for updates either; updates are delivered only through
the App Store or other operating system mechanisms.

Whether an app communicates at all, and with whom, differs per app; see the table
above. **Even for apps that do communicate, the destination is limited to a server or
device the user specified.**

> ⚠️ **About unencrypted (http) connections**
>
> In apps where the user enters a server URL, an `http://` address may be used. In that
> case **the user name and password are sent without encryption.** This is inherent to
> HTTP and cannot be prevented by the app. Use such connections only inside a private
> network or a VPN. **Apps to which this applies show a warning on screen.**

### 4. Third-Party Services

The covered apps use **no analytics or advertising SDKs**, including Google Analytics
and Firebase.

### 5. Crash Information

**The covered apps never send crash reports themselves.**

However, if you have enabled **"Share with App Developers"** on your device, Apple may
provide crash information to the developer. **This is a mechanism provided by Apple**,
not something the app transmits. You can change it in Settings → Privacy & Security →
Analytics & Improvements.

### 6. Children's Privacy

The covered apps are not directed at any specific age group and do not knowingly
collect personal information from children under 13.

### 7. Changes to This Policy

This policy may be revised without prior notice. When it changes, the "Last updated"
date at the top of this page is updated.

### 8. Contact

- GitHub Issues: https://github.com/EVAtiter/privacy-policy/issues
