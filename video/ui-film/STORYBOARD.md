---
format: 1920x1080
duration: 128s
message: "AI の UI の差は、人が書いた 1 行から生まれていた"
arc: 朝6時の問い → 同じ依頼を3回 → 3つの答え → 人が書いた1行 → 原因と仕組み(3層) → 本当に止めたログ → それでも人が見る → 朝6時に戻る
audience: AI コーディングエージェントで画面を作っている開発者・デザイナー
mode: autonomous
---

# シーンカード

各カードの `reads` は「観客が理解すること」とその時間窓（シーン内の秒）。窓は重ならず、文字数に足りる長さにする。

## Frame 1: 作業場の朝 (0-11s)

- act: 問い
- src: compositions/s1-dawn.html
- duration: 11s
- poster: 8
- transition_in: cut（冒頭）
- scene: 焙煎色の作業場。巨大な 06:00 と、2m 先のタブレット。問い「今日、あと何kg焼く？」
- reads: 「朝 6 時。焙煎機の横で、立ったまま。」(0.4-3.2s); 「画面までは、2 m。」(3.4-5.6s); 「今日、あと何 kg 焼く？」(6.0-10.6s)
- sound: ほぼ無音。（音源があれば）低い環境音
- status: animated

観客が自分の朝に置き換えられる状況から始める。タブレットの画面は読めない（ぼけている）。この「読めない」が最後に回収される。

## Frame 2: 依頼書 (11-24s)

- act: 実験
- src: compositions/s2-request.html
- duration: 13s
- poster: 9
- transition_in: 色の洪水（焙煎色 → 帳場の白、問いは残る）
- scene: 罫線の伝票に依頼文が 1 行ずつ印字され、3 枚に分かれて判が押される
- reads: 「この画面を、AI に作らせる。」(0.3-2.8s); 依頼文と「合計kg」の下線 (2.8-8.0s); 「同じ依頼を、3 つの条件で。」+ 条件 3 つ (8.8-13.0s)
- sound: 印字ごとに小さなキー音、判ごとに打音
- status: animated

依頼文自体が「合計kg」を求めていることを、ここで下線で見せておく（シーン 4 の伏線）。

## Frame 3: 3 つの答え (24-46s)

- act: 実験
- src: compositions/s3-answers.html
- duration: 22s
- poster: 15
- transition_in: 伝票が裏返って画面になる
- scene: 実画面 3 枚。1 つずつ寄って一番大きな数字を囲む。B だけが「残り」。A と A2 が退き B が残る
- reads: 「A の答え：合計 35.5 kg」(2.0-7.0s); 「A2 の答え：合計 34.0 kg」(7.0-12.0s); 「B の答え：残り 29.5 kg」(12.0-17.0s); 「『残り』を答えたのは、B だけ。」(17.2-22.0s)
- sound: 囲みごとにポップ。B で一段高い音
- status: animated

## Frame 4: 人が書いた 1 行 (46-58s)

- act: 理由
- src: compositions/s4-brief.html
- duration: 12s
- poster: 9
- transition_in: マッチカット（B の「残り」→ 文書の「残り」）
- scene: 画面ブリーフの紙面。1 行に蛍光の帯。「人が書いた / 5 分」の判
- reads: 「なぜ B は、知っていたのか。」(0.2-3.0s); 引用の 1 行 (3.4-7.6s); 「依頼文は『合計』。答えを変えたのは、人が書いた 1 行。」(7.8-12.0s)
- sound: 帯を引く擦過音
- status: animated

## Frame 5: 原因 1 — 固有の情報が無い (58-70s)

- act: 仕組み
- src: compositions/s5-cause1.html
- duration: 12s
- poster: 9.5
- transition_in: 文書が横へ払われ（whip）、A の画面が入る
- scene: A の画面に定番の型の札が 3 つ → 台帳の 1 行目
- reads: 札 3 つ (0.4-3.0s); 「ロゴを替えれば、どの業種にも使える画面。」(1.2-6.0s); 台帳 1 行目「固有の情報が無い → 人が書く」(6.4-12.0s)
- sound: 札ごとに紙の音
- status: animated

## Frame 6: 原因 2 — 見ずに作っている (70-84s)

- act: 仕組み
- src: compositions/s6-cause2.html
- duration: 14s
- poster: 6
- transition_in: 台帳から A2 の帯へズーム
- scene: A2 の時間軸の帯に寸法線 3 本 → エージェント自身の報告の引用 → 台帳 2 行目
- reads: 「個性は出た。でも、読めない。」(0.4-3.0s); 測定値 3 つ (1.4-7.0s); 引用 (7.2-10.6s); 台帳 2 行目 (10.8-14.0s)
- sound: 測定値ごとに短い警告音（控えめ）
- status: animated

## Frame 7: 原因 3 と門 (84-104s)

- act: 仕組み
- src: compositions/s7-gate.html
- duration: 20s
- poster: 9
- transition_in: 台帳 3 行目の「門」が広がり端末の世界へ
- scene: 台帳 3 行目 → 端末。Stop フックの差し戻し、lint フックの error と、変更を戻して質問するエージェント
- reads: 台帳 3 行目 (0.3-4.0s); 「本当に、止めたか。」(4.3-6.5s); ログ 1「まだ見ていない 6 枚」(6.5-12.0s); ログ 2 と「トークン追加か、理由付きの例外か。」(12.2-20.0s)
- sound: 1 行ごとにキー音、差し戻しで打音
- status: animated

## Frame 8: それでも、人が見る (104-114s)

- act: 限界
- src: compositions/s8-human.html
- duration: 10s
- poster: 7
- transition_in: 端末が閉じて白地へ
- scene: チェック 3 つ → B のノート PC 幅の画面、豆名の折り返しに 8 つの印
- reads: 「機械の検査は、全部通過。」(0.3-3.3s); 「それでも、豆名 9 件中 8 件が折り返していた。」(3.6-7.4s); 「最後に見るのは、人の目。」(7.5-10.0s)
- sound: 印ごとに小さな音
- status: animated

## Frame 9: 朝 6 時、ふたたび (114-128s)

- act: 結論
- src: compositions/s9-return.html
- duration: 14s
- poster: 10
- transition_in: 色の洪水（帳場 → 作業場）
- scene: 作業場のタブレットに B の主役の数字。読める。結論 1 行
- reads: 「06:00」とタブレットの「残り 7 バッチ 29.5 kg」(0.4-5.2s); 「差を生むのは、人が書いた 1 行。」(5.6-12.0s)
- sound: 結論の 1 行に 1 回だけ低い打音（作品中で唯一）。そのあと無音
- status: animated
