# agent-verification-skills

AIエージェントに作らせる側の検証ゲート集。
A collection of verification gates for people who have AI agents build things.

## これは何か / What this is

AIエージェントは「完成しました」と報告するのが得意で、実際に動いているかどうかは別問題です。
このリポジトリは、日常の制作・運用で実際に起きた失敗（見えない画面、数え間違い、未確認の断定、
壊れたリンクの提示など）から抽出した、小さな検証スキル17件の集まりです。
各スキルは「報告する前に何を確認するか」を1つの型に固定したもので、
エージェントのスキル置き場に置くか、プロンプトに貼って使います。

AI agents are good at reporting "done"; whether the thing actually works is another matter.
This repository collects 17 small verification skills distilled from real failures in everyday
building and operations: invisible screens, miscounted totals, unverified claims, broken links
presented as fact. Each skill fixes one check to run before reporting, and can be dropped into
an agent's skill directory or pasted into a prompt.

## スキル一覧 / Skills

### 検証ゲート / Verification gates

| Skill | 説明 / Description |
|---|---|
| [driven_build_audit](skills/driven_build_audit/SKILL.md) | 完成と言う前に、実際に操作して画面を撮り、レア状態はデバッグフックで強制して確認する / Drive a build through play and visual capture, forcing rare states with debug hooks, before calling it complete |
| [derivative_fidelity_gate](skills/derivative_fidelity_gate/SKILL.md) | リメイク・派生版は原作と並べて比べ、代表1件を品質ゲートに通してから量産する / Compare a derivative against the original side by side and gate one representative item before producing the rest |
| [generated_image_visual_qa](skills/generated_image_visual_qa/SKILL.md) | 生成画像・動画は納品前にピクセル／フレーム単位で破綻を検査する / Inspect generated media at pixel and frame level before delivery |
| [roblox_publish_gate](skills/roblox_publish_gate/SKILL.md) | Roblox公開前にLuauコンパイル・アセット審査・スポーン視点を確認する / Compile Luau, screen assets, and verify the spawn view before publishing a Roblox place |
| [verify_delegate_before_building](skills/verify_delegate_before_building/SKILL.md) | 別エージェントに任せる前に、そのエージェントが実際に何を読めて・作れて・置けるか試す / Test what a delegate agent can actually read, create, and place before building its prompts |
| [verify_destination_before_presenting](skills/verify_destination_before_presenting/SKILL.md) | リンク・ドメイン・サービスの可否は、自分で開いて確かめてから事実として出す / Open or test a link, domain, or capability yourself before presenting it as fact |
| [verify_figure_and_state_from_source](skills/verify_figure_and_state_from_source/SKILL.md) | 期限・送信状態・変動する件数は要約や記憶でなく一次ソースから読む / Read expiry figures, send states, and volatile counts from the source, never from a summary or memory |
| [identity_grounding_before_naming](skills/identity_grounding_before_naming/SKILL.md) | 人名・事例は直接の識別子で裏取りしてから事実として出し、状況証拠は候補として出す / Ground a named person or case in a direct identifier; present circumstantial matches only as candidates |
| [data_completion_count_audit](skills/data_completion_count_audit/SKILL.md) | データ構築・ダッシュボードは約束した全次元を期待総数と突き合わせてから完了と言う / Count every promised dimension against its expected total before reporting done |
| [uncalibrated_estimate_labeling](skills/uncalibrated_estimate_labeling/SKILL.md) | 推定値は実測／較正済み／未較正を明示し、フォールバック値を捏造しない / Label estimates as measured, calibrated, or uncalibrated; never fabricate a fallback value |
| [alternate_route_before_unreachable](skills/alternate_route_before_unreachable/SKILL.md) | 「到達できない」と言う前に、別の入口・端末・取得元を試す / Try alternate entry points, devices, and sources before reporting something unreachable |
| [platform_limit_build_guard](skills/platform_limit_build_guard/SKILL.md) | プラットフォームの制限は反復開発の間ずっと見える場所に置き、超える前に回避策を探す / Keep a stated platform limit visible through iterations and search for a workaround first |

### 提示と制作の型 / Presentation and production patterns

| Skill | 説明 / Description |
|---|---|
| [present_urls_by_purpose](skills/present_urls_by_purpose/SKILL.md) | URLは「開く用はリンク、貼る用はコードブロック」と用途で出し分ける / Present each URL as a clickable link or a paste-ready code block, chosen by purpose |
| [no_unrequested_credits](skills/no_unrequested_credits/SKILL.md) | 承認された文面だけを公開し、頼まれていないクレジットを足さない。破壊的編集の前に削除範囲を確認する / Publish only the approved copy with no added credits; confirm deletion scope before destructive edits |
| [manga_text_first_production](skills/manga_text_first_production/SKILL.md) | 漫画はテキストを先に固定し、絵をテキストから派生させ、各コマを確認してから合成する / Fix comic text first, derive art from it, and check each panel before compositing |
| [hyperframes-video](skills/hyperframes-video/SKILL.md) | HyperFramesローカルCLIで縦1080x1920のテロップ動画をMP4化する（日本語フォント・制約VMの回避策込み） / Render vertical caption videos to MP4 with the local HyperFrames CLI |
| [japanese-tts](skills/japanese-tts/SKILL.md) | VOICEVOX / AivisSpeech / COEIROINK / Irodori-TTSで無料・商用可の日本語音声を作る（声レジストリとクレジット規約でゲート） / Free commercial-use Japanese TTS with local engines, gated by a voice registry and credit rules |

## 使い方 / Usage

各スキルは `skills/<name>/SKILL.md`（手順本文）と `skills/<name>/skill.yaml`
（名前・説明などのメタデータ）の2ファイル構成です。

- スキル対応エージェント: 使いたいスキルのフォルダをスキル置き場にコピーする
- それ以外: `SKILL.md` の本文をシステムプロンプトや作業指示に貼る

Each skill is two files: `skills/<name>/SKILL.md` (the procedure) and
`skills/<name>/skill.yaml` (name and description metadata). Copy a skill folder into your
agent's skill directory, or paste the `SKILL.md` body into a system prompt or task brief.

## ライセンス / License

MIT License. See [LICENSE](LICENSE).
