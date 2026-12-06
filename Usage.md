[[Home]] > [[利用方|Usage]]

# 利用方

レコードのキーは [[設計|Design]]、メソッドの一覧は [[機能|API]] にあります。

例の `test.zip` には、Deflate で圧縮した `hello.txt` (37 バイト) と、無圧縮の `readme.txt` (7 バイト) が入っています。`dir.zip` には、ディレクトリ `docs/` とその中のファイル、ZIP のコメントが入っています。
composer で入れた場合は `require_once 'IO/Zip.php';` の代わりに `require 'vendor/autoload.php';` と書きます。

## ファイルの一覧を出す

中央ディレクトリのレコードから、名前、元のサイズ、圧縮後のサイズ、更新日時を出します。

```php
require_once 'IO/Zip.php';
$zip = new IO_Zip();
$zip->parse(file_get_contents('test.zip'));
foreach ($zip->chunkList as $chunk) {
    if ($chunk['Signature'] === "PK\x01\x02") { // Central directory structure
        $d = $chunk['LastModDate'];
        $t = $chunk['LastModTime'];
        printf("%-12s %6d %6d  %04d-%02d-%02d %02d:%02d:%02d\n", $chunk['FileName'],
               $chunk['UncompressSize'], $chunk['CompressSize'],
               $d['Year'], $d['Month'], $d['Day'], $t['Hour'], $t['Minute'], $t['Second']);
    }
}
```

```
hello.txt        37     22  2026-11-27 12:34:56
readme.txt        7      7  2026-11-27 12:34:56
```

## 中身を取り出す

IO_Zip は展開をしないので、ファイルデータの位置を計算して切り出し、PHP の関数で展開します。
ローカルファイルヘッダは 30 バイトの固定部分の後にファイル名と拡張フィールドが続くので、中央ディレクトリの `RelativeOffsetOfLocalHeader` から、その長さを読んでデータの位置を出します。
ローカルファイルヘッダの拡張フィールドは中央ディレクトリのものと長さが違うことがあるので、ローカルファイルヘッダの側の長さを使います。

```php
require_once 'IO/Zip.php';

$data = file_get_contents('test.zip');
$zip = new IO_Zip();
$zip->parse($data);
foreach ($zip->chunkList as $chunk) {
    if ($chunk['Signature'] !== "PK\x01\x02") {
        continue;
    }
    // ローカルファイルヘッダは 30 バイトの固定部分の後にファイル名と拡張フィールドが続く
    $local = unpack('vnameLen/vextraLen', substr($data, $chunk['RelativeOffsetOfLocalHeader'] + 26, 4));
    $offset = $chunk['RelativeOffsetOfLocalHeader'] + 30 + $local['nameLen'] + $local['extraLen'];
    $body = substr($data, $offset, $chunk['CompressSize']);
    switch ($chunk['CompressionMethod']) {
      case 0: // stored
        break;
      case 8: // deflate
        $body = gzinflate($body);
        break;
      default:
        echo "{$chunk['FileName']}: unsupported method {$chunk['CompressionMethod']}\n";
        continue 2;
    }
    $ok = (crc32($body) === $chunk['CRC32']) ? 'OK' : 'NG';
    printf("%s (%d bytes, CRC %s): %s", $chunk['FileName'], strlen($body), $ok, $body);
}
```

```
hello.txt (37 bytes, CRC OK): Hello, IO_Zip! Hello, IO_Zip! Hello!
readme.txt (7 bytes, CRC OK): readme
```

## ディレクトリ、属性、コメント

ディレクトリは、名前が `/` で終わるレコードです。`VersionMadeBy` の上位バイトが 3 (Unix) なら、`ExternalFileAttr` の上位 16 ビットが Unix の st_mode (ファイルの種類とパーミッション) です。ZIP のコメントは中央ディレクトリ終端レコードの `ZIPComment` にあります。

```php
require_once 'IO/Zip.php';

$zip = new IO_Zip();
$zip->parse(file_get_contents('dir.zip'));
foreach ($zip->chunkList as $chunk) {
    switch ($chunk['Signature']) {
      case "PK\x01\x02":
        $isDir = (substr($chunk['FileName'], -1) === '/');
        $unixMode = $chunk['ExternalFileAttr'] >> 16;  // st_mode (VersionMadeBy の上位バイトが 3 (Unix) のとき)
        printf("%s %o %s\n", $isDir ? 'd' : '-', $unixMode & 0777, $chunk['FileName']);
        break;
      case "PK\x05\x06":
        echo "comment: {$chunk['ZIPComment']}\n";
        break;
    }
}
```

```
d 755 docs/
- 644 docs/a.txt
comment: sample comment
```

