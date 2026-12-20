# ChromeにURLとXPathを入れて自動で動かす：5パターン

DX エンジニア向け 実務ガイド（実行ツール `browser_kit` つき）

---

## 0. 前提と試験の状況

### 0-1. この資料の目的

基幹システムなど、**API がなく、画面でしか操作できない業務**を、Chrome の自動操作で動かすための方法を、5つのパターンで整理します。URL と XPath を指定して動かす方法を中心に、Claude を使う方法と、使わない方法を並べます。

### 0-2. 試験の状況（正直な記載）

| パターン | 状況 |
|---|---|
| ④ Python（Playwright）の実行ツール | **この環境で動作確認済み**。付属のテストサイトで、正常系・失敗系・許可外ホストの拒否・環境変数の未設定・dry-run・確認モード・ログの秘密マスクを確認しました。実際の Google Chrome（`--channel chrome`）と、実際の業務システムでは試していません |
| ⑤ ユーザースクリプト | スクリプトの**ロジック**を、Playwright で注入して確認済み。Tampermonkey などの拡張そのものでは試していません |
| ① Claude in Chrome、② Claude Code + Chrome、③ Playwright MCP | 公式ドキュメントとヘルプの記載に基づく説明です。**この環境では実行していません** |

### 0-3. 情報の基準日

Claude に関する記述は、**2026年12月20日時点の Anthropic 公式ドキュメント／ヘルプ**（Claude Code の Chrome 連携、Claude in Chrome のヘルプ）に基づきます。Playwright MCP は、Microsoft が公開する公式パッケージ（`@playwright/mcp`）に関する、公開情報の範囲で記載しています。仕様は更新されるため、実装の前に最新情報をご確認ください。

---

## 1. 5パターンの比較

| # | パターン | URL・XPath の入れ方 | 必要なもの | 再現の確実性 | 無人の定期実行 | 向く用途 |
|---|---|---|---|---|---|---|
| ① | **Claude in Chrome**（拡張） | 指示文にURLを書き、XPathも文中で指定 | Chrome、拡張、Claude アカウント | △ Claude が解釈する | ○ 拡張のスケジュール機能 | 人が見守れる軽い定型作業、調査 |
| ② | **Claude Code + Chrome** | 指示文にURLとXPath。結果をファイルに保存 | Claude Code、拡張、`/login` の認証 | △ | △ 対話セッション中心 | 開発しながらの確認、データ抽出 |
| ③ | **Playwright MCP + Claude Code** | URLは道具で指定。要素は画面の構造（スナップショット）から選ぶ | Node.js、Claude Code | △〜○ | ○ 構成次第 | 画面が変わりやすい作業、探索的な操作 |
| ④ | **Python（Playwright）+ YAML** | **YAML に URL と XPath を書く** | Python、Playwright | **◎ 決定的** | ◎ cron などで可能 | **基幹の定型の画面操作の再現（本命）** |
| ⑤ | **Chrome だけで完結**（DevTools、ユーザースクリプト） | スクリプトに URL パターンと XPath を書く | Chrome、ユーザースクリプト拡張 | ○ | × Chrome を開いている間のみ | 個人の小さな自動化、XPath の確認 |

### 1-1. 選び方

| 状況 | 第一候補 |
|---|---|
| 毎回同じ操作を、確実に再現したい（基幹の定型作業） | ④ |
| 画面が頻繁に変わる、ルールが書き切れない | ③（または①②） |
| 人が見ながら、手早く試したい | ① |
| 開発中のサイトを、確認しながら動かしたい | ② |
| ブラウザ内で完結する、小さな補助 | ⑤ |

### 1-2. 本資料の推奨

**確実な再現が必要な基幹の画面操作は、④ を中核にします。** Claude（①②③）は、**XPath を探す・YAML の下書きを作る・失敗の原因を調べる**といった補助に使うと、確実性と柔軟性を両立できます（第8章）。

---

## 2. 共通の前提：許可・安全

### 2-1. 始める前に決めること

