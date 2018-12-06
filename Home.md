System Group 6
==============
調査メモ．

## 非分類のリンク
- [klis Wiki](http://klis.tsukuba.ac.jp/klib/index.php?KISL%2Ftop) - 授業ページ
- [GitHub system-g6](https://github.com/qiugits/system-g6) - GitHubリポジトリ。みんなのアカウントにContributorリクエストを送ったので承認してくれれば、pushできるようになる。
- [Rails Tutorial](https://railstutorial.jp/) - Railsのチュートリアル。長いので、最初から最後まで丁寧にやらなくてもいい気がするけど、最初の数章だけとか、流し読みするとかである程度知っておいた方がいいと思う。もちろん他の情報源でもOK
- [さくらVPS](https://secure.sakura.ad.jp/vps/#/login) - 設定完了しているので再度使う必要はない


## バックエンド

- Docker x Rails
    - https://qiita.com/wMETAw/items/8cb41425a5d0bdace2df
    - https://qiita.com/togana/items/30b22fc39fe6f7a188ec
    - https://docs.docker.com/compose/rails/#view-the-rails-welcome-page
- Active Record の関連付け (アソシエーション
    - https://railsguides.jp/association_basics.html
- ルーティング　ネスト
    - https://railsguides.jp/routing.html#「浅い」ネスト

- before_save
    - https://qiita.com/suginoy/items/b10a1829e008a44d8a0c
        - うっかりsaveをネストしないように
    - https://railsguides.jp/active_record_callbacks.html
    - https://railsguides.jp/active_record_validations.html
    - http://www.techscore.com/blog/2012/12/25/railsのコールバックまとめ/

## データベース

データサイズ：2198種の食材(Excelシート)

### 栄養素の既存データベース
- [日本食品標準成分表2015年版（七訂）. 文部科学省](http://www.mext.go.jp/a_menu/syokuhinseibun/1365297.htm) - PDFとExcelが置いてある（第2章→Excel）
- [食品成分データベース. 文部科学省](https://fooddb.mext.go.jp/whats.html#about) - 検索できるデモサイト。情報源としては使えないが、参考までに
- [栄養計算データベース](http://www.nuis.ac.jp/~takagi/sql/masuno/eiyou.html) - 栄養計算できるらしいけどめっちゃ使いにくい。一応計算はできたので参考にできる時が来ないとも限らない

### 5大栄養素
- [食育](http://www.chantotaberu.jp/jikan/01/yomimono.html)

### 取り込む
- https://stackoverflow.com/questions/8342642/how-can-i-import-a-sql-file-into-a-rails-database

### DB設計
- [複数のテーブルに対して多対一で紐づくテーブルの設計アプローチ](https://spice-factory.co.jp/development/has-and-belongs-to-many-table/)

## フロントエンド
### UIデザイン
- [UIデザインパターン](https://www.sociomedia.co.jp/category/uidesignpatterns) - 授業で先生が言ってたやつ

### 食品登録

- input suggest, input サジェスト
    - https://1000ch.net/posts/2015/input-suggest.html
    - https://leaverou.github.io/awesomplete/
- ユーザの入力ブレを許さず、サジェストだけして選択肢だけ選ばせたいかも
    - [検索ボックスの値をリアルタイムに取得して、部分一致の絞込み検索を実装する](https://www.tam-tam.co.jp/tipsnote/javascript/post11315.html)
    - [google search: text box 検索結果 リアルタイム](https://www.google.com/search?client=safari&rls=en&ei=SfD2WpO6EsyB8gWcmpOoBw&q=text+box+%E6%A4%9C%E7%B4%A2%E7%B5%90%E6%9E%9C%E3%80%80%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%BF%E3%82%A4%E3%83%A0&oq=text+box+%E6%A4%9C%E7%B4%A2%E7%B5%90%E6%9E%9C%E3%80%80%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%BF%E3%82%A4%E3%83%A0&gs_l=psy-ab.3...252878.260152.0.260484.32.23.3.0.0.0.256.1650.5j8j1.14.0....0...1c.1j4.64.psy-ab..18.10.826...0j0i22i10i30k1j0i22i30k1j35i39k1j0i67k1j0i10i67k1j0i203k1j33i160k1.0.o-mB9sCCOo4)
- 検索
    - http://railscasts.com/episodes/37-simple-search-form
- Ajax使うのが良さそう
    - https://qiita.com/yuki-n/items/fdc5f7d5ac2f128221d1
    - https://qiita.com/Kta-M/items/99003e6d9d98b0ba512f


## 画像クロップ
- Image Magic
    - http://www.imagemagick.org/script/convert.php
    - 背景を白にして、中央揃えでpadを埋めるようにクロップ
        - http://www.imagemagick.org/Usage/crop/#splice
            - 結構網羅的。だが目的のものは載ってなかった
        - https://www.imagemagick.org/discourse-server/viewtopic.php?t=13175

## 機械学習
- Tensorflow on GitHub
    - https://github.com/tensorflow/tensorflow/blob/master/tensorflow/contrib/learn/python/learn/datasets/mnist.py
    - https://github.com/tensorflow/tensorflow/blob/master/tensorflow/examples/tutorials/mnist/input_data.py
    - https://github.com/aymericdamien/TensorFlow-Examples/blob/master/notebooks/3_NeuralNetworks/convolutional_network.ipynb
    - https://github.com/aymericdamien/TensorFlow-Examples/blob/master/examples/3_NeuralNetworks/convolutional_network.py
    - https://github.com/rdcolema/tensorflow-image-classification/blob/master/cnn.ipynb
    - https://github.com/sankit1/cv-tricks.com/tree/master/Tensorflow-tutorials/tutorial-2-image-classifier
    - https://github.com/llSourcell/tensorflow_image_classifier

- Others
    - https://medium.com/@tifa2up/image-classification-using-deep-neural-networks-a-beginner-friendly-approach-using-tensorflow-94b0a090ccd4
    - http://cv-tricks.com/tensorflow-tutorial/training-convolutional-neural-network-for-image-classification/
    - https://qiita.com/kimkim42/items/0790786bf1bd39e32af3#opencvで読み込みデータセットをつくる
    - https://qiita.com/kaneU/items/ca84c4bfcb47ac53af99
- Official
    - https://www.tensorflow.org/tutorials/image_recognition
    - https://www.tensorflow.org/get_started/
    - https://js.tensorflow.org/tutorials/
    - 