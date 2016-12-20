使い方の備忘録

# クラスの立ち位置
publicで継承してクラスを作ってください。

# コンストラクタ
コンストラクタでjsonファイル名を指定。ロードはしない

# メンバ
## public
### virtual bool load(void);
ファイルからjsonを読み出す。オーバーライド可能だが、デフォルトでは、ファイルを開き、wlib::Jsonを作ってくれる。
trueで成功。失敗はprotectedメンバのjsonにisErrorやgetErrorで取得せよ

### void release(void);
json資源をreleaseする。デストラクタでも呼ばれる。shared_ptr管理だから別に呼ばれなくても問題はないけど、


