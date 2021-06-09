# TwinCAT

## ネットワークインターフェースが認識されない

* TwinCATが対応していない可能性があります
  * `C:\TwinCAT\3.1\Driver\System\TcI8254x.inf`に対応しているイーサネットアダプターの一覧が書かれています
  * Vendor IDとDevice IDの確認の仕方は以下のとおりです
    * デバイスマネージャー→ネットワークアダプターの一覧から, イーサネットアダプターのプロパティを表示します
      ![](https://github.com/shinolab/autd3-library-software/wiki/images/driver.png)
    * 次に, 「詳細」タブからハードウェアIDを選択します
      ![](https://github.com/shinolab/autd3-library-software/wiki/images/hardwareid.png)
    * ここに書かれている`PCI\VEN_xxxx&DEV_xxxx`が先程の`TcI8254x.inf`に書いてあれば対応しています