| 項目 | 内容 |
|---|---|
| 許可 | 対象システムの管理者の許可を得ているか。利用規約・社内規程に反しないか |
| 範囲 | 触れてよい URL（ホスト）と、操作の範囲 |
| 変更の有無 | 読み取りだけか、登録・更新・削除を伴うか |
| 認証 | ID・パスワード・2段階認証の扱い（**自動で突破しません**） |
| 失敗時 | 止める・通知する・人に戻す |

### 2-2. 安全の原則

| 原則 | 内容 |
|---|---|
| 秘密情報をファイルに書かない | パスワードは環境変数や秘密管理で渡します（`browser_kit` は `${ENV:名前}` に対応し、ログには `***` と出します） |
| 変更を伴う操作は、承認を挟む | `--dry-run`（存在確認のみ）と `--confirm`（毎回確認）を使います |
| 移動先を限定する | `allowed_hosts` で、許可したホスト以外への移動を拒否します |
| 2段階認証・CAPTCHA を回避しない | 人が行うか、別の認証方式を検討します。回避する手段（検知の回避など）は、使いません |
| ページ内の指示に従わない（AI を使う場合） | Web ページには、AI への指示が隠されていることがあります。公式も、機密性の高い作業には使わない、慎重に監督する、と案内しています |
| 本番の前に検証環境で | 画面の変更・負荷・二重登録の影響を、検証環境で確認します |

---

## 3. パターン① Claude in Chrome（拡張）

### 3-1. 概要

Chrome のサイドパネルから、Claude が、開いているページを読み、クリック・入力・移動・フォーム入力を行います（公式ヘルプの記載）。

### 3-2. 準備

1. Chrome ウェブストアで「Claude in Chrome」を追加し、Claude アカウントでサインインします。
2. 拡張をピン留めし、必要な権限を許可します。
3. 対応は Chrome です。**他の Chromium 系ブラウザやモバイルは、サポート外**と案内されています。

### 3-3. 動かし方

| 項目 | 内容 |
|---|---|
| 入力 | サイドパネルに、URL と手順を書きます |
| 計画の承認 | Claude が、アクセスするサイトと進め方の**計画を作り、承認を求めます** |
| 権限 | 「この操作のみ許可」、「このサイトで常に許可」などを選べます。**常に許可でも、ファイルのダウンロード・機微な情報の入力・認可の付与の前には、確認を求められます** |
| 再利用 | うまくいった指示を**ショートカット**として保存し、`/` で呼び出せます |
| 定期実行 | ショートカットを、**時計アイコンからスケジュール**できます |

### 3-4. URL と XPath の入れ方（指示文のテンプレ）

```text
次の手順で、Chrome を操作してください。変更を伴う操作の前には、必ず私に確認してください。

1. 〇〇のURLを開く：https://example.com/login
2. ログイン画面で、次の要素を使う
   - ユーザー入力欄：XPath  //input[@id='user']
   - ログインボタン：XPath  //button[@id='login']
   （ID・パスワードは、私が入力します）
3. ログイン後、受注一覧の表（XPath  //table[@id='orders']）を読み取り、
   注文番号・金額・状態の一覧を、表で報告してください
4. 一致する要素が複数あった場合は、操作せずに私に確認してください
```

### 3-5. 注意

- XPath は、**Claude が解釈して要素を特定する**ための手がかりです。厳密に XPath だけで動かす保証はありません。厳密さが必要な場合は、④ を使います。
- 公式は、信頼できるサイトから始めること、機微な作業は確認を挟むこと、異常な動きがあれば止めることを推奨しています。

---

## 4. パターン② Claude Code + Chrome

### 4-1. 概要

Claude Code が、Claude in Chrome 拡張と連携して、ターミナルや VS Code から、ブラウザを操作します（ベータ）。データの抽出、フォーム入力、複数サイトにまたがる作業、操作の GIF 記録ができます（公式ドキュメント）。

### 4-2. 前提（公式ドキュメントの記載）

| 項目 | 内容 |
|---|---|
| ブラウザ | Google Chrome または Microsoft Edge |
| 拡張 | Claude in Chrome（バージョン 1.0.36 以降） |
| Claude Code | 最新版を推奨 |
| 認証 | `/login` でのサインインが必要。**API キーや `claude setup-token` の長期トークンで認証している場合、Chrome 連携は無効になります** |
| 非対応 | WSL、Amazon Bedrock・Google Cloud・Microsoft Foundry などの第三者プロバイダー経由 |

