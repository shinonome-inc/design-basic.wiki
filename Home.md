# デザインコース編集について
 デザインコースの編集には２種類の方法があります。
- githubから直接編集する方法
- ターミナルでgatsbyを立ち上げて編集する方法

ターミナルやgitを使ったことがない方は前者を選択してください。

### 仕組み

- [ページ一覧](https://github.com/shinonome-inc/design-basic/tree/master/content/blog)のフォルダの中身がそれぞれページの１個1個になっている
- [markdown記法](https://qiita.com/Minalinsky_1911/items/b684cfabe0f2fde0c67b)で書くこと

#### [このページ](https://github.com/shinonome-inc/design-basic/blob/master/content/blog/figma/index.md)を例に説明します
- title -> ページのタイトル
- index -> 課題が表示される順番
- date -> 西暦を入力
- あとの部分は全て課題の本文として表示されます

## githubから直接編集する方法

#### 今あるページを編集したい時
1. [ページ一覧](https://github.com/shinonome-inc/design-basic/tree/master/content/blog)から対象のページを選択し、の右上のペンボタンをクリックする
2. 上の例を崩さないように注意して、編集する
3. 画像を使いたい場合は該当の章のimgフォルダを別タブで開き、右上の`Add file`、`Upload files`からアップロードし、緑色のボタン`Commit Changes`を押す(画像URLは`./img/画像ファイル名`で表示される)
4. 編集が完了したら、Previewタブに切り替えて表示に問題がないか確認する
5. 緑色のボタン`Commit Changes`を押す
6. しばらく(数分~10分程度)したら[デザインコースのサイト](https://design-basic.netlify.app/)に反映される

#### 新しくページを作成したい時
1. [このページ](https://github.com/shinonome-inc/design-basic/blob/master/content/blog/figma/index.md)の右上のペンボタンをクリックし、中のコードを全てコピーする
2. [ページ一覧](https://github.com/shinonome-inc/design-basic/tree/master/content/blog)から課題のカテゴリーにあったものをクリックする
3. 右上の`Add file`から`Create new file`を選択し、先ほどコピーした内容をペーストする
4. title,index,dateを上の例を真似て変更する
5. 本文を書く
6. 画像を使いたい場合は該当の章のimgフォルダを開き、の右上`Add file`から`Upload files`からアップロードし、緑色のボタン`Commit Changes`を押す(画像URLは`./img/画像ファイル名`で表示される)
7. 完成したら、緑色のボタン`Commit Changes`を押す
8. しばらく(数分~10分程度)したら[デザインコースのサイト](https://design-basic.netlify.app/)に反映される

## ターミナルでgatsbyを立ち上げて編集する方法

### Githubからクローンする

```
git clone https://github.com/shinonome-inc/design-basic.git
```

### npmパッケージのインストール

```
npm install
npm install -g gatsby-cli
```

## 教材を編集する

ローカルで開発サーバーが起動する。

```
gatsby develop
```

