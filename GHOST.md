# GHOST.md

このゴーストに固有の情報です。AI エージェントは作業の前に、`ukagaka-developer` スキルの指示（`AGENTS.md` のスタブが案内します）とあわせて読みます。
作者が自由に書き換えるファイルで、スキルの更新で上書きされることはありません。

## このゴーストについて

- 名前（`ghost/master/descript.txt` の `name`）: レジ打ちファイター翔子（`id` は Syoko、`title` は CashRegister）
- キャラクター（`sakura.name` / `kero.name`）: `\0` は翔子、`\1` は師匠
- 作者（`craftman` / `craftmanw`）: syoko developing team / [SSPBT/GL02]翔子開発チーム。連絡先は https://github.com/ponapalt/syoko （`craftmanurl`。以前は http://www6.airnet.ne.jp/nyago/ だった）
- 配布先・ネットワーク更新の URL: https://ponadocs.shillest.net/syoko/ （GitHub Pages。`homeurl`）。以前の配布先は http://ssp.shillest.net/ghost/syoko/（`updateurl`）
- 元にしたテンプレートやゴースト: 汎用栞「文」のゴーストテンプレート（umeici 作。辞書の見出しに残っている）
- SHIORI: YAYA（`yaya.dll` 6.08.11.0、Tc608-11 = 600 系）。辞書もそのほかのテキストも文字コードは UTF-8（BOM なし）。`ghost/master/yaya.txt` の `charset.*` は、`yaya.txt` 自体を ASCII だけで書いたうえで、すべて UTF-8
- YAYA の仕様書: https://yaya-shiori.github.io/yaya-docs/ （文法と関数は推測で書かず、ここで確かめる）

## 管理方法

- 以前は SVN（`svn://ssp.shillest.net/ghost/trunk/syoko`、取り込んだのはリビジョン 522）で管理していた。GitHub の git 管理に移行した。履歴は引き継いでいない（最初のコミットは svn export の内容）
- システム辞書 `ghost/master/system` は yaya-dic の submodule。clone 直後は `git submodule update --init` が要る
- 以前のシステム辞書は、umeici の辞書を C.Ponapalt が改造した `aya_shiori3.dic`（EP4/FullThrottle）だった。yaya-dic への移行で消し、ゴースト側で使っていた汎用関数 `E.*` は `aya_syokolib.dic` に移した
- コミットと push は、作者が頼んだときだけ行う
- `profile/`、`var`、`yaya_variable.cfg`、`ssp_shiori_log.txt`、`updates2.dau`、`ngm.dat` などの実行時のファイルは git で管理していない（`.gitignore`）

## ライセンス

- 辞書: `readme.txt` に利用条件の記載はない
- シェル: `shell/master`（`craftman` は nyago / にゃご）。利用条件は書かれていない。画像は、作者の了承を得るまで編集しない
- 謝辞（`readme.txt`）: 汎用栞「文」の作者 umeici さん、フリーパーツ「まんぷー」の作者 wat さん、SSTP Bottle の参加者の皆さん

## 辞書の構成

- 読み込む辞書（`ghost/master/yaya.txt` の `dic` / `dicdir`）: システム辞書 `system`（`dicdir`。ほかの辞書より先）、`aya_syokolib.dic`、`aya_word.dic`、`aya_string.dic`、`aya_aitalk.dic`、`aya_bootend.dic`、`aya_communicate.dic`、`aya_mouse.dic`、`aya_menu.dic`、`aya_etc.dic`、`aya_userinput.dic`、`aya_syokosystem.dic`、`aya_ghostchange_core.dic`、`aya_ghostchange.dic`
- 緊急モード（`yaya_emerg.txt`）: ない
- システム辞書（`ghost/master/system/`）: yaya-dic の submodule。`yaya_base/config.dic` などは書き換えない（変更が要るなら上流の yaya-dic に提案する）。あやりりすは読み込んでいない（`system/_loading_order.txt` で外れている）
- SHIORI の resource（ID が小文字で始まるもの）の関数は、`On_` を付けた名前で書く（例: `On_homeurl`、`On_username`、単語の取得 `On_\ms`）。旧システム辞書の `WORD_` 付きの名前ではない
- チェイントークは `{{CHAIN ... }}CHAIN`（旧システム辞書の `{{START_CHAIN` ではない）。遅延イベントは `SHIORI3FW.SetDelayEvent` / `SHIORI3FW.GetDelayEvent`
- ゴースト切り替えは `aya_ghostchange_core.dic` の `{{START_CHANGE ... when EMS_GC_... }}END_CHANGE` の形で書く
- 改行コードは LF（`.gitattributes` の `text=auto eol=lf`）、辞書のインデントはタブ（`.editorconfig`）

