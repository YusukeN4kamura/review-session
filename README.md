# review-session

PR や Git 差分の共同レビューを、全体像の理解、差分と論点の確認、根拠に基づく判断の順に進めるためのスキルです。詳しい手順は [SKILL.md](SKILL.md) を参照してください。

## インストール

Codex で `$skill-installer` を使い、このリポジトリのルートをスキルとしてインストールできます。たとえば、Codex に次のように依頼します。

> $skill-installer で YusukeN4kamura/review-session のルート（path は `.`、スキル名は `review-session`）をインストールして。

インストーラーを直接実行する場合の例：

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo YusukeN4kamura/review-session --path . --name review-session
```

`--name` は、ルートの `.` からスキル名を推測できないために必要です。インストール済みの場合、同名のディレクトリを上書きせず停止します。別の場所にも同名のスキルがある場合、Codex に複数表示されることがあります。

Git を使い、個人用スキルのディレクトリに配置することもできます。

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/YusukeN4kamura/review-session.git "$HOME/.agents/skills/review-session"
```

既に同じ場所にディレクトリがある場合は、内容を確認してから対応してください。スキルが表示されない場合は Codex を再起動してください。

## 使い方

Codex に `$review-session` を指定して、レビューしたい PR の URL や比較対象を伝えます。

```text
$review-session この PR を一緒にレビューしたい: <PR の URL>
```

使用できる場合は `explain-diff`、`visual-recap`、`investigate-codebase` などの補助スキルも活用します。これらは同梱されておらず、利用できない場合は `SKILL.md` の代替手順で進めます。

## 更新

Git でクローンした場合は、そのディレクトリの変更状況を確認したうえで `git pull --ff-only` を実行できます。スキルインストーラーで導入した場合は自動更新されません。更新時は既存のスキルを確認・退避したうえで、改めてインストールしてください。
