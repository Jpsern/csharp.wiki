※完成したら会社のリポジトリへ引越し予定

# C#(ASP.net)でのフォームについて
## 概要
## 基本的な取得方法
[Page クラスの Request プロパティ](https://msdn.microsoft.com/ja-jp/library/system.web.ui.page.request(v=vs.110).aspx) から取得する方法がわりと簡単です。
各フォームの name 属性値を指定することで取得できます。
GET, POST それぞれの取得方法は以下のとおりです。
### GET
Request.QueryStringプロパティから取得
```C#
//<input type="text" name="hoge"> の値を取得
Request.QueryString["hoge"];
```
### POST
Request.Formプロパティから取得
```C#
//<input type="text" name="hoge"> の値を取得
Request.Form["hoge"];
```

なお、ここでは `type="text"` を例に上げましたが、他の type でも同様です。
## ファイルアップロード
### テキストファイル
### 画像ファイル
## 各種挙動補足・メモなど
### 同じ名前のフォームが複数ある場合
