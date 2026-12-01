# uecsrxdump

UECS の CCM パケットを受信して表示するツールと、そのログを解析するツールをまとめたリポジトリ。

| ツール | 言語 | 役割 | 詳細 |
|:--|:--|:--|:--|
| uecsrxdump (C言語版) | C | 16520/udp の CCM パケットを受信し、整形して標準出力に出力する | [C_version/README.md](C_version/README.md) |
| uecsrxdump (Python版) | Python 3 | C言語版と同じオプション・同じ出力書式の Python 実装 | [python/README.md](python/README.md) |
| chkchg | bash + awk | `日時,値` 形式のログから、値が変化した箇所だけを抜き出す | [chkchg/README.md](chkchg/README.md) |

# ファイル構成

     .
     ├── C_version/
     │   ├── Makefile
     │   ├── README.md
     │   ├── rx.c          受信とオプション処理
     │   ├── ccm.c         -m / -s の変換処理
     │   └── ccm.h
     ├── python/
     │   ├── README.md
     │   └── uecsrxdump.py
     ├── chkchg/
     │   ├── README.md
     │   └── chkchg
     └── LICENSE

# uecsrxdump

UECS の 16520/udp のパケットを受信して、整形して標準出力に出力する。
C言語版と Python 版はオプションも出力書式も同じなので、環境に合わせてどちらかを使う。

## オプション

|   Option        |     意味                                  |
|:---------------:|:------------------------------------------|
|   -v            | Versionの表示                             |
|   -t            | 日時情報の付記                            |
|   -c CCM名      | 指定したCCMだけを出力する                 |
|   -i IPアドレス | 指定したIPアドレスからのCCMだけを出力する |
|   -m            | 冗長なXMLタグを省略出力 (中省略)          |
|   -s            | 不要なタグを排除してCSV出力 (CSV出力)     |
|   -h            | ヘルプの表示 (Python版のみ)               |

CCMは、大小文字を区別し全部一致で表示対象となる。
IPアドレスは全部一致で表示対象となり、パケット中の `<IP>` タグの値で判定する。

`-m` と `-s` は、UECSのバージョン(ver属性)や属性の並び順に依存せずに処理する。
`-s` では DATA 以外のパケット(NODESCAN など)はCSVに変換できないため出力しない。

## 出力例

     $ uecsrxdump -t -s
     2020-05-27 23:57:15 cnd.aXX,1,2,1,1,0,192.168.0.178
     2020-05-27 23:57:15 CndWSS.aXX,1,1,1,5,1,192.168.0.210
     2020-05-27 23:57:15 InAirTemp.mIC,1,3,1,29,16.4,192.168.0.191

CSVの列は `type,room,region,order,priority,値,IPアドレス` の順。
そのほかの出力例は、各版の README を参照。

## 他の受信プログラムとの併用

C言語版・Python版とも `SO_REUSEADDR` を設定して 16520/udp を待ち受ける。
同じホストで別の受信プログラムが 16520/udp を使っている場合は、そのプログラムも
`SO_REUSEADDR` を設定していれば同時に実行できる。設定していない場合は
`bind: Address already in use` で起動できない。

## インストール

C言語版

     $ cd C_version
     $ make
     $ sudo make install

Python版 (Python 3.10 以降)

     $ sudo install python/uecsrxdump.py /usr/local/bin/

どちらも /usr/local/bin の配下にインストールされる。Python版を拡張子なしの
`uecsrxdump` としてインストールすると、C言語版は上書きされる。

## C言語版とPython版の違い

| 項目 | C言語版 | Python版 |
|:--|:--|:--|
| 必要なもの | gcc、make | Python 3.10 以降 (追加パッケージなし) |
| 起動時間・メモリ | ほぼ一瞬・1MB 前後 | 数十ミリ秒・10MB 前後 |
| Ctrl-C での終了 | すぐに終了 | 最大1秒で終了 |
| -c / -i の引数 | 長すぎるとエラーで終了 | 長さの制限なし |
| -h (ヘルプ) | なし | あり |

Raspberry Pi などの非力な機械で常時動かす場合は C言語版、
普段の PC やサーバでの監視やログ取りなら Python版で十分。
どちらも受信待ちの間の CPU 負荷はほぼ 0%。

# chkchg

`日時,値` の2列のCSVを読み、値が変化した前後の行だけを出力する。
変化している間をひとつのブロックとして `---` で区切り、値が安定している行や
条件外の行は `:::(skipped N ...):::` に集約する。

## オプション

     $ chkchg [-a 最小値] [-b 最大値] [-m 304] ファイル名

| Option | 意味 |
|:--:|:--|
| -a 数値 | 値が指定値 **以上** の行だけを対象にする |
| -b 数値 | 値が指定値 **以下** の行だけを対象にする |
| -m 304 | M304 の cnd に現れる特定の値を、意味のある文字列で表示する |

`-m 304` で置き換えられる値は以下の通り。

| 値 | 表示 |
|--:|:--|
| 131074 | CHG PARAM FROM WEB |
| 132944 | PARAM INIT LOAD FROM EEPROM |
| 395264 | COLD REBOOT |
| 135167 | HOT REBOOT |
| 2064 | IGNORE DHCP |

## 出力例

     $ chkchg -m 304 cnd.csv
     :::(skipped 2 stable rows):::
     2025-12-20 00:08:50,8
     2025-12-20 00:08:51,CHG PARAM FROM WEB
     2025-12-20 00:08:52,3
     2025-12-20 00:08:53,3
     ---

## uecsrxdump と組み合わせる

uecsrxdump の `-t -s` 出力から `日時,値` の2列を取り出せば、chkchg にかけられる。
以下は、192.168.0.220 の cnd.mCD を記録し、あとから変化点だけを見る例。

     $ uecsrxdump -t -s -c cnd.mCD -i 192.168.0.220 \
         | awk -F, '{split($1,a," "); print a[1]" "a[2]","$6; fflush()}' >> cnd.csv
     $ chkchg -m 304 cnd.csv

chkchg はファイル名を引数に取るので、標準入力から渡すときは `/dev/stdin` を指定する。

     $ cat cnd.csv | chkchg /dev/stdin

## インストール

     $ sudo install chkchg/chkchg /usr/local/bin/

# Author

* 堀本　正文 (HORIMOTO Masafumi)
* YS Lab LLC.
* mh(at)ys-lab.tech

# License

"uecsrxdump" と "chkchg" は [MIT License](LICENSE) のもとで公開されている。