### 4-3. 動かし方

```bash
claude --chrome          # Chrome 連携つきで起動（または、起動後に /chrome）
```

`/chrome` で、接続の状態の確認、権限の管理、拡張の再接続ができます。「Enabled by default」で、毎回のフラグを省略できます。

### 4-4. URL と XPath の入れ方

```text
https://example.com/orders を開き、表（XPath  //table[@id='orders']）の全行を
orders.csv に保存してください。保存の前に、行数を報告してください。
一致する要素が複数ある場合や、見つからない場合は、操作せずに報告してください。
```

### 4-5. 注意

- 対話セッションでの利用が中心です。**無人の夜間実行に使えるかは、本資料では確認していません**（公式で確認してください）。無人実行は、④ を推奨します。
- 拡張のサービスワーカーが長時間のセッションで停止し、接続が切れることがあります。`/chrome` →「Reconnect extension」で再接続します。

---

## 5. パターン③ Playwright MCP + Claude Code

### 5-1. 概要

Microsoft が公開している Playwright の MCP サーバー（`@playwright/mcp`）を、Claude Code につなぎ、Claude が自然な言葉で実ブラウザを操作します。

### 5-2. 準備

```bash
claude mcp add playwright npx @playwright/mcp@latest
# チーム共有（.mcp.json に保存）：  claude mcp add --scope project playwright npx @playwright/mcp@latest
```

| 項目 | 内容 |
|---|---|
| 前提 | Node.js |
| 主な道具 | `browser_navigate`（URLを開く）、`browser_snapshot`（画面の構造を取得）、`browser_click`、`browser_type`、`browser_select_option`、`browser_wait_for`、スクリーンショットなど |
| 主なオプション（公開情報） | `--headless`、`--isolated`（ログイン状態を保存しない独立セッション）、`--extension`（既存のブラウザタブに接続）、`--config`（設定ファイル）、`--user-data-dir` |
| バージョン | 共有・CI では、バージョンを固定します（ベータ版の更新による、断続的な不具合を避けるため） |

オプションの最新の一覧は、公式リポジトリ（microsoft/playwright-mcp）でご確認ください。

### 5-3. URL と XPath の入れ方

URL は、`browser_navigate` で指定します。要素は、**画面の構造（スナップショット）から Claude が選びます**。XPath を直接渡す標準の道具は、私が確認できた範囲では見当たりません。

```text
Playwright の道具で https://example.com/orders を開き、画面のスナップショットを取得してください。
表（XPath  //table[@id='orders']  に相当する要素）の内容を読み取り、一覧で報告してください。
操作の前に、これから行う内容を私に確認してください。
```

### 5-4. 注意

- 実行ごとに、Claude が要素を選び直すため、**④ ほどの再現性はありません**。
- アクセス検知を回避する目的の「ステルス」系のサーバーなどは、使用しません（規約・安全の観点）。
- 無人で使う場合は、ブラウザのプロファイルの取り扱い（ログイン状態の保存）に注意します。

---

## 6. パターン④ Python（Playwright）+ YAML　【本命・動作確認済み】

### 6-1. 概要

**URL と XPath を YAML に書く**だけで、Chrome を自動操作する実行ツール（`run_steps.py`）です。Claude を使わないため、**同じ入力なら、同じ動き**になります。

### 6-2. セットアップと実行

```bash
pip install playwright pyyaml
python -m playwright install chromium        # 同梱の Chromium を使う場合

# 練習用のテストサイトを起動（別の端末）
cd test_site && python -m http.server 8765 --bind 127.0.0.1

# 認証情報は、環境変数で渡す
export DEMO_USER=demo DEMO_PASS=secret
python run_steps.py examples/steps_sample.yaml                              # 実行
python run_steps.py examples/steps_sample.yaml --channel chrome --headed    # 実際の Chrome を画面つきで
python run_steps.py examples/steps_dry.yaml --dry-run                       # 操作せず、XPath の存在だけ確認
python run_steps.py examples/steps_sample.yaml --confirm                    # 変更を伴う操作の前に、毎回確認
```