## イベントと辞書ファイルの対応

| ファイル | 主な中身 |
|---|---|
| `aya_aitalk.dic` | `OnAITalk`、ランダムトーク `RandomTalk`、チェイントーク（`ChainTalk.*`）、時報 `OnMinuteChange`、`OnSecondChange`、`OnSurfaceRestore` |
| `aya_bootend.dic` | `OnFirstBoot`、`OnBoot`、`OnClose`、`OnWindowStateRestore` |
| `aya_communicate.dic` | コミュニケート（`StartCommunicate`、`OnCommunicate` と、ほかのゴーストへの返事） |
| `aya_mouse.dic` | マウス操作（`OnMouseMove`、`OnMouseDoubleClick`、`OnMouseWheel`） |
| `aya_menu.dic` | メニュー（`OnChoiceSelect.OpenMenu` と `OnChoiceSelect.*`、`MenuItem`）。話す頻度の設定 |
| `aya_userinput.dic` | ユーザー名の入力（インプットボックスと敬称の選択） |
| `aya_ghostchange_core.dic`、`aya_ghostchange.dic` | ゴースト切り替え時のトーク。`aya_ghostchange_core.dic` が仕組み、`aya_ghostchange.dic` が相手ごとのトーク（`OnGhostChangeCall_<ゴースト名>`） |
| `aya_etc.dic` | インストール、ネットワーク更新、ヘッドラインセンス、シェル変更など、種々のイベント |
| `aya_syokosystem.dic` | ゴースト起動・終了時の処理（`OnGhostLoad`、`OnGhostUnload`）、ユーザー情報、`On_basewareversion`、`OnUserInput` / `OnChoiceSelect` の振り分け |
| `aya_syokolib.dic` | 汎用関数 `E.*`（`E.EvalEmbedValue`、`E.MakeLongText`、`E.TranslateSystemChar` など。旧システム辞書から移したもの） |
| `aya_word.dic` | 単語群と、単語の取得（`On_\ms` など） |
| `aya_string.dic` | SHIORI の resource（`On_username`、`On_homeurl`、ポータルサイトのリスト、ボタンの名前など） |

新しいイベントに反応させるときに書く場所: 起動・終了・切り替えは `aya_bootend.dic` と `aya_ghostchange*.dic`、マウスは `aya_mouse.dic`、ほかのイベントは `aya_etc.dic`。ランダムトークは `aya_aitalk.dic`。

## キャラクターとサーフェス

| スコープ | キャラクター | 人物像（一人称、口調、性格） | 使えるサーフェス |
|---|---|---|---|
| `\0` | 翔子 | 丁寧な口調（「〜ですか」「〜ですよ」）の女の子。店のレジのバイトで、「日本一のレジ打ちファイター」を目指している。師匠のことは「師匠」と呼ぶ。普段は明るいが、師匠の無茶に振り回される | 0、2〜8、30〜36、40、41 |
| `\1` | 師匠 | 翔子のレジ打ちの師匠で、見た目はエゾリス（エプロンウサギと言われる）。一人称は「俺」。「〜だ！！」「〜ぞ！！」と大声で言い切る、暑苦しい口調。翔子を「翔子」「貴様」「お前」と呼ぶ。話が飛躍し、でたらめな理屈を言い切る | 10、17、18 |

| 番号 | キャラクター | 表情・内容 | 使い方の例 |
|---|---|---|---|
| 0 | 翔子 | 素 | 話の始まり（`\h\s[0]`） |
| 2 | 翔子 | 白目驚き | 驚き |
| 3 | 翔子 | はずかし〜 | 照れ |
| 4 | 翔子 | はうぅ〜 | 困惑、あきれ |
| 5 | 翔子 | ほほえみ | 接客、にこやかに話す |
| 6 | 翔子 | 目閉じ | 目を閉じる、寝る |
| 7 | 翔子 | 怒り | 怒り |
| 8 | 翔子 | ジト目 | あきれ、冷たい目 |
| 30 | 翔子 | とんち | 考える |
| 31 | 翔子 | 頭痛 | 頭を押さえる |
| 32 | 翔子 | スカート | スカートを引っ張られたとき |
| 33 | 翔子 | 汗驚き | 汗をかいて驚く |
| 34 | 翔子 | ひらめき | ひらめき |
| 35 | 翔子 | どよーん | 落ち込み |
| 36 | 翔子 | ガッテン | 納得 |
| 40 | 翔子 | 疑問 | 疑問 |
| 41 | 翔子 | 目キラキラ | 期待、感激 |
| 10 | 師匠 | 素 | 話の始まり（`\u\s[10]`） |
| 17 | 師匠 | 怒り | 怒鳴る、気合を入れる |
| 18 | 師匠 | 汗 | 焦る |

