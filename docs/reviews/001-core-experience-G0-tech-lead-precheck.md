下調べ

## 結論
1. 6週に入れやすいのは、(c) 文字と図形（人物の関係図、時間の線、場面の移り変わり）を土台にし、(d) SF Symbols の天気、時間、気分のアイコンの動きを足す形です。端末だけで動き、標準 API だけで作れ、依存も増えません（iOS 17 からの API で、最低の iOS 26 の中に収まります）。
2. (b) 用意した絵の部品を組み合わせて動かす形は、部品を「背景と天気」程度に絞れば入ります［推測］。ただ、絵を作るのが designer の大きな仕事になります。ミステリーの殺人の場面を可愛い動きで見せてしまう、ちぐはぐさの危険もあります。
3. (a) 端末の中で絵を生成する形は、初版では危ないです。理由は次のとおりです。
   - アプリから自動で作る ImageCreator は、iOS 27 SDK で非推奨です。
   - 前面のアプリでしか作れません。
   - 代わりの方法は、毎回システムのシートを利用者が操作する形です。
   - 13歳未満の子どもは使えません。
   - 同じ人物を同じ見た目で描き続ける API が見当たりません。
4. いちばん危ないのは、絵より前の「材料の取り出し」です。構造化した出力（@Generable）は、ナイフと死体が出る、ふつうのミステリーの1ページでも止まりました。permissiveContentTransformations を付けても止まります（spike と公式文書で確認）。止まったときは文字のあらすじだけで見せる形を、AC に必ず入れる必要があります。穏やかな文（児童書のような文）なら日本語で取り出せました。
5. Kids カテゴリにすると、第三者の計測（TelemetryDeck）は使えない見込みです。Image Playground は13歳以上です。そこで、子ども「も」使える一般向けにとどめ、説明に「子ども向け」と書かない形を勧めます（ガイドライン 2.3.8）。

## 表
| 型 | 端末だけで作れるか | 最低 iOS と端末 | 制約 | 6週に入るか | 根拠 |
|---|---|---|---|---|---|
| (a) 端末の中の画像生成（Image Playground） | 作れる。ただし iOS 26 以降には `externalProvider` という画風があり、外の事業者で作る可能性がある（名前から判断。中身は未確認）。外すには、使える画風を自分で指定する必要がある | ImageCreator は iOS 18.4 から、iOS 27.0 で非推奨。シートは iOS 18.1 から。使える端末は Apple Intelligence の端末だけ（未確認） | ①自動で作る API は非推奨で、置き換えは利用者が操作するシート ②前面でないと作れない（spike では backgroundCreationForbidden） ③13歳未満の子どもは使えず、保護者が「画像作成」を止められる ④同じ人物を同じ見た目で描き続ける方法が見当たらない ⑤できるのは静止画だけで、動かすのは別の仕事 ⑥日本語の指示が使えるかと、作る秒数は未確認 | 危ない | ImagePlayground.swiftinterface:183-184（ImageCreator の deprecated 27.0）、:189-200（エラーの種類）、:62（画風の指定）。imagecreator.json、child-safety の k4n88xwnliel。spike の出力 |
| (b) 用意した部品を、取り出した型に合わせて組み合わせ、動かす | 作れる | iOS 17 以上（KeyframeAnimator、PhaseAnimator）、MeshGradient は iOS 18。SpriteView は iOS 14。端末の制限はアニメーション側にはない。取り出しは Apple Intelligence の端末だけ | ①部品の数が組み合わせで増える（役割、表情、場所、天気、時間）。designer の仕事が大きい ②取り出しが止まった文（暴力の場面）では型が空になり、決めておいた代わりの絵が要る ③場所の自由な文を、決まった背景の列挙に当てはめる品質が未確認 ④Rive（MIT）や Lottie（Apache-2.0）は不要。使うなら contracts/dependencies.md に足す必要がある | 部品を絞れば入る［推測］。背景8枚程度、天気、時間、気分の色まで。人物の絵まで作ると危ない | SwiftUICore.swiftinterface:2889（KeyframeAnimator、iOS 17.0）、:18138（PhaseAnimator、iOS 17.0）、:19126（MeshGradient、iOS 18.0）。_SpriteKit_SwiftUI.swiftinterface:12（SpriteView、iOS 14.0）。GitHub API（rive-ios は MIT、2026-10-10 更新。lottie-ios は Apache-2.0、2026-10-06 更新） |
| (c) 文字と図形だけを動かす（人物の関係図、時間の線、場面の移り変わり） | 作れる | 最低の iOS 26 の中で足りる。取り出しは Apple Intelligence の端末だけ | 人物名と出来事の取り出しに頼る。止まったときは、permissive の文字の出力から決まった形の行を拾う作り（未確認）か、人物の図を出さずに文字だけで見せる | 入る［推測］ | 同上の SwiftUI。spike（穏やかな文では人物と出来事を取り出せた） |
| (d) SF Symbols の天気、時間、気分のアイコンを動かす（(c) に足す） | 作れる | symbolEffect は iOS 17 | 人物は表せない。気分と場面の空気だけ | 入る［推測］。(c) と合わせて0.5週ほど | SwiftUI.swiftinterface:3182（symbolEffect、iOS 17.0） |

