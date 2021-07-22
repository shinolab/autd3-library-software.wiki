# TwinCAT

## ネットワークインターフェースが認識されない

* TwinCATが対応していない可能性があります. [サポートされているネットワークアダプターの一覧](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_overview/9309844363.html&id=)で確認することもできますが, **以下の方法のほうが確実です**.
  
1. TwinCAT3をインストールします
1. `C:\TwinCAT\3.1\Driver\System\TcI8254x.inf`を開き, 対応しているイーサネットアダプターの`Vendor ID`と`Device ID`を確認します
1. 自分のアダプターの`Vendor ID`と`Device ID`を確認します. 確認の仕方は以下のとおりです
    1. デバイスマネージャー→ネットワークアダプターの一覧から, イーサネットアダプターのプロパティを表示します

        ![](https://github.com/shinolab/autd3-library-software/wiki/images/driver.png)

    1. 次に, 「詳細」タブからハードウェアIDを選択します

        ![](https://github.com/shinolab/autd3-library-software/wiki/images/hardwareid.png)

    1. ここに書かれている`PCI\VEN_xxxx&DEV_xxxx`が先程の`TcI8254x.inf`に書いてあれば対応しています
