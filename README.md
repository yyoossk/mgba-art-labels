# mgba-art-labels

Box art and cartridge label images for the mGBA for Android app.

The app already downloads box art and labels from other servers (labels: the geon Game Boy labels collection first, then the slot. art servers; box art: the libretro thumbnails first, then the slot. art servers).

This repository is an additional source for the images those servers do not have.

The app reads the two index files in the root of this repository and downloads the images listed there.

## Folder layout

The first level separates box art from labels.

The second level separates three categories.

The third level separates regions.

```text
boxart/
  original/   JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  custom/     JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  romhack/    JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
labels/
  original/   JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  custom/     JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  romhack/    JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
index_boxart.json
index_labels.json
```

## Categories

`original` is for retail games.

Use it for images the other servers do not have.

The app uses this category only as a fallback, after the existing servers.

`custom` is for user-made images (redrawn, cleaned up, or original artwork).

`romhack` is for ROM hacks.

A hack cannot always be told apart from the retail game by the ROM header, so this category is matched by CRC32 when the hack is registered in the index, and by name otherwise.

## Regions

Region codes follow the codes used by the geon label collection.

JPN (Japan), USA (United States), EUR (Europe), NOE (Germany), FAH (France), ESP (Spain), ITA (Italy), UKV (United Kingdom), AUS (Australia), KOR (Korea).

## Index format: labels

`index_labels.json` has a `labels` array and a `crc` map.

Each label entry has these fields:

