[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]] にあります。

## クラス構成

| クラス | 役割 |
|---|---|
| `IO_Zip` | ZIP ファイル全体。`parse()`、`dump()`、`build()` |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き (`getData()`, `getUI16LE()`, `getUI32LE()`, `putUI16LE()`, `putUI32LE()`, `hexdump()`) |

## データの持ち方

`parse()` の結果は主に次の 3 つのプロパティに入ります。

| プロパティ | 内容 |
|---|---|
| `chunkList` | レコードの配列 (ファイルの中の順) |
| `offsetOfPayload` | 最初の、長さが 0 でないファイルデータの位置。無ければ `null` |
| `offsetOfCentralDirectory` | 最初の中央ディレクトリのレコードの位置。無ければ `null` |

位置は、どちらも `parse()` に渡したデータの先頭からのバイト数です。

ほかに、`dump()` の 16 進ダンプと `build()` のために、`chunkInfoList` (`chunkList` と同じキーで、レコードの位置 `Offset` と長さ `Length`。ローカルファイルヘッダはファイルデータ `Data` とデータデスクリプタのシグネチャの有無 `DescriptorSignature` も)、`zipdata` (渡したデータ)、`parseOffset` (開始位置) を持ちます。

どのレコードも `Signature` (4 バイトのバイト列のまま。例: `"PK\x03\x04"`) を持ちます。そのほかのキーはレコードの種類で決まり、ファイルの中のフィールドの順に並びます。長さのフィールドが 0 のとき、その可変長のキー (`FileName`, `Extra` など) はありません。

| レコード (シグネチャ) | キー |
|---|---|
| ローカルファイルヘッダ (`PK\x03\x04`) | `VersionNeeded`, `GeneralFlag`, `CompressionMethod`, `LastModTime`, `LastModDate`, `CRC32`, `CompressSize`, `UncompressSize`, `FileNameLen`, `ExtraLen`, `FileName`, `Extra`, `DataDescriptor` |
| 中央ディレクトリ (`PK\x01\x02`) | `VersionMadeBy`, `VersionNeeded`, `GeneralFlag`, `CompressionMethod`, `LastModTime`, `LastModDate`, `CRC32`, `CompressSize`, `UncompressSize`, `FileNameLen`, `ExtraLen`, `FileCommentLen`, `DiskNumberStart`, `InternalFileAttr`, `ExternalFileAttr`, `RelativeOffsetOfLocalHeader`, `FileName`, `Extra`, `FileComment` |
| 中央ディレクトリ終端レコード (`PK\x05\x06`) | `NumOfDisk`, `NumOfDiskWithStartCentralDirectory`, `TotalNumOfEntriesOnDisk`, `TotalNumOfEntries`, `SizeOfCentralDirectory`, `StartOffsetCentralDirectory`, `ZIPCommentLen`, `ZIPComment` |
| デジタル署名 (`PK\x05\x05`) | `SizeOfData`, `SignatureData` |
| アーカイブ追加データレコード (`PK\x06\x08`) | `ExtraFieldLength`, `ExtraFieldData` |
| 知らないシグネチャ | `Signature` だけ |

- 整数のフィールドは、どれもリトルエンディアンの符号なしの値です。`CompressionMethod` (0: 無圧縮, 8: Deflate など) や `GeneralFlag`、`ExternalFileAttr` は数値のままで、名前や意味には直しません。
- `FileName`, `Extra`, `FileComment`, `ZIPComment` などはバイト列のままです。文字コードの変換はしません。
- `LastModTime` は `Hour`, `Minute`, `Second` の配列、`LastModDate` は `Year`, `Month`, `Day` の配列です (MS-DOS 形式。秒は 2 秒単位、年は 1980 年から)。
- `DataDescriptor` は、汎用フラグのビット 3 が立ったローカルファイルヘッダにだけあり、`CRC32`, `CompressSize`, `UncompressSize` を持ちます。そのとき、ヘッダの `CRC32` やサイズは 0 のことがあります。
- ファイルデータ自体は `chunkList` に入れません。`chunkInfoList` の `Data` にあるほか、位置を計算して元のデータから切り出すこともできます ([[利用方|Usage]] の「中身を取り出す」)。

## parse の流れ

1. `$offset` (既定は 0) から読み始めます。
2. 4 バイトのシグネチャを読み、その種類のレコードを読んで `chunkList` に足します。これを繰り返します。
3. ローカルファイルヘッダでは、続くファイルデータを `chunkInfoList` の `Data` に取っておき、読み進めます。
   - データの長さはヘッダの `CompressSize` です。
   - 汎用フラグのビット 3 が立っていて `CompressSize` が 0 なら、データデスクリプタのシグネチャ (`PK\x07\x08`) を後ろへ探します。その中の圧縮サイズが、データの先頭からの距離と同じになる最初のものを、データの終わりとします。
   - ビット 3 が立っていれば、データの後のデータデスクリプタ (シグネチャは有っても無くてもよい) を読みます。
