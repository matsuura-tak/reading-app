PASS

## 指摘

### 重大
なし（実現性、非機能、費用、第1部と「G0 の前の確認」について。verifier r1 の重大（AC-27）は、テストできるかの観点なのでここには重ねません）

### 要修正
1. **要修正**、docs/prd/001-core-experience.md:15、:348：「声も文字もこの iPhone の外には出ません」と iCloud バックアップが食い違う
   - 何が問題か：iOS は既定でアプリのデータを iCloud バックアップに含めます。L348 は「要確認」のままで、18 に問いがありません。含めるなら L15 の約束は事実と違います。外すと、iCloud 同期がない（L135）ので、機種変更や復元でしおりがすべて消えます。
   - 根拠：どちらの作りもできます（SDK の NSURL.h:443 `NSURLIsExcludedFromBackupKey`、iOS 5.1 から）。
   - 直す方向：18 に問い8として足し、Takuma が決めます。tech-lead の推奨は「含める（既定のまま）」で、L15 を「開発者にも第三者のサーバーにも送りません（iPhone のバックアップには、ほかのアプリと同じく含まれます）」の意味に直します。この推奨へのいちばん強い反論は、高度なデータ保護を切っている人のバックアップは Apple が鍵を持つ、という点です。外す場合は、verifier の指摘6と同じく、バックアップから外す印を確かめる AC を足します。
2. **要修正**、:380〜:392、:383、:395：計測のプライバシー表示に「識別子」が抜けている
   - 何が問題か：TelemetryDeck の公式の手引きは、既定の使い方では「Identifiers：Device ID」と「Usage Data：Product Interaction」の2つに印を付けるよう書いています。どちらも「ユーザーと結び付かない」「トラッキングでない」と答えてよい、とあります。15 は「使用状況データ」だけです。L383 の理由「利用者 ID を送らない」も、インストールごとの識別子をハッシュして送る SDK の既定の動きと合いません。
   - 直す方向：問い2で (a) を選ぶなら、15 に「識別子：デバイス ID（結び付かない、トラッキングでない）」を足し、L383 の理由を直します。L403 の ATT は、事業者の手引きに「TelemetryDeck does not fall under the definition of tracking」とあることを確かめました。［推測］を外してかまいません。
3. **要修正**、:413（問い2）、:117：計測の無料枠を超えると、主の指標のデータが途中で止まる
   - 何が問題か：2026-07-01 以降に作った口座の無料枠は月5万件です。超えると「the organization's namespace stops accepting data」になります（公式ブログ）。利用者1,000人が週4回しおりを残すと仮定すると［推測］、15 の全イベントで月6万〜8万件になり、撤退基準1を判定するためのイベントが月の途中から届かなくなるおそれがあります。
   - 直す方向：Bookmark Viewed、Bookmark Played、Transcript Finished、Book Added、Book Finished、Shortcut Run は、13 のどの指標にも使われていません。送るものを KPI が使う4つ（Bookmark Saved、Second Resume Reached、Permission Answered、Data Deleted）に絞ると、月約2万件で無料枠に収まります［推測］。絞るか、有料プランの予算を取るかを問い2に足して、Takuma に聞きます。
4. **要修正**、:353、:358、:372：28日の窓が D+28 では閉じない
   - 何が問題か：主の指標は「最初のしおりから28日以内に2回以上」です。D+28 の時点で窓が閉じているのは、公開日に始めた人だけです。D+10 に始めた人は18日分しか見られないので、割合が低く出て、撤退基準1（10%未満）を誤って引くおそれがあります。
   - 直す方向：対象と判定日を合わせます。例：「D〜D+13 に最初のしおりを残した人」を対象にし、判定日を D+42 にする。Second Resume Reached の first_bookmark_week と days_since_first_bookmark があれば計算できます。
5. **要修正**、:201〜:203（AC-10）、:401：言語の資産を取りに行く時と、後から文字にし直すかが決まっていない
   - 何が問題か：spike では、ja_JP が installedLocales に出ているのに、SpeechTranscriber の資産の状態は `supported`（入っていない）でした。iPhone でも、最初に使うときに資産のダウンロード（通信）が要る見込みです。届く前に残した声のしおりは AC-10 の unavailable のまま残り、最初の数件に文字が付きません。
   - 直す方向：次の2つを PRD に書きます。(1) 資産をいつ取りに行くか（例：最初にマイクを許可して、通信があるとき）。(2) 資産が届いたら、unavailable のしおりを文字にし直すか。し直すなら AC を1つ足します。verifier の指摘13（状態の一覧）とそろえます。
