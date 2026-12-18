# Pomo

Keyboard-driven Pomodoro timer for Omarchy: a Qt 6 / QML app (`pomo`) plus an omarchy-shell bar widget plugin. MIT.

## Layout

- `src/`: app source. `main.cpp`, `backend.{h,cpp}` (timer state, writes `$XDG_RUNTIME_DIR/pomo/status.json`), `theme.{h,cpp}`, `translator.{h,cpp}`, QML (`Main.qml`, `Sheet.qml`, `Keycap.qml`, `Pal.qml`, `Txt.qml`), `i18n/`, `resources.qrc`.
- `tests/`: Qt Test suite (`pomo_tests.cpp`, `pomo_tests.pro`).
- `bin/`: `build`, `test`, `install` scripts.
- `pomo.pro`: qmake project for the app.
- `pkgbuild/`: Arch PKGBUILD used by `bin/install`.
- `plugin/exu23.pomo/`: omarchy-shell bar widget (`BarWidget.qml`, its own README).

## Commands

    bin/build     # qmake6 + make, output build/pomo
    bin/test      # builds tests/pomo_tests.pro, runs with QT_QPA_PLATFORM=offscreen
    bin/install   # bin/build, then makepkg -fsi in pkgbuild/ (installs a system package)

Needs Qt 6 (base, declarative, quickcontrols2) and `qmake6`.

## Do not

- Do not run `bin/install` unless asked: it installs a package system-wide.
- Do not commit `build/`, `pkgbuild/pkg/`, `pkgbuild/src/` or `*.pkg.tar.*` (gitignored).
- Do not change the `status.json` format without updating `plugin/exu23.pomo/BarWidget.qml`, which reads it.
- Do not hand-edit generated files or rewrite history.