4. 中央ディレクトリ終端レコードを読んだら終わります。
5. 知らないシグネチャ (Zip64 のレコードを含む) では、`Unknown: <16進> :<シグネチャ>` を標準出力に出し、`Signature` だけのレコードを足して終わります。

中央ディレクトリ終端レコードの `StartOffsetCentralDirectory` や、中央ディレクトリの `RelativeOffsetOfLocalHeader` は読むだけで、位置の移動には使いません。CRC やサイズが合っているかも確かめません。

途中でデータが尽きたときは、IO_Bit の `IO_Bit_Exception` がそのまま投げられます。中央ディレクトリ終端レコードが無いデータも、最後のシグネチャを読むところで同じ例外になります。

## ダンプ

`dump()` はレコードごとに、種類の名前と、種類ごとの通し番号 (`Local file header #1` など) を出し、続けて `  キー: 値` を 1 行ずつ出します。

- 配列の値 (`LastModTime`, `LastModDate`, `DataDescriptor`) は、値を `,` でつないで 1 行に出します (例: `LastModDate: 2026,11,27`)。
- `Signature` やファイル名は、バイト列をそのまま出力します。
- 最後に `OffsetPayload:` と `OffsetCentralDirectory:` を出します。
- `hexdump` オプション (zipdump.php の `-h`) を付けると、各レコードの `キー: 値` の後に、そのレコードのバイト列 (`chunkInfoList` の `Offset` から `Length` バイト) を 16 進ダンプで出します。

## build の流れ

1. `chunkList` に Zip64 や知らないレコードがあれば例外にします。終わりが中央ディレクトリ終端レコードでなければ例外にします。
2. 元の位置の基準を求めます (最初の中央ディレクトリのレコードの実際の位置 − `StartOffsetCentralDirectory`)。ZIP の先頭からの位置で書かれた ZIP も、先頭に付いたデータを含めた位置で書かれた ZIP (`zip -A`) も、同じ基準のまま書きます。
3. `parse()` の開始位置より前のバイト列をそのまま書きます。
4. レコードを `chunkList` の順に書きます。
   - 長さのフィールド (`FileNameLen`, `ExtraLen`, `FileCommentLen`, `ZIPCommentLen`, `ExtraFieldLength`, `SizeOfData`) は、書くバイト列の長さにします。
   - ローカルファイルヘッダの後に、ファイルデータ (`chunkInfoList` の `Data`) とデータデスクリプタ (元にシグネチャがあればシグネチャも) を書きます。
   - `RelativeOffsetOfLocalHeader` は、元が指していたローカルファイルヘッダの新しい位置にします。
   - 中央ディレクトリ終端レコードの `SizeOfCentralDirectory` は最初の中央ディレクトリ (かデジタル署名) のレコードから終端レコードの前まで、`StartOffsetCentralDirectory` はその始まりの位置にします。
   - CRC32、サイズ、エントリ数、日時などはそのまま書きます。
5. 終端レコードより後のバイト列をそのまま書きます。

手を加えなければ入力と同じバイト列になります。

## 既知の制限

- 展開と CRC の確認はありません。`build()` はファイルデータを変えてもサイズや CRC32 を計算し直しません。
- `build()` は Zip64 や知らないレコードを書けません (例外)。中央ディレクトリの大きさは、最初の中央ディレクトリ (かデジタル署名) のレコードから終端レコードまでとして計算します。
- 先頭から順に読むだけで、中央ディレクトリ終端レコードや中央ディレクトリから各ファイルの位置を引くことはしません。ファイルデータの間にレコードではないデータがあると、そこで知らないシグネチャとして止まります。
- Zip64 には対応していません。Zip64 のレコードで止まり、サイズが 0xFFFFFFFF のローカルファイルヘッダでは IO_Bit_Exception になります。Info-ZIP の `zip` で標準入力から作った ZIP (`zip - -`) はこの形になるので読めません。
- ヘッダにサイズが無いファイルの、シグネチャの無いデータデスクリプタは見つけられず、ファイルデータを知らないシグネチャとして止まります。Zip64 のデータデスクリプタは正しく読めません。
- 暗号化や拡張フィールド (`Extra`) の中身は解釈しません。
- 知らないシグネチャのメッセージは、`parse()` が標準出力に出します。
