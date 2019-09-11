執筆日時: 2019/09/11
最終確認日時: 2019/09/11

devブランチ用

### 必要なもの ###

()内は最終確認時のverです.

* Hardware
  * AUTDv3
  * 24V電源
  * Cat5e以上のLANケーブル
* Software
  * Windows: Visual Studio 2019 (16.2.4) or 2017 (15.9.15)  
  * Windows: WinPcap (4.13)
  * Linux: gcc
  * MacOSX: clang
  * CMake 3.10以上 (3.15.2)
* Library
  * Eigen 3 (3.3.7)

とりあえず動かすなら以上を用意すればいいです.

ただ, 追加で

* Git (2.23.0)

もあったほうが良いです.

また, WindowsでTwinCATを利用する場合は[こちら](https://github.com/shinolab/autd3-library-software/wiki/Install)も参照してください.

## 手順 ##

### Windows ###

#### 1. Visual Studio 2019 Community Editionのインストール ####

2017も同様です.

まずは[公式サイト](https://visualstudio.microsoft.com/ja/thank-you-downloading-visual-studio/?sku=Community&rel=16)からVS2019をダウンロードし, インストールします.
![screenshot.2](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.2.png)
**.Net デスクトップ開発**と**C++によるデスクトップ開発**が入っていればいいです. 

既にVS2019がインストールされている場合も,  同様に上記インストーラからこの二つが入っていることを確認してください．

だいぶ時間がかかるので気長に待ちます.

#### 2. Gitのインストール ####

[公式サイト](https://git-scm.com/)からGitをダウンロードし, インストールします.

途中で色々聞かれますが, 基本デフォルトのままで大丈夫です.

#### 3. Eigen3のインストール ####

[公式サイト](http://eigen.tuxfamily.org/index.php?title=Main_Page)から Eigen3のlatest stable releaseをダウンロードし, 適当に解凍します.

解凍した物を適当な場所に置いておきます.

ここでは, 名前を"Eigen3"に変更し, C直下に"Lib"フォルダを作り, その中に置きました.
![screenshot.4](https://github.com/shinolab/autd3-library-software/wiki/images/screenshot.4.png)
最後にこのパス(この例だとC:\Lib\Eigen3)をシステム環境変数PATHに追加します.

#### 4. CMakeのインストール ####

[公式サイト](https://cmake.org/download/)からダウンロードしてインストールするだけです.

設定はデフォルトのままで大丈夫です．

#### 5. Winpcap ####

これも[公式サイト](https://www.winpcap.org/install/default.htm)からダウンロードしてインストールするだけです.

#### 6. AUTD Libraryのインストール ####

適当な場所でGit Bashを開きます. デフォルトインストールだと, 右クリックメニューに"Git Bash Here"が追加されています.

ここでは, Desktopにしました. 

Bash画面から

```
git clone -b dev https://github.com/shinolab/autd3-library-software.git
cd autd3-library-software
git submodule update --init --recursive
```

をそれぞれ入力しEnter. 終了後, Bashは閉じてもらって大丈夫です.

次に"autd3-library-software\client"フォルダの中に"build.ps1"または"build.bat"があるのでこれをダブルクリックで実行してください.
(powershell scriptの実行には, 実行ポリシーの変更が必要かもしれません. また, VS2017やx86を使いたい人はreadmeを参照して下さい.)

正常に終了すると, buildフォルダ以下にautd3.slnが生成されています.

また, "autd3-library-software\dist\server"フォルダ以下に"Install.bat"があるのでこれを管理者として実行してください.

以上で, インストールは終了です.

### Linux ###

Eigenがない場合は
```
sudo apt-get install libeigen3-dev
```
で入れておいてください.

あとは, ターミナルから
```
git clone -b dev https://github.com/shinolab/autd3-library-software.git
cd autd3-library-software
git submodule update --init --recursive
mkdir build
cd build 
cmake ..
make
sudo example_soem/simple_soem
```
でできます.

### MacOSX ###

Eigenがない場合は
```
brew install eigen
```
で入れておいてください.

あとは, ターミナルから
```
git clone -b dev https://github.com/shinolab/autd3-library-software.git
cd autd3-library-software
git submodule update --init --recursive
mkdir build
cd build 
cmake ..
make
sudo example_soem/simple_soem
```
でできます. 
C++のコンパイラをclangに指定しておく必要があります