# Typst packages environment

## Initial configuration

```bash
git clone --depth 1 --no-checkout --filter="tree:0" git@github.com:gabdumal/typst_packages.git typst_packages

cd typst_packages
git sparse-checkout init
git sparse-checkout set packages/preview/quati-abnt

git remote add upstream git@github.com:typst/packages
git config remote.upstream.partialclonefilter tree:0

git checkout main
```

## Register as a submodule

```bash
git submodule add git@github.com:gabdumal/typst_packages.git typst_packages
```

## Pull updates

```bash
git submodule update --init --recursive
```
