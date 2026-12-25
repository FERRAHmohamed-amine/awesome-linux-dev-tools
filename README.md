# Awesome Linux Dev Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **awesome** Linux applications and tools for developers. All are free software and open source; most are installable directly with your distribution's package manager.

**Legend:** 🖥️ GUI · ⌨️ CLI · 🔧 Library/Framework · 🐧 Linux-native

Any comment or suggestion? Can't find a tool for something? [Let us know!](https://github.com/YOUR_USERNAME/awesome-linux-dev-tools/issues)

Inspired by the [Awesome Mac list](https://github.com/jaywcjlove/awesome-mac/). For general-purpose apps see [Awesome Linux Software](https://github.com/VoLuong/Awesome-Linux-Software). To contribute, read [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Editors and IDE](#editors-and-ide)
- [Development Tools](#development-tools)
- [Command Line Tools](#command-line-tools)
- [Terminal Emulators](#terminal-emulators)
- [Version Control](#version-control)
- [Containers & Orchestration](#containers--orchestration)
- [Database](#database)
- [API Development & Testing](#api-development--testing)
- [System & Monitoring](#system--monitoring)
- [Networking](#networking)
- [Security](#security)
- [Build Tools & Package Managers](#build-tools--package-managers)
- [Design and Graphics](#design-and-graphics)
- [Writing & Documentation](#writing--documentation)
- [Productivity](#productivity)
- [File Management](#file-management)
- [Virtual Machines](#virtual-machines)
- [Translation Tools](#translation-tools)
- [Frameworks for Hybrid Apps](#frameworks-for-hybrid-apps)

## Editors and IDE

### Editors

* [Pulsar](https://pulsar-edit.dev/) - A community-led hackable text editor (forked from Atom). 🖥️
* [Zed](https://zed.dev/) - A minimal code editor crafted for speed and collaboration with humans and AI. 🖥️
* [Brackets](http://brackets.io) - A modern, open source text editor that understands web design. 🖥️
* [Kate](https://kate-editor.org/) - An advanced editor integrated in the KDE desktop environment. 🖥️
* [Lapce](https://lap.dev/lapce/) - Lightning-fast and powerful code editor, written in Rust. 🖥️
* [Emacs](https://www.gnu.org/software/emacs/) - A popular text editor used by programmers, scientists, engineers, students, and system administrators. 🖥️⌨️
* [Vim](http://www.vim.org/) - A highly configurable text editor built to make creating and changing any kind of text very efficient. ⌨️
* [Neovim](https://neovim.io/) - A Vim fork with modern features, LSP support, and Lua config. ⌨️
* [Helix](https://helix-editor.com/) - A post-modern modal text editor with built-in LSP. ⌨️
* [Micro](https://micro-editor.github.io/) - A modern and intuitive terminal-based text editor. ⌨️
* [VS Code](https://code.visualstudio.com/) - Popular extensible code editor. 🖥️
* [VSCodium](https://vscodium.com/) - Telemetry-free, community-built VS Code. 🖥️

### IDE

* [Gnome Builder](https://wiki.gnome.org/Apps/Builder) - IDE for the GNOME platform. 🖥️🐧
* [KDevelop](https://www.kdevelop.org/) - A cross-platform IDE for C, C++, Python, JavaScript and PHP. 🖥️
* [QtCreator](https://wiki.qt.io/Qt_Creator) - A cross-platform IDE tailored to the needs of Qt developers. 🖥️
* [Eclipse](https://www.eclipse.org) - Popular open-source IDE, mainly for Java but with plugin support for many languages. 🖥️
* [NetBeans IDE](https://netbeans.org/) - Free and open source IDE, mainly for Java but supports many languages. 🖥️
* [CodeBlocks](http://codeblocks.org/) - Open source, cross-platform C, C++ and Fortran IDE. 🖥️
* [LiteIDE X](https://github.com/visualfc/liteide) - Simple, open source, cross-platform Go IDE. 🖥️

## Development Tools

* [Git](https://git-scm.com/) - The Version Control Tool. ⌨️
* [Git Cola](https://git-cola.github.io/) - A sleek and powerful graphical Git client. 🖥️
* [Gitg](https://wiki.gnome.org/Apps/Gitg/) - The GNOME GUI client to view git repositories. 🖥️
* [Koala](http://koala-app.com) - A GUI application for Less, Sass, Compass and CoffeeScript compilation. 🖥️
* [Meld](http://meldmerge.org/) - An application to visually compare and merge files. 🖥️🐧
* [TeXstudio](http://www.texstudio.org) - An integrated writing environment for creating LaTeX documents. 🖥️
* [Gisto](http://www.gistoapp.com/) - Snippets manager, desktop frontend for GitHub Gist. 🖥️

### Test Tools

* [Bruno](https://www.usebruno.com/) - Git-friendly and offline-first open-source API client. 🖥️
* [LinkChecker](https://wummel.github.io/linkchecker/) - Find out all the invalid links. ⌨️
* [GtkInspector](https://wiki.gnome.org/Projects/GTK/Inspector) - Built-in interactive debugging support in GTK+. 🖥️
* [FakeSMTP](http://nilhcem.com/FakeSMTP/) - Fake SMTP server with GUI for testing emails easily. 🖥️
* [FakeSmtpServer](https://github.com/gessnerfl/fake-smtp-server) - A simple SMTP server for testing purposes. ⌨️
* [Certificate Ripper](https://github.com/Hakky54/certificate-ripper) - A CLI tool to extract server certificates from a URL. ⌨️

## Command Line Tools

* [tmux](https://github.com/tmux/tmux) - A terminal multiplexer: access many terminals from one window. ⌨️
* [screen](https://www.gnu.org/software/screen/) - Multiplexes a physical terminal between several processes. ⌨️
* [Fish Shell](https://fishshell.com/) - A smart and user-friendly shell. ⌨️
* [Prezto](https://github.com/sorin-ionescu/prezto) - Configuration framework for zsh. ⌨️
* [oh-my-zsh](http://ohmyz.sh) - A delightful community-driven framework for managing your zsh config. ⌨️
* [oh-my-fish](https://github.com/oh-my-fish/oh-my-fish) - Like oh-my-zsh, for Fish Shell. ⌨️
* [bash-it](https://github.com/Bash-it/bash-it) - A Bash framework with plugins, aliases and themes. ⌨️
* [mycli](https://github.com/dbcli/mycli) - A command line client for MySQL with auto-completion and syntax highlighting. ⌨️
* [fzf](https://github.com/junegunn/fzf) - A general-purpose command-line fuzzy finder. ⌨️
* [ripgrep](https://github.com/BurntSushi/ripgrep) - Recursively searches directories for a regex pattern (fast `grep`). ⌨️
* [fd](https://github.com/sharkdp/fd) - A simple, fast and user-friendly alternative to `find`. ⌨️
* [bat](https://github.com/sharkdp/bat) - A `cat` clone with syntax highlighting and Git integration. ⌨️
* [eza](https://github.com/eza-community/eza) - A modern replacement for `ls`. ⌨️
* [zoxide](https://github.com/ajeetdsouza/zoxide) - A smarter `cd` command. ⌨️
* [starship](https://starship.rs/) - A minimal, fast, infinitely customizable prompt. ⌨️
* [delta](https://github.com/dandavison/delta) - A syntax-highlighting pager for git and diff output. ⌨️

## Terminal Emulators

* [Tilix](https://gnunn1.github.io/tilix-web/) - A tiling terminal emulator for Linux. 🖥️🐧
* [Alacritty](https://alacritty.org/) - A GPU-accelerated terminal emulator. 🖥️
* [Kitty](https://sw.kovidgoyal.net/kitty/) - A fast, feature-rich, GPU-based terminal. 🖥️🐧
* [WezTerm](https://wezterm.org/) - A GPU-accelerated cross-platform terminal emulator. 🖥️

## Version Control

* [Git](https://git-scm.com/) - Distributed version control system. ⌨️
* [lazygit](https://github.com/jesseduffield/lazygit) - A simple terminal UI for git commands. ⌨️
* [GitKraken](https://www.gitkraken.com/) - A popular Git GUI client. 🖥️
* [gh](https://cli.github.com/) - GitHub's official command-line tool. ⌨️
* [GitLab CLI](https://gitlab.com/gitlab-org/cli) - GitLab's official CLI. ⌨️
* [Fossil](https://fossil-scm.org/) - A distributed SCM with wiki, ticket tracker and web UI. ⌨️

## Containers & Orchestration

* [Docker](https://www.docker.com/) - The container platform. ⌨️🖥️
* [Podman](https://podman.io/) - A daemonless container engine. ⌨️
* [Docker Compose](https://docs.docker.com/compose/) - Multi-container orchestration. ⌨️
* [K3s](https://k3s.io/) - Lightweight certified Kubernetes. ⌨️🐧
* [minikube](https://minikube.sigs.k8s.io/) - Local Kubernetes for dev. ⌨️
* [Lazydocker](https://github.com/jesseduffield/lazydocker) - Terminal UI for Docker and Compose. ⌨️
* [Portainer](https://www.portainer.io/) - Container management GUI. 🖥️

## Database

* [MySQL Workbench](http://dev.mysql.com/downloads/workbench/) - MySQL Official GUI. 🖥️
* [ElectroCRUD](http://garrylachman.github.io/ElectroCRUD/) - Modern MySQL CRUD Application. 🖥️
* [SQLiteBrowser](https://sqlitebrowser.org/) - Visual tool to create, search and edit SQLite databases. 🖥️
* [Beekeeper Studio](https://github.com/beekeeper-studio/beekeeper-studio) - Open source SQL editor and database manager. 🖥️
* [DBeaver](https://dbeaver.io/) - Universal database tool for many engines. 🖥️
* [pgAdmin](https://www.pgadmin.org/) - PostgreSQL admin and management tool. 🖥️

## API Development & Testing

* [Bruno](https://www.usebruno.com/) - Offline-first, git-friendly API client. 🖥️
* [HTTPie](https://httpie.io/) - User-friendly HTTP client (CLI + GUI). ⌨️🖥️
* [Insomnia](https://insomnia.rest/) - API client for REST and GraphQL. 🖥️
* [Hoppscotch](https://hoppscotch.io/) - Open-source API development ecosystem. 🖥️
* [LinkChecker](https://wummel.github.io/linkchecker/) - Find invalid links in your projects. ⌨️

## System & Monitoring

* [htop](https://htop.dev/) - Interactive process viewer. ⌨️🐧
* [btop](https://github.com/aristocratos/btop) - A resource monitor with a modern look. ⌨️🐧
* [Glances](https://github.com/nicolargo/glances) - Cross-platform curses-based system monitor. ⌨️
* [sysdig](http://www.sysdig.org/) - System-level exploration and troubleshooting. ⌨️
* [LNav](http://lnav.org) - Log file navigator. ⌨️
* [Baobab](https://wiki.gnome.org/Apps/Baobab) - Graphical disk usage analyzer. 🖥️🐧
* [Netdata](https://www.netdata.cloud/) - Real-time performance monitoring. 🖥️⌨️
* [Prometheus](https://prometheus.io/) - Metrics collection and alerting. 🔧⌨️
* [Grafana](https://grafana.com/) - Dashboards and visualization. 🖥️
* [strace](https://strace.io/) - System call tracer. ⌨️
* [bpftrace](https://github.com/bpftrace/bpftrace) - High-level tracing with eBPF. ⌨️

## Networking

* [curl](https://curl.se/) - Command-line tool for transferring data with URLs. ⌨️
* [wget](https://www.gnu.org/software/wget/) - Network downloader. ⌨️
* [Wireshark](https://www.wireshark.org/) - Network protocol analyzer. 🖥️
* [nmap](https://nmap.org/) - Network discovery and security scanning. ⌨️
* [mtr](https://www.bitwizard.nl/mtr/) - Network diagnostic tool combining traceroute and ping. ⌨️
* [ngrok](https://ngrok.com/) - Secure tunneling to localhost. ⌨️

## Security

* [OpenSSH](https://www.openssh.com/) - The SSH implementation. ⌨️
* [GnuPG](https://gnupg.org/) - OpenPGP encryption and signing. ⌨️
* [Vault](https://www.vaultproject.io/) - Secrets management. ⌨️🖥️
* [Trivy](https://github.com/aquasecurity/trivy) - Vulnerability and misconfiguration scanner. ⌨️
* [Certificate Ripper](https://github.com/Hakky54/certificate-ripper) - Extract server certificates from a URL. ⌨️

## Build Tools & Package Managers

* [CMake](https://cmake.org/) - Cross-platform build system. ⌨️
* [Meson](https://mesonbuild.com/) - Fast, user-friendly build system. ⌨️
* [Ninja](https://ninja-build.org/) - A small, fast build system. ⌨️
* [just](https://github.com/casey/just) - A handy command runner. ⌨️
* [asdf](https://asdf-vm.com/) - Manage multiple runtime versions. ⌨️
* [mise](https://mise.jdx.dev/) - Dev environment and version manager. ⌨️
* [Flatpak](https://flatpak.org/) - App distribution and sandboxing. ⌨️🖥️🐧
* [Snap](https://snapcraft.io/) - App packaging and distribution. ⌨️🐧

## Design and Graphics

* [Inkscape](https://inkscape.org/) - The vector graphics editor. 🖥️
* [Gimp](https://www.gimp.org/) - A cross-platform image editor. 🖥️
* [Krita](https://krita.org/) - Professional free and open source painting program. 🖥️
* [Blender](https://www.blender.org/) - 3D creation software. 🖥️
* [Trimage](https://trimage.org/) - Compress images in multiple formats. 🖥️
* [GColor](http://gcolor2.sourceforge.net/) - Color-picking tool. 🖥️
* [GPick](http://www.gpick.org/) - Advanced color picker. 🖥️

## Writing & Documentation

* [Zim](http://zim-wiki.org/) - A desktop wiki. 🖥️
* [Marp](https://yhatt.github.io/marp/) - Markdown presentation writer. 🖥️⌨️
* [EME](https://eme.moe/) - Elegant Markdown editor. 🖥️
* [MkDocs](https://www.mkdocs.org/) - Static site generator for documentation. ⌨️
* [Docusaurus](https://docusaurus.io/) - Docs website builder. ⌨️
* [Pandoc](https://pandoc.org/) - Universal document converter. ⌨️
* [mdBook](https://rust-lang.github.io/mdBook/) - Create books from Markdown. ⌨️

## Productivity

* [Getting Things Gnome](http://gtgnome.net/) - Personal tasks and todo-list organizer. 🖥️🐧
* [Hamster](http://projecthamster.org/) - Personal time tracker. 🖥️🐧
* [Freeplane](http://freeplane.sourceforge.net/) - Free mind mapping software. 🖥️
* [ShellShape](http://gfxmonk.net/shellshape/) - GNOME extension for tiling windows. 🖥️🐧
* [KeePassXC](https://keepassxc.org/) - Lightweight, open-source password manager. 🖥️

## File Management

* [File Roller](http://fileroller.sourceforge.net/) - Archive manager for ZIP, RAR, ACE and more. 🖥️🐧
* [Krusader](https://userbase.kde.org/Krusader) - Advanced twin-panel file manager. 🖥️
* [ranger](https://ranger.github.io/) - A console file manager with VI key bindings. ⌨️

## Virtual Machines

* [VirtualBox](http://www.virtualbox.org/) - x86 and AMD64/Intel64 virtualization. 🖥️
* [Boxes](https://wiki.gnome.org/Apps/Boxes) - Access remote or virtual systems. 🖥️🐧
* [QEMU](https://www.qemu.org/) - Generic machine emulator and virtualizer. ⌨️🐧

## Translation Tools

* [Poedit](https://poedit.net/) - The best editor for translating gettext PO files. 🖥️
* [Lokalize](https://userbase.kde.org/Lokalize) - Localization tool for KDE and other open source software. 🖥️

## Frameworks for Hybrid Apps

* [nw.js](http://nwjs.io) - Build desktop apps with HTML and JavaScript. 🔧
* [Electron](http://electron.atom.io) - Build cross-platform desktop apps with JavaScript, HTML and CSS. 🔧
* [React Native for Ubuntu](https://github.com/CanonicalLtd/react-native) - Build Ubuntu desktop apps using React Native. 🔧
* [AppJS](http://appjs.com/) - Build desktop apps for Linux, Windows and Mac. 🔧

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
