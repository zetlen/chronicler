# Contributing

Chronicler is developed in a private upstream repository. This GitHub repo is
a generated publish target: every commit here is a snapshot produced by the
upstream sync, and nothing is committed here directly.

Issues and pull requests are welcome. Accepted changes are ported upstream by
the maintainer and appear here in a subsequent sync commit.

## Conventions

### Text in wp-admin

The people who read the admin screens are game masters publishing a transcript,
not developers. Text in the session editor, the PHP admin screens, and the block
editor describes the outcome or the action, not the mechanism. Leave out how
messages are fetched or transformed, rate limits, and capability names. State a
fact that has consequences, such as "refreshing replaces the saved messages", in
plain words. The custom CSS editor and the regex rules screen may use the terms
of their subject.

### Character sheet expressions

`derived` formulas, list-field `when` conditions, and effect modifiers share one
expression language, defined in `wordpress-plugin/sheets/formulas.php`. An
expression is evaluated when a sheet is read or a roll is made, and it never
writes stored state. A value that depends on what happened earlier cannot be
derived from current values, so it is an ordinary property that a person sets. Do not add a second condition language,
or a template mechanism that writes stored values.

### Names in Slack mentions

`slack-markdown` inserts whatever a `slackCallbacks` function returns into its
HTML without escaping it. The `escapeHtml` calls around names in
`lib/transform/mrkdwn.ts` keep a crafted display name from injecting markup. Do
not remove them as a double escape.

### React state

ESLint rejects `Date.now()` during render and a synchronous `setState` in an
effect. Read state that lives outside React through `useSyncExternalStore`, as
`components/admin/sessionRoute.ts` does.
