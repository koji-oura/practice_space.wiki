#背景  
Firebase（）の検証を行うアプリの実行環境作りのために実施

  
#インストール環境  
・Mac mini Late 2012  
・OS X El Capitan（10.11.6）  
  
#1. Homebrewのインストール  
OS X用のパッケージ管理ツールHomebrewをインストール。  
以下のコマンドをターミナルに入力。  
  
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  
  
  
#2. rbenvのインストール  
Cocoapodsのインストールを行った際、インストールに必要なRubyのバージョンが2.2以降のため、  
Mac OSにインストール済みのRubyのバージョン（2.0）から更新する必要があった。  
しかし、デフォルトの実行環境を残して、Rubyの実行環境を切り替えられるツールがあると知り、rbenvのインストールを行った。  
  
以下のコマンドでrbenvをインストール  
  
    $ brew install rbenv ruby-build  
    
#3. Cocoapodsのインストール  
コンソールに以下のコマンドを入力して実行  
  
    brew install cocoapods  
  

参考  
・[Homebrew](http://brew.sh/index_ja.html)  
・[Cocoapods](https://cocoapods.org/)  
・[MacにHomeBrew,rbenv,bundlerをインストールする](http://qiita.com/shinkuFencer/items/3679cfd966f6a61ccd1b)  
・[rbenvでバージョンがうまく切り替わらなかった時にやったこと](http://qiita.com/akatsuki174/items/c0384b9903b4b5cbbdaf)
・[SwiftとAFNetworkingの簡単サンプル](http://qiita.com/tajihiro/items/ad8606f61f3273423ea8)  