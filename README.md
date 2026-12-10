# review-session

PR や Git 差分の共同レビューを、全体像の理解、全変更の認識と論点の確定・判断、未決着の論点の調査・判断の順に進めるためのスキルです。詳しい手順は [SKILL.md](SKILL.md) を参照してください。

## レビューの進め方

1. **全体像の理解：** 代表的な操作を変更前後で追い、条件を一つ変えると結果がどう変わるかを図や表で示します。影響を受ける利用先と根拠をたどり、次に確かめたい判断から変更グループ（G）を選べます。
2. **全変更の認識と論点の確定：** AI が各グループの変更単位を一覧化し、提示前に必要な事実を可能な限り調査します。変更単位ごとに概要と根拠を示し、人間が見なくてよいと言えるかを判定します。言えない場合は、判断事項や未確認事項を論点候補（R）として示します。読み手が一つの変更単位を確認してから次へ進みます。その場で許容・指摘・修正方針などが決まった論点は判断済みとし、最後に未決着の論点一覧を確定します。
3. **未決着の論点の調査と判断：** 未決着の論点だけを一つずつ扱います。事前調査の結果を再利用し、不足する証拠だけを追加で調べ、読み手が判断します。未決着の論点がなければ、この段階を省略して終了確認へ進みます。

全変更の認識は必須ですが、実コードの精読は任意です。見なくてよいと判定した変更も、概要・根拠・実差分の参照先を示します。読み手が概要と根拠を認識し異論がなければ、その変更単位の確認は完了です。個別実装の承認を求めることはありません。

判断済みの論点は、読み手が再検討を求めるか、新たな証拠や変更が判断の前提に影響しない限り、再調査・再判断しません。対応方針の確定と、修正・コメント投稿などの実施完了は区別します。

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

## 依存する補助スキル

以下はレビューの各段階で優先して活用する**任意の補助スキル**です。いずれもこのリポジトリには同梱されず、`review-session` のインストール時に自動インストールされません。必要に応じて各入手先の手順で別途インストールしてください。

| スキル | 主な役割 | 入手先 |
|---|---|---|
| `explain-diff` | 差分の全体像の要約とレビューの着眼点の整理 | [Chris-Graffagnino/explain-diff](https://github.com/Chris-Graffagnino/explain-diff) |
| `visualize` | チャット内で代表例の分岐や参照関係を図解 | 利用環境に Visualize がある場合に使用 |
| `visual-recap` | 図表と対応する差分を独立したレビュー資料にまとめる | Agent Native：`npx @agent-native/core@latest skills add visual-recap` |
| `review-walkthrough` | 変更を順番に確認するためのウォークスルー | [trailofbits/skills のスキル定義](https://github.com/trailofbits/skills/tree/main/plugins/review-walkthrough/skills/review-walkthrough) |
| `investigate-codebase` | 判定や未決着の論点に必要なコード上の事実調査 | [Data-System-School/agent-skills のスキル定義](https://github.com/Data-System-School/agent-skills/tree/main/investigate-codebase) |

利用可能で対象に適合するスキルを、それぞれの呼び出し条件に従って使用します。明示指定が必要なスキルは、指定がない場合には利用を提案し、指定を待たずにレビューを進めます。補助スキルが利用できない場合は、理由と代替手段を示し、`review-session` の手順で進めます。詳しい使い分けは [SKILL.md の補助スキルの表](SKILL.md#進行管理と補助スキル) を参照してください。

## 更新

Git でクローンした場合は、そのディレクトリの変更状況を確認したうえで `git pull --ff-only` を実行できます。スキルインストーラーで導入した場合は自動更新されません。更新時は既存のスキルを確認・退避したうえで、改めてインストールしてください。
