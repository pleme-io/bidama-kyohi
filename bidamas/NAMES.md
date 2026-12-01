# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `kyohi` | `findings` | `kyohi::check` | 0.1.2 |
| `kyohi` | `refuse` | `kyohi::enforce` | 0.1.2 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `kyohi` | 拒否 | refusals as data — a refusal is [kind, why]; refusal, kind, why, kinds, check, which returns every finding of a subject against rules, and enforce, its raising form: one error, the first finding's kind or refused, every why joined | 2026-09-30 | KEEP | The plain noun for the subject (拒否 = refusal, rejection). Clean with controls (`shikumi` = 1483 files, `caixa` = 138 dirs): 0 repo dirs, 0 design docs, 0 `keywords.tlisp` or `org.yaml` rows, 0 hits in blue before this package; the only content hits are vendored Japanese locale strings (`ansible-ui`, `awx`, faker `lorem.yml`) and base64 inside a vendored `*.caixa.lisp`, not claims. Near words swept the same day and also clean: `kyakka` (却下, dismissal — a legal ruling, so it would teach a court's verdict) and `kyozetsu` (拒絶, a harder rejection); `kyohi` is the everyday word for refusing a request. **Adjacent SENSE, recorded:** raifusaikuru's refusals are a four-field record ([position, type, kind, detail]) and stay its own; kyohi holds the two-field refusal that kueri, kinji and nisshi each wrote. First consumers: kueri, kinji, nisshi (their names are bridges here until 0.2.0). |
