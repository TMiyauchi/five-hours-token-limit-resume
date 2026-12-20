# five-hours-token-limit-resume

[日本語](#ja) · [English](#en) · [MIT License](LICENSE)

<a id="ja"></a>

## 日本語

Codex デスクトップと Claude Code で、利用制限などにより中断した開発作業を同じ会話で再開するためのスキルです。依頼を受けるとすぐに作業を始め、約5時間後に進捗を確認します。

**5時間は予約を入れた時点から数えます。** 利用枠の回復時刻は検知しません。たとえば10時に依頼して12時に制限に達した場合、最初の確認は15時ごろです。

### インストール

macOS・Linux では、次のコマンドで1つの [SKILL.md](SKILL.md) を両方のアプリから参照できます。片方だけ使う場合は、必要なリンクだけ作成してください。

```sh
git clone https://github.com/TMiyauchi/five-hours-token-limit-resume.git
cd five-hours-token-limit-resume
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills" "$HOME/.claude/skills"
ln -s "$PWD" "${CODEX_HOME:-$HOME/.codex}/skills/five-hours-token-limit-resume"
ln -s "$PWD" "$HOME/.claude/skills/five-hours-token-limit-resume"
```

リンク作成後はクローン先を移動せず、更新時はそのディレクトリで `git pull --ff-only` を実行します。

### 使い方

新しい会話で、作業内容と完了条件を一緒に指定します。

**Codex デスクトップ**

```text
$five-hours-token-limit-resume CSV出力に日付フィルターを追加し、境界日のテストを実行してください。
```

**Claude Code**

```text
/five-hours-token-limit-resume CSV出力に日付フィルターを追加し、境界日のテストを実行してください。
```

予約IDと次回時刻を確認してください。途中で止めるには、同じ会話で「この作業の自動再開を停止して」と伝えます。

### 動作と制約

- **Codex** は同じスレッドに5時間ごとの定期予約を1件作ります。ローカル作業ではパソコンとアプリを起動したままにしてください。
- **Claude Code** は5時間後の単発予約を作り、未完了なら再開時に次を予約します。セッションを開いたままにしてください。予約時刻に利用制限が続いていると次の予約が途切れることがあります。
- 作業中の処理は重複して開始しません。完了・中止・ユーザーの判断待ちになったら、この作業の予約を解除します。
- 各アプリの予約機能が必要です。再開時も既存の権限が適用され、実行時に利用枠を消費する場合があります。

<a id="en"></a>

## English

This skill helps Codex desktop and Claude Code resume interrupted development work in the same conversation. Work starts immediately, with a progress check scheduled for about five hours later.

**The timer starts when the check is scheduled.** The skill cannot detect when your quota resets. If you start at 10 AM and hit a limit at noon, the first check is due around 3 PM.

### Installation

On macOS or Linux, link both apps to one copy of [SKILL.md](SKILL.md). If you use only one app, create just its link.

```sh
git clone https://github.com/TMiyauchi/five-hours-token-limit-resume.git
cd five-hours-token-limit-resume
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills" "$HOME/.claude/skills"
ln -s "$PWD" "${CODEX_HOME:-$HOME/.codex}/skills/five-hours-token-limit-resume"
ln -s "$PWD" "$HOME/.claude/skills/five-hours-token-limit-resume"
```

Keep the clone in place so the links stay valid. Run `git pull --ff-only` in that directory to update both apps.

### Usage

In a new conversation, describe the task and how to verify it.

**Codex desktop**

```text
$five-hours-token-limit-resume Add a date filter to CSV exports and run tests for both date boundaries.
```

**Claude Code**

```text
/five-hours-token-limit-resume Add a date filter to CSV exports and run tests for both date boundaries.
```

Check the schedule ID and next run time. To cancel, say “Stop automatic resumption for this task” in the same conversation.

### Behavior and limitations

- **Codex** schedules one recurring check every five hours in the same thread. Keep your computer and the desktop app running for local work.
- **Claude Code** schedules a one-time check five hours ahead. If work remains, it schedules the next check before continuing. Keep the session open. If a usage limit still applies when a check fires, the next check may never be scheduled.
- The skill checks for work already in progress to avoid duplicate runs. It cancels the task’s schedule on completion, cancellation, or when it needs your decision.
- Scheduling tools must be available in the host app. Resumed work uses existing permissions and may consume quota.

## 参考資料 / References

[Codex scheduled tasks](https://developers.openai.com/codex/app/automations/) · [Claude Code scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)

## ライセンス / License

[MIT](LICENSE) © 2026 Takashi Miyauchi
