# review-session

PR や Git 差分の共同レビューを、全体像の理解、全変更の認識と論点の確定、根拠に基づく判断の順に進めるためのスキルです。詳しい手順は [SKILL.md](SKILL.md) を参照してください。

## レビューの進め方

1. **全体像の理解：** AI が全差分を分析し、変更目的・前後の動作・影響範囲を示してグループ（G）にまとめます。
2. **全変更の認識と論点の確定：** AI が各グループの変更単位を一覧化し、提示前に必要な事実を可能な限り調査します。変更単位ごとに概要と根拠を示し、人間が見なくてよいと言えるかを判定します。言えない場合は、判断事項や未確認事項を論点候補（R）として示します。読み手が一つの変更単位を確認してから次へ進み、最後に論点一覧を確定します。
3. **調査と判断：** 確定した論点を一つずつ扱います。事前調査の結果を再利用し、不足する証拠だけを追加で調べ、読み手が判断します。

全変更の認識は必須ですが、実コードの精読は任意です。見なくてよいと判定した変更も、概要・根拠・実差分の参照先を示します。読み手が概要と根拠を認識し異論がなければ、その変更単位の確認は完了です。個別実装の承認を求めることはありません。

判定基準は [DevelopersIO のトリアージ型 PR レビューの記事](https://dev.classmethod.jp/articles/pr-review-judgment-left-after-ai/) に基づきます。実行済みの CI 証跡、全数確認、一次資料、コード構造から確認できる事実を根拠とし、推測だけでは省略しません。事実を確認できても、許容するかを人間が決める必要があれば論点に残します。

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