### 6-3. YAML の書き方

```yaml
base_url: http://127.0.0.1:8765
allowed_hosts: ["127.0.0.1"]       # ここに無いホストへの移動は拒否
timeout_ms: 8000
output_dir: out

steps:
  - {id: open_login,  action: goto,   url: /login.html}
  - {id: input_user,  action: fill,   xpath: "//input[@id='user']", value: "${ENV:DEMO_USER}"}
  - {id: input_pass,  action: fill,   xpath: "//input[@id='pass']", value: "${ENV:DEMO_PASS}"}
  - {id: click_login, action: click,  xpath: "//button[@id='login']"}
  - {id: check_login, action: assert_text, xpath: "//div[@id='msg']", contains: "ようこそ"}
  - {id: save_table,  action: extract_table, xpath: "//table[@id='orders']", save_csv: orders.csv}
```

主な action：`goto`、`fill`、`click`、`press`、`select`、`check`、`wait_for`、`get_text`、`get_attr`、`assert_text`、`assert_count`、`extract_table`、`extract_list`、`screenshot`、`sleep`。共通の項目として、`retries`（再試行）、`continue_on_error`、`first`／`nth`（複数一致のとき）があります。

### 6-4. 動作確認の結果（この環境）

| 試験 | 結果 |
|---|---|
| 正常系（ログイン → 一覧取得 → 出荷登録、17ステップ） | 全ステップ成功。表をCSVに保存（Excelで開ける形式）、画面を保存 |
| 存在しない XPath を指定 | 該当ステップで失敗し、**終了コード1**、失敗画面の画像を保存。以降のステップは実行せず |
| 許可外のホストへの移動 | 拒否（`allowed_hosts`） |
| 環境変数が未設定 | 該当ステップで、分かりやすいエラーを出して停止 |
| `--dry-run` | 操作をスキップし、XPath が1件だけ見つかることを確認 |
| `--confirm` で拒否（n） | 操作せずに停止 |
| ログ | パスワードの文字列が、ログに出ないこと（`***`）を確認 |

### 6-5. 設計上の工夫

| 工夫 | 内容 |
|---|---|
| XPath は1件一致が基本 | 複数に一致すると、誤った要素を操作しないよう、エラーにします |
| 失敗時の証拠 | 失敗した画面のスクリーンショットと、JSON の実行ログを保存します |
| 終了コード | 成功は0、失敗は1。cron やジョブ基盤から、成否を判定できます |
| 安全装置 | `allowed_hosts`、`--dry-run`、`--confirm`、秘密情報のマスク |
| ログイン状態の保持 | `user_data_dir` を指定すると、プロファイルを保持できます（**取り扱いに注意**。権限を限定し、共有しないでください） |

### 6-6. Claude から安全に実行させる（スキル）

`claude_skill/browser-steps/SKILL.md` は、Claude Code から、このツールを**決まった手順**で実行させるための雛形です。`--dry-run` → 人の承認 → 実行、の順を定め、XPath の修正は「提案」にとどめます（`disable-model-invocation: true` で、人が呼んだときだけ動きます）。

### 6-7. 無人の定期実行

```bash
# cron の例（毎朝 7:00）。認証情報は、秘密管理から環境変数として渡す
0 7 * * * cd /opt/browser_kit && python run_steps.py steps/daily.yaml >> /var/log/browser_kit.log 2>&1
```

終了コードが1の場合に、通知（メール・チャット）を送る設定を併用します。

### 6-8. 限界

- iframe とシャドウ DOM の中の要素は、直接指定できません（別の指定が必要です）。
- 2段階認証・CAPTCHA は、自動で突破しません。
- 画面が変わると、XPath が壊れます。第9章の点検で、早く気づく運用にします。

---

## 7. パターン⑤ Chrome だけで完結

### 7-1. DevTools で XPath を確認する（すべてのパターンの下準備）

| 方法 | 手順 |
|---|---|
| 要素から XPath を得る | DevTools の「Elements」で要素を右クリック →「Copy」→「Copy XPath」 |
| XPath を試す | DevTools の「Console」で `$x("//button[@id='login']")`。結果の件数と要素が確認できます |
| 件数を確認 | `$x("//table[@id='orders']//tr").length` |

