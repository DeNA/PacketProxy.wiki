## 概要

最近のスマホゲームやスマホアプリでは、クライアント-サーバ間通信で gRPC が使われるケースが増えてきました。
プログラムのデバッグやセキュリティ診断のため、gRPC通信をMITM（閲覧や改ざん）できると、とても便利です。

本ドキュメントでは、PacketProxyを利用して、gRPC通信をMITMする方法について解説します。

github.comで公開されている[gRPC](https://github.com/grpc)のexamplesに含まれるHelloworldプログラムのクライアント-サーバ間のgRPC通信を、実際にPacketProxyでMITMしていきます。


## 準備

### gRPCクライアントとgRPCサーバを構築

1. Macを用意しWifiに接続します
    - IPアドレスは 192.168.11.4 とします

2. Android端末を用意しWifiに接続します
    - IPアドレスは 192.168.11.20 とします

3. [gRPC公式のチュートリアル](https://grpc.io/docs/languages/cpp/quickstart/) を参考にして、[gRPC](https://github.com/grpc)のHelloworldプログラムをビルドします
    - Helloworldサーバ
      - grpc/examples/cpp/helloworld/greeter_server
    - Helloworldクライアント（Androidアプリ）
      - grpc/examples/android/helloworld
      - ビルド済みアプリは[ここ](https://grpc-download.funacs.com/helloworld.apk)からダウンロードできます。

4. ビルドした Helloworld サーバをデプロイします
    - ホスト名: grpc.funacs.com
    - ポート番号：50051

5. HelloworldクライアントをAndroidにインストールし、サーバにアクセスして動作確認します
    - grpc.funacs.com:50051にメッセージ`test`を送信し、`Hello test`を受信できれば問題なく動作しています

<img src="https://user-images.githubusercontent.com/1781263/189867981-180c5a5b-acdf-49f0-add6-609cea77da9a.png" width="20%" />


# PacketProxyでgRPC通信をMITMする

それでは、Helloworldプログラムのクライアント-サーバ間のgRPC通信をMITMしていきます。

#### 1. PacketProxyでHelloworldサーバを定義する

- `Options`タブの`Server`の`Add`ボタンをクリックしてサーバを定義します。
  - `サーバ名`: `grpc.funacs.com`
  - `サーバポート`: `50051`
  - `SSL/TLSを利用`: `なし`
  - `Encodeモジュール`: `gRPC`
    - gRPCパケットをPacketProxy上で綺麗にフォーマットして表示するためです。
  - `DNS偽装`: `なし`
  - `Upstream Http Proxy`: `なし`

- 最終的なサーバの設定は下記の通りです。

<img src="https://user-images.githubusercontent.com/1781263/189870782-8eabe240-d1e8-4172-89fa-02311026c4d1.png" width="50%" />


#### 2. PacketProxyでListenポートを定義する

- `Listen Port`: `50051` 
  - 基本的にはサーバのポート番号と同じポート番号（今回の例では`50051`）をListenするように設定しますが、クライアントから出力されたgRPCパケットを入力できるのであれば別のポート番号でも問題ありません。
- `Type`: `FORWARDER`
  - ポートから入ってきたパケットを、指定したサーバに直接流すことができます。
- `転送先サーバ`: `grpc.funacs.com:50051（gRPC)`
  - 先ほど定期したサーバを指定します。
- `署名に利用するCA証明書`: 何でも良い
  -  `FORWARDER` タイプはSSL通信以外には関与しないので、何を指定しても影響はありません。

- 最終的なListenポートの設定は下記の通りです。

<img src="https://user-images.githubusercontent.com/1781263/189868135-dc006998-7fa0-46f7-8fbc-1bfb14d4b89a.png" width="50%" />


#### 3. HelloworldクライアントでgRPC通信する

- HelloworldクライアントでgRPCメッセージをサーバに送ってみます。
  - ホスト名として、MacのIP（例：192.168.11.4）を指定します
  - ポート番号として、Listenポートとして定義した`50051` を指定します。
  - メッセージとして、`test` を指定し送信ボタンをタップします。

<img src="https://user-images.githubusercontent.com/1781263/189868179-85728158-79dd-4679-8018-54d82a7bd12f.png" width="20%" />

- すると、下記のようにPacketProxyでgRPC通信をMITMすることができました。

<img src="https://user-images.githubusercontent.com/1781263/189872665-72331c2d-3974-4bd0-860a-d3a96ff0d713.gif" width="50%" />



#### 4. 【応用】 DNS偽装 (DNS Spoofing) を利用してみる

- Helloworldクライアントにおいて、gRPCメッセージの送信先アドレスとして、PacketProxyが動作しているMacのIPアドレス(192.168.11.4)を指定できましたが、アプリによっては送信先の指定が難しいケースがあります。

- その場合には、DNS偽装を利用し、grpc.funacs.com の名前解決の結果が MacのIP（192.168.11.4）になるようにすることで、Hellowordクライアントを改変することなく、送信先を正規のサーバからPacketProxyに変更することができます。

- 設定方法は次の通りです。

DNS偽装にチェックを入れます。

<img src="https://user-images.githubusercontent.com/1781263/189868241-8519910d-cf28-4ac2-8683-f23cf47bf7c5.png" width="50%" />

DNSサーバを起動します。

<img src="https://user-images.githubusercontent.com/1781263/189868255-23f3413f-050f-4c0c-8059-3b1cec27c2f3.png" width="50%" />

Android端末のDNS設定で、DNSサーバとしてMacのアドレスを指定します。

<img src="https://user-images.githubusercontent.com/1781263/189868277-8021b865-8a91-425e-b3d9-946269822b1a.png" width="20%" />

以上でDNS偽装の設定は完了です。Androidクライアントで送信先を`grpc.funacs.com`にしたまま、PacketProxyでMITMできます。

<img src="https://user-images.githubusercontent.com/1781263/189868300-61aa9b60-8384-48cf-9e54-6aa8497c73c7.png" width="20%" />


# PacketProxyでSSL上のgRPC通信をMITMする

前章のgRPC通信は、SSLを利用していないgRPC通信でしたが、本章ではSSL上のgRPC通信もMITMしてみます。gRPC利用シーンとしては、SSL上でgRPCを利用することの方が一般的です。


#### 1. サーバとクライアントをSSL対応する

- HelloworldサーバとHelloworldクライアントをSSLを有効にしてビルドします。実際のやり方は割愛します。

- ビルドができたら、SSL対応したサーバをデプロイします。

  - ホスト名: grpc.funacs.com
  - ポート番号：50052

- SSL対応したクライアントは[ここ](https://grpc-download.funacs.com/helloworld-ssl.apk)からダウンロードできます。


#### 2. PacketProxyの設定を変更します

- `Server`の設定をします。
  - `サーバ名`: `grpc.funacs.com`
  - `サーバポート`: `50052`
  - `SSL/TLSを利用`: `有効`
  - `Encodeモジュール`: `gRPC`
  - `DNS偽装`: `なし`
  - `Upstream Http Proxy`: `なし`

- `Listen Port` の設定をします。
  - `Listen Port`: `50052` 
  - `Type`: `SSL_FORWARDER`
  - `転送先サーバ`: `grpc.funacs.com:50052（gRPC)`
  - `署名に利用するCA証明書`: `PacketPorxy per-user CA`

- 最終的なPacketProxyの設定は、下記の通りです。

<img src="https://user-images.githubusercontent.com/1781263/189874732-6ada6293-ad54-464a-8eeb-e301b391cc96.png" width="50%" />


#### 3. 動作確認する

- SSL対応したHelloworldクライアントを利用して、正常にSSL対応したサーバにアクセスできることを確認します。


#### 4. PacketProxyでMITMしてみる

1. DNS偽装のチェックボックスを入れます。
2. HelloworldクライアントでgRPCメッセージを送信します。
3. しかし、gRPCメッセージを送信してみると、MITMできず、次のようにSSLのエラーが表示されてしまいます。

<img src="https://user-images.githubusercontent.com/1781263/189868413-51089f8c-4d7f-4b3d-89ad-829aac93c337.png" width="20%" />

- これは、PacketProxyから送られてくるサーバ証明書がHelloworldクライアントに信頼されていないのが原因です。
- 詳しい解説は`SSL/TLS通信をMITMできる仕組み`を参照してください。


#### 5. Helloworldクライアントに PacketProxyのCA証明書 を信頼させる

- PacketProxyから送られてくるサーバ証明書の信頼性は、署名されている上位CAの証明書が信頼されているものかどうかで決定されます。サーバ証明書は、PacketProxyのCA証明書で署名されているのですが、PacketProxyのCA証明書はAndroidのトラストストア(信頼されたCA証明書のデータベース）に保存されていないので、サーバ証明書はエラー（＝信頼できない）になってしまうのです。
- つまり、PacketProxyのCA証明書をクライアントに信頼させれば良いことになります。
- 詳細な解説については[PacketProxyがSSL-TLS通信をMITMできる仕組み](https://github.com/DeNA/PacketProxy/wiki/PacketProxyがSSL-TLS通信をMITMできる仕組み)をご確認ください。
- 下記の4つの方法の内、いずれかの方法を使えば、クライアントにPacketProxyのCA証明書を信頼させることができます。
  1. PacketProxyのCA証明書を、Android端末のシステムのトラストストアに追加する
      - システムのトラストストアは、Read Onlyに設定されているため、改変するにはRoot化端末が必要となりますが、一番確実な方法になります。
  1. PacketProxyのCA証明書を、Android端末のユーザー定義のトラストストアに追加する
      - Androidにはユーザ定義のトラストストアというものが存在し、AndroidアプリがAndroid標準の通信ライブラリを使っている場合には、このトラストストアも参照してもらえます（Root化端末は必要ありません）。
      - しかし、今回のHelloworldアプリは、独自の通信ライブラリを利用しており、ユーザ定義のトラストストアを参照しないので、この方法は利用できません。
  1. Helloworldクライアントのコードを修正して、サーバ証明書のverify関数が機能しないように改ざんします。
      - この修正をしたapkを[ここ](https://grpc-download.funacs.com/helloworld-ssl-no-verify.apk)からダウンロードできます。
  1. Helloworldクライアントのコードを修正して、Androidシステムのトラストストアではなく、PacketProxyのCA証明書が入った独自のトラストストアを参照するようにします。
      - この修正は、余力のある方の課題とさせていただきます。


#### 5. 再度 MITM に挑戦

- PacketProxy CA証明書を信頼させた後、gRPCメッセージを送ると、無事にMITMできるようになりました。

<img src="https://user-images.githubusercontent.com/1781263/189868434-696cf750-b15a-4b78-b009-205c6fd3b9a7.png" width="20%" />
<img src="https://user-images.githubusercontent.com/1781263/189868455-c04b5903-3574-4b39-8070-685e75b85095.png" width="50%" />

#### 6. 【応用】 SSL_TRANSPARENT_PROXY を使ってみる

- `Type`として`SSL_FOWRADER`ではなく、`SSL_TRANSPARENT_PROXY`に変更してみます。
  - `SSL_TRANSPARENT_PROXY`を利用する場合は、`転送先サーバ`を指定する必要がありません。
- 変更しても問題なくMITMできることが確認できると思います。
- `SSL_TRANSPARENT_PROXY`を使うことで、転送先サーバを指定しなくても、SSLハンドシェイク時に交換されれるClientHelloメッセージ中のSNIフィールドに含まれているホスト名を参照して、自動的にPacketProxyが転送先を識別してくれるようになります。
- 複数のサーバへの通信がPacketProxyの同じListenポートに到着するような場合は、`SSL_TRANSPARENT_PROXY`が便利です。

<img src="https://user-images.githubusercontent.com/1781263/189868469-4de13104-9454-4ccc-9d57-3e1f4f691492.png" width="50%" />