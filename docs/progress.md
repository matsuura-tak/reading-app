# 進捗ログ

指揮役（メインセッション）だけが書きます。セッションを始めたら、まずここを読みます。
関門を通ったとき、止まったとき、Takuma の返事を待つときに、「## 記録」のいちばん下へ1行ずつ書き足します。
古い行は書き換えません。セッションの最初に、最後の3行が表示されます。

1行の形：`- 日付 機能名 関門かステップ 結果 根拠のファイル`
例：`- 2026-10-09 001-sign-in G0 PASS docs/approvals/001-sign-in-G0.md`
例：`- 2026-10-10 001-sign-in G1 Takuma待ち デザインの色を決めてほしい（docs/reviews/001-sign-in-G1-design-reviewer-r1.md）`

## 記録
- 組織を導入した。最初の機能は Takuma が /feature で始める。
- 2026-10-09 001-core-experience 開始 ブランチ feat/001-core-experience を作った。G0 に向けて pdm が PRD を書く
- 2026-10-09 001-core-experience G0 Takuma待ち 判定 r1 は verifier FAIL、tech-lead PASS（要修正8）。PRD を直す前に、方向（声の栞か）と計測、バックアップ、最低 iOS、実機などを決めてほしい（docs/reviews/001-core-experience-G0-verifier-r1.md、docs/reviews/001-core-experience-G0-tech-lead-r1.md）
- 2026-10-09 001-core-experience G0 差し戻し Takuma の返事「発想は悪くないが実用性があまりない。手軽で楽に使えることが日常に使われる上での価値」。pdm に方向を出し直させる（第1部と候補3つだけ）
- 2026-10-09 001-core-experience G0 Takuma待ち pdm が方向を出し直した（候補 A あらすじ栞／B すきま連載／C となりの本棚、推奨 A）。どれにするか選んでほしい（docs/prd/001-core-experience.md の 8 と付録 A）
- 2026-10-10 001-core-experience G0 方向を決めた Takuma の返事「Aの案でいくとして情報をよりユニークなアニメーションとかで可視化できたら良さそうですよね。キャラクターが出てくるや内容に沿った簡単なアニメーションが入るとわかりやすくなりそうで子供とかも使いやすそう。なんならこの方向も合わせて検討し改めて最高の施策案を検討してほしい」。tech-lead に見せ方の実現性を調べさせ、pdm に案を練り直させる
- 2026-10-10 001-core-experience G0 Takuma待ち pdm が施策案「しおり座」にまとめた。この案で作るか、対象、キャラクターの意味などを決めてほしい（docs/prd/001-core-experience.md の 8、18、付録 A）
