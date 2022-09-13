## 概要

PacketProxyがSSL/TLS通信をMITM（閲覧・改ざん・再送）する仕組みについて解説します。


## TLS通信を傍受・解読しているわけではない

PacketProxyは、下図のようにクライアント-サーバ間のTLS通信を傍受し、暗号データを解読しているわけではありません。

<img src="https://user-images.githubusercontent.com/1781263/189863783-ca2f5cb6-6f32-4315-9b0f-a49771b0b782.png" width="80%" />

ちなみにWiresharkはこの手法を利用しています（ただし、解読をしているわけではなく、ユーザが暗号鍵を設定することで復号しています）。


## ２つのTLS通信を利用

PacketProxyは、下図のようにクライアント側とサーバ側で異なる2つのTLS通信を実行することでMITMしています。

<img src="https://user-images.githubusercontent.com/1781263/189863820-86abd622-cd46-4e5f-bec6-35e8d221a69b.png" width="80%" />

ただし、このままMITMしようとすると、クライアント側のTLS通信はTLSエラーで失敗します。

理由はクライアントはTLS通信のハンドシェイク時に、通信相手が確かにサーバであること（真正）をチェックするからです。


## クライアントを騙す！？

クライアント側のTLS通信を成功させるには、実際の通信相手がPacketProxyにも関わらず、クライアントを騙して、サーバと通信しているように見せかける必要があります。

クライアントを騙すには、クライアントによるサーバの真正チェックの仕組みを知る必要があります。


## クライアントによるサーバの真正チェックの仕組み

クライアントは、通信相手から送られてきたサーバ証明書をチェックすることにより、通信相手が確かに通信したい相手であることを確認します。

クライアントによる、特に重要なチェック項目は、下記の2つです。
  - サーバ証明書に記載されたサーバ名のチェック
    - サーバ証明書に記載されたサーバ名リストに、接続しようとしているサーバ名が含まれていることをチェックします。
  - サーバ証明書を署名したCA証明書のチェック
    - サーバ証明書が信頼されたCA証明書で署名されていることをチェックします。
      - クライアントは、トラストストアという信頼されたCA証明書データベースをあらかじめ持っており、サーバ証明書がトラストトアのいずれかのCA証明書によって署名されているかどうかをチェックします。

例として、Chromeブラウザで https://example.com/ へMITMをせずに通常アクセスした場合のサーバ証明書と署名に利用されているCA証明書を見てみます。

<img src="https://user-images.githubusercontent.com/1781263/189863862-be2e7377-267e-4722-85c1-576363720957.png" width="80%" />

上図の赤矢印の通り、サーバ証明書の`証明書のサブジェクトの代替名`（SAN: Subject Alternative Name）に、サーバ名として`example.com`が含まれていることが分かります。

また、上図の青矢印の通り、サーバ証明書の署名については`DegiCert Global Root CA`によって`DegiCert TLS RSA SHA256 2020 CA1`が署名され、さらに`DegiCert TLS RSA SHA256 2020 CA1`によって`www.example.org(サーバ証明書)`が署名されていることが分かります。

ちなみに`DegiCert Global Root CA`は、下図のようにOSのトラストストアに登録されているCA証明書です。つまり、信頼されたCA証明書から署名されたサーバ証明書ということになります。

<img src="https://user-images.githubusercontent.com/1781263/189863886-9bfff7eb-bc28-4675-84fa-a42b9b03c850.png" width="80%" />
　

## MITMのためにPacketProxyはクライアントを騙す

それではPacketProxyでMITMした状態で、Chromeブラウザから https://example.com/ へアクセスしてみます。

すると、PacketProxyから、PacketProxyのCA証明書によって署名され、サーバ名として`example.com`を含むサーバ証明書が送られてきました。

<img src="https://user-images.githubusercontent.com/1781263/189863907-bb6b75c0-4514-4b38-90d6-de74d47fb25c.png" width="80%" />

あらかじめPacketProxyのCA証明書をOSのトラストストアに追加しておくことで、PacketProxyがChromeの通信をMITMできるようになることが分かると思います。

各OSのトラストストアにPacketProxyのCA証明書を登録する方法については[PacketProxyのCA証明書の各OSへのインストール方法](https://github.com/DeNA/PacketProxy/wiki/PacketProxyのCA証明書の各OSへのインストール方法)
を確認してください。

