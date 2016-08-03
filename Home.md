# 手順
(1) Rtoolsをインストールします
  （Rtools\binのパスを通すこと）

(2) 以下のファイルが同一のフォルダにあることを確認します
  * _DESCRIPTION.txt（DESCRIPTION_FILE）
  * _INDEX.csv（INDEX_FILE）
  * _MakePackage.r
  * rファイル（関数の入ったファイル）
  * rdファイル（必要であれば）

(3) 以下のファイルを適切に修正してください
  * _DESCRIPTION.txt（DESCRIPTION_FILE）
  * _INDEX.csv（INDEX_FILE）
    - パッケージ自体の説明を忘れないこと
    - 最終行も改行していること

(4) 管理者権限でRを起動します

(5) _MakePackage.rを実行します
  * ファイル ⇒ Rコードのソースを読込み

# 注意
* funcA.r、funcB.r、funcC.rはデモ用のサンプルスクリプトです。
* 再度実行する場合は、remove.packages() ⇒ Rの再起動をしてから行ってください。