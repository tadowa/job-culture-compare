# job-culture-compare

求人の文化的側面を比較・検討するための仕様・ドキュメント置き場（MVP フェーズ）。

## 公開について

このリポジトリは **Public** 前提です。個人情報・認証情報・秘密鍵・`.env` などはコミットしないでください（`.gitignore` で除外済みのものがあります）。

## ディレクトリの意味

| パス | Git に含めるか | 説明 |
|------|----------------|------|
| `.kiro/specs/`, `.kiro/steering/` | 含める | Kiro（cc-sdd）由来の **仕様・プロダクト文脈**。クローンした人も同じ仕様から読める。 |
| `.kiro/settings/` | 含める | テンプレート類（プロジェクトのドキュメント構造のひな型）。 |
| `docs/` | 含める | マーケ・要件トレースなどプロジェクト文書。 |
| `.cursor/skills/` | **含めない** | Cursor 用の Agent Skill。**機密というより「各人の Cursor 設定・ワークフロー一式」**になりやすく、かつ cc-sdd が **再生成**できるため、このリポジトリでは追跡対象外としている。 |

## Cursor で Kiro の Slash を使いたい場合

ローカルで [cc-sdd](https://github.com/gotalab/cc-sdd) の Cursor Skills を入れ直す（例）:

```bash
npx cc-sdd@latest --cursor-skills --lang ja
```

マーケティング／要件校正など **別途コピーしている Skill** は、各自の Cursor のユーザースキル（例: `~/.cursor/skills`）や、このリポジトリの `docs/` の内容を参照してください。

## 参照

- `AGENTS.md` — エージェント向けのプロジェクト指針（cc-sdd）
- `.kiro/specs/job-culture-mvp/requirements.md` — MVP 機能要件・受入・境界の正
