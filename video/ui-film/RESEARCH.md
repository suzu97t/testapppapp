# 調査メモ — 専門家の作り方と、この動画での踏襲

「自己流ではなく、専門家の手順で」作るために、制作前に調べたことと、それをどう使ったかの記録。

## 1. 制作工程（プリプロダクション → 本制作 → レビュー）

| 工程 | 専門家のやり方 | 出典 | この動画での成果物 |
|---|---|---|---|
| リサーチ | Kurzgesagt は毎回、本や一次資料を読んで台本の土台を作り、科学者の確認を何度も通してから絵に進む。主張はすべて出典に戻れること | [Kurzgesagt: Our video process](https://kurzgesagt.org/youtube/), [CERN での講演資料](https://indico.cern.ch/event/914586/sessions/348932/attachments/2160174/3644471/Kurzgesagt.pdf) | 題材は `docs/ui-system.md` と `experiments/ab/` の実データのみ。画面は実物のスクリーンショット |
| 企画 | 1 つの物語に決める前に、世界・装置・形式が異なる 3 案を出し、推奨を 1 つ選ぶ | HyperFrames `references/story.md` §2 | `STORYLINES.md` |
| 台本 | 2 カラムの AV 台本（左に映像、右に音・文字）。1 ショット 1 行で、各行に尺を書く | [StudioBinder: AV script](https://www.studiobinder.com/templates/av-scripts/two-column-script-template/), [PCC: Scripts and Scripting](https://www.pcc.edu/video-production/scripts-scripting/), [UF/IFAS WC124](https://edis.ifas.ufl.edu/publication/WC124/pdf) | `SCRIPT.md` |
| 絵コンテ | 台本の承認後に、1 ショット 1 枚の静止画 + 下に短い説明。変更が最も安い段階 | 同上、[Boords](https://boords.com/video-script-template) | `STORYBOARD.md`（シーンカード）+ `boards/` |
| スペック | 形容詞をすべて数値にする（色は hex、文字は px、動きは秒とイージング） | HyperFrames `references/spec.md` | `SPEC.md` |
| アニマティック | 絵コンテの静止画を尺どおりに並べた仮編集で、テンポを確かめる。大きな変更の最後の機会 | [Kurzgesagt 講演](https://indico.cern.ch/event/914586/sessions/348932/attachments/2160174/3644471/Kurzgesagt.pdf), [Yum Yum Videos](https://www.yumyumvideos.com/blog/explainer-video-production-process/) | 各シーンの静止ポーズを先に組み、`snapshot` で全カットを確認してから動きを付ける |
| レビュー | 作者ではなく初見の観客として見る。問題を P0/P1/P2 で並べ、文字 → タイミング → 細部の順で直す | HyperFrames `references/review.md` | `REVIEW.md` |

## 2. 引き込むための原則

- **最初の数秒で問いを立て、答えを後に置く（オープンループ）。** 先に見せたものの決着を見たくて視聴が続く。
  冒頭で約束を 1 つの実例で示す。([vidIQ](https://vidiq.com/blog/post/audience-retention-secrets-youtube/), [Search Engine Land](https://searchengineland.com/guide/audience-retention))
  → 冒頭で「今日、あと何kg焼く？」と問い、3 つの画面に答えさせ、答えられたのは 1 つだけ、という決着まで引っ張る。
- **説明動画は「1 つの具体例を最後まで通す」。** 抽象的な装置は、視聴者が知っている状況の中に、問いへの答えとして登場させる。最後は人に戻る。(HyperFrames `references/types/explainer.md`)
  → 背骨は「同じ依頼文を 3 回 AI に渡した」実験。焙煎士の朝 6 時に始まり、朝 6 時に戻る。
- **因果でつなぐ。** 各カットは次のカットの原因になる（「だから」「それなのに」）。スローガンを並べない。(HyperFrames `references/spec.md`)
- **2 分を超えると注意が落ちる。** 説明動画は 60〜120 秒が目安。([Boords](https://boords.com/video-script-template))
  → 約 2 分。章（原因 1・2・3）ごとに画面の世界を替えて、2〜4 秒ごとに何かが変わるようにする。
- **ありがちな生成映像を名指しで禁止する。** 暗い背景に小さな要素が浮かぶ、光る・粒子、全要素がフェード＋スライドアップ、3 枚カード、角のロゴ。(HyperFrames `references/spec.md` BANNED)

## 3. 数値の基準（HyperFrames の実測値から）

- 読ませる文字は 1080p で 28px 以上。保持時間は 0.5 秒 + 1 語 0.3 秒（和文は 1 文字 ≒ 0.13 秒で換算）。最後の 1 行は 2 秒以上
- 速い動きは 0.3〜0.6 秒。到着は長い ease-out（`expo.out` / `power4.out`）、退場は到着の 40〜50% の長さで加速（`power3.in`）
- 1 ショットに主役の動きは 1 つ。副次の動きは 50〜70% の距離で 100〜200ms 遅れて
- トランジションは 3〜5 種類、すべて画面上の物が原因。世界同士をクロスフェードしない

## 4. 制約と判断

- **ナレーションなし。** 依頼に無く、元資料も文章。大きな和文タイトルが語る（`story.md` §6）
- **音楽なし。** HyperFrames の音楽カタログは HeyGen へのサインインが必要で、この環境では未サインイン。
  スキルの指示どおり、音楽をコードで作ることはせず無音で納品し、追加方法を `REVIEW.md` に書く
