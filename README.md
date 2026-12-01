# bidama-kyohi

kyohi (拒否): refusals as data — a refusal is [kind, why]; refusal, kind, why, kinds, check, which returns every finding of a subject against rules, and enforce, its raising form: one error, the first finding's kind or refused, every why joined

kyohi (拒否): a blue bidama: refusals as data — a refusal is [kind, why]; refusal, kind, why, kinds, check, which returns every finding of a subject against rules, and enforce, its raising form

## Use

In a project's Bluefile:

```
source("bidama-kyohi", "github:pleme-io/bidama-kyohi", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kyohi", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kyohi/kyohi.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kyohi` with its history.
