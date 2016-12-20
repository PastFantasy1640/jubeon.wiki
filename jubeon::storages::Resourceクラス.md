# Resourceクラスについて
そのまま、リソースクラス。

# 使い方
## ファイルから画像を読み込む場合

```
Resource test = Resource::setf("ファイル名",TEX);
Resource test2 = Resource::setf("ファイル名",TEX);
//これを実行しても、読み込まれるリソースはひとつだけ。

//重いリソースなら、ロード画面とかでロードしよう。
test.load();

//テクスチャが欲しいときは
sf::Texture t = test.gett();

Resource::setKey("テスト1のリソース",test);

Resource test3 = Resource::setk("テスト1のリソース");
```