- `r`: the product code, such as `AGB-BPEJ`, `CGB-BV6J` or `DMG-APAJ`. Leave it empty when there is none (most ROM hacks).
- `g`: the region code, matching the folder name.
- `t`: the title used for name matching. For retail games, the No-Intro title. For ROM hacks, the hack's name as it appears in ROM file names.
- `i`: the image path, relative to the repository root.
- `c`: the category: `original`, `custom` or `romhack`.
- `a`: the author of the image. Leave it empty when the author is unknown. Entries without this field are treated the same as an empty author.
- `k`: the cartridge colour id (as defined in the app's `CartColors`) that this label belongs with. While this label is the one shown for a game in the cartridge menu, the cartridge is shown in this colour. This is meant for ROM hack labels whose cartridge colour cannot be derived from the ROM header (for example the full-colour editions of Pocket Monsters Red / Green / Blue / Pikachu, whose base ROMs are the Japanese grey-cartridge releases). Leave the field out for entries without a fixed cartridge colour. A colour the player picked manually for the game still takes precedence.

The `crc` map maps a ROM CRC32 (8 uppercase hex digits) to the position of its entry in the `labels` array.

Several entries may exist for the same game (same `r`, or the same title) in the `custom` and `romhack` categories, one per author.

Name the image file `<key>-<author>.png`, where the key is the product code for labels that have one, or the name key for ROM hacks (for example `DMG-AAUJ-someone.png`, `example-hack-someone.png`).

Leave the author out of the file name only for entries whose author is unknown.

When the author's name cannot be used in a file name as it is (for example a Japanese name), use a romanised safe form in the file name and keep the real name in `a`.

For example, the author `メインクーンといっしょ` appears in file names as `mainecoon-to-issho`.

When a game has several `custom` or `romhack` candidates, the app shows them in the game's settings with thumbnails and author names, and the player can choose one.

The choice is saved per game and used from then on.

When nothing has been chosen, the app uses the first candidate in the index.

The `original` category does not work this way: the app simply uses the first match, as before.

Example:

```json
{
  "version": 1,
  "labels": [
    {"r": "AGB-BPEJ", "g": "JPN", "t": "Pocket Monsters Emerald", "i": "labels/original/JPN/AGB-BPEJ.avif", "c": "original"},
    {"r": "", "g": "JPN", "t": "Example Hack", "i": "labels/romhack/JPN/example-hack.png", "c": "romhack", "a": ""},
    {"r": "", "g": "JPN", "t": "Example Hack", "i": "labels/romhack/JPN/example-hack-someone.png", "c": "romhack", "a": "someone"}
  ],
  "crc": {"6D3BA0A5": 1}
}
```

## Index format: box art

`index_boxart.json` has a `boxarts` array and a `crc` map.

Each box art entry has these fields:

- `n`: the name used for name matching. For retail games, the No-Intro name (for example `Pocket Monsters Emerald (Japan)`). For ROM hacks, the hack's name as it appears in ROM file names.
- `g`: the region code, matching the folder name.
- `i`: the image path, relative to the repository root.
- `c`: the category: `original`, `custom` or `romhack`.
- `a`: the author of the image. Leave it empty when the author is unknown. Entries without this field are treated the same as an empty author.

The `crc` map works the same way as in the labels index.

Several entries may exist for the same game (the same name) in the `custom` and `romhack` categories, one per author.

Name the image file `<name key>-<author>.png` (for example `example-hack-someone.png`), and leave the author out only when the author is unknown.

The in-app choice works the same way as for labels: with several candidates the player can choose in the game's settings, the choice is saved per game, and the first candidate in the index is used when nothing has been chosen.

Example:

```json
{
  "version": 1,
  "boxarts": [
    {"n": "Example Hack", "g": "JPN", "i": "boxart/romhack/JPN/example-hack.png", "c": "romhack", "a": ""},
    {"n": "Example Hack", "g": "JPN", "i": "boxart/romhack/JPN/example-hack-someone.png", "c": "romhack", "a": "someone"}
  ],
  "crc": {"6D3BA0A5": 0}
}
```

## How the app matches a ROM

For labels, the app tries, in order: CRC32, product code (from the ROM header), then title.

For box art, the app tries CRC32, then name.

For ROM hacks, a registered CRC32 identifies the hack exactly.

Without a registered CRC32, the app falls back to name matching against the ROM's file name.

## Adding an image

Put the image file in the folder for its kind, category and region.

For `custom` and `romhack` images, name the file `<key>-<author>.png` and put your name in the entry's `a` field, so that several authors' images for the same game can live side by side.

Add an entry to the matching index file.

If you know the ROM CRC32, add it to the `crc` map as well.

PNG is preferred.

AVIF, JPEG and WebP also work, because the app converts what it downloads to PNG.

---

# mgba-art-labels

mGBA for Android アプリ用の、ボックスアートとカートリッジラベルの画像を置く場所です。

アプリは既に他のサーバーからボックスアートとラベルを取ってきます（ラベルは geon のラベル集が先で、次に slot. の素材サーバー。ボックスアートは libretro の画像集が先で、次に slot. の素材サーバー）。

このリポジトリは、それらのサーバーに無い画像のための追加の取得元です。

アプリはこのリポジトリの最上位にある2つの索引ファイルを読んで、そこに載っている画像を取ってきます。

## フォルダの構成

第1階層でボックスアートとラベルに分けます。

第2階層で3つの種類に分けます。

第3階層で地域に分けます。

```text
boxart/
  original/   JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  custom/     JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  romhack/    JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
labels/
  original/   JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  custom/     JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
  romhack/    JPN/ USA/ EUR/ NOE/ FAH/ ESP/ ITA/ UKV/ AUS/ KOR/
index_boxart.json
index_labels.json
```

## 種類

`original` は市販のソフト用です。

他のサーバーに無い画像に使います。

アプリでは、既存のサーバーの後ろの予備としてだけ使います。

`custom` は自作の画像（描き直し、清書、オリジナルの絵）用です。

`romhack` はロムハック用です。

ロムハックは ROM のヘッダーだけでは市販版と判別できないことがあるため、この種類は索引に CRC32 が登録されていれば CRC32 で照合し、無ければ名前で照合します。

## 地域

地域の記号は geon のラベル集で使われているものに合わせています。

JPN（日本）、USA（アメリカ）、EUR（ヨーロッパ）、NOE（ドイツ）、FAH（フランス）、ESP（スペイン）、ITA（イタリア）、UKV（イギリス）、AUS（オーストラリア）、KOR（韓国）。

## 索引の形式: ラベル

`index_labels.json` は `labels` の配列と `crc` の対応表を持ちます。

ラベルの各項目の項目は次のとおりです。

- `r`: 型番。`AGB-BPEJ`、`CGB-BV6J`、`DMG-APAJ` など。無いもの（ロムハックの多く）は空にします。
- `g`: 地域の記号。フォルダ名と合わせます。
- `t`: 名前の照合に使う題名。市販のソフトは No-Intro の名前。ロムハックは、ROM のファイル名に出てくるハックの名前。
- `i`: 画像の道。リポジトリの最上位からの相対です。
- `c`: 種類。`original`、`custom`、`romhack` のどれか。
- `a`: 画像の作者。分からないときは空にします。この項目が無い項目も、作者なしとして同じに扱います。
- `k`: そのラベルと組み合わせるカートリッジの色の ID（アプリの `CartColors` で定義されているもの）。カートリッジメニューでそのラベルが表示されている間、カートリッジはこの色で表示されます。ROM のヘッダーからは色が決められないロムハックのラベル向けです（例: ポケットモンスター 赤・緑・青・ピカチュウのフルカラー版。元の ROM は日本版のグレーカートリッジです）。決まった色が無い項目では、この項目自体を入れません。プレイヤーが手動で選んだ色があれば、そちらが優先されます。

`crc` の対応表は、ROM の CRC32（大文字16進8桁）から `labels` 配列の位置を引くものです。

`custom` と `romhack` では、同じゲーム（同じ `r`、または同じ題名）に対して、作者ごとに複数の項目を持てます。

画像のファイル名は `<キー>-<作者>.png` にします。キーは、型番があるラベルは型番、ロムハックは名前のキーです（例: `DMG-AAUJ-someone.png`、`example-hack-someone.png`）。

作者が分からない項目だけ、ファイル名に作者を入れません。

作者名がそのままではファイル名に使えないとき（日本語の名前など）は、ファイル名にはローマ字の安全な表記を使い、`a` には実際の名前を入れます。

例: 作者 `メインクーンといっしょ` は、ファイル名では `mainecoon-to-issho` と書きます。

ゲームに `custom` や `romhack` の候補が複数あるときは、アプリのゲームごとの設定で、小さい画像と作者名の一覧から選べます。

選択はゲームごとに保存され、それ以降はその選択が使われます。

未選択のときは、索引の先頭の候補を使います。

`original` はこの仕組みではなく、従来どおり最初に当たったものを使います。

例:

```json
{
  "version": 1,
  "labels": [
    {"r": "AGB-BPEJ", "g": "JPN", "t": "Pocket Monsters Emerald", "i": "labels/original/JPN/AGB-BPEJ.avif", "c": "original"},
    {"r": "", "g": "JPN", "t": "Example Hack", "i": "labels/romhack/JPN/example-hack.png", "c": "romhack", "a": ""},
    {"r": "", "g": "JPN", "t": "Example Hack", "i": "labels/romhack/JPN/example-hack-someone.png", "c": "romhack", "a": "someone"}
  ],
  "crc": {"6D3BA0A5": 1}
}
```

## 索引の形式: ボックスアート

`index_boxart.json` は `boxarts` の配列と `crc` の対応表を持ちます。

ボックスアートの各項目の項目は次のとおりです。

- `n`: 名前の照合に使う名前。市販のソフトは No-Intro の名前（例: `Pocket Monsters Emerald (Japan)`）。ロムハックは、ROM のファイル名に出てくるハックの名前。
- `g`: 地域の記号。フォルダ名と合わせます。
- `i`: 画像の道。リポジトリの最上位からの相対です。
- `c`: 種類。`original`、`custom`、`romhack` のどれか。
- `a`: 画像の作者。分からないときは空にします。この項目が無い項目も、作者なしとして同じに扱います。

`crc` の対応表はラベルの索引と同じです。

`custom` と `romhack` では、同じゲーム（同じ名前）に対して、作者ごとに複数の項目を持てます。

画像のファイル名は `<名前のキー>-<作者>.png` にします（例: `example-hack-someone.png`）。作者が分からないときだけ、ファイル名に作者を入れません。

アプリでの選択の仕組みはラベルと同じです。候補が複数あればゲームごとの設定で選べ、選択はゲームごとに保存され、未選択のときは索引の先頭の候補を使います。

例:

```json
{
  "version": 1,
  "boxarts": [
    {"n": "Example Hack", "g": "JPN", "i": "boxart/romhack/JPN/example-hack.png", "c": "romhack", "a": ""},
    {"n": "Example Hack", "g": "JPN", "i": "boxart/romhack/JPN/example-hack-someone.png", "c": "romhack", "a": "someone"}
  ],
  "crc": {"6D3BA0A5": 0}
}
```

## アプリでの照合の仕方

ラベルは、CRC32、型番（ROM のヘッダーから）、題名の順に照合します。

ボックスアートは、CRC32、名前の順に照合します。

ロムハックは、CRC32 が登録されていれば、それでぴったり見分けます。

登録が無ければ、ROM のファイル名との名前の照合に切り替えます。

## 画像の追加の仕方

画像ファイルを、種類・カテゴリ・地域のフォルダに入れます。

`custom` と `romhack` の画像は、ファイル名を `<キー>-<作者>.png` にし、項目の `a` に作者名を入れます。同じゲームに複数の作者の画像が並べられるようにするためです。

対応する索引ファイルに項目を追加します。

ROM の CRC32 が分かれば、`crc` の対応表にも追加します。

画像は PNG が望ましいです。

AVIF、JPEG、WebP も使えます（アプリが取ってきた画像を PNG に変換するため）。
