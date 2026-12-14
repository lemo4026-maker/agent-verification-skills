# 無料・商用可の日本語音声合成（VOICEVOX / AivisSpeech / COEIROINK / Irodori-TTS）

## When to use this skill

- 日本語のナレーション・キャラセリフ・ゲーム内ボイスを、無料かつ
  収益化動画・広告付きゲームに使える条件で生成したいとき。
- 解説動画の読み上げ、聞き比べサンプル等。
- 有料TTSや声のクローンが要る場面は別。ここはローカル4エンジンのみで、
  課金・アカウント登録はしない。

## 入口（これだけ使えばいい）

ローカルに用意したラッパーCLI（エンジン起動・話者レジストリ・ライセンス確認を
一括で扱うもの）から呼ぶ。構成の要点は「声のレジストリを正本にし、
商用条件を確認済みの声だけを登録する」こと。

```bash
python3 tts.py list        # 登録済みの声・ライセンス・クレジット
python3 tts.py status
python3 tts.py say --engine aivis --speaker <話者名> --text "こんにちは" --out out.wav
python3 tts.py say --engine voicevox --speaker <話者名> --style <スタイル> --text "..." --out out.wav
python3 tts.py say --engine coeiroink --speaker <話者名> --text "..." --out out.wav
python3 tts.py say --engine irodori --speaker <話者名> --text "..." --out out.wav
```

- 正本は声のレジストリ（registry.json 等）とその README。
- **レジストリに無い声は使わない**（商用条件未確認のため）。
  声を足すときは公式規約/ライセンスを確認してからレジストリに登録する。
- エンジンは `say` 時に自動起動し生成後に落とす（RAM節約）。
  常駐オプションと速度変更オプションを用意しておく。
- **VOICEVOX (port 50021) は他タスクと共有されがち。既存プロセスを殺さない。**
  停止コマンドは自分が起動した分しか止めない設計にする。

## 声の使い分け（例）

| 声のタイプ | エンジン | 用途 | クレジット |
|---|---|---|---|
| 言葉で設計した30代会社員男性・淡々とした解説調 | irodori | 解説ナレーション | 不要 (MIT) |
| 言葉で設計した20代女性の複数バリエーション | irodori | キャラセリフ | 不要 (MIT) |
| 阿井田 茂 (Calm) | aivis | 落ち着いた男性ナレーション | 任意 `AivisSpeech: 阿井田 茂` |
| まお | aivis | 若い女性・小悪魔系 | 任意 `AivisSpeech: まお` |
| コハク | aivis | 若い女性（エンジン既定モデル） | 任意 `AivisSpeech: コハク` |
| 青山龍星 | voicevox | 渋い男性 | **必須** `VOICEVOX:青山龍星` |
| ずんだもん | voicevox | 明るい解説キャラ | **必須** `VOICEVOX:ずんだもん` |
| 玄野武宏 | voicevox | 男性キャラ | **必須** `VOICEVOX:玄野武宏` |
| つくよみちゃん | coeiroink | 落ち着いた女性解説 | **必須** `COEIROINK:つくよみちゃん` |
| AI声優-朱花 | coeiroink | 強気な若い女性 | **必須** `COEIROINK:AI声優-朱花` |
| AI声優-銀芽 | coeiroink | 大人の男性低音 | **必須** `COEIROINK:AI声優-銀芽` |

## 商用・クレジットの絶対条件

- VOICEVOXとCOEIROINKは**クレジット表記が必須**（概要欄かコンテンツ内）。
  投稿文・説明欄に必ず入れる。クレジットを入れたくないという指示と
  規約が衝突したら、衝突を伝えた上で判断を仰ぐ。勝手に省かない。
- 青山龍星は個人の収益化は可だが、**企業が携わる形は事前確認**が要る。
  会社案件では使わない。
- AivisSpeechの登録モデルはACML 1.0（商用可・クレジット任意）。
  **ACML-NC（非商用限定）モデルを追加しない。**
- 共通の禁止: なりすまし、批判・攻撃、政治・宗教の呼びかけ、誇大広告。
- 収益化・法人案件の前はレジストリの source_url で規約を再確認。

## 運用メモ

- エンジンの既定ポート: VOICEVOX 50021 / AivisSpeech 10101 / COEIROINK 50032。
  COEIROINK は GUI ではなくエンジン直接起動（ヘッドレス）で使う。
- CPU生成。実測の目安: 起動に AivisSpeech 初回約272秒 / COEIROINK 約138秒、
  合成はモデルロード込みで56〜87秒/文。**量産時は常駐させてまとめて生成する。**
  エンジン同時起動はRAM圧迫のため避ける。
- COEIROINKは全スタイル同時配置でOOMする。各キャラ1スタイルのみ配置する。
  同一プロセスで話者切替もOOMするので1プロセス1話者（話者変更時は再起動）。
- 読み間違いは台本をひらがな化して回避。
- Irodori-TTS（irodori-cpu、ソースビルド）は単体CLIで常駐なし。
  モデルMIT・クレジット不要、同意なき声複製・なりすまし禁止。
  style=mf（既定・高速）/ v5（caption追従）。競合下実測でMF約30秒/9.8秒音声、
  v5は数分/文。メモリ約2GB、他エンジンと同時実行でOOM実績あり。
