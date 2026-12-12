# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

個人の音楽ライブラリ。`flac/`（原本）を MP3 に変換して `mp3/` に同じ階層で複製し、`mp3/` を rclone のリモート `akamai` へ同期する。コードは `Rakefile` 1 本だけで、テストも lint も無い。音声ファイルは `.gitignore` 済みで、git が追跡するのは `Rakefile`・`CLAUDE.md`・`.gitignore`・`.gitkeep` だけ。

- `flac/` は再生成できない原本。変更・削除しない。`mp3/` は派生物。
- `@Recently-Snapshot` と `@Recycle` は NAS が作るフォルダ。触らない。

## コマンド

| コマンド | 内容 |
|---|---|
| `rake -T` | タスク一覧。`conv2_*` は Rakefile の読み込み時に `flac/*` から生成される |
| `rake conv2_<アーティスト>` | 1 アーティスト分を変換する。MP3 が無い曲と、FLAC の方が新しい曲だけが対象。最後に FLAC と MP3 の数を照合し、合わなければ失敗する |
| `rake all` | 全アーティストの `rake conv2_*` を別プロセスで順番に実行する。1 つ失敗するとそこで止まる |
| `rake "mp3/<アーティスト>/<アルバム>/<曲>.mp3"` | 1 曲だけ変換する（`rule` 経由） |
| `rake sync` | `rclone sync mp3 akamai:music-flac/mp3 --verbose -i`。対話式（`-i`）で、リモートにしか無いファイルは削除の対象になる |
| `rake` | デバッグ用の残骸で、何も変換しない |

- タスク名のアーティスト部分は `sanitize`（空白・`.`・`&` を `_` に置換）を通した名前。例: `ALL JAPAN PRO.WRESTLING` → `conv2_ALL_JAPAN_PRO_WRESTLING`。正確な名前は `rake -T` で確認する。
- `conv2_*`・`all`・`sync` は頼まれたときだけ実行する。変換は長時間かかり、`sync` は確認入力が要るうえ外部のデータを書き換える。

## 変換の流れ（`conv2_<アーティスト>`）

前提の階層は `flac/<アーティスト>/<アルバム>/**/*.flac`（ディスク別のサブフォルダ可）。出力先は `flac/` を `mp3/` に、拡張子を `.mp3` に置き換えた同じパス。

1. `get_folders` でアルバム一覧を、`get_files2` でアルバム内の FLAC と対応する MP3 のパスを得る。
2. 曲ごとに `file mp3 => flac` タスクをタスク本体の中で定義し、その場で `invoke` する（直列実行）。
3. アクションは `~/.bin/xld -f mp3 --profile FlacToMp3 -o <出力フォルダ> <flac>` → `mp3gain -r -c <mp3>`（音量を揃えるために MP3 を書き換える）→ `mp3info` と `metaflac` で両者の秒数を表示、の順。秒数は目視確認用で、食い違っても失敗にはならない。
4. 全アルバムが終わると `verify_counts` で数を照合する。`/usr/bin/find` で数えた FLAC、`get_files2` が拾った FLAC、`find` で数えた MP3 の 3 つが揃わなければ `数が合いません` で失敗し、食い違った曲を表示する。変換する曲が無かった回も照合する。
5. 照合を通ると `osascript` で macOS の通知を出す。

## リポジトリの外にある依存

- `~/.bin/xld`: `/Applications/XLD.app` を `--cmdline` 付きで呼ぶラッパー。
- XLD のプロファイル `FlacToMp3`: MP3 のエンコード設定は XLD の GUI で保存したこのプロファイルにあり、リポジトリには無い。
- `mp3gain`、`mp3info`、`metaflac`、`/usr/bin/find`（数の照合用）、`rclone`（リモート名 `akamai`）、`osascript`（macOS 専用）。

## コードを読むときの注意

