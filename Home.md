==============================================================================

# SsMergeTool v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## <a name="summary">概要  
- SsMergeToolとは  
SpriteStudio5で作成したアニメーションに含まれる画像ファイルを１つに統合するツールです。  
１プロジェクト内のテクスチャを統合したり、複数のプロジェクトで使われているテクスチャを統合する事が出来ます。  
同じシーンで使用するアニメーションのテクスチャを統合する事で、ドローコールを減らす事が出来ます。  

- １つのプロジェクト内でテクスチャを統合する場合のイメージ  
複数のテクスチャを使用しているアニメーションを  
![統合前](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen1.png)  
[大きく表示](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen1.png)  
１つのテクスチャに統合する事ができます。  
![統合後](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen2.png)  
[大きく表示](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen2.png)  

- 複数のプロジェクトのテクスチャを統合する場合のイメージ  
それぞれのプロジェクトのテクスチャを１つに統合する事ができます。    
![統合前](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen3.png)  
[大きく表示](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen3.png)  
統合後はssaeとssceをコピーしてプロジェクトに追加する事でプロジェクトを統合する事ができます。  
![統合後](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen4.png)  
[大きく表示](https://github.com/SpriteStudio/SsMergeTool/wiki/gamen4.png)  
  
- 免責事項  
本ソフトウェアはベータ版であり、動作検証、評価を目的として配布しているため、何らかの不具合が含まれている可能性があることをご了承いただいた上で、ご利用いただきますようお願い致します。  
予期しない不具合を含んでいる可能性がありますので、事前にデータのバックアップを取得するなど、ユーザー様の責任においてご利用ください。 ベータ版を利用することで発生したユーザー様の損害については、ウェブテクノロジは一切の責任を負いません。

## <a name="acquisition">取得方法
- リポジトリの Tools フォルダの下の SsMergeToolce.zip が実行ファイルのアーカイブです。  
 以下からダウンロードして下さい。  
  - Windows版  
 [ダウンロード](https://github.com/SpriteStudio/SsMergeTool/blob/master/Tools/SsMergeTool.zip?raw=true)  
  - Mac版  
 [ダウンロード](https://github.com/SpriteStudio/SsMergeTool/blob/master/Tools/SsMergeTool_Mac.zip?raw=true)  

## <a name="behavior">動作を確認している環境  
- 動作を確認しているOSのバージョン  
  Windows版	：7、8.1  
  Mac版		：10.9.4、10.9.5 、10.10.1

## <a name="procedure">使い方  
- １．SsMergeToolを実行しマージするプロジェクトを登録します。  
  - マージファイル  
    テクスチャを統合するプロジェクト（sspj）をドラッグ＆ドロップでリストに登録します。  
    複数のプロジェクトを登録する事で、すべてのプロジェクトのテクスチャを統合する事ができます。  

  - リスト読み込みボタン  
    保存したマージファイルのリストを読み込む事ができます。  

  - リスト保存ボタン  
    マージファイルのリストを保存する事ができます。  

  - 選択した項目の削除ボタン  
    選択しているマージファイル名をリストから削除する事ができます。  

  - リストクリアボタン  
    マージファイルに登録されているリストをすべて削除します。  

- ２．出力フォルダを選択します。  
  テクスチャを統合したしたプロジェクトを出力するフォルダを選択します。  
  ※統合するプロジェクトを出力フォルダにコピーして編集しますので、統合ずるプロジェクトのあるフォルダを出力フォルダに設定しないでください。

- ３．出力ssce名を選択します。  
  統合したテクスチャの名前を入力します。  
  ※マージするのプロジェクトで使用していないテクスチャ名にしてください。  

- ４．テクスチャ設定を行います。  
  - テクスチャの幅  
    統合したテクスチャの幅を設定します。  
    入りきらない場合はコンバート中にエラーが出力されます。

  - テクスチャの高さ  
    統合したテクスチャの高さを設定します。  
    入りきらない場合はコンバート中にエラーが出力されます。

  - ssce間の余白  
    テクスチャを配置する際の余白を設定します。

  - 画像の詰め順  
    面積順、幅順、高さ順、名前順を選択する事ができます。
    詰め順を変える事でテクスチャの結果が変わります。
    余白があるのに入りきらない場合に変更して試してみてください。

- ５．コンバートを開始します。  
コンバート開始ボタンを押します。  
コンバートが成功すると出力フォルダにそれぞれのプロジェクトがコピーされ、統合したテクスチャがsspjに登録され、ssceは統合したテクスチャを参照した状態になります。  
ssaeファイルとssceファイルをコピーして任意のプロジェクトへ追加する事でプロジェクトを統合する事ができます。


- 設定の保存  
終了ボタンを押して終了する事でテクスチャ設定が保存されます。  
コンバータのフォルダに作成されるconfigファイルを削除すると設定が初期化されます。  


## <a name="note">ご注意  

- 出力フォルダについて  
  統合するプロジェクトを出力フォルダにコピーして編集しますので、統合ずるプロジェクトのあるフォルダを出力フォルダに設定しないでください。

- 出力ssce名について  
  マージするのプロジェクトで使用していないテクスチャ名にしてください。  

- マージ後のプロジェクトの統合について  
  同じssae名、ssce名を複数のプロジェクトで使用している場合、コピーすると上書きとなってしまいますが元プロジェクトをSS5で開きリネームしてから統合してください。

- 統合するプロジェクトファイルのフォルダ構成について  
  一度出力フォルダにコピーして編集を行うため、sspjのあるフォルダ以外にssae、ssce、png等のファイルがあると読み込みに失敗します。  
  基準フォルダ設定を使用したsspj、各ファイルが絶対パスで構成されているsspjは使用できませんのでご注意ください。

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SsMergeTool/issues?labels=question" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SsMergeTool/issues?labels=bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用の Photoshop のバージョンを記載
  - 同じ欄に、ご利用の OS のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SsMergeTool]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、添付ファイルを暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/SsMergeTool/issues?labels=question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SsMergeTool/issues?labels=request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。