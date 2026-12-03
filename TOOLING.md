# TOOLING.md — haashiya-releases

No build tooling lives here. This repo is the public release feed for Haashiya (source: private `amitd01/Margin-Jason`).
- Artefacts (signed + notarized Mac .dmg, Windows .exe/.msi) are published here by Margin-Jason's GitHub Actions
  workflows (`build-mac.yml`, `build-windows.yml`) when a `v*` tag is pushed there.
- The updater manifest and release notes come from Margin-Jason `docs/RELEASE.md` §4.
- Downloads are linked from the website, haashiya.reposhifu.com.
