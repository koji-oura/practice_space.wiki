#背景  
[Firebase](https://www.firebase.com/)の検証を行うアプリの実行環境作りのために実施

  
#インストール環境  
・Mac mini Late 2012  
・OS X El Capitan（10.11.6）  
・Xcode 7.3.1  
  
#1. Homebrewのインストール  
OS X用のパッケージ管理ツールHomebrewをインストール。  
以下のコマンドをターミナルに入力。  
  
    $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  
  
Homebrewを最新の状態にする  
  
    $ brew update
  
#2. rbenvのインストール  
Cocoapodsのインストールを行った際、インストールに必要なRubyのバージョンが2.2以降のため、  
Mac OSにインストール済みのRubyのバージョン（2.0）から更新する必要があった。  
しかし、デフォルトの実行環境を残して、Rubyの実行環境を切り替えられるツールがあると知り、rbenvのインストールを行った。  
  
以下のコマンドでrbenvをインストール  
  
    $ brew install rbenv ruby-build  
  
インストールされたことを確認するために、バージョン確認  
  
    $ rbenv -v
  
以下のコマンドでRuby 2.2.5をインストールする。  
  
    $ rbenv global 2.2.5  
  
rbenvでインストールしたrubyが使えるようにパスを通す。  
  
    $ vi ~/.bash_profile  
  
.bash_profileに以下のスクリプトを追記する。  
  
    eval "$(rbenv init -)"  
  
設定を反映させる。  
  
    $ source ~/.bash_profile
  
/Users/ユーザ名/.rbenv/shimsのパスが通っていることを確認する。  
  
    $ echo $PATH  
  
Rubyのバージョンが2.2.5になっていることを確認する。  
  
    $ ruby -v  
  
#3. Cocoapodsのインストール  
コンソールに以下のコマンドを入力して実行  
  
    $ brew install cocoapods  
  
動作確認のため、Xcodeで適当なプロジェクト（プロジェクト名は"AFTestApp"とする）を作成し、AFNetworkingのインストールを行う。  
  
ターミナルで、プロジェクトのディレクトリまで移動し、Podfileを作成する。  
  
    $ cd /Users/ユーザ名/xcode_work/AFTestApp  
    $ pod init  
  
プロジェクトのディレクトリ配下に"Podfile"というファイルが作成される。  
このファイルにプロジェクトでインストールするライブラリを記述する。  
  
PodfileにAFNetworkingをインストールする記述を追加する。  
  
    $ vi Podfile
    
    # Uncomment this line to define a global platform for your project  
    # platform :ios, '9.0'  
    platform :ios, '7.0'  
    
    target 'AFTestApp' do  
    # Comment this line if you're not using Swift and don't want to use dynamic frameworks  
    use_frameworks!  
    
    # Pods for AFTestApp  
    pod 'AFNetworking', '~> 2.0'  
    
    end
  
Xcodeを終了し、以下のコマンドを入力し、AFNetworkingをインストールする。  
  
    $ pod install
  
インストール完了後、新規に作成されたワークスペースファイル（AFAppTest.xcworkspace）を開くと、  
AFNetworkingがインストールされている。  
  
#Firebaseのインストール  
AFNetworkingと同様に、Cocoapodsを利用してFirebaseをプロジェクトにインストールする。  
  
Firebase Consoleから「アプリを追加」を選択する。  
アプリのBundle ID（jp.ayudante.AFAppTest）を入力  
設定ファイルをダウンドロードして、プロジェクトに追加  
ターミナルでプロジェクトのディレクトリに移動している状態で、Firebaseをインストール  
  
    $ cd /Users/ユーザ名/xcode_work/AFTestApp  
    $ vi Podfile  
    
    # Uncomment this line to define a global platform for your project  
    # platform :ios, '9.0'  
    platform :ios, '7.0'  
    
    target 'AFTestApp' do  
    # Comment this line if you're not using Swift and don't want to use dynamic frameworks  
    use_frameworks!  
    
    # Pods for AFTestApp  
    pod 'AFNetworking', '~> 2.0'  
    pod 'Firebase'  
    
    end  
 
AppDelegate.swiftを以下のように記載する。  
  
    import UIKit  
    import Firebase  
    
    @UIApplicationMain  
    class AppDelegate: UIResponder, UIApplicationDelegate {  
    
        var window: UIWindow?  
    
    
        func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {  
            // Firebase初期化コード  
            FIRApp.configure()  
        
            return true  
        }  

    
  
参考  
・[Homebrew](http://brew.sh/index_ja.html)  
・[Cocoapods](https://cocoapods.org/)  
・[MacにHomeBrew,rbenv,bundlerをインストールする](http://qiita.com/shinkuFencer/items/3679cfd966f6a61ccd1b)  
・[rbenvでバージョンがうまく切り替わらなかった時にやったこと](http://qiita.com/akatsuki174/items/c0384b9903b4b5cbbdaf)
・[SwiftとAFNetworkingの簡単サンプル](http://qiita.com/tajihiro/items/ad8606f61f3273423ea8)  