[[Home]] > [[ZIP 形式|Format]]

# ZIP 形式

ZIP ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_Zip で読みたい人は「レベル 3」から読んでください。
IO_Zip での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | ZIP を使ったことがある人 | ZIP とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | 3 つの部品と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 各レコードのフィールド、日時、作成 OS と版、フラグ・圧縮方式・拡張フィールド ID・シグネチャの全一覧、データデスクリプタ、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、Zip64、文字コード、仕様の版と実装の癖、安全 (CVE)、道具、うんちく |

例に使う `test.zip` は、Deflate で圧縮した `hello.txt` (37 バイト) と、圧縮していない `readme.txt` (7 バイト) を Info-ZIP の `zip` でまとめた 241 バイトのファイルです。

# レベル 1: 入門

## ZIP とは

ZIP は、いくつものファイルを 1 つにまとめ、それぞれを圧縮して入れておく形式です。1989 年に PKWARE 社の Phil Katz が作り、仕様書 (APPNOTE.TXT) が公開されています。

拡張子が `.zip` でなくても、中身が ZIP のファイルはたくさんあります。

| ファイル | 中身 |
|---|---|
| `.docx` `.xlsx` `.pptx` (Office) | XML ファイルなどを ZIP にまとめたもの |
| `.jar` (Java), `.apk` (Android) | クラスファイルやリソースの ZIP |
| `.epub` (電子書籍) | HTML や画像の ZIP |
| `.odt` (OpenDocument) | XML の ZIP |

## 全体の形

ZIP は、大きく 3 つの部分でできています。

![ZIP ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-overview.svg)

1. ファイルの中身: ファイルごとに「ローカルファイルヘッダ」(名前やサイズ) と、圧縮したデータが並びます。
2. 中央ディレクトリ: 全ファイルの目次です。ファイルごとに 1 つのレコードがあり、名前やサイズのほか、そのファイルのローカルファイルヘッダの位置を持ちます。
3. 中央ディレクトリ終端レコード: ファイルの最後にあり、目次 (中央ディレクトリ) がどこにあるかを持ちます。

目次が最後にあるので、ファイルを追加するときは、古い目次の位置に新しいファイルを書き、その後に新しい目次を書けば済みます。

# レベル 2: 基礎

## 部品はシグネチャで見分ける

どの部品も、先頭の 4 バイトが決まった値 (シグネチャ) です。どれも `PK` (Phil Katz の頭文字) で始まります。

| シグネチャ (16 進) | 文字で見ると | 部品 |
|---|---|---|
| `50 4b 03 04` | `PK\x03\x04` | ローカルファイルヘッダ |
| `50 4b 01 02` | `PK\x01\x02` | 中央ディレクトリのレコード |
| `50 4b 05 06` | `PK\x05\x06` | 中央ディレクトリ終端レコード |
| `50 4b 07 08` | `PK\x07\x08` | データデスクリプタ (レベル 3) |

## 数はリトルエンディアン

2 バイトや 4 バイトの数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば `25 00 00 00` は 0x00000025 = 37 です。

## 実際のバイト列

`test.zip` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 504b 0304 1400 0000 0800 5c64 7b5d a0ed  PK........\d{]..
00000010: 61ba 1600 0000 2500 0000 0900 0000 6865  a.....%.......he
00000020: 6c6c 6f2e 7478 74f3 48cd c9c9 d751 f0f4  llo.txt.H....Q..
00000030: 8f8f ca2c 5054 f0c0 c255 e402 0050 4b03  ...,PT...U...PK.
00000040: 040a 0000 0000 005c 647b 5db3 90e4 1607  .......\d{].....
```

- 0 バイト目の `PK\x03\x04` が 1 つ目のローカルファイルヘッダです。
- 30 バイトの固定部分と 9 バイトのファイル名 `hello.txt` の後、39 バイト目から 22 バイトが Deflate で圧縮したデータです。
- 61 (0x3d) バイト目から 2 つ目のローカルファイルヘッダ (`PK\x03\x04`) が始まります。

ファイルの最後の 22 バイトが終端レコードです。

```
000000db: 504b 0506 0000 0000 0200 0200 6f00 0000  PK..........o...
000000eb: 6c00 0000 0000                           l.....
```

`6f 00 00 00` (111) が中央ディレクトリの大きさ、`6c 00 00 00` (108) がその位置です。

## IO_Zip で見る

`sample/zipdump.php` は、この並びをそのまま表示します ([[利用方|Usage]] の「サンプル」)。

```
% php sample/zipdump.php -f test.zip
Local file header #1
  Signature: PK^C^D
  VersionNeeded: 20
  GeneralFlag: 0
  CompressionMethod: 8
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 3126980000
  CompressSize: 22
  UncompressSize: 37
  FileNameLen: 9
  ExtraLen: 0
  FileName: hello.txt
