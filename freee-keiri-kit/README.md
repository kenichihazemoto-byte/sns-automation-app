# freee経理キット（Claude Code × freee MCP）

ハゼモト建設／あかねパートナーズの経理を、盛坪さんが **Claude Code に頼むだけで自走できる** ようにするための一式です。

## 中身
| ファイル | 内容 |
|---|---|
| `CLAUDE.md` | Claude が常に守るルール（承認制・どっと原価が正・2社の取り違え防止 など） |
| `.claude/skills/filebox-shori` | ファイルボックスの証憑 → 紐付け／新規登録／重複検出 |
| `.claude/skills/dotgenka-shogo` | どっと原価 ⇔ freee 照合（どっと原価を正としてfreeeを修正） |
| `.claude/skills/nyukin-keshikomi` | 入金 ⇔ 請求書（売掛金）の消込、請求書の売掛登録 |
| `.claude/skills/ayamari-zesei` | 自動登録の誤り 9項目チェックと是正 |
| `.claude/skills/getsuji-shime` | 月次締めチェック・代表向け工事別レポート |
| `.claude/skills/akane-kessan` | あかねパートナーズの正常化・決算準備 |
| `prompts/盛坪さん用_プロンプト集.md` | コピペで使う頼み方 |
| `docs/資料分析_freeeMCP×Claude_応用.md` | 講演資料の分析と当社への応用 |
| `docs/akane_現状診断_20261129.md` | あかねパートナーズの freee 診断結果 |
| `docs/動画マニュアル_台本.md` | 画面録画マニュアルの台本（全5話） |
| `inbox/` `outbox/` | 入力データ置き場／Claude の作業記録 |

## 使い始め方
※ 盛坪さん・田中さんの Claude Code は、すでに freee に接続済みです（追加の設定は不要）。
1. このフォルダ `freee-keiri-kit` を PC の分かりやすい場所に置く
2. このフォルダで Claude Code を開く
3. 最初に「今どの事業所？」と聞き、作業する事業所（ハゼモト建設／あかねパートナーズ）を確認する
4. `prompts/盛坪さん用_プロンプト集.md` の例文をコピーし、【 】だけ書き換えて貼る

## 日常の流れ
```
毎日   ファイルボックス処理（プロンプト①）
週1    どっと原価照合（プロンプト②）
随時   請求書を出したら売掛登録（④）／入金が来たら消込（③）
毎月5日  誤りチェック（⑤）
毎月10日 月次締め＋代表レポート（⑥）
```