「Copy XPath」は、絶対パス（`/html/body/div[3]/...`）になることがあり、画面の変更に弱いです。**id・data 属性・表示文字を使った、相対的な XPath に書き直します**（第8章）。

### 7-2. ユーザースクリプトで自動実行する

`xpath_autorun.user.js` は、Tampermonkey などのユーザースクリプト管理拡張で使うスクリプトです。**URL パターンに一致したページを開くと、XPath の操作を順に自動で行います。**

| 設定 | 内容 |
|---|---|
| `@match` | 対象の URL（広すぎる範囲にしない） |
| `RULES` | `urlPattern`（URL の正規表現）と、`steps`（`fill`・`click`・`select`・`check`・`wait`・`text`） |
| `DRY_RUN` | `true` で、操作せず、XPath の存在だけを確認 |
| 待ち時間 | 要素が現れるまで、最大8秒ポーリング |
| 安全 | XPath が複数に一致した場合は、停止します |

```javascript
const RULES = [{
  urlPattern: '^https://example\\.com/login',
  steps: [
    { action: 'fill',  xpath: "//input[@id='user']", value: 'demo' },
    { action: 'click', xpath: "//button[@id='login']" },
  ],
}];
```

### 7-3. 動作確認

テストサイトで、`DRY_RUN`（操作なし・XPath の存在確認のみ）と、実行（ログイン成功の表示まで）の両方を確認しました。ただし、**Playwright でスクリプトを注入した確認**であり、拡張機能そのものでは試していません。

### 7-4. 注意

- ユーザースクリプトは、**そのブラウザで、そのページを開いている間だけ**動きます。無人の定期実行には向きません。
- パスワードなどの秘密情報は、スクリプトに書かないでください。
- Chrome の拡張機能の仕様変更により、ユーザースクリプトの許可設定が必要になる場合があります。お使いの拡張の案内に従ってください。

---

## 8. XPath の書き方：壊れにくくするコツ

### 8-1. 良い例と避ける例

| 良い例 | 理由 |
|---|---|
| `//button[@id='login']` | id は変わりにくい |
| `//*[@data-testid='submit']` | 試験用の属性は、画面の見た目の変更に強い |
| `//label[normalize-space()='ユーザー']/following::input[1]` | 表示文字を手がかりにする |
| `//td[normalize-space()='A-001']/following-sibling::td[2]` | 表の行を、キー（注文番号）で特定する |
| `//table[@id='orders']//tbody/tr` | 表の範囲を、id で限定する |

| 避ける例 | 理由 |
|---|---|
| `/html/body/div[3]/div[2]/form/input[1]` | 画面の構造が少し変わるだけで、壊れる |
| `//div[5]`、`//input[2]` | 位置への依存 |
| `//*[contains(text(),'確認')]` | 同じ文字の要素が複数あり、誤操作の恐れ |

### 8-2. 手順

1. DevTools の Console で、`$x("…")` の件数が **1件**になるまで絞る。
2. 表示文字・id・属性など、**変わりにくい手がかり**を選ぶ。
3. YAML に書き、`--dry-run` で再確認する。
4. 画面が更新されたら、点検（第9章）で、早く気づく。

### 8-3. Claude を使った XPath の調査

①②③ のいずれかで、次のように依頼すると、XPath の候補を効率よく得られます。

```text
この画面（URL：〇〇）で、次の要素の XPath の候補を、壊れにくい順に3つずつ出してください。
- ユーザー入力欄　- ログインボタン　- 受注一覧の表
条件：絶対パスは使わず、id・属性・表示文字を手がかりにする。
各候補が、画面上で1件だけ一致することを確認し、一致件数も報告してください。
```

得られた候補は、必ず `$x()` と `--dry-run` で、人が確認してから、YAML に反映します。

---

## 9. 基幹システムの再現への当てはめ

### 9-1. 優先順位

| 順 | 手段 | 理由 |
|---|---|---|
| 1 | API・データベース・MCP（前の資料のプラン③④） | 画面より安定し、速く、検証しやすい |
| 2 | **④ Python（Playwright）+ YAML** | 画面操作しかない場合の、確実な再現 |
| 3 | ①②③（Claude による画面操作） | 例外が多い・画面が変わりやすい作業の補助 |
| 4 | ⑤ | 個人の補助 |