6. **要修正**、:346、:81、:376：速さを測る端末が決まっておらず、spike に使える実機がない
   - 何が問題か：
     - フォーラムの複数の報告では、`SpeechTranscriber.isAvailable` は A13 の端末（iPhone 11 系、SE 第2世代）で false です。Apple の DTS は端末の一覧を出さず、実行時に isAvailable を見るよう答えています。シミュレーターでも false という報告があります。
     - この Mac には実機がつながっていません（devicectl の一覧は simulated だけ）。このままでは、撤退基準5（G1 の判定日に tech-lead が判定）を判定できません。
   - 直す方向：12 の「最低対応の端末」を次のように決めます。「速さを測る端末は、A14 以上で手元にあるいちばん古い iPhone。A13 の端末では文字起こしなし（AC-10）で使える」。実機を用意してほしい、と Takuma に頼みます（下の質問 Q-A）。
7. **要修正**、:66、:97（:27）：「証拠が3つの出典で重なる」は言い過ぎ
   - 何が問題か：O-1（筋と自分の考えを思い出したい）を直接示すのは E-3 だけで、しかも米国の英語の電子書籍の話です。E-2 は「内容の定着」全般の話で、E-4 は「どこまで読んだか（ページ）を記録したい」という別の困りごとです。6 の価値の行は「直接の証拠なし」と正しく書いているので、L66 と L97 がそれと食い違っています。
   - 直す方向：「直接の証拠は E-3 の1件。E-2 と E-4 は間接」と書き直し、6 の確かめ方で支える、と書きます。
8. **要修正**、:36〜:45：不満の引用があるアプリが2件しかない
   - 何が問題か：引用があるのは読書メーターと Basmo だけです。PRD の確認の項目は「不満の記録なし」を認めていますが、gates.md:32 の要約は「アプリ3件以上（URL と不満の引用つき）」です。日本のアプリで引用があるのは読書メーターの1件だけです。
   - 直す方向：product.md の 4 にある mekuru（製品ページのレビュー）か Bookly（JP の低評価4件）から、引用を1件足します。引用元の RSS は今日、どれも0件を返しました。引用を取ったときの JSON を docs/ に残すと、後から確かめられます。

### 提案
9. :117：計測の Kano は、利用者から見ると「当たり前」ではなく「無関心」か「逆効果」です。やることの表から外し、「測るための内部の要件」と書く方が正直です。
10. :375：撤退基準4は数値のない二値の状態です。そのままでよいですが、「二値」と書いておくとよいです。
11. :224（AC-14）：音声認識の許可が要るかは、一次資料にありません（下の証拠）。G1 の spike で決めます。
    - 要る場合：XCUITest では許可を未回答に戻せないので、自動のテストは H-6 の差し込みで行い、実機で設定アプリから許可を切って1回確かめます。
    - 要らない場合：「なし」にでき、許可を求める画面が1つ減ります（4 の乗り換えの不安に効きます）。
12. :416（問い5）：推奨は「iOS 26.0 以上で、文字起こしは SpeechTranscriber だけ」です。古い iOS のために SFSpeechRecognizer を足すと、作りが2通りになり、音声認識の許可も必ず要るので、6週に入りにくくなります。A13 の端末のための DictationTranscriber は次の機能に回します。
13. :347：「最大7日分ためて送る」に TelemetryDeck の SDK で合わせられるかは未確認です。G1 で SDK の仕様を見て、できなければ「SDK の既定に従う」に直します。
14. :314〜:318（AC-29）：空き容量を API で確かめる作りにすると、プライバシーマニフェストで理由を書く API（ディスクの空き容量）に当たります。書き込みの失敗を捕まえるだけの作りなら当たりません。G1 で決めます。

