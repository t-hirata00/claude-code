# Claude（GitHub App）に書き込み権限を付与する手順

Claude Code からリポジトリへプッシュする際に `403 Resource not accessible by integration`
が出る場合、Claude の GitHub App にリポジトリへの **書き込み権限（Contents: Read and write）** が
付与されていないことが原因です。以下の手順で付与します。

---

## 1. インストール済みアプリの画面を開く

> ⚠️ **Marketplace ではありません。** Marketplace は新しくアプリを探して入れる場所で、
> すでに入っているアプリの権限設定はできません。設定するのは
> **「Installed GitHub Apps（インストール済みアプリ）」** の画面です。

ブラウザで次の URL を直接開くのが確実です。

👉 <https://github.com/settings/installations>

手動でたどる場合:

1. GitHub 右上の自分のアイコン → **Settings（設定）**
2. 左メニューの **Integrations → Applications**
3. **「Installed GitHub Apps」タブ** を開く
   （隣の「Authorized OAuth Apps」「Authorized GitHub Apps」ではない方）

---

## 2. Claude のアプリを選んで Configure

1. 一覧から名前に **「Claude」「Claude Code」「Anthropic」** を含むアプリを探す
2. 右側の **「Configure」** ボタンをクリック

---

## 3. リポジトリアクセスを付与する

**Repository access** セクションで、いずれかを設定します。

- **All repositories**（全リポジトリ）、または
- **Only select repositories** を選び、対象リポジトリ（例: `t-hirata00/claude-code`）を追加

**Permissions** に `Contents: Read and write` が含まれていることを確認します。
権限が更新された場合は GitHub から承認を求められるので承認してください。

最後に **Save** で保存します。

> 🏢 Organization のリポジトリの場合は、Organization のオーナーによる承認が
> 必要なことがあります。
> 設定先: `https://github.com/organizations/<org>/settings/installations`

---

## 一覧に「Claude」が無い場合

権限不足ではなく、**そもそもこのリポジトリにアプリが入っていない**可能性が高いです。
その場合は次の手順でインストールします。

1. Claude の GitHub App ページを開く: <https://github.com/apps/claude>
2. **Install / Configure** を押す
3. **Repository access** で対象リポジトリを選んでインストール

---

## 別経路: Claude Code on the web 側から設定する

Web セッションを使っている場合は、アプリ側からも再連携できます。

1. <https://claude.ai/code> を開く
2. **Settings（設定）→ GitHub / Integrations** で連携状態を確認
3. リポジトリが未接続なら **Connect / Add repository** で対象リポジトリを接続
4. 接続時に表示される権限リクエストを GitHub 側で承認

---

## 補足

- 認証（読み取り）自体が機能している場合、不足しているのは
  **書き込み（Contents: write）権限だけ** です。
- `403` はネットワークエラーではなく **ポリシー / 権限による拒否** のため、
  リトライや迂回はせず権限付与で解決します。
- 設定の詳細は公式ドキュメントを参照してください:
  <https://code.claude.com/docs/en/claude-code-on-the-web>

---

権限を付与し終えたら Claude に伝えてください。コミット済みの変更をそのまま再プッシュできます。
