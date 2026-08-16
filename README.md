# CEOと従業員の給与格差

欧米および日本を含む主要6カ国(日・米・英・仏・独・加)における、CEOと一般従業員の給与格差を可視化する静的サイトです。外部ライブラリ・ビルド不要の `index.html` 1ファイルで構成され、そのまま GitHub Pages で公開できます。

## コンテンツ

- **ワッフル図(ヒーロー)** — 「1マス = 働き手1人分の年収」で各国CEOの報酬を体感(国タブで切替)
- **国別比較** — 各国の代表的調査による格差倍率(米312倍 〜 独42倍)
- **換算** — 働き手の年収1年分をCEOが稼ぐのにかかる日数
- **推移** — 米国のCEO対労働者報酬倍率、1965〜2024年(EPI)
- **水準** — 日米英独仏の大企業CEO総報酬中央値(WTW)
- **日本の現在地** — 役員報酬1億円以上の開示状況ほか
- **データと注記** — 全数値の出典表と手法の注意点

## 主なデータ出典

| 国 | 調査 |
|---|---|
| 米国 | AFL-CIO Executive Paywatch / Economic Policy Institute |
| 英国 | High Pay Centre |
| フランス | Oxfam France |
| ドイツ | DSW / ミュンヘン工科大学(TUM) |
| カナダ | CCPA |
| 日本 | WTW「日米欧CEO報酬比較」/ 東京商工リサーチ / 東洋経済オンライン |

調査ごとに「CEOの範囲」「比較相手(全国の労働者か自社従業員か)」「株式報酬の評価方法」が異なるため、倍率の横並びは目安です(詳細はページ内の注記を参照)。日本の倍率(約47倍)のみ、WTWと東京商工リサーチの数値を組み合わせた本サイトの試算値です。

## GitHub Pages での公開手順

```bash
# 1. GitHubにリポジトリを作成してプッシュ
gh repo create kklab-ceo-salary --public --source=. --push

# 2. GitHub Pages を有効化(mainブランチのルートを配信)
gh api -X POST repos/{owner}/kklab-ceo-salary/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

または Web UI から: リポジトリの **Settings → Pages → Build and deployment** で
Source を「Deploy from a branch」、Branch を `main` / `/ (root)` に設定。

公開URL: `https://<ユーザー名>.github.io/kklab-ceo-salary/`

## 更新

`index.html` 冒頭の `<script>` 内にあるデータ配列(`COUNTRIES` / `EPI` / `PAY`)を書き換えれば、チャートに反映されます。あわせて「データと注記」セクションの表と最終更新日も更新してください。

## 制作について

このサイトは、Anthropic の AI モデル **Claude Fable 5**([Claude Code](https://claude.com/claude-code))を使って作成しました。データ収集(各国調査の検索・確認)、デザイン、実装、GitHub Pages への公開までを Claude Fable 5 が行っています。

最終更新: 2026年8月16日