## 1〜5 の答え

### 1. 撮ったページの読み取り（日本語の縦書き）
- 答え：見込みはあります。
  - RecognizeTextRequest（iOS 18 から）と RecognizeDocumentsRequest（iOS 26 から。文書の読み取りの新しい API）の両方が、実行時に ja-Jpan-JP を対応言語として返しました。
  - 縦書きで描いた画像を、両方とも誤り0で読みました（文字の誤りの割合、CER が 0.000）。列は右から左の順に、1列が1つの結果として返りました。
  - 3度傾けて背景を灰色にした画像でも、CER は 0.000 でした。
- 速さ：最初の1回は7.09秒（モデルの読み込み）、2回目からは0.26〜0.35秒でした。ただし Mac での値です。
- 根拠：
  - Vision.swiftinterface（iOS 27.0 SDK）:599-600 の RecognizeDocumentsRequest は `@available(... iOS 26.0 ...)`。:617 に recognitionLanguages、:645 に supportedRecognitionLanguages。
  - :2190-2191 の RecognizeTextRequest は `iOS 18.0`。:2223-2224 に automaticallyDetectsLanguage と recognitionLanguages。
  - 縦書きを指定する API はありません。`grep -i vertical` で出たのは verticallyFlipped（:2785、:3336）だけでした。
  - VNRecognizeTextRequest.h:97 によると Revision2 の対応言語に日本語はありません。:103-106 の Revision3（iOS 16）は「新しい言語を足した」とだけ書いていて、言語の名前はありません。日本語に対応している証拠は、実行時の一覧です。
- 未確認：
  - 本物の写真で読めるか。紙の曲がり、見開きの綴じ目、ルビ、柱やノンブル、暗い部屋の光で崩れないか。
  - 見開きで、右のページを先に読む順になるか。
  - iPhone での速さ。
  - これらは G1 で、実機の iPhone 15 Pro 以降で確かめる必要があります（PRD 18 の問い5）。

### 2. 本文から「絵にする材料」を取り出す（Foundation Models）
- 答え：穏やかな文なら日本語で取り出せます。暴力の描写がある文では止まります。
  - 穏やかな文（自作の児童書のような文）：@Generable の型（場所、時間、天気、気分の列挙、人物の配列［名前、役割、印象、表情］、出来事）で取り出せました。Mac で1.9秒です。
  - ミステリーの文（自作。書斎で当主が胸にナイフ、絨毯に血）：次の3通りとも guardrailViolation（"May contain unsafe content"）で止まりました。
    - default
    - permissiveContentTransformations
    - 用途を contentTagging にして permissive
  - 刺す場面の文も同じく止まりました。
  - 文字（String）の出力に permissive を付けると、両方の文とも要約できました（0.9〜1.7秒）。default の文字の出力は、刺す場面の文で止まりました。
