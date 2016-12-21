# Musicクラスについて
楽曲あたりに作られるクラス。ただし、メタデータのみ保持し、音楽などのデータは別に用意される。

# Musicが持つ内容
## 画像ファイル
曲名
アーティスト
ジャケット



# メンバ
## public
### Music(std::string meta_file_path);
コンストラクタ。メタデータ（json）を読み出す。

### virtual ~Music();
デストラクタ。特記することは無い。

### int getID(void) const;

### std::string getNotesFilePath(const Difficulty level) const;

### std::string getBpm(void) const;

###