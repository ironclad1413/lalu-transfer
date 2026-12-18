# Lalu File Explorer

A fast, modern file manager for Windows, with a companion macOS app. Lalu brings tabs, dual panes, previews, archives, search, transfers, and shell integration into one native application.

## Build from source

Windows:

~~~powershell
cargo build --release -p rf-app --bin lalu
~~~

macOS (requires macOS 26 or later):

~~~sh
macos/build.sh release
~~~

This source tree is derived from [RustyFiles](https://github.com/gelenmedya/rustyfiles), originally created by Özer Güzel and contributors. Lalu keeps the MIT license and upstream copyright notices. See [LICENSE](LICENSE) and [CONTRIBUTING.md](CONTRIBUTING.md).

Lalu's public source and issue tracker: [ironclad1413/lalu-transfer](https://github.com/ironclad1413/lalu-transfer).
