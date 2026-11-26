---
name: video-edit-kit
description: >
  撮った素材と「編集指示書（edit.json）」から、動画編集を0〜100まで ffmpeg で行うスキル。
  カット（無音詰め）→ 字幕 → BGM・効果音 → テロップ → 書き出し → サムネ の順に進め、最後に予定と実物の長さを測って照合し edit_report.md を出す。
  投稿・送信はしない。「動画を編集して」「無音をカットして」「ジェットカットして」「字幕とBGMをつけて」「テロップと効果音を入れて」
  「サムネも作って」「動画編集を丸投げしたい」と言われたときに使う。
  Use when the user wants to hand off video editing end-to-end (cut, captions, BGM, SFX, telops, export, thumbnail) with a verifiable report. Never uploads.
---

# video-edit-kit（動画編集を0〜100まで丸投げするキット）

素材を渡されたら、次の順で進めます。1段ごとに結果を短く見せ、判断が要る所だけご本人に聞きます。
できあがるのはパソコンの中のファイルだけです。YouTube などへの投稿・送信はしません。

```
 0 受け取り     素材フォルダ（絶対パス）と handoff_sheet.md（編集指示書）をもらう
 1 素材を測る    probe：長さ・解像度・音の有無
 2 カット       silence：無音詰めの下書き edit.json → 言い直しなどをご本人と確認して直す
 3 字幕        clips の caption（要点だけ）か、srt（全文。つないだ後の時刻）
 4 BGM・効果音   bgm（音量 0.10〜0.15）と sfx（テロップ・場面転換の瞬間だけ）
 5 テロップ     telops（強調の文字。つないだ後の時刻・30秒に1つが目安）
 6 点検        check：NG 0件まで直す
 7 書き出し     render：カット → つなぎ → 字幕・テロップ → BGM・効果音 → メタデータ削除 → 長さ照合
 8 サムネ       thumbnail（render と同時）または thumb サブコマンド
 9 実物を見る    edit_report.md の判定・静止画3枚・サムネを自分の目で見る
10 渡す        ファイルの場所・判定・人が見るべき所を伝える
```

スクリプトの場所は `<このスキルのフォルダ>/scripts/vedit.py`。以下 `VEDIT` と書きます。
作業フォルダの形：

```
<作業フォルダ>/
  raw/   撮った素材（元ファイル。上書きしない）
  bgm/   BGM（利用条件を確かめたもの）
  se/    効果音（vedit.py sfx で作るか、利用条件を確かめたもの）
  out/   書き出し先（自動で作られる）
  edit.json
```

---

## 1 素材を測る

```
python3 VEDIT probe <作業フォルダ>/raw/*.mp4
```

表を handoff_sheet.md の「2 素材の一覧」に貼ります。音が「なし」の素材は、書き出し時に無音を足してつなぎます。

## 2 カット（無音詰め・ジェットカット）

```
python3 VEDIT silence <作業フォルダ>/raw/<話している素材>.mp4 --out <作業フォルダ>/edit.json
```

| 指定 | 既定 | 変えるとき |
|---|---|---|
| `--noise` | -35dB | 部屋がうるさくて切れない → -30dB。小声が切れる → -40dB |
| `--min` | 0.6 | テンポを上げたい → 0.4。間を残したい → 1.0 |
| `--pad` | 0.12 | 語尾が切れる → 0.2 |

下書きは「たたき台」です。言い間違い・言い直しは見つけられません。区間の一覧をご本人に見せ、切りたい所・残したい所を聞いて直します。
差し込み素材（画面録画・B ロール）は、clips の好きな位置に `{"src","in","out"}` を足します。

## 3 字幕

| やり方 | 項目 | 向いている動画 |
|---|---|---|
| 要点だけ | clips[].caption | 解説・ショート |
| 全文 | srt（**つないだ後の時刻**で書いた .srt） | 話をすべて字幕にしたい動画 |

両方は使いません（check が注意を出します）。srt の長い行は自動で折り返します（横26字・縦13字）。
文字起こしはこのキットに入っていません。全文字幕にするときは、要：文字起こしツール（手元で動く無料のもの、または文字起こしサービス）で、**つないだ後の動画**から .srt を作ってもらいます。

## 4 BGM・効果音

