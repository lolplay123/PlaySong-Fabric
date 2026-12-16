# PlaySong-Fabric
PlaySong-Paper プラグインが導入されたサーバで使用するクライアントMODです。
リソースパックに含まれるカスタムサウンド（OGGファイル）をクライアント側で再生し、サーバからの再生指示に応じて音楽を再生・操作できます。

# 導入方法
1. このモッドをmodsフォルダーに入れる。
2. 起動して、PlaySong-Paper が導入されているサーバにログインする。

# 使用方法
必要な権限: `playsong.play`

/playsong start <音楽名> [プレイヤー名] | 指定した音楽の再生を開始する。

/playsong stop [プレイヤー名] | 再生している音楽を停止する。

/playsong seek <分:秒[.ミリ秒]> [プレイヤー名] | 指定した秒数から再生する。

/playsong forward <分:秒[.ミリ秒]> [プレイヤー名] | 指定した秒数進んで再生する。

/playsong back <分:秒[.ミリ秒]> [プレイヤー名] | 指定した秒数戻って再生する。

/playsong pause [プレイヤー名] | 再生を一時停止する。

/playsong resume [プレイヤー名] | 一時停止を解除する。

必要な権限: `playsong.admin`

/playsong reload | config.ymlを再読み込みする。
