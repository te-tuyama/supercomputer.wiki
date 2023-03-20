遺伝研スパコンをつかってるとよくpermission deniedというエラーメッセージが出てきます。

# permissionとは

https://qiita.com/takuyanin/items/18590600d077df707923

# 可能性1.権限がついていない

パーミッションの確認

![image](https://user-images.githubusercontent.com/66586471/226251903-8ff89f0a-c2e6-4c74-9aed-aac41d686f9a.png)


chmodコマンドで権限を変更する

https://qiita.com/shisama/items/5f4c4fa768642aad9e06


chmod オーナー/グループ/他ユーザー ファイル名

<html>
<body>
<!--StartFragment-->

モード(数字) | モード(アルファベット) | 権限
-- | -- | --
4 | r | 読み取り
2 | w | 書き込み
1 | x | 実行

<!--EndFragment-->
</body>
</html>

例)
```
# オーナー(r + w + x = 7), グループ(r + w = 5), 他ユーザー(r + w = 5)をpra.txtに与える
chmod 755 pra.txt
```

# 可能性2.どこかでrootユーザーに関わるコマンドを使っている

遺伝研スパコンではrootユーザー権限でコマンドを実行できない。

解決法：原因となる部分を見つけて変更する/諦めてdockerやsingularityを使う