## 証拠
- **対象**：/Users/au/reading-app/docs/prd/001-core-experience.md（feat/001-core-experience。HEAD は c1a9502 で、PRD は 6920bdf から変わっていません。`git diff --stat 6920bdf HEAD` は review のファイルだけ）。あわせて /Users/au/reading-app/docs/prd/product.md も読みました。

- **観点の表1：AC ごとの実現性**（iOS の端末だけ。外部の依存は計測だけ）

| AC | 判定 | 使う API や仕組み | 根拠 |
|---|---|---|---|
| 1 | 実現できる | SwiftData（VersionedSchema）、TextField | SwiftData.swiftinterface に VersionedSchema と SchemaMigrationPlan（12件） |
| 2 | 実現できる | 空白を除いて空なら保存を無効にする | 標準 |
| 3 | 実現できる | Character（書記素）の数で切る。変換中の文字の扱いは G1 で決める | 標準 |
| 4 | 実現できる | ContentUnavailableView | SwiftUI.swiftinterface にある |
| 5 | 実現できる | 最後のしおりの日時で並べる。Calendar で日数を数える | 標準 |
| 6 | 実現できる | AVAudioSession、AVAudioRecorder（AAC の m4a）。保存は項目を1件足すだけで1秒より十分短い［推測］ | AVAudioRecorder.h の record |
| 7 | 実現できる | 文言を出すだけ | 標準 |
| 8 | 実現できる | `recordForDuration:` に60秒を渡す | AVAudioRecorder.h |
| 9 | 条件付き | SpeechAnalyzer と SpeechTranscriber（iOS 26 から）、AssetInventory | ja_JP に対応し、資産のダウンロードが要る（spike）。A13 とシミュレーターでは使えないという報告。30秒以内かは未確認で、G1 の spike S-1 で確かめる |
| 10 | 実現できる | isAvailable、supportedLocale、AssetInventory.status、結果が空のとき | Speech.swiftinterface:408〜415、:33〜56 |
| 11 | 実現できる | 文字の入力欄 | 標準 |
| 12 | 実現できる | AC-3 と同じ | 標準 |
| 13 | 実現できる | AVAudioApplication の recordPermission、UIApplicationOpenSettingsURLString | AVAudioApplication.h、UIApplication.h |
| 14 | 未確認（そもそも要るか） | SFSpeechRecognizer.authorizationStatus | 一次資料に書いていない。S-1 で決める |
| 15 | 実現できる | 数字の入力欄 | 標準 |
| 16 | 実現できる | 最新の1件を取り出す | 標準 |
| 17 | 実現できる | AVAudioPlayer で0秒から再生する | 標準 |
| 18 | 実現できる | 新しい順の一覧 | 標準 |
| 19 | 実現できる | AppIntent の supportedModes（iOS 26 で openAppWhenRun は非推奨）、AppShortcutsProvider（iOS 16 から）。アクションボタンはショートカットを割り当てるだけで、アプリ側の API は要らない | AppIntents.swiftinterface:3100〜3107、:3237、:10727 |
| 20 | 実現できる | 本が0冊なら本を加える画面へ移る | 標準 |
| 21 | 実現できる | 本の状態を表す enum | 標準 |
| 22〜24 | 実現できる | SwiftData の削除（cascade）と FileManager でファイルを消す | 標準 |
| 25 | 実現できる | 通信は計測だけ。資産のダウンロードはシステムが行い、利用者のデータを含まない | 標準 |
| 26 | 実現できる | UNUserNotificationCenter を呼ばない | 標準 |
| 27 | 実現できる | 文字起こしは資産が入っていれば通信なしで動く見込み（未確認。S-1） | spike |
| 28 | 実現できる | AVAudioSessionInterruptionNotification。iOS 27 では非推奨になり、DidBecomeInactive と ResumptionRecommendation に置き換わる。iOS 26 を最低にすると、#available で使い分ける | AVAudioSession.h |
| 29 | 実現できる | NSFileWriteOutOfSpaceError（640）を捕まえる | FoundationErrors.h |
| 30〜32 | 実現できる | Dynamic Type、accessibilityLabel、String Catalog（ja と en） | 標準 |
| 33 | 実現できる（計測を入れる場合） | 送信を包む層で、オフなら送らない。ためた分を捨てられるかは未確認（G1） | 標準 |

  集計：実現できる 31件、条件付き 1件（AC-9）、未確認 1件（AC-14 の要否）。新しい依存は計測の SDK だけです（問い2で (a) を選ぶ場合）。

