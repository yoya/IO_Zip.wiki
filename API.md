[[Home]] > [[機能|API]]

# 機能

`IO_Zip` の公開メソッドとプロパティの一覧です。レコードのキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## 読み込み・表示

| メソッド | 内容 |
|---|---|
| `parse($zipdata, $offset = 0)` | ZIP のバイト列を `$offset` から読み、`chunkList`, `offsetOfPayload`, `offsetOfCentralDirectory` に入れる。前の結果は消える。途中でデータが尽きると `IO_Bit_Exception` |
| `dump($opt = array())` | `chunkList` と 2 つの位置を表示する。`$opt['hexdump']` が真なら、各レコードの後にそのバイト列 (ローカルファイルヘッダはファイルデータとデータデスクリプタを含む) を 16 進ダンプで出す |
| `IO_Zip::signatureName($sig)` | 4 バイトのシグネチャの名前 (static)。知らないものは `Unknown Signature` |

`signatureName()` が知っている名前は次のとおりです。

| シグネチャ | 名前 |
|---|---|
| `PK\x01\x02` | `Central directory structure` |
| `PK\x03\x04` | `Local file header` |
| `PK\x05\x05` | `Digital signature` |
| `PK\x05\x06` | `End of central directory record` |
| `PK\x06\x06` | `Zip64 end of central directory record` |
| `PK\x06\x07` | `Zip64 end of central directory locator` |
| `PK\x06\x08` | `Archive extra data record` |

Zip64 の 2 つは名前があるだけで、`parse()` は読みません。

## 書き出し

| メソッド | 内容 |
|---|---|
| `build($opts = array())` | `chunkList` から ZIP のバイト列を作って返す。名前・拡張フィールド・コメントの長さ、`RelativeOffsetOfLocalHeader`、中央ディレクトリの大きさと位置は計算し直す。ファイルデータ、CRC32、サイズ、エントリ数、データデスクリプタは parse したまま。Zip64 や知らないレコードがある、中央ディレクトリ終端レコードで終わっていない、`RelativeOffsetOfLocalHeader` がローカルファイルヘッダを指していないときは `IO_Bit_Exception` |

詳しくは [[設計|Design]] の「build の流れ」にあります。

## 内部で使うメソッド

どれも public ですが、`parse()` と `build()` から呼ばれるものです。

| メソッド | 内容 |
|---|---|
| `getDosTime(&$reader)` | `IO_Bit` から 2 バイトを読み、`Hour`, `Minute`, `Second` の配列で返す |
| `getDosDate(&$reader)` | `IO_Bit` から 2 バイトを読み、`Year`, `Month`, `Day` の配列で返す |
| `putDosTime($writer, $t)` | `Hour`, `Minute`, `Second` の配列を 2 バイトにして `IO_Bit` に書く |
| `putDosDate($writer, $d)` | `Year`, `Month`, `Day` の配列を 2 バイトにして `IO_Bit` に書く |
| `IO_Zip::field($chunk, $key)` | `$chunk[$key]` を返す。無ければ空文字列 (static) |

## プロパティ

| プロパティ | 内容 |
|---|---|
| `chunkList` | レコードの配列。`parse()` の前は `null` |
| `offsetOfPayload` | 最初の、長さが 0 でないファイルデータの位置。無ければ `null` |
| `offsetOfCentralDirectory` | 最初の中央ディレクトリのレコードの位置。無ければ `null` |
| `chunkInfoList` | `chunkList` と同じキーで、レコードの入力の中の位置 `Offset` と長さ `Length`。ローカルファイルヘッダには、ファイルデータ `Data` と、データデスクリプタのシグネチャの有無 `DescriptorSignature` もある |
| `zipdata`, `parseOffset` | `parse()` に渡したデータと開始位置 (`dump()` の 16 進ダンプと `build()` が使う) |

## サンプル

| ファイル | 内容 |
|---|---|
| `sample/zipdump.php -f <file> [-h]` | `dump()` の出力。`-h` で 16 進ダンプ付き |
| `sample/ziprebuild.php -f <file> [-o <offset>] > <out>` | parse して `build()` した結果を書き出す。`-o` は parse の開始位置 (先頭に別のデータが付いた ZIP 用)。例外はメッセージを STDERR に出して終了コード 1 |