(以下略)
```

# レベル 3: 詳細

## ローカルファイルヘッダ

![ローカルファイルヘッダのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-local-header.svg)

| 位置 | 大きさ | 内容 | IO_Zip のキー |
|---|---|---|---|
| 0 | 4 | シグネチャ `PK\x03\x04` | `Signature` |
| 4 | 2 | 展開に必要な版 (20 なら 2.0) | `VersionNeeded` |
| 6 | 2 | 汎用フラグ (下の表) | `GeneralFlag` |
| 8 | 2 | 圧縮方式 (下の表) | `CompressionMethod` |
| 10 | 2 | 更新時刻 (MS-DOS 形式) | `LastModTime` |
| 12 | 2 | 更新日付 (MS-DOS 形式) | `LastModDate` |
| 14 | 4 | 展開後のデータの CRC-32 | `CRC32` |
| 18 | 4 | 圧縮後のサイズ | `CompressSize` |
| 22 | 4 | 元のサイズ | `UncompressSize` |
| 26 | 2 | ファイル名の長さ (n) | `FileNameLen` |
| 28 | 2 | 拡張フィールドの長さ (m) | `ExtraLen` |
| 30 | n | ファイル名 | `FileName` |
| 30+n | m | 拡張フィールド | `Extra` |

この後に、圧縮後のサイズ分のファイルデータが続きます。

## 中央ディレクトリのレコード

ローカルファイルヘッダとほぼ同じ内容に、作成した環境、コメント、属性、ローカルファイルヘッダの位置が加わります。固定部分は 46 バイトです。

| 位置 | 大きさ | 内容 | IO_Zip のキー |
|---|---|---|---|
| 0 | 4 | シグネチャ `PK\x01\x02` | `Signature` |
| 4 | 2 | 作成した版 (上位バイトが OS: 0 は MS-DOS、3 は Unix) | `VersionMadeBy` |
| 6 | 2 | 展開に必要な版 | `VersionNeeded` |
| 8〜27 | | フラグから元のサイズまで (ローカルファイルヘッダと同じ) | `GeneralFlag` 〜 `UncompressSize` |
| 28 | 2 | ファイル名の長さ (n) | `FileNameLen` |
| 30 | 2 | 拡張フィールドの長さ (m) | `ExtraLen` |
| 32 | 2 | ファイルコメントの長さ (k) | `FileCommentLen` |
| 34 | 2 | 開始ディスク番号 | `DiskNumberStart` |
| 36 | 2 | 内部属性 (ビット 0 はテキスト) | `InternalFileAttr` |
| 38 | 4 | 外部属性 (Unix なら上位 16 ビットが st_mode) | `ExternalFileAttr` |
| 42 | 4 | ローカルファイルヘッダの位置 | `RelativeOffsetOfLocalHeader` |
| 46 | n, m, k | ファイル名、拡張フィールド、コメント | `FileName`, `Extra`, `FileComment` |

`test.zip` の `VersionMadeBy` は 798 (0x031E) で、Unix (3) の 3.0 (30) です。

## 中央ディレクトリ終端レコード

| 位置 | 大きさ | 内容 | IO_Zip のキー |
|---|---|---|---|
| 0 | 4 | シグネチャ `PK\x05\x06` | `Signature` |
| 4 | 2 | このディスクの番号 | `NumOfDisk` |
| 6 | 2 | 中央ディレクトリが始まるディスクの番号 | `NumOfDiskWithStartCentralDirectory` |
| 8 | 2 | このディスクのレコードの数 | `TotalNumOfEntriesOnDisk` |
| 10 | 2 | レコードの総数 | `TotalNumOfEntries` |
| 12 | 4 | 中央ディレクトリの大きさ | `SizeOfCentralDirectory` |
| 16 | 4 | 中央ディレクトリの位置 | `StartOffsetCentralDirectory` |
| 20 | 2 | コメントの長さ (k) | `ZIPCommentLen` |
| 22 | k | ZIP ファイルのコメント | `ZIPComment` |

ディスクの番号は、フロッピーに分けて保存していた頃の名残で、普通は 0 です。

## 日時 (MS-DOS 形式)

時刻と日付はそれぞれ 16 ビットで、ビットを区切って時・分・秒、年・月・日を入れます。

![MS-DOS 形式の時刻と日付のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-dostime.svg)

- 秒は 2 で割って入れるので、奇数の秒は表せません。
- 年は 1980 年からの差 (0〜127) です。
- タイムゾーンを持たないので、作った環境の時刻のまま入ります。より細かい時刻は、拡張フィールド (下) に入れることがあります。

IO_Zip は、これを `LastModTime` (`Hour`, `Minute`, `Second`) と `LastModDate` (`Year`, `Month`, `Day`) の配列に分けます。

## 作成した OS と展開に必要な版

中央ディレクトリの「作成した版」(version made by) の上位バイトは、外部属性の読み方を決める OS の番号です。下位バイトは作成したソフトが従う APPNOTE の版で、10 で割った商が主版、余りが副版です (30 なら 3.0)。

| 値 | OS | 値 | OS |
|---|---|---|---|
| 0 | MS-DOS と OS/2 (FAT、VFAT、FAT32) | 10 | Windows NTFS |
| 1 | Amiga | 11 | MVS (OS/390、z/OS) |
| 2 | OpenVMS | 12 | VSE |
| 3 | UNIX | 13 | Acorn Risc |
| 4 | VM/CMS | 14 | VFAT |
| 5 | Atari ST | 15 | alternate MVS |
| 6 | OS/2 HPFS | 16 | BeOS |
| 7 | Macintosh | 17 | Tandem |
| 8 | Z-System | 18 | OS/400 |
| 9 | CP/M | 19 | OS X (Darwin) |
| | | 20〜255 | 未使用 |

「展開に必要な版」(version needed to extract) は、そのファイルを展開するのに要る機能のうち、いちばん大きい版です。

| 版 | 機能 |
|---|---|
| 1.0 | 既定 |
| 1.1 | ボリュームラベル |
| 2.0 | ディレクトリ、Deflate、従来の PKWARE 暗号 |
| 2.1 | Deflate64 |
| 2.5 | PKWARE DCL Implode |
| 2.7 | パッチデータ |
| 4.5 | Zip64 |
| 4.6 | BZIP2 |
| 5.0 | DES、3DES、元の RC2、RC4 |
| 5.1 | AES、修正した RC2 |
| 5.2 | 修正した RC2-64 |
| 6.1 | 非 OAEP の鍵ラップ |
| 6.2 | 中央ディレクトリの暗号化 |
| 6.3 | LZMA、PPMd、Blowfish、Twofish |

外部属性 (4 バイト) の意味は作成した OS で変わります。MS-DOS では下位バイトが DOS の属性 (0x10 がディレクトリ) で、UNIX では上位 16 ビットに st_mode を入れるのが Info-ZIP の慣習です。tests/data の `basic.zip` の `hello.txt` は 0x81A40000 (上位が 0o100644、通常のファイル rw-r--r--)、`dir.zip` の `dir/` は 0x41ED0010 (上位が 0o040755 のディレクトリ、下位が DOS のディレクトリ属性 0x10) です。内部属性はビット 0 だけが定義されていて、1 ならテキストらしいファイルです (ビット 1、2 は PKWARE の予約)。

## 汎用フラグ

![汎用フラグのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-general-flag.svg)

| ビット | 意味 |
|---|---|
| 0 | 暗号化されている |
| 1 | Implode (方式 6) なら 8K の辞書 (0 なら 4K)。LZMA (方式 14) なら EOS の印がある |
| 2 | Implode なら Shannon-Fano の木が 3 本 (0 なら 2 本) |
| 2、1 | Deflate (方式 8、9) の圧縮の強さ: 00 通常、01 最大、10 速い、11 最速 |
| 3 | CRC とサイズはデータの後のデータデスクリプタにある (ローカルヘッダの値は 0) |
| 4 | Deflate の拡張用に予約 |
| 5 | パッチデータ (PKZIP 2.70 以降) |
| 6 | 強い暗号化。ビット 0 も立て、展開に必要な版を 50 以上 (AES なら 51 以上) にする |
| 7〜10 | 未使用 |
| 11 | 言語エンコーディング (EFS)。ファイル名とコメントは UTF-8 |
| 12 | PKWARE の強化圧縮用に予約 |
| 13 | 中央ディレクトリを暗号化していて、ローカルヘッダの値を隠した (マスク) |
| 14 | PKWARE の代替ストリーム用に予約 |
| 15 | PKWARE の予約 |

ビット 1、2 は、上の方式のほかでは意味を持ちません。ビット 3 について、APPNOTE は DOS 版 PKZIP 2.04g が Deflate (方式 8) でしかこのビットを認めないと注記しています。

## 圧縮方式

APPNOTE 6.3.10 に載っている値の全部です。

| 値 | 方式 | 補足 |
|---|---|---|
| 0 | 無圧縮 (stored) | |
| 1 | Shrink | 1〜6 は古い方式で、使わないよう書かれている |
| 2〜5 | Reduce (圧縮率 1〜4) | |
| 6 | Implode | |
| 7 | Tokenizing のために予約 | |
| 8 | Deflate | いちばん多い |
| 9 | Deflate64 (拡張 Deflate) | |
| 10 | PKWARE Data Compression Library Imploding (古い IBM TERSE) | |
| 11 | PKWARE の予約 | |
| 12 | BZIP2 | |
| 13 | PKWARE の予約 | |
| 14 | LZMA | |
| 15 | PKWARE の予約 | |
| 16 | IBM z/OS CMPSC | |
| 17 | PKWARE の予約 | |
| 18 | IBM TERSE (新) | |
| 19 | IBM LZ77 z Architecture | |
| 20 | 廃止 (zstd には 93 を使う) | |
| 93 | Zstandard | |
| 94 | MP3 | |
| 95 | XZ | |
| 96 | JPEG の変種 | |
| 97 | WavPack | |
| 98 | PPMd version I, Rev 1 | |
| 99 | AE-x 暗号化の印 | 本当の方式は拡張フィールド 0x9901 にある (WinZip の AES) |

21〜92 は 6.3.10 では割り当てがありません。2026 年 11 月の 6.3.11 の暫定版 (PRELIMINARY) では、91 (Visware の ZIP Extractor Encryption) と 92 (proprietary) が足され、Apple の IPA ファイルでは 99 が LZFSE を表すことがあるという注意も加わりました。

Deflate のデータは、zlib のヘッダが付かない生の Deflate です。PHP なら `gzinflate()` で展開できます。

## データデスクリプタ

圧縮しながら書き出すときは、ヘッダを書く時点で CRC やサイズが分かりません。そのときはフラグのビット 3 を立て、ヘッダの値を 0 にして、データの後にデータデスクリプタを置きます。

![データデスクリプタ](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-descriptor.svg)

データデスクリプタのシグネチャ `PK\x07\x08` は省略してもよいことになっています。

## 拡張フィールド

![拡張フィールドの TLV](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-extra-field.svg)

拡張フィールドは「2 バイトの ID、2 バイトの長さ、データ」の繰り返し (TLV) です。ID の 0〜31 は PKWARE の予約で、残りを各社が使います。知らない ID は長さを見て読み飛ばします。ヘッダ全体 (ファイル名、コメント、拡張フィールドを含む) は 64K を超えないように、と書かれています。

PKWARE が定めた ID (APPNOTE 4.5.2):

| ID | 内容 |
|---|---|
| `0x0001` | Zip64 の拡張情報 (8 バイトのサイズと位置、4 バイトのディスク番号) |
| `0x0007` | AV Info |
| `0x0008` | 拡張言語エンコーディング (EFS) 用に予約 |
| `0x0009` | OS/2 |
| `0x000a` | NTFS |
| `0x000c` | OpenVMS |
| `0x000d` | UNIX |
| `0x000e` | ファイルストリームとフォークの記述用に予約 |
| `0x000f` | パッチの記述 |
| `0x0014` | X.509 証明書の PKCS#7 ストア |
| `0x0015` | ファイルごとの X.509 証明書 ID と署名 |
| `0x0016` | 中央ディレクトリ用の X.509 証明書 ID |
| `0x0017` | 強い暗号化のヘッダ |
| `0x0018` | Record Management Controls |
| `0x0019` | PKCS#7 の暗号化の受信者証明書リスト |
| `0x0020` | タイムスタンプ用に予約 |
| `0x0021` | Policy Decryption Key Record |
| `0x0022` | Smartcrypt Key Provider Record |
| `0x0023` | Smartcrypt Policy Key Data Record |
| `0x0065` | IBM S/390 (Z390)、AS/400 (I400) の属性 (非圧縮) |
| `0x0066` | 同じ属性の圧縮版用に予約 |
| `0x4690` | POSZIP 4690 (予約) |

ほかの会社がよく使う ID (APPNOTE 4.6.1。PKWARE は中身の正しさを保証しないと断っています):

| ID | 内容 | ID | 内容 |
|---|---|---|---|
| `0x07c8` | Macintosh | `0x5455` | 拡張タイムスタンプ ("UT") |
| `0x1986` | Pixar USD | `0x554e` | Xceed の Unicode |
| `0x2605` | ZipIt Macintosh | `0x5855` | Info-ZIP UNIX (元の形、"UX") |
| `0x2705` | ZipIt Macintosh 1.3.5+ | `0x6375` | Info-ZIP の Unicode コメント ("uc") |
| `0x2805` | ZipIt Macintosh 1.3.5+ | `0x6542` | BeOS ("Be") |
| `0x334d` | Info-ZIP Macintosh ("M3") | `0x6854` | THEOS |
| `0x4154` | Tandem | `0x7075` | Info-ZIP の Unicode パス ("up") |
| `0x4341` | Acorn/SparkFS ("AC") | `0x7441` | AtheOS/Syllable |
| `0x4453` | Windows NT のセキュリティ記述子 ("SD") | `0x756e` | ASi UNIX ("nu") |
| `0x4704` | VM/CMS | `0x7855` | Info-ZIP UNIX (新、"Ux") |
| `0x470f` | MVS | `0x7875` | Info-ZIP UNIX (UID/GID、"ux") |
| `0x4854` | THEOS (古い) | `0x9901` | AE-x 暗号化 (WinZip の AES) |
| `0x4b46` | FWKCS MD5 | `0x9902` | 不明 |
| `0x4c41` | OS/2 のアクセス制御リスト ("AL") | `0xa11e` | Data Stream Alignment (Apache Commons Compress) |
| `0x4d49` | Info-ZIP OpenVMS ("JM") | `0xa220` | Microsoft Open Packaging Growth Hint |
| `0x4d63` | Macintosh Smartzip ("cM") | `0xcafe` | Java の JAR |
| `0x4f4c` | Xceed の元の場所 | `0xd935` | Android の ZIP の境界合わせ |
| `0x5356` | AOS/VS (ACL) | `0xe57a` | 韓国語の ZIP のコードページ |
| | | `0xfd4a` | SMS/QDOS |

括弧の中の 2 文字は Info-ZIP の extrafld.txt に書かれた呼び名です。6.3.11 の暫定版では `0x9101` (Visware の ZEE) と `0x9903` (proprietary) が足されています。

Zip64 の `0x0001` は、ヘッダの欄が 0xFFFF か 0xFFFFFFFF になっているものだけを、元のサイズ、圧縮後のサイズ、ローカルヘッダの位置、開始ディスク番号の決まった順で入れます。ただしローカルヘッダの `0x0001` には、元のサイズと圧縮後のサイズの両方を入れます。

IO_Zip は拡張フィールドをバイト列 (`Extra`) のまま持ち、中は解釈しません。

## シグネチャの一覧

![ZIP のシグネチャとファイル内の並び](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-signatures.svg)

| シグネチャ | 数として (LE) | 部品 | IO_Zip |
|---|---|---|---|
| `PK\x03\x04` | 0x04034b50 | ローカルファイルヘッダ | 読む |
| `PK\x07\x08` | 0x08074b50 | データデスクリプタ (省略可)。分割アーカイブの先頭の印にも使う | ビット 3 のときだけ読む。先頭の印は知らないシグネチャとして止まる |
| `PK\x30\x30` (`PK00`) | 0x30304b50 | 分割を始めたが 1 つに収まったときの仮の印 | 読まない (知らないシグネチャで止まる) |
| `PK\x06\x08` | 0x08064b50 | アーカイブ追加データレコード (中央ディレクトリの暗号化用) | 読む |
| `PK\x01\x02` | 0x02014b50 | 中央ディレクトリのレコード | 読む |
| `PK\x05\x05` | 0x05054b50 | デジタル署名 (中央ディレクトリの末尾) | 読む |
| `PK\x06\x06` | 0x06064b50 | Zip64 中央ディレクトリ終端レコード | 読まない (そこで止まる) |
| `PK\x06\x07` | 0x07064b50 | Zip64 中央ディレクトリ終端ロケータ | 読まない (そこで止まる) |
| `PK\x05\x06` | 0x06054b50 | 中央ディレクトリ終端レコード | 読んで終わる |

暗号化したファイルのデータの前の暗号化ヘッダ (従来の PKWARE 暗号では 12 バイト) と、中央ディレクトリの前のアーカイブ復号ヘッダには、シグネチャがありません。

## 特別な値

| 値 | 場所 | 意味 |
|---|---|---|
| 0xFFFF、0xFFFFFFFF | 各ヘッダと終端レコードのサイズ・位置・数 | 本当の値は Zip64 の拡張フィールドか Zip64 終端レコードにある |
| 0 | ローカルヘッダの CRC-32 とサイズ | 汎用フラグのビット 3 が立っていれば、値はデータデスクリプタにある |
| 0xFFFFFFFF と 1 の補数 | CRC-32 | レジスタを全ビット 1 で始め、最後に反転する。APPNOTE の言う「マジックナンバー」は 0xDEBB20E3 |
| 1980 | 日付の年 | 7 ビットに 1980 年からの差を入れる。表せるのは 2107 年まで |
| 2 秒 | 時刻の秒 | 5 ビットに秒の半分を入れる |
| 0〜31 | 拡張フィールドの ID | PKWARE の予約 |
| 12 バイト | Zip64 終端レコードの大きさの欄 | 自分の大きさから、シグネチャと大きさの欄の 12 バイトを除く |
| 65535 | 終端レコードのコメントの長さ | これより長いコメントは無いので、末尾の 22 + 65535 バイトを探せば終端レコードが見つかる |
| ファイル名の `/` | ファイル名 | 区切りは常に `/`。ドライブ名と先頭の `/` は入れない |

tests/data の `dir.zip` の `dir/` には、DOS 形式で表せる最後の日時が入っています。

```
00000000: 504b 0304 0a00 0000 0000 7dbf 9fff 0000  PK........}.....
```

時刻 `7d bf` は 0xBF7D で 23:59:58、日付 `9f ff` は 0xFF9F で 2107-12-31 です。`basic.zip` の `world.txt` は逆に、時刻 0x0000、日付 0x0021 で 1980-01-01 00:00:00 です。

Deflate は小さいデータでは元より大きくなることがあります。`basic.zip` の `world.txt` は元が 5 バイトで、Deflate のデータは非圧縮ブロック 1 つの 10 バイト (`01 05 00 fa ff` + `world`) です。この場合も方式は 8 のままで、展開に必要な版は 2.0 です。

# レベル 4: 実務

## 正しい読み方は「後ろから」

仕様の考え方では、ZIP は後ろから読みます。

1. ファイルの末尾から `PK\x05\x06` を探して、終端レコードを見つけます。コメント (最大 65535 バイト) があるので、末尾の 22 + 65535 バイトの範囲を後ろから探します。
2. 終端レコードの位置と大きさから、中央ディレクトリを読みます。
3. 各レコードの `RelativeOffsetOfLocalHeader` からローカルファイルヘッダに飛び、データを読みます。

中央ディレクトリに載っていないローカルファイルヘッダ (削除・更新で残った古いデータなど) は、ファイルとしては存在しないものとして扱います。
また、ローカルファイルヘッダと中央ディレクトリで値が違うときは、中央ディレクトリが正です。

IO_Zip は先頭から順に読むだけで、この読み方はしません ([[設計|Design]] の「既知の制限」)。中央ディレクトリの位置からデータを取り出す例は、[[利用方|Usage]] の「中身を取り出す」にあります。

## 先頭に別のデータが付いた ZIP

自己解凍の実行ファイル (`.exe` に ZIP を付けたもの) のように、ZIP の前に別のデータが付くことがあります。
中の位置は、ZIP を作ったときのまま (付けたデータを含まない) のことも、付けたデータを含めて直してあることもあります (`zip -A` で直せます)。
IO_Zip では、`parse()` の 2 つ目の引数に ZIP の始まる位置を渡します。

## Zip64

サイズや位置が 4 バイト (4 GiB) に収まらないとき、あるいは 65535 個を超えるファイルがあるときは、Zip64 の拡張を使います。

- ヘッダの値を `0xFFFFFFFF` (または `0xFFFF`) にして、本当の値を拡張フィールド `0x0001` に 8 バイトで入れます。
- 終端レコードの前に、Zip64 中央ディレクトリ終端レコード (`PK\x06\x06`) とロケータ (`PK\x06\x07`) を置きます。

![Zip64 で中央ディレクトリにたどり着く順](https://raw.githubusercontent.com/wiki/yoya/IO_Zip/images/zip-zip64.svg)

APPNOTE は、ファイルが 0xFFFFFFFF バイトを超えなくても Zip64 を使ってよいとしています。

小さいファイルでも Zip64 になることがあります。たとえば Info-ZIP の `zip` で標準入力から作ると (`zip - -`)、サイズが分からないので Zip64 になります。IO_Zip は Zip64 を読めません。

## ファイル名の文字コード

フラグのビット 11 が立っていればファイル名は UTF-8 です。立っていないときは、仕様 (APPNOTE の付録 D) では元の IBM PC の文字コード (コードページ 437) に従うとされていますが、守られていないことが多く、日本語の Windows で作った ZIP では Shift_JIS (CP932) のことが多くあります。
展開する側は、文字化けに備えて文字コードを推測するか、拡張フィールド `0x7075` (Info-ZIP の Unicode パス) を見ます。IO_Zip はファイル名をバイト列のまま返します。

## 仕様の版と実装の癖

- データデスクリプタのシグネチャ: `PK\x07\x08` は、もとは割り当てられていなかった値が慣習として広まったものです。APPNOTE は、書く側には付けるよう勧め、読む側には有無の両方に備えるよう求めています。同じ値は PKZIP の分割アーカイブの先頭の印にも使われていて、位置で見分けます。
- BZIP2 の版: APPNOTE によると、7.2 より前の PKZIP 7.x は、BZIP2 で圧縮したファイルの「展開に必要な版」を 46 でなく 50 にしていました。
- Zstandard の番号: 6.3.7 で Zstandard に番号を付けたあと、6.3.8 で番号の衝突を直しています。いまの表では 20 は廃止で、Zstandard は 93 です。
- PPMd の版: PPMd (98) は「展開に必要な版」を 6.3 にすることになっていますが、APPNOTE 自身が、守らない ZIP プログラムがあり、6.3 にすると展開できないものもあると書いています。
- 拡張フィールド ID の衝突: 2 つのプログラムが同じ ID を使うことがあるので、APPNOTE はデータの先頭に 2 バイト以上の独自の印を置き、それも確かめてから読むよう勧めています。
- Apple の IPA: 6.3.11 の暫定版は、IPA では方式 99 が AES の印ではなく LZFSE の圧縮を表すことがあると注意しています。
- ファイル名の区切り: `\` を使わず `/` にするのは、APPNOTE によると Amiga や UNIX のファイルシステムとの互換のためです。

## 展開するときの安全


ZIP を展開するプログラムでは、次の点に気を付けます。

- パスの検査: `../` を含む名前や `/` で始まる名前は、展開先の外に書き出す攻撃 (Zip Slip) に使われます。
- 展開後のサイズ: 小さな ZIP が巨大なデータに展開されること (ZIP 爆弾) があります。宣言されたサイズを信用せず、展開しながら上限を確かめます。
- CRC の確認: 展開したデータの CRC-32 を、中央ディレクトリの値と比べます。
- 同じ名前のエントリ: 署名の確認と展開で別のエントリを見ると、すり替えができます。
- 重なったエントリ: 複数の中央ディレクトリのレコードが同じデータを指すと、小さな ZIP で巨大な展開量を作れます。

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2013-4787 | Android 1.6〜4.2 | APK の中に同じ名前のエントリを 2 つ入れ、署名の確認と実際のインストールで別のものを使わせる ("Master Key") |
| CVE-2014-8139 | Info-ZIP UnZip 6.0 以前 | `unzip -t` の CRC32 の確認でのヒープバッファオーバーフロー |
| CVE-2018-1002200 | plexus-archiver 3.6.0 より前 | 名前の `../` によるディレクトリトラバーサル (Zip Slip) |
| CVE-2019-13232 | Info-ZIP UnZip 6.0 | ZIP の中で重なったファイルを扱えず、資源を使い果たす ("better zip bomb") |

David Fifield の「A better zip bomb」は、多くのローカルファイルヘッダで 1 つの圧縮データを共有させる方法で、42 kB が 5.5 GB、10 MB が 281 TB、Zip64 を使う 46 MB が 4.5 PB に展開されると示しました。入れ子にしない 1 段の ZIP です。


## 道具

| 道具 | 使い方 |
|---|---|
| `zipinfo -v file.zip` | 全レコードのフィールドを人が読める形で出す (Info-ZIP) |
| `unzip -l file.zip` | ファイルの一覧 |
| `xxd file.zip` | バイト列をそのまま見る |
| `zip -A file.zip` | 先頭に付けたデータの分だけ位置を直す |
| `php sample/zipdump.php -f file.zip` | IO_Zip でレコードを先頭から順に出す |

## データディスクリプタに署名がない場合

ローカルファイルヘッダの汎用フラグのビット 3 が立っていれば、CRC-32 とサイズをファイルデータの後ろに置けます。出力先がシークできなくても、圧縮を終えてから確定した値を書けます。tests/data の `descriptor.zip` の生成コードは、`50 4B 07 08` 付きのものと、シグネチャの無いものの両方を作ります。

Zip64 でないデータデスクリプタは、CRC-32、圧縮後のサイズ、元のサイズの各 4 バイトで、シグネチャが無ければ 12 バイト、あれば 16 バイトです。境界を `50 4B 07 08` の検索だけで決めると、シグネチャの無いエントリを見失います。中央ディレクトリが読める場合は、ローカルファイルヘッダ、可変長のファイル名と拡張フィールドからデータの先頭を出し、中央ディレクトリの圧縮後のサイズを足してデータデスクリプタの位置を求めます。

[テストデータ生成コード](https://github.com/yoya/IO_Zip/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Zip/blob/master/tests/run.php)

## うんちく

- 拡張フィールドの ID の名前: Info-ZIP は ID をファイルに並ぶバイトの順の 2 文字で呼びます。0x5455 は `55 54` と並ぶので "UT"、0x7875 は "ux"、0x756e は "nu" です。tests/data の `basic.zip` でも `55 54 05 00 ...` と見えます。
- 存在しない日付: APPNOTE の改訂履歴で、6.3.5 の日付は 11/31/2018 と書かれています。11 月 31 日はありません。
- 1980 年の起点: 日付の年は 1980 年からの 7 ビットなので、DOS 形式で表せる最後は 2107 年 12 月 31 日 23:59:58 です (tests/data の `dir.zip`)。それより前の UNIX 時刻 (たとえば `basic.zip` の拡張タイムスタンプの 1979 年) は、拡張フィールドでしか表せません。
- 従来の暗号: PKWARE の従来の暗号は、データの前に 12 バイトの暗号化ヘッダを置き、パスワードから作った 32 ビットの鍵 3 つを、CRC-32 と同じ計算で更新しながら使います。

## 仕様


- [APPNOTE.TXT](http://www.pkware.com/documents/casestudies/APPNOTE.TXT) (PKWARE の ZIP の仕様。このリンクはいま 6.3.9 に転送される)
- [APPNOTE 6.3.10](https://pkwaredownloads.blob.core.windows.net/pkware-general/Documentation/APPNOTE-6.3.10.TXT) (2022 年 11 月、FINAL。このページの一覧の基準)、[APPNOTE 6.3.11](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT) (2026 年 11 月、PRELIMINARY)
- [Info-ZIP の extrafld.txt](https://github.com/madler/unzip/blob/master/proginfo/extrafld.txt) (Info-ZIP の拡張フィールドの形と 2 文字の呼び名)
- [DosDateTimeToFileTime](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-dosdatetimetofiletime) (Microsoft。DOS 形式の日付と時刻のビット)
- [A better zip bomb](https://www.bamsoftware.com/hacks/zipbomb/) (David Fifield)
- CVE: [CVE-2013-4787](https://nvd.nist.gov/vuln/detail/CVE-2013-4787)、[CVE-2014-8139](https://nvd.nist.gov/vuln/detail/CVE-2014-8139)、[CVE-2018-1002200](https://nvd.nist.gov/vuln/detail/CVE-2018-1002200)、[CVE-2019-13232](https://nvd.nist.gov/vuln/detail/CVE-2019-13232) (NVD)
- [MS-DOS の日付と時刻](http://www.vsft.com/hal/dostime.htm)
- ISO/IEC 21320-1 (Office や EPUB が使う、機能を絞った ZIP の規格)