- 公式文書が、この振る舞いを明記しています："When you generate responses other than String, this mode behaves the same way as default mode and throws guardrailViolation errors."。文字でも "the model may still sometimes refuse"。
- 外し方を試した結果：2段の回避（permissive の文字の出力で穏やかな説明に書き直し、その文から @Generable で取り出す）は失敗しました。モデルが書き直しの指示を無視して原文をほぼ写したので、2段目でまた止まりました（各1回の試行）。
- 気づいた点：
  - 指示が日本語でも、印象が英語で返りました（"curious"、"kind"）。
  - 要約に本文にない推測が入りました。例：「この臭いは、男の犯罪を明らかにする手がかりとなりました」「さらなる謎が潜む可能性があることが示された」。PRD の「撮ったページより先を語らない」の AC に関わります。
- 根拠：
  - FoundationModels.swiftinterface（iOS）:328 と :335-343 に Guardrails と permissiveContentTransformations（iOS 26.0）。:281-283 に UseCase（general、contentTagging）。:389 に init(useCase:guardrails:)。:366-368 に deviceNotEligible、appleIntelligenceNotEnabled、modelNotReady。:1133 に Generable、:1142 に Guide、:1460 に maximumCount。
  - :1530-1531 に iOS 27 で新しくなった LanguageModelError.guardrailViolation と refusal。:3543-3546 で、古い GenerationError.guardrailViolation が iOS 27 で非推奨。
  - https://developer.apple.com/tutorials/data/documentation/foundationmodels/systemlanguagemodel/guardrails/permissivecontenttransformations.json
- 未確認：
  - permissive の文字の出力に決まった形の行（例：「人物｜名前｜役割」）を書かせ、コードで拾う作りが安定するか。
  - 青空文庫の実際のミステリーのページで、どれだけの割合が止まるか（今回は自作の文で各1回。出力は毎回変わります）。
  - iPhone での速さ。

### 3. 絵とアニメーションの作り方
- 答え：上の表のとおりです。
- (a) について：
  - Mac の spike で ImageCreator を作ると、availableStyles は animation、emoji、illustration、sketch、messages-background でした。3回とも（英語の指示、日本語の指示、本文からの取り出し）backgroundCreationForbidden で止まり、作る秒数は測れていません。コマンドラインの道具は前面のアプリではないためです。
  - エラーの種類に unsupportedLanguage と conceptsRequirePersonIdentity（iOS 26 から）があります（ImagePlayground.swiftinterface:193、:200）。
  - 文書の概要は "The system interface manages all interactions with the person" です。自動で作る ImageCreator は deprecated です（imageplayground.json、imagecreator.json）。
- (b) と (c) について：標準の SwiftUI（KeyframeAnimator、PhaseAnimator、Canvas、MeshGradient）と SpriteKit で足ります。外部のライブラリは要りません。
- 未確認：
  - Image Playground が日本語の指示を受け付けるか。検索結果の要約に「Apple の Image Playground のストアのページに Japanese」とありましたが、ページは開いていません。
  - 作る秒数。
  - externalProvider の中身。
  - (b) で、場所の自由な文を列挙の背景に当てはめる精度。

### 4. 子どもが使う場合の審査と法律
- 答え：
  - ガイドライン 1.3：Kids カテゴリでは次のことが求められます。
    - 外へのリンクと購入は、保護者の確認（parental gate）の奥に置く。
    - "should not include third-party analytics or third-party advertising"。例外は限られた場合だけで、端末を識別できる情報を集めも送りもしないことが条件です（"any device, network, or other information that could be used ... to identify users and their devices"）。
    - 一度 Kids カテゴリを選ぶと、外した後もこの決まりを守り続ける必要があります。
  - 5.1.4：主に子ども向けのアプリも、第三者の計測を入れないのが原則です。写真などを集めたり送ったりできるなら、プライバシーポリシーが要ります。
  - 2.3.8：Kids カテゴリでないアプリは、名前、説明、スクリーンショットで、主な対象が子どもだと示せません。
  - TelemetryDeck：インストールごとに識別子をハッシュして送ります（r1 で確認した、同社の手引きの「Device ID」）。1.3 の例外に入らない見込み［推測］です。子ども向けにすると、計測は「なし」（PRD 18 の問い2の (b)）になる見込みです。
  - 子どものアカウント（iOS 27 の保護者向けの手引き）：
    - Image Playground は "at least 13 years old or the minimum age required in their country or region"。
    - 写実的な画像の推奨は18歳以上。
    - Siri AI (Beta) は13歳以上で、13歳未満は Siri Classic。
    - 保護者は「Writing Assistance」「Image Creation or Realistic Images」を個別に止められます。