- 現役なのは `conv2_*`・`all`・`sync` とそのヘルパー。`get_files` と、ファイル末尾のコメントアウトされたブロック（旧 `conv_*`・`validate_*`・`gain_*`）は旧実装の残骸。
- `rule` は `rake mp3/….mp3` と直接指定したときだけ使われる。`conv2_*` は同じ変換を `file` タスクとして自前で定義しているので、変換コマンドを変えるときは両方を直す。
- `get_folders` と `get_files2` は、名前を glob パターンに埋め込まず `Dir.glob(..., base:)` で渡し、得たパスを `fs_path` で NFD に戻す（理由は次の節）。`FileList["…#{名前}…"]` に戻すと、`[` `]` `{` `}` を含む名前や濁点入りの名前を取りこぼす。
- パス（アーティスト名・アルバム名・ファイル名）はシェルのコマンド文字列にそのまま埋め込まれる。エスケープされるのは `"` だけで、それも不完全。
  - アーティスト名に `'` があると `rake all` と完了通知のシェル文字列が壊れる。`rake all` は `(` `)` でも壊れる。
  - ファイル名に `"` があると `conv2_*` は `Don't know how to build task` で止まる（エスケープ済みの文字列がそのままタスク名になるため）。`rule` 経由でも `mp3gain` に渡す名前はエスケープされない。
- アーティスト直下に置いた FLAC（アルバムフォルダ無し）と、名前が `.` で始まるアルバム・サブフォルダ・曲は拾われない（glob は `.` で始まる名前を返さない）。変換されないまま、最後の照合でエラーになる。
- `verify_counts` は Ruby の glob ではなく `find` の結果で数える。glob の取りこぼしを見つけるための照合なので、数え方を `Dir.glob` や `get_files2` に置き換えない。`find` が失敗したときも、通さずにエラーにする。
- 照合が見るのは数だけ。FLAC が無い MP3（改名や削除の残り）があっても数が合わなくなり、止まる。逆に数が揃っていれば通るので、中身が古い MP3 は検出しない（そちらは rake の更新日時の比較が受け持つ）。`flac/` に無いアーティストのフォルダが `mp3/` に残っていても見ない。

## このボリューム特有の落とし穴（SMB と Unicode 正規化）

`/Volumes/MusicLib` は SMB でマウントした NAS。2026-12-11〜12（macOS 27.2.1、Ruby 3.3.1）に次を確認した。

- OS は名前を NFD で返すが、Ruby の `Dir.glob`（`FileList` も同じ）と zsh は NFC に直して返す。
- 親フォルダを列挙した直後は、濁点・半濁点・ウムラウトなど NFD で分解される文字を含む名前を NFC のパスで stat すると ENOENT になることがある。NFD のパスや open は通る。`mp3/` の更新日時を見る限り 2026-08 までは起きていなかった。原因は未確認で、SMB クライアント側のキャッシュと思われる。
- 修正前の Rakefile は NFC のパスを使っていたため、`rake conv2_川井憲次` が `Don't know how to build task` で止まった（FLAC の `File.exist?` が偽になる）。名前に「分解される文字」と「ASCII 英字」の両方があるアーティスト・アルバムは、glob が 0 件を返して飛ばされていた。
- 2026-12-12 に `fs_path`（`encode('UTF8-MAC')` で NFD に戻す）を入れて直した。ファイルシステムに渡すパスは必ず `fs_path` を通す。修正後はライブラリ全体で `find` と一致することを読み取りで確かめ、新規 2 アーティストを実際に変換して確認した。
- `rule` 経由（`rake "mp3/….mp3"`）は未対応で、コマンドラインで渡した名前をそのまま使う。
- 変換漏れは Ruby や zsh の glob ではなく `find` で確認する（OS が返す名前をそのまま使うため）。`conv2_*` の最後の照合（`verify_counts`、2026-12-12 に追加）もこの方法を使う。追加時点で全 106 アーティストが照合を通ることを、変換を伴わない読み取りで確かめた。新しい曲を実際に変換した直後の照合は、実ライブラリではまだ通していない。手で確かめる例: `find "flac/<アーティスト>" -name '*.flac' | wc -l` と `find "mp3/<アーティスト>" -name '*.mp3' | wc -l` を比べる。
- ライブラリ全体の走査は遅い（`find` で 1 分強、Ruby で全曲を stat すると約 8 分）。調査は 1 アーティスト単位に絞る。
