Microsoft Service Fabric サービス上でTCPリスナサービスを稼働できるのか、検証の為に作成しました。

Stateless サービスで稼働することを確認できました。

下記のサイトを参考にしました。
[Creating an external facing Azure Worker Role endpoint](http://blog.maartenballiauw.be/post/2010/01/17/Creating-an-external-facing-Azure-Worker-Role-endpoint.aspx)

実際の運用には、まだいくつかの課題があります。

・Azureポータルにて、ServiceFabricに対し複数のIPアドレスendpointを作成できない？

　　→ ServiceFabricセットで1ポート1サービスしか提供できない


・SSL

