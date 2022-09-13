# 概要

PacketProxyを利用してTLS通信をMITMするには、各OSのトラストストアへPacketProxyのCA証明書をインストールすることが必要になります。

手順の流れは、PacketProxyのCA証明書をエクスポート後、それを各OSのトラストストアにインストールするという流れになります。

# 1. PacketProxyのCA証明書のエクスポート

- PacketProxyの`Options`タブの下図に示すボタンからエクスポートできます。
  - 出力ファイル名は、`packetproxy-ca.crt`とします。
  - 出力フォーマットは、自動的にDER（バイナリ形式）になります。

<img src="https://user-images.githubusercontent.com/1781263/189926195-b0ce46e3-659e-4ee6-a3d6-bcc3611ae696.png" width="70%" />


# 2. 各OSのトラストストアへのインストール方法

## Androidへのインストール方法

### システムのトラストストアにインストールする方法 （Root化端末が必要）

下記の手順で、システムのトラストストアにCA証明書をインストールできます。

```sh
$ openssl x509 -inform der -in packetproxy-ca.pem -out packetproxy-ca.pem
$ openssl x509 -noout -subject_hash_old -in packetproxy-ca.pem
16b7b0ea
$ mv packetproxy-ca.pem 16b7b0ea.0
$ adb push 16b7b0ea.0 /sdcard/
$ adb shell
android> su
android# mount -o rw,remount /system
android# cp /sdcard/16b7b0ea.0 /system/etc/security/cacerts/
android# chmod 644 /system/etc/security/cacerts/16b7b0ea.0
android# mount -o ro,remount /system
```

また、もしMagiskを利用しているのであれば、CA証明書をMagiskモジュールにしておき、それをMagiskからインストールすることでCA証明書をデプロイすることもできます。


### ユーザ定義のトラストストアにインストール （Root化端末必要なし）

Root化端末を持っていない場合は、下記の方法で、CA証明書をユーザ定義のトラストストアにインストールすることができます。

1. PacketProxyのCA証明書をAndroid端末にコピーします。
    ```sh
    $ adb push packetproxy-ca.crt /sdcard/Download/
    ```

2. Androidのシステム設定画面からCA証明書をインポートします。

<img src="https://user-images.githubusercontent.com/1781263/189926287-747c4aef-e64b-423b-90b6-ebfc150b701b.png" width="30%" />

さらに、下記の手順で、アプリ毎にユーザ定義のトラストストアの利用許可設定をしておく必要があります。

1. APKを展開します。
    - Apktool等のツールを使ってAPKを展開します。

2. 展開したAPKのAndroidManifest.xmlを修正します。
    - 下記のように`AndroidManifest.xml`に`networkSecurityConfig`を追加します。
      ```xml: AndroidManifest.xml
      <application android:networkSecurityConfig="@xml/network_security_config" ...>
      ```

3. 展開したAPKにネットワークセキュリティ設定を追加します。
    - 下記内容のxmlファイルを`res/xml/network_security_config.xml`に追加します。
      ```xml: network_security_config.xml
      <?xml version="1.0" encoding="utf-8"?>
      <network-security-config>
          <base-config cleartextTrafficPermitted="true">
              <trust-anchors>
                  <certificates src="system"/>
                  <certificates src="user"/>
              </trust-anchors>
          </base-config>
      </network-security-config>
      ```

4. APKをリパッケージ・署名し、Androidにインストールします。
    - Apktool等を使ってAPKをリパッケージし、apksignerで署名した上で、Androidにインストールします。

注意点として、アプリによってはユーザ定義のトラストストアを利用せず常にシステムのトラストストアのみ利用するケースや、独自のトラストストアを使うケースもあります。そのような場合には、別の方法（例えばコード改ざんをしてTLSライブラリ中のサーバ証明書のチェック関数（verify関数）を無効にする等）が必要になります。


## iOSへのインストール

iOSのシステムのトラストストアへCA証明書をインストールするには、Apple Configuratorを使います。Jailbreak端末は必要ありません。

1. MacでApple Configuratorを起動します。
2. `ファイル`メニューから`新規プロファイル`を選択します。
3. 新規プロファイル設定画面の左ペインから`証明書`機能を選択し、右ペインの`構成`ボタンからpacketproxy-ca.crtを下記のように読み込ませます。

<img src="https://user-images.githubusercontent.com/1781263/189926335-2aa212b2-93da-4777-8631-6114699b6c7b.png" width="70%" />

4. packetproxy-ca.mobileconfigとして、任意のディレクトリにプロファイルを保存します。
5. ライトニングケーブルでiPhoneをMacに接続します。
6. AppleConfigurator上でiPhoneが検出されるので、検出したiPhoneを選択後`Action`→`追加`→`プロファイル`から、先ほど作成したプロファイルをiPhoneにインストールしてください。
7. プロファイルをiPhoneにインストールできたら、iPhoneの`設定`→`一般`→`情報`→`証明書信頼設定`から下記のようにCA証明書を有効化すれば完了です。

<img src="https://user-images.githubusercontent.com/1781263/189928183-b4cb09c9-0785-40ee-96b7-ee03855f78f5.png" width="30%" />


もしJailbreak端末を利用しているのであれば、SSL Kill Switch 2等のツールを使うことで、サーバ証明書のverify処理自体を無効化するという荒技を使うこともできます。


## MacOSへのインストール

1. Finderでpacketproxy-ca.crtをダブルクリックすることで、キーチェーンアクセスアプリにCA証明書をロードします。

<img src="https://user-images.githubusercontent.com/1781263/189928808-460193b3-d301-429d-8ffe-ae9f2419b3ba.png" width="70%" />

2. ロードしたCA証明書に対して`右クリック`→`情報を見る`を選択し、プロパティを表示します。
3. プロパティのドップダウンリストで`常に信頼`を選択し保存します。

<img src="https://user-images.githubusercontent.com/1781263/189926564-7cdff541-4496-456a-9e6c-eec958b0b6ee.png" width="70%" />

## Windowsへのインストール

- DigiCertの[Webページ](https://knowledge.digicert.com/ja/jp/solution/SO23057.html)を参考にしてインストールできます。