- **観点の表2：端末の中での日本語の文字起こし**

| 方式 | 最低 iOS | 日本語 | 通信なし | 資産のダウンロード | 音声認識の許可 | 端末とシミュレーター |
|---|---|---|---|---|---|---|
| SpeechAnalyzer と SpeechTranscriber | 26.0（ヘッダー `@available(anyAppleOS 26, *)`、文書の platforms も iOS 26.0） | ja_JP、en_US とも対応（spike、macOS 26.6.2） | 資産を端末に入れて動く作り。機内モードで動くかは未確認（S-1） | 要る（このMac では status が supported で、入っていなかった） | 未確認。Swift のインターフェースと文書の両方に authorization の語が0件 | A13 で false の報告。シミュレーターでも false の報告。Apple は実行時に isAvailable を見るよう案内している |
| DictationTranscriber | 26.0 | ja_JP に対応（spike） | 未確認 | 要ると見込む | 未確認 | 文書が「使えない端末での代わり」として挙げている |
| SFSpeechRecognizer の requiresOnDeviceRecognition | 13（ヘッダー） | ja_JP で supportsOnDeviceRecognition が true（macOS。iPhone は未確認） | supportsOnDeviceRecognition が true のときだけ。false なら通信が要る（SFSpeechRecognizer.h:162） | 未確認 | 要る（requestAuthorization） | なし |

  結論：iOS 26.0 以上にして SpeechTranscriber だけを使います。AC-14 は条件つきのまま残し、S-1 で決めます。

- **verifier の3点への判断**
  - シミュレーターで SpeechTranscriber が使えない点：使えないものとして設計します。文字起こしの差し替え口（protocol）を1つだけ置くのは正当です（テストと非対応の端末の2つのため）。G3 は「モックだけの合格は認めない」ので、AC-9 は A14 以上の実機を機内モードにして確かめる必要があり、Takuma の実機が要ります。
  - 音声認識の許可を XCUITest で戻せない点：許可が要る場合は、H-6 の差し込みと、実機で設定アプリから許可を切った1回の確認を組み合わせます。要らない場合は AC-14 を「なし」にします。
  - iCloud バックアップ：要修正1のとおりです。

- **ショートカットと6週**：ショートカットは0.5週［推測］です。intent を前面で開き、共有のナビゲーションの状態で本を選ぶだけです。全体の見積もり［推測］は次のとおりで、合計約5.5週です。
  - 本棚、データモデル、削除：1.0週
  - 録音、再生、中断、容量：1.0週
  - 文字起こし（資産の取得、状態、実機での確認）：1.0週。いちばん不確か
  - 本の画面、文字のしおり、ページ番号：0.5週
  - ショートカット：0.5週
  - 計測と設定：0.5週
  - アクセシビリティ、英語、状態の仕上げ：0.5週
  - 受け入れテストの手直し：0.5週

  枠の6週には G1 の設計も入るので、余裕はほとんどありません。超えそうなときに削る順の推奨は、英語の文字起こし、DictationTranscriber、文字起こしのし直しです。「iOS 26 だけ、文字起こしの作りを1つにする」が収まる条件です。

- **計測（TelemetryDeck）**
  - IP：保存しない（同社のプライバシーポリシーとプライバシー FAQ。検索結果の要約で、ページは開いていません）。
  - 識別子：インストールごとに端末でソルトを付けてハッシュし、サーバーでもう一度ハッシュする（同上）。
  - プライバシー表示：Device ID と Product Interaction。どちらも「結び付かない」「トラッキングでない」（開いて確かめた）。
  - 費用：新しい口座の無料枠は月5万件で、超えると受け付けを止める（開いて確かめた）。有料の価格は画像だけで、未確認です。
  - SDK が自分で送るシグナル（セッションの開始など）と、プライバシーマニフェストの有無は未確認です。G1 で contracts/dependencies.md に書く前に確かめます。

