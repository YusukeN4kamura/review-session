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

### Codex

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

### Claude Code

個人の全プロジェクトで使う場合は、次のコマンドで配置します。リポジトリ直下の `SKILL.md` をそのまま使えます。

```sh
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/YusukeN4kamura/review-session.git "$HOME/.claude/skills/review-session"
```

対象プロジェクトだけで使う場合は、そのルートの `.claude/skills/review-session/` に、このリポジトリの `SKILL.md`、`README.md`、`LICENSE` をコピーします。Claude Code で `/skills` を開き、`review-session` が表示されることを確認してください。[Claude Code のスキル仕様](https://code.claude.com/docs/en/skills)

### Claude.ai

クローンしたリポジトリのルートで次のコマンドを実行すると、アップロード用の ZIP ができます。

```sh
git archive --format=zip --prefix=review-session/ -o review-session.zip HEAD SKILL.md README.md LICENSE
```

Claude のカスタムスキルのアップロード画面で ZIP を選び、有効にします。レビューを始めるときは、対象の差分と必要な周辺コードを Claude が読める形で渡してください。[Claude のカスタムスキル導入手順](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## 使い方

Codex に `$review-session` を指定して、レビューしたい PR の URL や比較対象を伝えます。

```text
$review-session この PR を一緒にレビューしたい: <PR の URL>
```

Claude Code では、レビュー対象のリポジトリで次のように呼び出します。

```text
/review-session 現在のブランチと main の差分を一緒にレビューしたい
```

### Claude Code で図解する

更新入力を「省略」「明示的に解除」と切り替え、保存結果の違いを操作して確かめたい場合は、Anthropic 公式マーケットプレイスの `playground` が使えます。Claude Code で `/plugin install playground@claude-plugins-official` を実行し、「この二つの入力と保存結果を比較できる playground を作って」と依頼します。[playground の配布元](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground)

差分と影響範囲を一枚の HTML 資料で読み返す場合は、Claude Code でも `visual-explainer` が使えます。次の順で導入し、レビュー対象を指定します。[visual-explainer の配布元](https://github.com/nicobailon/visual-explainer)

```text
/plugin marketplace add nicobailon/visual-explainer
/plugin install visual-explainer@visual-explainer-marketplace
/visual-explainer:diff-review HEAD~1..HEAD
```

## 依存する補助スキル

`explain-diff`、視覚化スキルを少なくとも一つ、`review-walkthrough` を用意してください。コード上の事実を追加で確かめるときは `investigate-codebase` も必要です。いずれもこのリポジトリには同梱されず、`review-session` のインストール時に自動インストールされません。必要に応じて各入手先の手順で別途インストールしてください。

| スキル | 主な役割 | 入手先 |
|---|---|---|
| `explain-diff` | 差分の要約と着眼点の整理。独立した HTML 資料が必要な場合は `--html` | [Chris-Graffagnino/explain-diff](https://github.com/Chris-Graffagnino/explain-diff) |
| `visual-explainer` | 構造・処理・変更・影響範囲を対応づけ、ブラウザで読み返せる HTML 図解を作る | [nicobailon/visual-explainer（Codex・Claude Code の導入手順）](https://github.com/nicobailon/visual-explainer) |
| `playground` | Claude Code で入力を切り替え、結果を比較する対話型 HTML | [Anthropic 公式マーケットプレイス](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground) |
| `visualize` | チャット内で代表例の分岐や参照関係を図解 | Visualize がある環境で使用。Claude Code では HTML 図解も選択可能 |
| `review-walkthrough` | 変更を順番に確認するためのウォークスルー | [trailofbits/skills のスキル定義](https://github.com/trailofbits/skills/tree/main/plugins/review-walkthrough/skills/review-walkthrough) |
| `investigate-codebase` | 判定や未決着の論点に必要なコード上の事実調査 | [Data-System-School/agent-skills のスキル定義](https://github.com/Data-System-School/agent-skills/tree/main/investigate-codebase) |

差分が小さくても、段階1では `explain-diff` の summary で変更内容をつかみ、視覚化スキルで図を作ります。段階2ではウォークスルーを実差分と照合し、`explain-diff` の expert が挙げた着眼点を各変更の調査に使います。Claude Code で明示起動を求められたら、同じレビュー対象で `/review-walkthrough:review-walkthrough` を実行してください。資料ができたらその続きから進めます。実行できない場合はその段階で止まり、代替手順で続けるかを読み手が選べます。段階2の判定にコード上の根拠が足りない場合は `investigate-codebase` で調べます。段階3で追加調査するのは、未決着の問いに不足する事実がある場合です。[各段階で使うスキル](SKILL.md#各段階で使うスキル)

## 更新

Git でクローンした場合は、そのディレクトリの変更状況を確認したうえで `git pull --ff-only` を実行できます。スキルインストーラーで導入した場合は自動更新されません。更新時は既存のスキルを確認・退避したうえで、改めてインストールしてください。
