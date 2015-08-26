※完成したら会社のリポジトリへ引越し予定

# C#(ASP.net)でのフォームについて

## 目次
1. [概要](/tomita-ychr/csharp/wiki/フォームwiki下書き用#概要)
1. [基本的な取得方法](/tomita-ychr/csharp/wiki/フォームwiki下書き用#基本的な取得方法)
1. [ファイルの取得方法](/tomita-ychr/csharp/wiki/フォームwiki下書き用#ファイルの取得方法)
1. [ファイルをサーバーに保存](/tomita-ychr/csharp/wiki/フォームwiki下書き用#ファイルをサーバーに保存)
1. [生POSTデータについて](/tomita-ychr/csharp/wiki/フォームwiki下書き用#生postデータについて)
1. [注意点](/tomita-ychr/csharp/wiki/フォームwiki下書き用#注意点)

## 概要
C# で、PHP の $_GET, $_POST, $_FILES のような値取得の代替手段や、C# 特有のフォームの動きなどをこのWikiにまとめていく予定です。

## 基本的な取得方法
[Page クラスの Request プロパティ](https://msdn.microsoft.com/ja-jp/library/system.web.ui.page.request(v=vs.110).aspx) から取得する方法がわりと簡単です。
各フォームの name 属性値を指定することで取得できます。
GET, POST それぞれの取得方法は以下のとおりです。
### GET
Request.QueryStringプロパティから取得
```C#
//<input type="text" name="hoge"> の値を取得
String hoge = Request.QueryString["hoge"];
```
### POST
Request.Formプロパティから取得
```C#
//<input type="text" name="hoge"> の値を取得
String hoge = Request.Form["hoge"];
```
戻り値はいずれも String 型です。
なお、ここでは `type="text"` を例に上げましたが、他の type でも同様です。

## ファイルの取得方法
フォームから送信したファイルを取得したい場合、 [Request.Files プロパティ](https://msdn.microsoft.com/ja-jp/library/24zf1t3t(v=vs.110).aspx) から取得が可能です。  
HTML 側の form タグに `enctype="multipart/form-data"` が指定されていないとファイルコレクションが取得されないため留意が必要です。
```C#
//<input type="file" name="hogefile"> で送信したファイルの取得
Request.File["hogefile"];
```
なお、`Request.Files["param_key"]` の戻り値は [`HttpPostedFile`](https://msdn.microsoft.com/ja-jp/library/system.web.httppostedfile(v=vs.90).aspx) クラスのオブジェクトです。ファイルの種類やファイルの有無を問わず、常にこのオブジェクトが取得されます。そのため、入力値チェックを実装する場合、HttpPostedFile そのものではなく、各プロパティ等を見てチェックする必要があります。

## ファイルをサーバーに保存
[HttpPostedFile.SaveAs メソッド](https://msdn.microsoft.com/ja-jp/library/system.web.httppostedfile.saveas(v=vs.90).aspx) で保存可能です。  
引数は **物理パス** が必要です。(物理パス指定でないと例外になります)
```C#
HttpPostedFile file = Request.Files["param_key"];
String file_path = "C:\Projects\site\MyWebSite"+file.FileName;
file.SaveAs(file_path);
```

### 仮想パス → 物理パス
[Page.MapPath メソッド](https://msdn.microsoft.com/ja-jp/library/system.web.ui.page.mappath(v=vs.90).aspx) を使うとt手っ取り早く物理パスの取得が可能です。
メソッドの引数に仮想パスを渡すと物理パスが返ってきます。戻り値は String 型です。
```C#
String path = Page.MapPath("sample.txt");//=> "C:\Projects\site\MyWebSite\sample.txt"
```

前述のファイルをサーバーに保存するコードも以下のように書き換えが可能です。
(保存するディレクトリが違う場合は別途保存先の物理パス指定が必要です。)
```C#
HttpPostedFile file = Request.Files["param_key"];
file.SaveAs(Page.MapPath(file.FileName));
```

## 生POSTデータについて
POST送信されているリクエストの中身を直接確認したい場合は、[StreamReader クラス](https://msdn.microsoft.com/ja-jp/library/system.io.streamreader(v=vs.90).aspx) を使うことで可能です。

```C#
StreamReader reader = new StreamReader(Request.InputStream);
var result = reader.ReadToEnd();//@return System.String
```

### 備考
StreamReader はさまざまな初期化パターンがあります。
上記では Stream 型のオブジェクトを引数に渡していますが、例えば読み取り対象が特定のファイルである場合、`Request.Files["param_key"].InputStream` だけではなく、そのファイルの物理パスを渡しても読み取りが可能です。
詳しくは [StreamReader コンストラクタ](https://msdn.microsoft.com/ja-jp/library/system.io.streamreader.streamreader(v=vs.90).aspx) をご覧ください。

## 注意点
C# を使ったフォームの実験中に気になった点などを追記していきます。
### チェックボックス使用時の挙動
チェックボックスのように複数の値が送信できる入力フォームの場合、サーバーで取得した場合 **カンマ区切りの文字列** が取得されます。GET、POST共に同じ動きをします。**PHP とは異なり、値の上書きは行われません。**

例えば、以下のようなチェックボックスがあったとします。(ひとまず `method="POST"` とします)
```HTML
<input type="checkbox" name="lang" value="jp">
<input type="checkbox" name="lang" value="en">
<input type="checkbox" name="lang" value="ko">
```

全てにチェックを入れて、サーバーで値を取得した場合、以下のようになります。
- PHP
```PHP
$_POST["lang"]//=> string "ko"
```
- C#
```C#
Request.Form["lang"]//=> string "jp,en,ko"
```

### 同じ名前のフォームが複数ある場合の挙動
`input` 要素の `type` によって異なります。  
#### `type="file"`
サーバーで取得できるのは **最初のフォーム** にセットされたファイルだけです。
例えば以下のようなフォームがあった場合、サーバーでは sample01.txt だけが取得できます。
```HTML
<input type="file" name="hoge"> <!--sample01.txt をセット-->
<input type="file" name="hoge"> <!--sample02.txt をセット-->
```

#### `type="file"` 以外
カンマ区切りの文字列になります。

たとえば、こんな色んなtypeのフォームが混ざっている場合
```HTML
<ol>
  <li><input type="text" name="hoge" ></li><!--"aaaa"と入力-->
  <li><input type="text" name="hoge" ></li><!--"bbbb"と入力-->
  <li><textarea name="hoge"></textarea></li><!--"cccc"と入力-->
</ol>
```
これをサーバーで取得すると、このようなカンマで区切られただけの一つの文字列になります。
```
"aaaa,bbbb,cccc"
```
ちなみに3番目以外のフォームに何も入力しなかった場合
```
",,cccc"
```
となります。