- 表情の名前は `shell/master/surfacetable.txt` による。使い方の例は、その名前からの推測で、画像では確かめていない（確かめるときは `scripts/dump-surface.ps1`）
- 当たり判定（`surfaces.txt` の `collision`）: `\0` は Head、Face、Bust、Skirt（`\0` のサーフェスの多くにある）。`\1` は Skirt、Tail、Ear、Face（Ear は 2 か所）
- 画像がない番号、トークで使わないサーフェス（アニメーション用の部品など）: 3001、3002、4001〜4014、4021、4022、4031、4041〜4043、4051、4061、4062、4071。`surfacetable.txt` の `__disabled` グループにある
- シェルの一覧（`shell/` 以下と、その作者）: `shell/master`（nyago / にゃご）

## トークの書き方

- トークは、さくらスクリプトを `'...'` で直接書く。話し始める側のスコープとサーフェスを最初に指定する（`\h\s[0]` の翔子、`\u\s[10]` の師匠）
- 間は `\w5`（短い間）と `\w9`（長い間）で取る。話し手が替わるときは、前の台詞の後に `\w9\w9` を入れることが多い。`\n\n[half]` で、半分の行間を空けて改行する
- 例（`aya_aitalk.dic`）:

  ```
  '\h\s[0]\u\s[10]ふっふっふ、\w5これはこれで面白そうだ！！\w9\w9\h\s[33]き、\w5急になんですか、\w5師匠！！\w9\w9\u\n\n[half]…'
  ```

- ユーザーの呼び方は、変数 `username` を `"...%(username)..."` と展開して使う（初期値は「お客様」。メニュー「ポイントカード登録」で入力する）。`'...'` の中では展開されないので、使うトークは `"..."` で書く
- 時刻は `hour`、`hour12`、`minute` などのシステム辞書の関数を使う（`hour12` は正午に 0 を返す。12 が欲しいときは `hour12ex`）
- 注意: 既存のトークの口調と語尾に合わせる。師匠の台詞は大声で言い切る形

## 配布の仕組み

- push → `auto check` が通る → `auto deploy`（`.github/workflows/auto_deploy.yml`）が、`build-site.ps1` でサイトを作って Pages に出す。nar `syoko.nar` は Releases（タグ `latest`）にも置く。`main` と `master` のどちらのブランチの push でも動く
- ネットワーク更新ファイル（`updates2.dau`、`updates.txt`）は git で管理せず、デプロイのたびに作る。`.narignore` と `.updateignore` が、nar と更新ファイルに入れないものを決める
- `delete.txt` は、更新で利用者の手元から消すファイルを書く。辞書やファイルを消したら足す

## 独自のルール

- `ghost/master/descript.txt` の `homeurl` と `aya_string.dic` の `On_homeurl` は、配布先 URL（上の「このゴーストについて」）をそろえる。ゴーストの起動中は `On_homeurl` が優先される
- 以前の配布先（http://ssp.shillest.net/ghost/syoko/）から更新している利用者を新しい `homeurl` へ移す作業は、配布先のサーバー側の作業で、このリポジトリでは行わない

- 辞書のエラーを残さない。`scripts/check.ps1` を通す
- シェルの画像は、作者の了承なしに編集しない
- metainfo（`.ukagaka/`）の UUID は、metainfo のフォルダの URL（https://ponadocs.shillest.net/syoko/.ukagaka/ ）から計算した。URL を変えたら計算し直す。`.ukagaka/preview/` の立ち絵（`sakura.png` はサーフェス 0、`kero.png` はサーフェス 10）は、シェルの画像を `scripts/dump-surface.ps1` で合成したもの。シェルを変えたら作り直す
