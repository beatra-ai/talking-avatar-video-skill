# Talking Avatar Video Skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

> 👉 こちらもどうぞ [Multilingual Voiceover Skill](https://github.com/beatra-ai/multilingual-voiceover-skill)

ポートレート 1 枚と短い台本から、トーキングアバター動画を作成。Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw のどれからでもそのまま使えます。

> [!IMPORTANT]
> 生成には [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill) アカウントが必要で、クレジットを消費します。スキル自体のインストールは無料です。

| 項目 | 内容 |
| --- | --- |
| **できること** | ポートレート1枚と短い台本または音声から、解説、告知、研修、商品紹介に使えるトーキングアバター動画を作ります。 |
| **モデル** | MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4、Wan 3.0 Video、Wan 2.7、MiniMax H3、HappyHorse 1.1、Seedance 2.0 Mini、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime |
| **動作要件** | Python 3.10 以上と、`SKILL.md` を読み込めるエージェント |
| **費用** | インストールは無料。新規 Beatra アカウントには有効期限なしの初期クレジット 600 が付与されます（カード登録不要）。自動更新なしの買い切り制：Starter $9.90（17,000 クレジット・30 日間）または有効期限なしの追加パック $5（7,500 クレジット）から。課金は、その生成を明示的に依頼したとき、または価格カードを承認したときのみ実行されます。 |
| **対応エージェント** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="架空のプレゼンターのポートレート（左）と、それを元に短い英語の合成音声で動かしたトーキングアバター動画の 1 フレーム（右）。Beatra AI で生成。"></p>

*架空のプレゼンターのポートレート（左）と、それを元に短い英語の合成音声で動かしたトーキングアバター動画の 1 フレーム（右）。Beatra AI で生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`talking-avatar-video`](skills/talking-avatar-video) | [SKILL.md](skills/talking-avatar-video/SKILL.md) | 0.4.1 |

このリポジトリは [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/talking-avatar-video) から自動的に公開されています。問題の報告はそちらへお願いします。

## インストール