- 根拠：
  - https://developer.apple.com/app-store/review/guidelines/ （先頭から10万文字まで読みました。最終更新日の表示はありませんでした）
  - https://support.apple.com/guide/child-safety/k4n88xwnliel
- 未確認：
  - 13歳未満のアカウントで、他社アプリの Foundation Models が使えるか。保護者の Writing Assistance の設定が効くか。一次資料が見つかりませんでした。どちらにしても `availability` の `.appleIntelligenceNotEnabled` などに備える作りにします。
  - 年齢の区分の質問に、AI の生成物の項目があるか。
  - 子どもが持つ iPhone の多くは Apple Intelligence に対応しない古い機種、という見方［推測］。

### 5. 本の登場人物の絵を AI で作ることの著作権や審査の心配
- 答え：未確認です。一次資料の中身を読めませんでした。文化庁の英語の概要の PDF は、この環境に PDF を読む道具がなく開けませんでした。
- 確かめたのは次のことだけです。
  - 文化庁のページに「AIと著作権に関する考え方について」（令和6年3月15日）と「AIと著作権に関するチェックリスト＆ガイダンス」（令和6年7月31日）が載っています。
  - 同じページに「生成AIと著作権の関係に関する判例及び裁判例の蓄積がない」とあります。
- 心配の要点［推測］：
  - 生成した人物の絵が、表紙、挿絵、アニメ化の公式の絵に似ると、似ているか（類似性）と、元の作品に頼って作ったか（依拠性）が問題になりうる。
  - 端末の中で作って共有しなくても、アプリがその機能を配ることは、利用者の私的な使用と同じとは言い切れない。
  - (a) の externalProvider を許すと、本の文が外に出るおそれがある。
  - (b) と (c) の、自前の部品と文字の形なら、この心配はほぼない。
- App Store の知的財産の項目（5.2）は、今回は確かめていません。

## 証拠
- 開いた URL（確認日 2026-10-10。9件）：
  1. https://developer.apple.com/tutorials/data/documentation/foundationmodels/systemlanguagemodel/guardrails/permissivecontenttransformations.json （permissive は String だけ。それ以外は default と同じ）
  2. https://developer.apple.com/tutorials/data/documentation/imageplayground/imagecreator.json （iOS 18.4 から、27.0 で非推奨。置き換えはシートか ImagePlaygroundViewController）
  3. https://developer.apple.com/tutorials/data/documentation/imageplayground.json （システムの画面がやり取りを受け持つ。ImageCreator は deprecated）
  4. https://support.apple.com/guide/child-safety/k4n88xwnliel （Image Playground は13歳以上。iOS 27 以上が前提）
  5. https://developer.apple.com/app-store/review/guidelines/ （1.3、5.1.4、2.3.8、2.5.18、5.1.2(i)）
  6. https://api.github.com/repos/rive-app/rive-ios （curl。MIT、2026-10-10 更新、837 stars）
  7. https://api.github.com/repos/airbnb/lottie-ios （curl。Apache-2.0、2026-10-06 更新、26,897 stars）
  8. https://www.bunka.go.jp/seisaku/chosakuken/aiandcopyright.html （資料の名前と日付だけ）
  9. https://www.bunka.go.jp/english/policy/copyright/pdf/94055801_01.pdf （PDF を読めず、根拠に使っていない）
