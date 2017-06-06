# 手順
(1) Rtoolsをインストールします
  （Rtools\binのパスを通すこと）

![MyJPG](https://github.com/WAKU-TAKE-A/RMakePackage/wiki/img/install_rtools_01.jpg)

(2) 以下のファイルが同一のフォルダにあることを確認します
  * _DESCRIPTION.txt
  * _INDEX.csv
  * _RMakePackage.r
  * rファイル（作った関数の入ったもの）
  * rdファイル（ドキュメント、必要であれば）

(3) 以下のファイルを適切に修正してください
  * _DESCRIPTION.txt
  * _INDEX.csv
    - パッケージ自体の説明を忘れないこと
    - 最終行を改行していること

(4) 管理者権限でRを起動します

(5) _RMakePackage.rを実行します
  * ファイル ⇒ Rコードのソースを読込み

![MyGIF](https://github.com/WAKU-TAKE-A/RMakePackage/wiki/img/how_to_use_RMakePackage.gif)

# 注意
* funcA.r、funcB.r、funcC.rはデモ用サンプルスクリプトです。
* 再度実行する場合は、remove.packages() ⇒ Rの再起動をしてから行ってください。
* winDialogTools.rは、私が昔に作成した簡易ダイアログ作成ツールです。