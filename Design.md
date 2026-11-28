[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]] にあります。

## クラス構成

| クラス | 役割 |
|---|---|
| `IO_Zip` | ZIP ファイル全体。`parse()` と `dump()` |
| `IO_Bit` (別パッケージ) | バイト単位の読み込み (`getData()`, `getUI16LE()`, `getUI32LE()`) |

## データの持ち方

`parse()` の結果は 3 つのプロパティに入ります。

| プロパティ | 内容 |
|---|---|
| `chunkList` | レコードの配列 (ファイルの中の順) |
| `offsetOfPayload` | 最初の、長さが 0 でないファイルデータの位置。無ければ `null` |
| `offsetOfCentralDirectory` | 最初の中央ディレクトリのレコードの位置。無ければ `null` |

位置は、どちらも `parse()` に渡したデータの先頭からのバイト数です。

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
- ファイルデータ自体は `chunkList` に入れません。位置を計算して元のデータから切り出します ([[利用方|Usage]] の「中身を取り出す」)。

## parse の流れ

1. `$offset` (既定は 0) から読み始めます。
2. 4 バイトのシグネチャを読み、その種類のレコードを読んで `chunkList` に足します。これを繰り返します。
3. ローカルファイルヘッダでは、続くファイルデータを読み飛ばします。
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

## 既知の制限

- 読み込みとダンプだけです。展開、CRC の確認、build はありません。
- 先頭から順に読むだけで、中央ディレクトリ終端レコードや中央ディレクトリから各ファイルの位置を引くことはしません。ファイルデータの間にレコードではないデータがあると、そこで知らないシグネチャとして止まります。
- Zip64 には対応していません。Zip64 のレコードで止まり、サイズが 0xFFFFFFFF のローカルファイルヘッダでは IO_Bit_Exception になります。Info-ZIP の `zip` で標準入力から作った ZIP (`zip - -`) はこの形になるので読めません。
- ヘッダにサイズが無いファイルの、シグネチャの無いデータデスクリプタは見つけられず、ファイルデータを知らないシグネチャとして止まります。Zip64 のデータデスクリプタは正しく読めません。
- 暗号化や拡張フィールド (`Extra`) の中身は解釈しません。
- 知らないシグネチャのメッセージは、`parse()` が標準出力に出します。
- `signatureName()` が知らないシグネチャに返す名前は `Unknonw Signature` (綴りはソースのとおり) です。
