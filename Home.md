# 紹介

IO_Zip は、ZIP ファイルの構造を読む PHP ライブラリです。
ローカルファイルヘッダ、中央ディレクトリ、中央ディレクトリ終端レコードなどのレコードを、先頭から順に配列に読み込み (parse)、ダンプし (dump)、書き出し (build) ます。
ファイルの中身の展開はしません。
バイト単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.6 以降と IO_Bit (`^4.0`) が必要です。

```
% composer require yoya/io_zip
```

`IO/Zip.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。サンプルは、composer で入れたプロジェクトのトップで動かします。

composer を使わない場合は、IO_Zip と IO_Bit の `IO` を PHP の include_path に置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_Zip.git
% cp -r IO_Bit/IO IO_Zip/IO <PHP_INCLUDE_DIR>/.
```

## できること

- ローカルファイルヘッダ、中央ディレクトリ、中央ディレクトリ終端レコード、デジタル署名、アーカイブ追加データレコードの読み込み
- データデスクリプタ (汎用フラグのビット 3) の読み込み。ヘッダにサイズが無いファイルも、データの長さを探して読み進めます
- MS-DOS 形式の更新日時の、年月日・時分秒への分解
- 最初のファイルデータと、中央ディレクトリの位置の記録
- 先頭に別のデータ (自己解凍の実行部分など) が付いた ZIP の、途中の位置からの読み込み
- 構造のダンプ (`sample/zipdump.php`。`-h` で各レコードのバイト列の 16 進ダンプ付き)
- ファイル名やコメントを書き換えての書き出し (`build()`)。長さのフィールドと位置は計算し直し、手を加えなければ入力と同じバイト列 (`sample/ziprebuild.php`)

できないこと (Zip64、展開など) は [[設計|Design]] の「既知の制限」にあります。

# ページ一覧

| ページ | 内容 |
|---|---|
| [ZIP 形式](https://github.com/yoya/IO_Zip/wiki/Format) | ZIP ファイルの構造の解説 (入門から実務まで、図付き) |
| [設計](https://github.com/yoya/IO_Zip/wiki/Design) | クラス構成、データの持ち方 (レコードのキー)、parse と build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_Zip/wiki/Usage) | 一覧を出す・中身を取り出す・書き換えて書き出す・ダンプするコード例、サンプル |
| [機能](https://github.com/yoya/IO_Zip/wiki/API) | 公開メソッドとプロパティの一覧 |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_Zlib](https://github.com/yoya/IO_Zlib/wiki) | 圧縮方式 8 (deflate) の中身。zlib ヘッダの無い deflate データは IO_Zlib_Deflate で伸長できる |

IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

依存の無い回帰テストです。テストのデータは合成したバイト列です。失敗すると終了コード 1 を返します。

# 参考

- [APPNOTE.TXT](http://www.pkware.com/documents/casestudies/APPNOTE.TXT) (PKWARE の ZIP の仕様)
- [MS-DOS の日付と時刻](http://www.vsft.com/hal/dostime.htm)