- **ファイルの保護、バックアップ、音声の形式**（推奨は G1 の ADR に書く）
  - SwiftData のストア：既定の NSFileProtectionCompleteUntilFirstUserAuthentication のままにします。Complete にすると、ロック中に続きの処理が読み書きに失敗するおそれがあります。
  - 音声ファイル：NSFileProtectionCompleteUnlessOpen にします。ロックの前に開いたファイルは書き終えられ、ロック中は新しく開けません。
  - ヘッダーの根拠：NSFileManager.h:1308〜1316、NSURL.h:443。
  - 形式：AAC-LC、モノラル、32 kbps の m4a。spike では10.62秒で 47,959 バイトでした。60秒で約0.27MB、20秒のしおり200件で約18MB［推測］です。サンプリング周波数は G1 で `bestAvailableAudioFormat` に合わせます。
  - バックグラウンドで音声を扱う設定は入れません。アプリを離れると録音が止まります（verifier の指摘10と合わせる）。

- **審査と権限で気になる点**
  1. NSMicrophoneUsageDescription は必須です（ないと落ちます）。日英で用途を書きます（5.1.1）。
  2. 音声認識の用途の説明は、S-1 で要ると決まった場合だけ要ります。
  3. 5.1.1：断っても使える（AC-13）ので合っています。許可の前に出す説明の画面で、「許可」に見える誘導をしないこと。
  4. 4.3(b)：混んでいる分類です。最初の3枚のスクリーンショットで違いを見せます（G5）。
  5. 審査の端末で資産が入っていないか、端末が対応していないと、文字起こしが unavailable になります。審査メモに書きます（G5）。
  6. プライバシーマニフェストで理由が要る API：UserDefaults、ファイルの日時、空き容量（提案14）。計測の SDK のマニフェストは未確認です。
  7. 通知、位置、カメラ、バックグラウンドの実行は使いません。外部の AI への送信もありません。暗号は HTTPS だけで、輸出規制の扱いは免除になる見込み［推測］です。
  8. ショートカットのフレーズには、アプリ名を日英とも入れます。

- **利用者1,000人あたりの月の費用**：0円〜約3,000円です。
  - サーバー：0円
  - 外部の API：0円（文字起こしは端末の中）
  - 計測：月5万件までは0円です。全イベントを送ると超える見込み（要修正3）で、超えると有料プランになります。2026-07 以降の価格は未確認です。参考は2023年の構成の €19/月で150万件で、G2 の検索結果、二次情報、ページは開いていません。
  - 利用者数によらない固定費：Apple Developer Program（年99ドル。今回は確かめていない）。

- **観点の表3：第1部と「G0 の前の確認」**（印は信じずに確かめた）

| 項目 | 判定 | 証拠の PRD の行 |
|---|---|---|
| 3 にアプリ3件以上、代替1つ以上、各行に URL と引用か「記録なし」 | 満たす（引用は2件。要修正8） | L38〜L45 |
| 根拠のすべてに印、［推測］だけの結論なし、URL 3つ以上 | 満たす（E-1〜E-8 すべてに印、URL 7つ。言い過ぎは要修正7） | L22〜L31、L16、L55、L70 |
| Job は1つで、画面名と機能名なし | 満たす | L19〜L20 |
| 機会と解決案が3つ以上で、理由あり | 満たす（O-1〜O-3、S-1〜S-5） | L63〜L74 |
| 6 の全行と 7 の5行、結び付けた先 | 満たす | L79〜L83、L89〜L94 |
| 8 に推奨、反論、作らない場合 | 満たす | L97〜L99 |
| 9 の Kano と機会、無関心と逆効果なし | 形の上では満たす（提案9） | L105〜L117 |
| 10 のやらないことと理由 | 満たす | L128〜L136 |
| 全 AC に5項目 | 満たす（`grep -cE '^- AC-[0-9]+：'` で33件） | L146〜L343 |
| 13 にガードレールがあり、主が見かけの指標でない。全行に出典と判定日 | 満たす（主は行動の割合で見かけでない。窓は要修正4） | L358〜L365 |
| 14 の全行に数値、日付、行動、pdm 以外の役 | 満たす（行4は二値。提案10。行5は tech-lead） | L372〜L377 |
| 15 の全イベントに区分 | 満たす（識別子の抜けは要修正2） | L383〜L392 |
| 第1部は約120行以内 | 満たす（88行） | L12〜L99 |