### 9-2. 画面の変更に気づく点検

| 項目 | 内容 |
|---|---|
| 毎日の点検 | 本番の前に、`--dry-run`（読み取りのみ）で、主な XPath が1件ずつ見つかるかを確認する |
| 失敗の通知 | 終了コード1で、担当者に通知し、失敗画面の画像を添える |
| 画面の変更の連絡 | システム側の変更予定を、事前に共有してもらう |

### 9-3. 等価性テスト

現行の自動動作（または手作業）と、画面操作の結果を比べます（前の資料の第9章と同じ考え方）。**出力（取得したデータ）・副作用（登録された件数）・エラー時の動作・再実行（二重登録されないか）**を比べ、並行稼働で差分を確認してから切り替えます。

### 9-4. 二重登録の防止

画面操作は、再実行すると**二重登録**になる恐れがあります。登録の前に「すでに登録済みか」を、画面（検索）で確認するステップを入れ、**冪等**にします。

---

## 10. チェックリストと NG

### 10-1. 導入前

- [ ] 管理者の許可・規約・社内規程を確認しました
- [ ] 触れてよいホストと、操作の範囲を決めました
- [ ] 認証情報は、ファイルに書かず、環境変数・秘密管理で渡します
- [ ] 2段階認証・CAPTCHA の扱いを決めました（自動で突破しません）
- [ ] 変更を伴う操作は、承認（`--confirm` またはスキルの手順）を挟みます
- [ ] 検証環境で、`--dry-run` → 通常実行の順に試しました
- [ ] 失敗時の通知と、再実行の手順を決めました
- [ ] 二重登録を防ぐ確認を入れました

### 10-2. NG

| NG | 代わりに |
|---|---|
| 絶対パスの XPath を使う | id・属性・表示文字の、相対的な XPath |
| 複数一致のまま `first` で押し切る | 一致が1件になるまで、XPath を絞る |
| パスワードを YAML やスクリプトに書く | `${ENV:名前}` で渡す |
| 本番で、いきなり変更を伴う操作を行う | `--dry-run` と検証環境から |
| 失敗しても、気づかない | 終了コードと通知、画面の画像 |
| CAPTCHA・検知を回避する工夫をする | 人が行う、または API・別の認証方式を検討する |

---

## 11. 付属物と参考情報

### 11-1. 付属の `browser_kit`

| ファイル | 内容 |
|---|---|
| `run_steps.py` | 実行ツール |
| `examples/` | 正常・失敗・許可外ホスト・dry-run の例 |
| `test_site/` | 練習用のテストサイト |
| `xpath_autorun.user.js`、`test_userscript.py` | パターン⑤のスクリプトと確認 |
| `claude_skill/browser-steps/SKILL.md` | Claude Code から安全に実行させるスキル |
| `README.md` | 使い方 |

### 11-2. 公式情報（2026年12月確認）

| 内容 | URL |
|---|---|
| Claude Code の Chrome 連携 | https://code.claude.com/docs/en/chrome |
| Claude in Chrome：はじめに | https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome |
| Claude in Chrome：権限のガイド | https://support.claude.com/en/articles/12902446-claude-in-chrome-permissions-guide |
| Claude in Chrome：安全に使う | https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely |
| Claude Code の MCP | https://code.claude.com/docs/en/mcp |
| Playwright MCP（公式リポジトリ） | https://github.com/microsoft/playwright-mcp |

### 11-3. 本資料の位置づけ

- 比較表の評価（◎○△）、選び方、推奨構成、XPath のコツ、点検の運用は、公式の記載ではなく、**本資料の提案**です。
- ①②③ の手順は、公式の記載に基づく説明で、**この環境では実行していません**。画面や仕様が更新されている場合があります。
- Playwright MCP のオプションの一覧は、公開情報の範囲です。最新は公式リポジトリでご確認ください。
- 本資料のツールは、テストサイトでの動作確認です。実際の業務システムでは、必ず検証環境で試してから使ってください。
