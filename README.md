# Typst packages environment

```bash
cd packages
git sparse-checkout init
git sparse-checkout set packages/preview/quati-abnt
git remote add upstream git@github.com:typst/packages
git config remote.upstream.partialclonefilter tree:0
git checkout main
```
