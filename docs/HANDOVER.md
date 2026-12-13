# AI_avatar 設計・ロードマップ(改訂版)

`character-talk` の引き継ぎ書(`NEXT_GEN_AVATAR_HANDOVER.md`)をもとに、レビューを反映して再構成したものです。

- リポジトリ: `~/Documents/AI_avatar`(GitHub は **Public**)
- 進め方: ハンズオンで 1 ステップずつ。各ステップで動作確認してから次へ進む。

> [!NOTE]
> モデル名・API 仕様・遅延の数値は変わりやすい/目安です。実装時に必ず最新の公式ドキュメントで確認すること。

---

## 1. 方針(Phase 1)

無料中心の最小構成で始める。

| 役割 | 採用 | 備考 |
|---|---|---|
| 録音 | ブラウザ MediaRecorder / AudioWorklet | Chrome 前提 |
| 文字起こし + 返答 | Gemini(API キーはサーバー側のみ) | 無料枠の範囲を確認 |
| 音声 | VOICEVOX(ローカル) | 無料。利用規約・クレジット確認 |
| 見た目 | 2D 透過 PNG + 口パク | `character-talk` の素材を流用 |

### 構成A/B の比較(欠点も含む)
| 項目 | A: Gemini Live | B: STT→LLM→TTS(今回) |
|---|---|---|
| 遅延(目安) | 小さい | やや大きい |
| 日本語認識 | 誤認識が出やすい | 言語固定しやすい |
| 声のオリジナル性 | 低い | 高い |
| コスト | 1 サービス | 複数サービス(今回は無料構成) |
| 障害点 | 少ない | 多い(各 API の失敗処理が必要) |
| 実装難度(割り込み等) | 低 | 高 |

---

## 2. 引き継ぐ技術ノウハウ(要点)
**音声入力**
- Chrome の `GainNode(0)` は無音最適化で音が消えるので使わない。`AudioWorklet` を使う。
- 48kHz→16kHz 変換でサンプルを間引かない。`new AudioContext({ sampleRate: 16000 })` を優先し、フォールバックは連続位相+線形補間。
- 発話後の無音を長く送らない(他言語の幻覚出力の原因)。前 320ms バッファ+語尾 250〜300ms のみ送る。
- Mac では iPhone 連係マイクを誤選択しがち。マイク選択 UI を用意する。

**Gemini(Live API を使う場合)**
- `toolResponse` の `scheduling: "SILENT"` は `response` の外(トップレベル)に置く。
- サーバー自動 VAD 任せにせず、クライアントで状態遷移を持つ。
- 日本語固定は `systemInstruction` 冒頭で強く指定する。

**キャラ設計**
- 短い相槌縛りにしない。25〜45 文字目安で、相手の語を 1 つ拾う。
- 頻度と Few-shot(例文 5 個以上)で指定する。
- ポーズ・効果線・感情をキャラ設定と連動させる。
- 透過 PNG は外側のみ透過し、白目などの内部の白を抜かない。

---

## 3. ロードマップ(完了条件つき)

### Phase 1: 最小の会話ループ
| Step | 内容 | 完了条件 |
|---|---|---|
| 0 | 土台(.gitignore / .env.example / README / docs) | GitHub に push 済み |
| 1 | Node サーバー+画面の雛形 | `localhost:3000` に画面が出る |
| 2 | マイク録音→日本語文字起こし | 話した内容が画面に出る |
| 3 | LLM 返答+`character.md` の人格 | テキストで会話が成立 |
| 4 | VOICEVOX で音声再生 | 返答が声で出る |
| 5 | アバター表示+口パク | 声に合わせて口が動く |

### Phase 2: 表現力
- 返答に `{speech, emotion, pose, effect}` の構造化出力を使い、ポーズ・効果線を同期。
- 母音リップシンク。

### Phase 3: 記憶・モード
- `characters/<name>/memory.json`(Git 管理外)に要約を保存。削除・編集 UI を用意。
- 会話モード切替。個人情報は LLM に送られる前提で扱う。

### Phase 4: 発展
- AI VAD(Silero)、半二重/割り込み切替、画面共有・カメラ、Web 検索。

### Phase 5: Live2D / VRM、2 体目のキャラ

---

## 4. 品質基準(目安)
- 日本語の誤認識: 主観で 10 回中 9 回以上正しい(Step 2 時点)。
- 発話終了から音声再生開始まで: 3 秒以内(Phase 1)。
- API 失敗時: 画面にエラーを表示し、落ちない。

## 5. セキュリティ
- `.env.local` はコミットしない(`.gitignore` 済み)。キーをブラウザ側コードへ渡さない。
- `memory.json` は Git 管理外。Public のため、私的な内容や素材の権利に注意。
- Mac で npm キャッシュ権限エラーが出たら `npm --cache /tmp/npm-cache-avatar install`。

## 6. 予定フォルダ構成
```text
AI_avatar/
├── server/index.mjs
├── characters/<name>/{character.md, voice.json, assets/}
├── public/{index.html, style.css, js/}
├── docs/HANDOVER.md
├── .env.example
└── package.json
```