```
"bgm": {"src": "bgm/bgm.mp3", "volume": 0.10, "fade_out": 2, "loudnorm": true},
"sfx": [{"src": "se/pop.wav", "at": 0.2, "volume": 0.5}]
```

- BGM は声より必ず小さく（0.10〜0.15）。最後はフェードアウト。loudnorm で全体の音量をそろえる
- 効果音はテロップが出る瞬間・場面が切り替わる瞬間だけ。多くても30秒に2つ
- 効果音が無いときは、著作権の心配がない音を作る：

```
python3 VEDIT sfx --kind pop    --out <作業フォルダ>/se/pop.wav
python3 VEDIT sfx --kind ding   --out <作業フォルダ>/se/ding.wav
python3 VEDIT sfx --kind whoosh --out <作業フォルダ>/se/whoosh.wav
```

## 5 テロップ

```
"telops": [{"text": "編集は丸投げできる", "start": 0.2, "end": 2.8, "pos": "top", "color": "yellow"}]
```

- 時刻は**つないだ後**の秒数。check の「予定の長さ」を超えると NG
- pos は top（上）か center（真ん中）。color は yellow / white など。size を書けば文字の大きさを指定できる
- 1つ10文字前後、言い切りの形。0.15秒でふわっと出る

## 6〜7 点検と書き出し

```
python3 VEDIT check  <作業フォルダ>/edit.json
python3 VEDIT render <作業フォルダ>/edit.json
```

- check：素材が在るか、in/out が素材の長さに収まるか、テロップ・効果音・サムネの時刻が仕上がりに収まるか。NG があれば終了コード 1
- render：予定と実物の差がクリップごと 0.10 秒、全体 0.30 秒を超えたら NG（終了コード 2）

## 8 サムネ

edit.json に書いておけば render と同時に作ります（字幕の無い素材の1コマから取るのがおすすめ）。

```
"thumbnail": {"src": "raw/talk.mp4", "at": 2.0, "text": "動画編集を丸投げ", "out": "out/thumbnail.png"}
```

単独で作るとき：

```
python3 VEDIT thumb <動画> --at 2.0 --text "動画編集を丸投げ" --out <作業フォルダ>/out/thumbnail.png
```

大きさは、横動画なら 1280x720、縦動画なら 1080x1920（`size` / `--size` で変更可）。

## 9 実物を見る（「できました」の前に必ず）

```
ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,duration -of compact <output>
ffmpeg -y -loglevel error -ss 1 -i <output> -frames:v 1 <作業フォルダ>/out/check_head.png
ffmpeg -y -loglevel error -sseof -2 -i <output> -frames:v 1 <作業フォルダ>/out/check_tail.png
```

冒頭・つなぎ目・最後の3枚とサムネを自分で開いて見ます。字幕やテロップがはみ出していないか、黒い画面になっていないか。
長さは画面の表示ではなく、レポートと ffprobe の数字で伝えます（測った時刻つき）。

## 10 渡すときに伝えること

- 書き出したファイル・サムネ・edit_report.md の場所、判定（OK/NG）と実物の長さ
- 人の目で見てほしい所（レポート末尾のチェック欄）
- 直したい所は「〇分〇秒の何がどうなっているので、どうしてほしい」の形で返してもらう

## やってはいけないこと

- 他人の動画・音楽・画像・効果音を、許可や利用条件の確認なしに使う
- 予定の長さだけ見て「できました」と言う（必ず render 後の実物を測り、静止画を見る）
- 素材の元ファイルを上書きする（書き出しは必ず別のファイルに）
- YouTube などへのアップロード・投稿、そのためのスクリプトを書くこと

## つまずいたとき

| 症状 | 対処 |
|---|---|
| `No such filter: 'subtitles'` | libass の入った ffmpeg（brew 版など）を入れる。または srt をやめて caption を使う |
| `No such filter: 'drawtext'` | freetype の入った ffmpeg を入れる（brew 版は入っている） |
| つなぎ目で音がプツッと鳴る | `--pad` を広げる／in を 0.05 秒前に |
| 字幕の時間がずれる | srt は「つないだ後」の時間で書く |
| テロップ・効果音の時刻が NG | つないだ後の時刻で書き直す（check の「予定の長さ」以内） |
| 長さの判定が NG | edit_report.md の表でどのクリップがずれたか見る。可変フレームレートの素材が原因のことが多い |
| 同じエラーが3回続く | エラー全文をご本人に見せて止まる（要約しない） |
