# video-edit-kit — AIエージェントに動画編集を0〜100まで丸投げする動画制作完全自動化キット

特典⑤「【完全丸投げOK】AIエージェントに動画編集を0〜100まで丸投げする動画制作完全自動化キット」の Claude Code スキル一式です。

撮った素材と「編集指示書（edit.json）」を渡すと、Claude Code が ffmpeg で次の順に編集し、
最後に**予定と実物の長さを測って照合したレポート**を出します。

```
カット（無音詰め）→ 字幕 → BGM・効果音 → テロップ → 書き出し → サムネ
```

YouTube などへの投稿・送信はしません。できあがるのはパソコンの中のファイルだけです。

## できること

| コマンド | 内容 |
|---|---|
| `probe` | 素材の長さ・解像度・音の有無を一覧にする |
| `silence` | 無音を探して「残す区間」の下書き edit.json を作る（ジェットカット） |
| `check` | 書き出さずに指示書を点検（素材・区間・テロップ・効果音・サムネの時刻） |
| `render` | カット → つなぎ → 字幕・テロップ → BGM・効果音 → メタデータ削除 → 長さ照合 → サムネ → edit_report.md |
| `thumb` | 動画の1コマからサムネ画像を作る（文字を重ねられる） |
| `sfx` | 著作権の心配がない効果音（pop / ding / whoosh）を ffmpeg で作る |

## 中身

```
.claude/skills/video-edit-kit/
  SKILL.md                      Claude Code が読む手順書（0〜10の工程）
  scripts/vedit.py              上の6つのコマンド（Python 標準ライブラリ＋ffmpeg）
  templates/edit_example.json   指示書（機械用）の見本：字幕・テロップ・BGM・効果音・サムネ入り
  templates/handoff_sheet.md    指示書（人用）。AI にも外注の編集者にも同じものを渡す
```

## 必要なもの

- Claude Code
- Python 3.8 以上（追加のライブラリは不要）
- ffmpeg（drawtext と subtitles が使えるもの。Mac は `brew install ffmpeg`、Windows は `winget install Gyan.FFmpeg`）
- ffprobe は無くても動きます（ffmpeg の表示から長さを読みます）
- 全文字幕を使う場合だけ：要：文字起こしツール（.srt を作るもの。このキットには入っていません）

## 入れ方

1. このフォルダで Claude Code を起動する（`.claude/skills/video-edit-kit/` がそのまま使えます）
   いつでも使えるようにするなら、`.claude/skills/video-edit-kit` フォルダを `~/.claude/skills/` にコピーする
2. 「video-edit-kit で、この素材を編集して：<素材フォルダの絶対パス>」と話しかける

## 手で動かす場合

```
V=.claude/skills/video-edit-kit/scripts/vedit.py
python3 $V probe   ~/edit/raw/*.mp4
python3 $V silence ~/edit/raw/talk.mp4 --out ~/edit/edit.json
python3 $V sfx --kind pop --out ~/edit/se/pop.wav
（edit.json に caption・telops・bgm・sfx・thumbnail を書き足す。templates/edit_example.json を参照）
python3 $V check   ~/edit/edit.json
python3 $V render  ~/edit/edit.json
```

最後に `長さの確認: 予定 xx 秒 / 実物 xx 秒 / 差 x.xx 秒 -> OK` と出れば成功です。NG のときは終了コード 2 で止まります。

## 動作確認の記録（2026-11-27 05:05〜05:07 / macOS・ffmpeg 6.0・ffprobe 7.1）

テスト素材は手元で生成（読み上げ音声3文＋無音2か所の横動画 11.12 秒、音なしの縦動画 4 秒、正弦波の BGM）。

| 試したこと | 結果 |
|---|---|
| `silence` | 無音2か所 → 残す区間3個・9.03 秒の下書き（81% に短縮） |
| `sfx` pop / ding / whoosh | 0.15 秒 / 0.70 秒 / 0.50 秒の効果音を作成 |
| `check`（テロップの終わりが仕上がりより後・効果音ファイルなし） | NG 2件・終了コード 1 |
| `render` 横 1920x1080（縦素材の差し込み・caption・テロップ2・BGM・効果音3・サムネ） | 予定 11.53 秒 / 実物 11.57 秒 → OK。ffprobe：映像 11.567 秒・音声 11.570 秒 |
| `render` 縦 1080x1920（srt 全文字幕・テロップ・効果音・素材からのサムネ） | 予定 9.03 秒 / 実物 9.07 秒 → OK。ffprobe：1080x1920・9.070 秒 |
| `thumb`（単独） | 1280x720 の PNG を作成 |

## 注意

- 他人の動画・音楽・画像・効果音は、許可や利用条件を確かめたものだけを使ってください
- 素材の元ファイルは上書きしません。書き出しは必ず別ファイルです

## ライセンス

MIT License（LICENSE を参照）