- **競合を開いた確認**
  - 読書メーターの製品ページの全レビュー：やぽんじんさん（2024/09/03）のレビューに「今日どこまで読んだかの読書記録は付けられないらしい」がありました。L39 の1件目の引用と日付が一致します。
  - 「何ページまで読んだかが登録できない」（2024-06-23）は、製品ページに出る10件の中にありませんでした。
  - 読書メーターの RSS（json と xml）と Basmo の RSS は、どちらも0件を返しました。Basmo の引用は確かめられていません（ないと示したわけではありません）。
  - iTunes Lookup で評価の数を見ました：Kindle 1,123,566、読書メーター 7,178、ブクログ 28,232、Bookly 237、mekuru 335（公開 2026-08-12）。PRD と一致します。

- **読んだファイル**：
  - /Users/au/reading-app/docs/prd/001-core-experience.md
  - /Users/au/reading-app/docs/prd/product.md
  - /Users/au/reading-app/docs/reviews/001-core-experience-G0-verifier-r1.md
  - /Users/au/reading-app/.claude/org/app.json
  - /Users/au/reading-app/CLAUDE.md
  - /Users/au/reading-app/docs/org/gates.md
  - /Users/au/reading-app/docs/templates/review-report.md
  - contracts/ は dependencies.md だけ、docs/adr/ は空でした。

- **実行したコマンドと結果**（どれも `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`）：
  - `xcrun --sdk iphoneos --show-sdk-path`／`--show-sdk-version`：iPhoneOS27.0.sdk、27.0。
  - Speech.swiftmodule/arm64e-apple-ios.swiftinterface を grep：
    - SpeechAnalyzer、SpeechTranscriber、DictationTranscriber、AssetInventory はどれも `@available(anyAppleOS 26, *)`。
    - `isAvailable`、`supportedLocales`、`installedLocales`、`AssetInventory.status`、`assetInstallationRequest` がある。
    - `uthoriz` は0件。
  - SFSpeechRecognizer.h と SFSpeechRecognitionRequest.h を grep：`requiresOnDeviceRecognition API_AVAILABLE(ios(13))`、`supportsOnDeviceRecognition API_AVAILABLE(ios(13))`、`requestAuthorization`。
  - spike（スクラッチパッドで1回だけ。リポジトリには何も残していない）：
    - 音声：`say -v Kyoko` で原稿の音声を作り、`afconvert -d aac -b 32000 -c 1` で変換。`afinfo` は10.62秒、32,710 bps、47,959 バイト。
    - `swiftc main.swift` でビルドして実行（ビルドの終了コードは0）。出力：
      ```
      SpeechTranscriber.isAvailable: true
      SpeechTranscriber.supportedLocale(ja_JP): ja_JP
      SpeechTranscriber.supportedLocale(en_US): en_US
      DictationTranscriber.supportedLocale(ja_JP): ja_JP
      SpeechTranscriber.installedLocales (ja/en): ["ja_JP"]
      SFSpeechRecognizer.authorizationStatus ...: 0
      SFSpeechRecognizer(ja_JP).supportsOnDeviceRecognition: true
      AssetInventory.status(ja SpeechTranscriber): supported
      assets not installed: skip transcription (spike does not download)
      ```
    - 資産はダウンロードせず、文字起こしの時間は測っていません（macOS の速さは iPhone の代わりにならないため）。
  - AppIntents.swiftinterface を grep：`openAppWhenRun` は iOS 26 で非推奨（"Please provide 'supportedModes' instead"）。`supportedModes` は `anyAppleOS 26.0`、`AppShortcutsProvider` は iOS 16.0。
  - AVFAudio、Foundation、UIKit、SwiftUI、SwiftData のヘッダーを grep：表1の根拠の行（AVAudioSessionInterruptionNotification は iOS 27.0 で非推奨）。
  - `xcrun devicectl list devices`：simulated（Vision Pro、iPhone 16e、iPhone 17）だけで、実機はなし。
  - `git status --porcelain`：空で、リポジトリは変えていません。HEAD は c1a9502。