## 先頭に別のデータが付いた ZIP

自己解凍の実行部分などが先頭に付いた ZIP は、最初のローカルファイルヘッダの位置を `parse()` の 2 つ目の引数に渡して読みます。
`offsetOfPayload` と `offsetOfCentralDirectory` は渡したデータの先頭からの位置ですが、ZIP の中に書かれた位置 (`StartOffsetCentralDirectory` など) は ZIP を作ったときのままです。次の例では、27 バイトのシェルスクリプトの後に `test.zip` をつないでいます。

```php
require_once 'IO/Zip.php';

$data = file_get_contents('sfx.bin');
$start = strpos($data, "PK\x03\x04");
$zip = new IO_Zip();
$zip->parse($data, $start);
echo "start: $start\n";
echo "payload: {$zip->offsetOfPayload}\n";
echo "central directory: {$zip->offsetOfCentralDirectory}\n";
$eocd = end($zip->chunkList);
echo "StartOffsetCentralDirectory: {$eocd['StartOffsetCentralDirectory']}\n";
```

```
start: 27
payload: 66
central directory: 135
StartOffsetCentralDirectory: 108
```

## 書き換えて書き出す

`chunkList` の値を書き換えて `build()` すると、長さのフィールドと位置を計算し直した ZIP のバイト列が返ります。ファイル名はローカルファイルヘッダと中央ディレクトリの両方にあるので、両方を変えます。下の例は `tests/data/basic.zip` (テストで使う合成データ) で動かしたものです。

```php
require_once 'IO/Zip.php';

$zip = new IO_Zip();
$zip->parse(file_get_contents('tests/data/basic.zip'));
foreach ($zip->chunkList as $i => $chunk) {
    // ローカルファイルヘッダと中央ディレクトリの両方のファイル名を変える
    if (isset($chunk['FileName']) && ($chunk['FileName'] === 'hello.txt')) {
        $zip->chunkList[$i]['FileName'] = 'greeting/hello.txt';
    }
}
file_put_contents('out.zip', $zip->build());
```

```
% php sample/zipdump.php -f out.zip | grep -E "FileName:|RelativeOffset|SizeOfCentral|StartOffset"
  FileName: greeting/hello.txt
  FileName: world.txt
  RelativeOffsetOfLocalHeader: 0
  FileName: greeting/hello.txt
  RelativeOffsetOfLocalHeader: 54
  FileName: world.txt
  SizeOfCentralDirectory: 133
  StartOffsetCentralDirectory: 112
% unzip -tq out.zip
No errors detected in compressed data of out.zip.
```

元はそれぞれ `45`, `124`, `103` で、名前が 9 バイト長くなった分ずれています。`FileNameLen` も計算し直されます。
ファイルデータ (`chunkInfoList` の `Data`) を差し替えることもできますが、`CRC32` とサイズは計算し直さないので、自分で合わせてください。

## 読めないデータ

途中で切れたデータや、中央ディレクトリ終端レコードが無いデータでは、IO_Bit の `IO_Bit_Exception` (`Exception` の子) がそのまま投げられます。
知らないシグネチャでは例外にならず、メッセージを標準出力に出して、そこまでの結果を残して終わります。

```php
require_once 'IO/Zip.php';

$zip = new IO_Zip();
foreach (['broken.zip', 'noeocd.zip'] as $file) {
    try {
        $zip->parse(file_get_contents($file));
    } catch (IO_Bit_Exception $e) {
        echo "$file: ".$e->getMessage()."\n";
    }
}
$zip->parse("JUNKdata");
$last = end($zip->chunkList);
echo count($zip->chunkList)." ".IO_Zip::signatureName($last['Signature'])."\n";
```

```
broken.zip: getUI32LE: 150 < 150 + 4
noeocd.zip: getData: 108 < 108 + 4
Unknown: 4a554e4b :JUNK
1 Unknown Signature
```

`broken.zip` は `test.zip` の先頭 150 バイト、`noeocd.zip` は中央ディレクトリの前 (108 バイト) までです。

# サンプル

## zipdump.php

構造をダンプします (`dump()` の出力です)。`-f -` で標準入力から読みます。`-h` で各レコードのバイト列を 16 進ダンプで添えます (下の「-h」)。
読めないデータでは、例外のメッセージを STDERR に出して終了コード 1 で終わります。`-f` が無いか、ファイルが読めないときは、使い方を出して終了コード 1 で終わります。

