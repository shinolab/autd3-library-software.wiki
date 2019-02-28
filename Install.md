執筆日時: 2019/01/21  
最終確認日時: 2019/01/21

### 必要なもの ###

()内は最終確認時のverです.

* Hardware
  * AUTDv3
  * 24V電源
  * Cat5e以上のLANケーブル
* Software
  * Visual Studio 2017 (15.9.5)
  * TwinCAT 3.1 (3.1.4022.25)
  * CMake (3.13.3)
*  Library
  * Eigen 3 (3.3.7)
  * Boost (1.69.0)

とりあえず動かすなら以上を用意すればいいです.

ただ, 追加で

* Git (2.20.1)

もあったほうが良いです.

### 手順 ###

#### 1. Visual Studio 2017 Community Editionのインストール ####

まずは[公式サイト](https://visualstudio.microsoft.com/ja/thank-you-downloading-visual-studio/?sku=Community&rel=15)からVS2017をダウンロードし, インストールします.
![screenshot.2](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.2.png)
**.Net デスクトップ開発**と**C++によるデスクトップ開発**が入っていればいいです. 

既にVS2017がインストールされている場合も,  同様に上記インストーラからこの二つが入っていることを確認してください．

だいぶ時間がかかるので気長に待ちます.

#### 2. Gitのインストール ####

[公式サイト](https://git-scm.com/)からGitをダウンロードし, インストールします.

途中で色々聞かれますが, 基本デフォルトのままで大丈夫です.

ただし, default editorの設定だけは好きな奴に変えておくことをお勧めします(あまり使わないですけどね...). 個人的にはVSCodeを使ってます.

#### 3. TwinCATのインストール ####

[公式サイト](https://www.beckhoff.co.jp/english/default.htm)からTwinCat 3.1 XAEをダウンロードし, 適当に解凍して, インストールします.

ダウンロードには登録が必要かもしれません.

インストール時のusernameは適当でorganizationは空欄で大丈夫です.

**注意: 途中でVS2017とのIntegrationのチェックを外して, VS2013 shellのinstallにチェックを入れてください.**
![screenshot.3](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.3.png)
インストール後, "C:\TwinCAT\3.1\System\win8settick.bat"を右クリックして, 「管理者として実行」を行ってください.

念のため, 再起動をお勧めします.

#### 4. Eigen3のインストール ####

[公式サイト](http://eigen.tuxfamily.org/index.php?title=Main_Page)から Eigen3のlatest stable releaseをダウンロードし, 適当に解凍します.

解凍した物を適当な場所に置いておきます.

ここでは, 名前を"Eigen3"に変更し, C直下に"Lib"フォルダを作り, その中に置きました.
![screenshot.4](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.4.png)
最後にこのパス(この例だとC:\Lib\Eigen3)をシステム環境変数PATHに追加します.

#### 5. Boostのインストール ####
  
[公式サイト](https://www.boost.org/users/download/)からwindows versionをダウンロードし, 適当に解凍します.

解凍した物を適当な場所に置いておきます.

ここでは, C直下の"Lib"フォルダ中に置きました.  
  
次にコマンドプロンプトを起動します. 起動は「Winキー+R」で"ファイル名を指定して実行"から"cmd"と打つのが簡単です.

起動後, 解凍フォルダまで移動します.

`cd C:\Lib\boost_1_69_0`

を入力しEnter, 該当フォルダまで移動したら

`bootstrap.bat`

と入力しEnter.
最後に

`b2.exe toolset=msvc-14.1 link=static runtime-link=static,shared --build-dir=build/x64 address-model=64 -j8 install --includedir=C:\Lib\boost_1_69_0\include --libdir=C:\Lib\boost_1_69_0\stage\lib\x64`

を入力してEnterでビルドが始まります. かなり長いので気長に待ちましょう. (32bit版が欲しい場合はこのコマンドのx64をx86に, address-model=32にしてください.)

**以上, 各自のインストール先のフォルダとversionによって合わせてください.**
  
最後に, ユーザ環境変数に**BOOST_ROOTという名前の変数を作り**, このパス(この例だとC:\Lib\boost_1_69_0)を追加します.
  
#### 6. CMakeのインストール ####

[公式サイト](https://cmake.org/download/)からダウンロードしてインストールするだけです.

設定はデフォルトのままで大丈夫です．

#### 7. AUTD Libraryのインストール ####

適当な場所でGit Bashを開きます. デフォルトインストールだと, 右クリックメニューに"Git Bash Here"が追加されています.

ここでは, Desktopにしました. 

Bash画面から

`git clone http://gitlab.hapis.k.u-tokyo.ac.jp/suzuki/autd3-library.git`

を入力してEnter, (初回のみ)gitlabへのログインが求められるのでログイン.

`cd autd3-library/
git submodule update --init --recursive
`
をそれぞれ入力しEnter. 終了後, Bashは閉じてもらって大丈夫です.

次に"autd3-library\autd3-software\client"フォルダの中に"build.bat"があるのでこれをダブルクリックで実行してください. (32bit版が欲しい場合はbuild_x86.bat, ただし動作確認してないです...)

正常に終了すると, buildフォルダ以下にautd3.slnが生成されています.

また, "autd3-library\autd3-software\dist\server"フォルダ以下に"Install.bat"があるのでこれを管理者として実行してください.

以上で, インストールは終了です.

続けて, 以下のテストを実行してください.

### テスト ###

1. AUTDを電源につなぎ, また, PCとLANケーブルでつなぎます.
2. まず, "autd3-library\autd3-software\dist\server"フォルダ内の"AUTDServer.exe"を実行します.
  * IP Addressの入力を求められますが, 何も入力せずEnterでOKです.
  *  **この作業は, AUTDやPCの電源を落としたり, AUTDをつなぎなおした場合に毎回必要です.**
3. (初回は)License関係のエラーが出るので, "AUTDServer.exe"を閉じずに, 裏で開かれた"TwinCATAUTDServer"プロジェクトからLisenceを追加します．
 ![screenshot.5](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.5.png)
  この画像の通りに, SYSTEM→Licenseを開いて, "7 Days Trial License..."をクリックします. 画面に現れた文字列を入力してOKしてください.
  * **この作業はライセンスが切れる度, すなわち7日毎に行う必要があります.**

4. プロジェクトとAUTDServer.exeを閉じ, もう一度AUTDServer.exeを起動します. 特に問題なければAUTDServer.exeもTwinCATAUTDServerも閉じてしまって問題ないです.
 * **No devices were foundと出てしまう場合.** TwinCATAUTDServerプロジェクトのツールバー"TWINCAT"→"Show Realtime Ethernet Compatible Devices..."から, Compatible devicesをinstallします.  
 ![screenshot.6](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.6.png)  
 ![screenshot.7](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.7.png)
 * この一覧に何もない場合は, TwinCATがPCのネットワークカードに対応してないです. デスクトップの場合は[この辺](https://www.amazon.co.jp/%E3%82%A4%E3%83%B3%E3%83%86%E3%83%AB-Gigabit-Desktop-Adapter-EXPI9301CT/dp/B001CXWWBE)とかを購入してください. ラップトップの場合はあきらめましょう.

5. buildした"autd3-library\autd3-software\client\build\autd3.sln"を開き, 「Ctrl+F5」を押してプログラムを実行します.

6. AUTDが動けば成功です.