Beatra のリモート MCP サーバーに直接接続する場合（標準 MCP OAuth によるブラウザサインイン、または SSH／コンテナ向けの[デバイス認証](https://docs.beatra.ai/ja/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

[`skills`](https://skills.sh) CLI を使う場合：

```bash
npx skills add beatra-ai/talking-avatar-video-skill
```

Claude Code プラグインとして：

```bash
claude plugin marketplace add beatra-ai/talking-avatar-video-skill
claude plugin install talking-avatar-video@talking-avatar-video-skill
```

Codex プラグインとして：

```bash
codex plugin marketplace add beatra-ai/talking-avatar-video-skill
codex plugin add talking-avatar-video@talking-avatar-video-skill
```

GitHub Copilot CLI プラグインとして：

```bash
copilot plugin marketplace add beatra-ai/talking-avatar-video-skill
copilot plugin install talking-avatar-video@talking-avatar-video-skill
```

Gemini CLI 拡張機能として：

```bash
gemini extensions install https://github.com/beatra-ai/talking-avatar-video-skill
```

Antigravity CLI プラグインとして：

```bash
agy plugin install https://github.com/beatra-ai/talking-avatar-video-skill
```

GitHub CLI を使う場合：

```bash
gh skill install beatra-ai/talking-avatar-video-skill talking-avatar-video
```

または、このリポジトリをクローンして `skills/talking-avatar-video` を次の場所にコピーします：Claude Code は `~/.claude/skills/`、Cursor は `~/.cursor/skills/`、Codex は `~/.agents/skills/`、Windsurf は `~/.codeium/windsurf/skills/`、Cline は `~/.cline/skills/`、OpenClaw は `~/.openclaw/skills/`。

または、次の文をエージェントに貼り付けてください：

```text
https://github.com/beatra-ai/talking-avatar-video-skill から talking-avatar-video スキル（フォルダ skills/talking-avatar-video）をインストールし、その SKILL.md に従って私の Beatra アカウントに接続してください。
```

クリーン環境で動作確認済み：Antigravity CLI (2026-11-09)。

## 作例

<p align="center"><img src="assets/preview.webp" width="800" alt="架空のポートレート 1 枚と合成音声の 1 文「Hi! In thirty seconds, I&#x27;ll show you how our new planner app saves your mornings.」から作った 6 秒のトーキングアバター動画。Beatra AI で生成。"></p>

[▶ フル動画を見る（MP4）](assets/full.mp4)

*音声付きのトーキングアバター動画の全編：架空の製品プレゼンターが「Hi! In thirty seconds, I'll show you how our new planner app saves your mornings.」と話す。Beatra AI で生成。*

エージェントへの依頼例：

```text
./presenter.jpg をプレゼンターにして、カメラに向かって温かく自然な声でこのセリフを話させて：「Hi! In thirty seconds, I'll show you how our new planner app saves your mornings.」カメラは固定、表情は親しみやすく。
```

プロンプト：

```text
A friendly presenter speaks directly to camera with a warm, natural delivery: steady eye line into the lens, restrained friendly expression, subtle natural head movement and occasional blinks, relaxed shoulders. Locked-off stable camera, plain studio background stays unchanged, same face, hair and green sweater throughout.
```

## 入力と出力

| | 種類 | 形式 | 仕様 |
| --- | --- | --- | --- |
| **入力** | 画像：プレゼンターのポートレート1枚 | JPG、PNG | 1 リクエストにつき 1 枚 |
| **入力** | テキスト：読み上げる短い台本 | — | — |
| **入力** | 音声：自分で録音した音声（任意） | MP3、WAV | 2〜15 秒／1 ファイル最大 15 MB |
| **出力** | 動画：音声に合わせて話すプレゼンター動画 | MP4 | 1 リクエストにつき 1 本／最長 120 秒 |
| **出力** | 音声：台本から作ったナレーション | MP3 | — |

## 技術仕様と出力上限

2026-12-09 時点。最新の一覧：https://docs.beatra.ai/ja/docs/models

- **アップロード** — 1 ファイルあたり最大 100 MB。下記の各モデルの入力制限も適用されます
- **音声合成** — 6 モデル（MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4）／FLAC、MP3、OPUS、PCM、WAV／101 言語／サンプルレート 8、16、22.05、24、32、44.1 kHz／1 リクエストあたり最大 10000 文字
  - 言語（ISO 639 コード）：zh, yue, en, es, fr, ru, de, pt, ar, it, ja, ko, id, vi, tr, nl, uk, th, pl, ro, el, cs, fi, hi, bg, da, he, ms, fa, sk, sv, hr, fil, hu, no, sl, ca, nn, ta, af, am, as, ast, az, be, bn, bs, ceb, ckb, cy, et, fuv, gl, gu, ha, hy, ig, is, jv, ka, kam, kea, kk, km, kn, ky, lb, lg, ln, lo, lt, luo, lv, mi, mk, ml, mn, mr, mt, my, ne, nso, ny, oc, ory, pa, ps, sd, sn, sq, sr, sw, te, tg, umb, ur, uz, wo, xh, yo, zu
- **参照素材から動画** — 11 モデル（Wan 3.0 Video、Wan 2.7、MiniMax H3、HappyHorse 1.1、Seedance 2.0 Mini、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime）／480p〜4K／2〜45 秒／アスペクト比 16:9、1:1、3:4、4:3、9:16、21:9、4:5、5:4、9:21／MOV、MP4
  - 4K：Seedance 2.0、最長 15 秒
  - 45 秒：HappyWan、HappyWan Prime、最高 1080p
  - ネイティブ音声：Wan 2.7、MiniMax H3

## 得られるもの

- **ナレーションを先に整える** — 用意した音声を使うか、短い台本から聞いて確認できるナレーションを作ってから動画へ進みます。
- **伝わる演出に絞る** — 視線、表情、動き、カメラ、背景を抑え、人物と口の動きを正直に確認します。

## 活用シーン

- **商品説明** — 新しい撮影をせず、機能、キャンペーン、発売情報を短く伝えます。
- **研修とレッスン** — オンボーディング、講座の導入、社内のお知らせをコンパクトに届けます。
- **告知とSNS** — 準備したメッセージを、視聴者に向けた告知やAIプレゼンター動画にします。

## よくある質問

### 始めるために必要なものは何ですか？

鮮明なポートレート1枚と、録音した音声、または短い台本とボイスです。

### 自分で録音した音声を使えますか？

はい。2〜15秒、15 MB までの MP3 か WAV の録音で、そのままプレゼンターを動かせます。

### プレゼンター動画はどう作りますか？

顔はポートレートから動かし、口の動きは音声で付けます。

## 更新とセキュリティ

2026 年 10 月のリリース以降、このスキルに自動更新機能はありません。インストールしたファイルだけを実行し、
自動的に置き換えることはありません。更新はインストールに使ったツール（`npx skills update talking-avatar-video` または
`gh skill update talking-avatar-video`）で行ってください。詳細はスキル内の `references/updates-and-security.md` を参照してください。

## ライセンス

このリポジトリのスキルファイル（`SKILL.md`、リファレンス、スクリプト）とこの README は [MIT-0](LICENSE) で提供しています。商用を含め、自由に使用・改変・再配布でき、クレジット表記は不要です。

生成は Beatra のクラウドサービスで行われ、[Beatra 利用規約](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill)が適用されます。

## リンク

- スキルページ — https://beatra.ai/skills/talking-avatar-video?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill
- ウェブサイト — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill
- ドキュメント — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill
- コンソール — https://console.beatra.ai
- AI エージェント向け — https://beatra.ai/llms.txt （インデックス）· https://beatra.ai/llms-full.txt （全スキルを 1 ファイルに）