- **開いた URL と確認した日付**（2026-10-09。全部で10件）：
  1. https://developer.apple.com/tutorials/data/documentation/speech/speechtranscriber.json（platforms は iOS 26.0。「端末が対応していなければ、機能を切るか DictationTranscriber を使う」という趣旨）
  2. https://developer.apple.com/tutorials/data/documentation/speech/speechanalyzer.json（資産を入れてから解析する手順。許可の記述はなし）
  3. https://itunes.apple.com/jp/rss/customerreviews/page=2/id=509979590/sortby=mostrecent/json（0件）
  4. https://itunes.apple.com/us/rss/customerreviews/page=1/id=1542456934/sortby=mostrecent/json（0件）
  5. https://itunes.apple.com/jp/rss/customerreviews/page=2/id=509979590/sortby=mostrecent/xml（0件）
  6. https://apps.apple.com/jp/app/%E8%AA%AD%E6%9B%B8%E3%83%A1%E3%83%BC%E3%82%BF%E3%83%BC/id509979590?see-all=reviews（引用1件を確認）
  7. https://telemetrydeck.com/docs/articles/apple-app-privacy/
  8. https://telemetrydeck.com/pricing/（404）
  9. https://telemetrydeck.com/blog/pricing-update-2026/
  10. https://itunes.apple.com/lookup?id=302584613,509979590,359066582,1085047737,6792955764&country=jp
  - 検索は4回で、結果の要約だけを使い、ページは開いていないもの：
    - https://telemetrydeck.com/privacy
    - https://telemetrydeck.com/docs/guides/privacy-faq/
    - https://developer.apple.com/forums/thread/802863
    - https://developer.apple.com/forums/thread/806765
    - https://developer.apple.com/forums/thread/801197
    - https://developer.apple.com/forums/thread/807739
    - G2 の TelemetryDeck の価格のページ

- **未確認と、その扱い**（gates.md:35 のとおり、spike の出力か G1 の spike の計画か質問を付けた）
  - G1 の spike S-1（A14 以上の実機。iOS 26 か 27）で次を確かめます。
    - (a) 日本語の資産のダウンロードの大きさと時間。
    - (b) 機内モードで、決めた原稿10秒の文字起こしを5回。合格の線は「止めてから最終の結果まで30秒以内」で、撤退基準5の判定に使います。
    - (c) NSSpeechRecognitionUsageDescription を入れず、許可も求めずに動くか。動けば AC-14 は「なし」、止まれば要ります。
    - (d) シミュレーター（iOS 26.2 と 27.0）での isAvailable。
    - (e) A13 があれば、isAvailable と DictationTranscriber。
    - 出力は docs/adr/features/001-core-experience.md の 4 に貼ります。
  - TelemetryDeck：有料の価格、SDK が自分で送るシグナル、ためた分の扱い、プライバシーマニフェスト。G1 で依存を足す前に確かめます。

- **未検証**：
  - 判定に要る項目の未検証は、なしです。
  - 参考として確かめきれなかったもの：Basmo の引用と、読書メーターの残り2件の引用（RSS が0件）。E-1、E-2、E-5 の数字（URL の上限で開いていません）。

- **Takuma への質問**（指揮役がまとめて聞く）
  - Q-A：G1 の spike のために、A14 以上の iPhone（できれば A13 も1台）をこの Mac に開発者モードでつなげるか、Takuma が spike のビルドを動かせるか。推奨はつなぐことです。反論は Takuma の手間が増えることです。元に戻せます。
  - Q-B：iCloud バックアップに含めるか（要修正1）。推奨は含めて、紹介文を直すことです。データの置き場所の判断なので、G1 の前に決める必要があります。
  - Q-C：計測は KPI の4イベントに絞るか、有料プランの予算を取るか（要修正3）。推奨は絞ることです。元に戻せます。
  - Q-D：問い5を「iOS 26.0 以上、SpeechTranscriber だけ」に決めてよいか（提案12）。G1 までなら戻せます。

## 記録（指揮役が保存するときに書き足す）
- 関門：G0
- 判定した役：tech-lead
- 回：r1
- 対象：docs/prd/001-core-experience.md（feat/001-core-experience、PRD は 6920bdf、HEAD は c1a9502）
- 日付：2026-10-09
- 備考：同じ指示の1体目はターンの上限で報告を出さずに止まったため、指揮役が上限を付けて新しく呼び直した（この報告は2体目のもの）。
