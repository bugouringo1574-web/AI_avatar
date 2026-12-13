# AI_avatar

声で会話できる AI アバター(無料中心の最小構成から段階的に開発)。

## 構成(Phase 1)
ブラウザ録音 → Gemini(文字起こし + 返答) → VOICEVOX(音声) → 2D アバター + 口パク

## 必要なもの
- Node.js 20 以上
- VOICEVOX(起動しておく。`http://localhost:50021`)
- Gemini API キー

## セットアップ
```bash
cp .env.example .env.local   # GEMINI_API_KEY を自分で記入
npm install
npm start
```

## 注意
- `.env.local` は絶対にコミットしない(このリポジトリは Public)。
- VOICEVOX の声を公開する場合は、キャラクターごとの利用規約とクレジット表記を確認する。

## ドキュメント
- [開発ロードマップ・設計](docs/HANDOVER.md)