```
% php sample/zipdump.php -f dir.zip
Local file header #1
  Signature: PK^C^D
  VersionNeeded: 10
  GeneralFlag: 0
  CompressionMethod: 0
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 0
  CompressSize: 0
  UncompressSize: 0
  FileNameLen: 5
  ExtraLen: 0
  FileName: docs/
Local file header #2
  Signature: PK^C^D
  VersionNeeded: 10
  GeneralFlag: 0
  CompressionMethod: 0
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 2022629935
  CompressSize: 4
  UncompressSize: 4
  FileNameLen: 10
  ExtraLen: 0
  FileName: docs/a.txt
Central directory structure #1
  Signature: PK^A^B
  VersionMadeBy: 798
  VersionNeeded: 10
  GeneralFlag: 0
  CompressionMethod: 0
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 0
  CompressSize: 0
  UncompressSize: 0
  FileNameLen: 5
  ExtraLen: 0
  FileCommentLen: 0
  DiskNumberStart: 0
  InternalFileAttr: 0
  ExternalFileAttr: 1106051088
  RelativeOffsetOfLocalHeader: 0
  FileName: docs/
Central directory structure #2
  Signature: PK^A^B
  VersionMadeBy: 798
  VersionNeeded: 10
  GeneralFlag: 0
  CompressionMethod: 0
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 2022629935
  CompressSize: 4
  UncompressSize: 4
  FileNameLen: 10
  ExtraLen: 0
  FileCommentLen: 0
  DiskNumberStart: 0
  InternalFileAttr: 1
  ExternalFileAttr: 2175008768
  RelativeOffsetOfLocalHeader: 35
  FileName: docs/a.txt
End of central directory record #1
  Signature: PK^E^F
  NumOfDisk: 0
  NumOfDiskWithStartCentralDirectory: 0
  TotalNumOfEntriesOnDisk: 2
  TotalNumOfEntries: 2
  SizeOfCentralDirectory: 107
  StartOffsetCentralDirectory: 79
  ZIPCommentLen: 14
  ZIPComment: sample comment
OffsetPayload:75
OffsetCentralDirectory:79
```

`Signature` は 4 バイトのバイト列をそのまま出力します。上は `PK` の後の制御文字を `^C` のように書いたものです (less などで見たときの表示)。

ヘッダにサイズが無く、後ろのデータデスクリプタにサイズがあるファイル (汎用フラグ 8) は、次のように出ます。`DataDescriptor` は CRC32、圧縮後のサイズ、元のサイズの順です。

```
Local file header #1
  Signature: PK^C^D
  VersionNeeded: 20
  GeneralFlag: 8
  CompressionMethod: 8
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 0
  CompressSize: 0
  UncompressSize: 0
  FileNameLen: 10
  ExtraLen: 0
  FileName: stream.txt
  DataDescriptor: 2277385319,16,14
(以下略)
```

### -h

各レコードの `キー: 値` の後に、そのレコードのバイト列を出します。ローカルファイルヘッダは、ファイルデータとデータデスクリプタまで含みます。

```
% php sample/zipdump.php -f tests/data/basic.zip -h
Local file header #1
  Signature: PK^C^D
  VersionNeeded: 10
  GeneralFlag: 0
  CompressionMethod: 0
  LastModTime: 12,34,56
  LastModDate: 2026,11,27
  CRC32: 909783072
  CompressSize: 6
  UncompressSize: 6
  FileNameLen: 9
  ExtraLen: 0
  FileName: hello.txt
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  50 4b 03 04 0a 00 00 00  00 00 5c 64 7b 5d 20 30  PK        \d{] 0
0x00000010  3a 36 06 00 00 00 06 00  00 00 09 00 00 00 68 65  :6            he
0x00000020  6c 6c 6f 2e 74 78 74 68  65 6c 6c 6f 0a           llo.txthello 
Local file header #2
(以下略)
```

## ziprebuild.php

parse して `build()` した結果を標準出力に書き出します。何も変えないので、読めた ZIP は同じバイト列になります。
先頭に別のデータが付いた ZIP は、`-o` で ZIP の始まる位置を渡します。先頭のデータもそのまま書き出され、中の位置の基準 (ZIP の先頭からか、ファイルの先頭からか) も元のままです。

```
% php sample/ziprebuild.php -f tests/data/basic.zip > out.zip
% cmp tests/data/basic.zip out.zip && echo same
same
% php sample/ziprebuild.php -o 8 -f tests/data/stub.zip > out.zip
% cmp tests/data/stub.zip out.zip && echo same
same
% php sample/ziprebuild.php -f tests/data/zip64.zip > out.zip
build: unsupported record: 504b0606
```

読めないデータや書き出せないレコード (Zip64 など) では、メッセージを STDERR に出して終了コード 1 で終わります。`-f -` で標準入力から読みます。
