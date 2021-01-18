# datascience講義1  2021/1/14

## イントロ
* データサイエンスは、目的を実現するツールでしかない。実務で使えるデータ分析方法（探索的データ解析）を学ぶ。
* AutoMLなど、非プログラマー向けのデータ分析ツールの提供開始により、機械学習プログラミングスキルは水平スキルとなった。
* RPA→人の判断が必要ないものを自動化する
* サイエンス→論理的に問題を発見する
* テクノロジー→テクノロジーの力で、問題を解決する
* **テクノロジーとサイエンス両方できる方がいい。いいエンジニアは、要件書の実行（テクノロジー）と問題に対する解決方法の提案（サイエンス）ができる**

![memo1](https://user-images.githubusercontent.com/74302915/104843586-cc7b9f00-590e-11eb-92cc-ba26739e01a1.png)

## 人工知能、機械学習とは？
* AIは、人間の機能の一部を人工的に再現したソフトウェア。
* 人工知能の機能＝　データ処理の方法（画像認識、音声認識、文章理解）＋アルゴリズム（機械学習）
* AIは数値に直す→分析し解釈する（機械学習）→規則を作る→システムにするで作られる
* これまでのプログラミングは、自分で規則を見つけ答えを見つけることだったが、**機械学習は規則を見つける**
￼* 機械→コンピューター、学習→分けるという処理
* **データサイエンスは、データを分けて、目的に対して正しい判断をすること**
![memo4](https://user-images.githubusercontent.com/74302915/104843750-97238100-590f-11eb-9f00-25c0f0bb2214.png)
![memo5](https://user-images.githubusercontent.com/74302915/104843786-c2a66b80-590f-11eb-9495-14b1d15740d9.png)
![memo6](https://user-images.githubusercontent.com/74302915/104843801-dfdb3a00-590f-11eb-8850-46ae09f76ad8.png)
![memo7](https://user-images.githubusercontent.com/74302915/104843855-14e78c80-5910-11eb-9508-bc5598aafb28.png)


## 人工知能は目的に最適な手段か？
![memo2](https://user-images.githubusercontent.com/74302915/104843663-1f555680-590f-11eb-8c1e-c060eb577ac3.png)
![memo3](https://user-images.githubusercontent.com/74302915/104843714-68a5a600-590f-11eb-8d48-2e484fd0fc9f.png)

## 探索的データ解析とは？
* 対象業務に携わっていない分析者が、対象に対して正しい仮説を立てられないと肝に命じる。業務関係者に何度も聞くか、仮説検証の数を増やして正しい仮説に近づけることが重要。
* 統計学の仮説検定は、推定無罪と同じ考え方。帰無仮説（証明したいことと逆の否定される仮説）を、否定（棄却）して、結論を出す。裁判では、被告人は無罪（帰無仮説）の前提の元、無罪である理由を否定していき、無罪である理由を証明できなければ、有罪となる。
![](https://user-images.githubusercontent.com/74302915/104870593-3f772b00-598c-11eb-813a-706ba3b3edb8.png)
* しかし、仮説はそもそも間違っていることが多く、正しい仮説にたどり着けるプロセスが重要。そのプロセつが探索的データ解析。
* 探索的データ解析→仮説は立てるものではなくて、データを繰り返し見てたどり着くものである。

## 仮説の立て方
* 分析対象（例えばタイタニックの生存率）を変えずに、比較軸（例えば、男女、人種、国別等）を変えて分析するのが、探索的データ解析のキモ！一つの対象に対して、違う軸で繰り返し、分析することがキモ！！！！
![](https://user-images.githubusercontent.com/74302915/104870903-025f6880-598d-11eb-8858-cca19eff2631.png)
![](https://user-images.githubusercontent.com/74302915/104870962-2c188f80-598d-11eb-9859-36f7de475c92.png)
![](https://user-images.githubusercontent.com/74302915/104871034-6124e200-598d-11eb-9c74-1cf17d042665.png)
![](https://user-images.githubusercontent.com/74302915/104871264-f0ca9080-598d-11eb-93c3-d2d789880123.png)
![](https://user-images.githubusercontent.com/74302915/104871331-23748900-598e-11eb-9041-e162ffb6d58d.png)
![](https://user-images.githubusercontent.com/74302915/104871520-9ed63a80-598e-11eb-9b49-9da30ebadc61.png)
![](https://user-images.githubusercontent.com/74302915/104871543-b01f4700-598e-11eb-88a5-fbdb3235bed7.png)
![](https://user-images.githubusercontent.com/74302915/104871569-bf05f980-598e-11eb-9ebb-b519e2ebd868.png)
![](https://user-images.githubusercontent.com/74302915/104871621-e1981280-598e-11eb-8aa0-544e1d850870.png)
![](https://user-images.githubusercontent.com/74302915/104871663-055b5880-598f-11eb-96da-1cc35d2b7868.png)