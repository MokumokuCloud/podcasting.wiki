とりあえず karur4n がさっきやったものを書きます。数値等はもっと究められる。

## 1. ノイズ除去(Audacity)
メニュー > エフェクト > ノイズの除去…

なんとなくこういう設定にしてる

- ノイズの除去 12
- 感度 6.00
- 周波数円滑化 0

## 2. 無音短縮(Audacity)

メニュー > エフェクト > 無音の短縮…

なんとなくこういう設定にしてる

- 無音の検出
  - レベル -25dB
  - 継続時間 4 seconds
- アクション
  - 無音の短縮 1 seconds
  - 圧縮 50 percent 

## 3. aiff で書き出し(Audacity)

次の Levelator は wav もしくは aiff（ざっくり言うと wav の apple 版） 形式を要求する。macOS だと aiff か。

Audacity で普通に書き出し。

## 4. Levelator でレベラー（音割れしないように音圧を上げる）

[Levelator](http://www.conversationsnetwork.org/levelator) につっこむといい感じにやってくれる。与えたファイルと同じディレクトリに ``*.output.aiff`` という名前で出力される。

## 5. Lame で変換

lame をインストールしておく。

```
$ brew install lame
```

mp3 に変換

```
$ lame -m m -b 64 <sound>.output.aiff <sound>.mp3
```

### オプションの解説

- -m （モード）
  - m は モノラル
- b (ビットレート）
  - 定番の 64ビット

詳しくは

```
$ lame --longhelp
```

## 6. 公開する

聴いてもらいましょう

## 参考

[Podcastのやっていきかた \- ✘╹◡╹✘](http://r7kamura.hatenablog.com/entry/2016/10/31/115822)