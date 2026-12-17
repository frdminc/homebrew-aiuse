# homebrew-aiuse

Homebrew tap for [`aiuse`](https://github.com/frdminc/aiuse).

```bash
brew install frdminc/aiuse/aiuse
```

On Homebrew 6, installing by the full name trusts the aiuse formula.
If Homebrew reports an existing aiuse install as untrusted, grant
formula-level trust and upgrade:

```bash
brew trust --formula frdminc/aiuse/aiuse
brew upgrade frdminc/aiuse/aiuse
```

[Homebrew tap trust documentation](https://docs.brew.sh/Tap-Trust)

Formula source of truth also lives in the main repo at
`packaging/homebrew/aiuse.rb` — keep this tap copy in sync on each release.
