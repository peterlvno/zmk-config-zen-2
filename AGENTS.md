# Corne-ish Zen V2 ZMK config

- Keymap: `config/corneish_zen.keymap`. Options: `config/corneish_zen.conf`. Build targets: `build.yaml`.
- No local build. GitHub Actions builds on push to `main`; for other branches run the
  "Build ZMK firmware" workflow by hand.
- The ZMK revision in `config/west.yml` must equal the SHA in `.github/workflows/build.yml`. Change both together.