- 検索（4回。要約だけで、根拠には使っていない）：子どものアカウントと Apple Intelligence、Image Playground の対応言語、子どものアカウントと Foundation Models（該当なし）、Image Playground の利用者向けの手引き（iOS 18.2 の頃の古い情報で、使っていない）。
- 実行したコマンドと出力の要点（どれも DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer）：
  - 環境：`xcrun --sdk iphoneos --show-sdk-path` は iPhoneOS27.0.sdk。`sw_vers` は macOS 26.6.2（25G83）、arm64。
  - ヘッダーと swiftinterface の grep：Vision、VNRecognizeTextRequest.h、FoundationModels、ImagePlayground、SwiftUI、SwiftUICore、_SpriteKit_SwiftUI。行は上の各項目に書きました。
  - spike（1つ。スクラッチの場所で行い、リポジトリには何も残していません）：
    - ビルド：`xcrun swiftc -swift-version 5 -target arm64-apple-macos26.0 main.swift -o spike`。終了コードは0で、fm2 も0。
    - 主な出力：
      ```
      RecognizeTextRequest.supportedRecognitionLanguages: [... "ja-Jpan-JP" ...]（RecognizeDocumentsRequest も同じ）
      [clean] RecognizeTextRequest obs=6 sec=7.09 CER(raw)=0.000
      [clean] RecognizeDocumentsRequest docs=1 sec=0.35 CER=0.000
      [rot3_gray] RecognizeTextRequest obs=6 sec=0.33 CER(raw)=0.000 / RecognizeDocumentsRequest sec=0.26 CER=0.000
      availability: available / supportsLocale(ja_JP): true
      [p1_mansion/default/Generable] ERROR guardrailViolation("May contain unsafe content")
      [p1_mansion/permissive/Generable] ERROR guardrailViolation
      [p1_mansion/permissive/String] OK sec=1.2
      [p2_stabbing/default/String] ERROR guardrailViolation / [p2_stabbing/permissive/String] OK sec=0.9
      [p3_calm/general/default] OK sec=1.9 PageScene(place: "小さな駅", timeOfDay: morning, weather: clear, mood: joyful, characters: [健太/少年/"curious"/happy, 祖母/祖母/"kind"/happy], events: [...])
      [p1/contentTagging/permissive] ERROR guardrailViolation
      [p1/stageA permissive String] OK（原文をほぼ写した）→ [p1/stageB general/default] ERROR guardrailViolation
      ImageCreator availableStyles: ["animation","emoji","illustration","sketch","messages-background"]
      [en_text]/[ja_text]/[ja_extracted] ERROR backgroundCreationForbidden
      ```
    - 注意：spike は Mac（macOS 26.6.2）で動かしたので、速さは iPhone の代わりになりません。縦書きの画像は CoreText で描いたもので、写真ではありません。文はどちらも自作で、青空文庫ではありません。
- `git status`：リポジトリのファイルは変えていません。コミットもしていません。
- 未確認の一覧：
  1. 本物の写真（曲がり、綴じ目、ルビ、見開き、暗さ）の読み取りと、iPhone での速さ（G1 の実機 spike）
  2. 実際の小説のページで @Generable が止まる割合と、文字の出力から決まった形の行を拾う回避策
  3. iPhone での Foundation Models の速さ
  4. Image Playground の日本語の指示、作る秒数、同じ人物を描き続けられるか、externalProvider の中身
  5. 13歳未満のアカウントで、他社アプリの Foundation Models が使えるか
  6. Kids カテゴリでの TelemetryDeck の可否（1.3 の例外）、年齢の区分の AI の項目
  7. 著作権の具体的な判断（文化庁の資料の中身）と、ガイドライン 5.2
  8. TextRenderer の最低 iOS（ヘッダーの近くの @available を読み切れず、表には使っていません）
- pdm と指揮役に伝えたいこと（範囲の外なので、直さずに報告します）：
  - PRD 6 の実現性の行の spike の合格線（「殺人の場面を含む…10枚のうち9枚以上で止まらず」）は、文字の要約なら permissive で届く見込みです。構造化した取り出し（絵の材料）では、今のままでは届きません。見せ方を絵にするなら、この行を「文字の要約」と「絵の材料」に分けて書き直す必要があります。
  - 絵の材料が止まるのは主に暴力の場面で、児童書のような穏やかな本では動きました。「子どもも使いやすい」という Takuma の要望と、扱う本の種類（ミステリーか児童書か）を合わせて決める材料になります。

## 記録（指揮役が保存するときに書き足す）
- 関門：G0（判定ではなく、pdm が案を練り直す前の下調べ）
- 役：tech-lead
- 対象：docs/prd/001-core-experience.md（d594dcc の版）と、Takuma の 2026-10-10 の要望
- 日付：2026-10-10
