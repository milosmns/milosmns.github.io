---
layout: post
title: Preparing a Mac for Engineering work
description: It's a bunch of little things that I do whenever I need to set up my Mac for development or other engineering work
date: 2020-03-23 15:00:00 +0100
image: '/images/posts/work-desk-mac.jpg'
tags: [op-ed, mac, software, setup]
featured: false
---

#### Why this?

Due to a series of hardware swaps over the past three months, I had to set up my work laptop from scratch four times. Repeating the same process gets old fast, and it's easy to miss small configuration details. I started keeping notes on everything I tweak on a fresh machine so I can reproduce the same environment reliably.

This post is that checklist – a reference for me, and a guide you're welcome to borrow from (I borrowed plenty of these ideas myself).

## Keyboard Setup

Open **System Preferences** and go through every menu and sub-menu, everywhere. You'll see preferences that need changing.

One example of that – all of my recent devices unfortunately had an Apple TouchBar. I find it useless and laggy, and I never found myself using the extra buttons. Good old Function keys are great for me. The setting for this is in **System Preferences** → **Keyboard** → **Keyboard Shortcuts** → **Function Keys**.

{:refdef: style="text-align: center;"}
![Keyboard Settings](/images/posts/mac-setup-keyboard.png)
*My TouchBar, disabled*
{: refdef}

Another example – I'm very used to Linux/Windows modifier keys (Ctrl, Alt, "Super"). It has always been just easier to continue with that, especially now that Apple isn't forcing their vision around keyboard preferences anymore. Latest macOS allows you to easily swap all modifiers, even Caps Lock and the Function key. This is done through **System Preferences** → **Keyboard** → **Keyboard Shortcuts** → **Modifier Keys**.

{:refdef: style="text-align: center;"}
![Modifier Keys](/images/posts/mac-setup-modifiers.png)
*My Modifier Keys, swapped*
{: refdef}

This is the moment when I also connect my [Magic Keyboard](https://www.apple.com/shop/product/MXK83LL/A/magic-keyboard-with-touch-id-and-numeric-keypad-for-mac-models-with-apple-silicon-usb-c-us-english-black-keys) and my [MX Master mouse](https://www.logitech.com/en-eu/shop/p/mx-master-3s-mac-bluetooth-mouse.910-006571), because the keyboard and mouse settings are per-device and not system-wide.

## Terminal Setup

{:refdef: style="text-align: center;"}
![Mac Terminal](/images/posts/mac-setup-terminal.png)
*The look of my Terminal*
{: refdef}

Let's make things easy first.

#### Homebrew

Setting up a development environment on a Mac without [Homebrew](https://brew.sh) is painful. It's the unofficial Mac package manager, and without it, installing and updating developer tools quickly becomes tedious.

You should check the project's homepage for the latest installation instructions.
Here's what I did from my Terminal:

```console
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

That's all. Installing new software is now a breeze, simply using `brew install x`.

#### Z-Shell

Your Mac probably already has [Z-Shell](https://formulae.brew.sh/formula/zsh) (`zsh`) installed and set as the default shell. Z-Shell provides a better UX and more features than the basic Bash shells.

You can check this using:

```console
$ which $SHELL # should output: /bin/zsh
$ echo $0      # should output: -zsh
```

If it's there, skip to the next section.

If you're not getting `zsh` there, you'll probably want to install and set up Z-Shell now. Your default is likely Bash (`/bin/bash`), which macOS shipped with prior to Catalina before switching to Z-Shell. Both `/bin/bash` and `/bin/sh` remain available whenever you need them, and [here are some reasons](https://github.com/hmml/awesome-zsh) why `zsh` is a better daily driver.

To install `zsh` using Homebrew:

```console
$ brew install zsh
```

It's worth [following Homebrew's author](https://twitter.com/mxcl/status/608682016205344768) as well.

After installing Z-Shell, you can set it as your default shell. If you already see Z-Shell in your path (run `which zsh` to check), you can set it as default like so:

```console
$ chsh -s $(which zsh)
```

If it's not available immediately, it's probably stuck in your Homebrew Cellar. Then it's going to be something like this:

```console
$ # This might not be 5.8 for you
$ chsh -s /usr/local/Cellar/zsh/5.8/bin/zsh
```

Restart your Terminal to see the changes.

## Fast text editing

You might not like editing files in the Terminal. I can take `nano`, but even that is often slow… so, I usually do it using a fast desktop app. My favorite **text editor** is [Sublime Text](https://www.sublimetext.com). It's much better than the default TextEdit app you get with your Mac.

Sublime Text also has code coloring when editing code, syntax-related completion, plugins… but I really only see it as a text editor that is also capable of displaying code – and that's how I use it.

Downloading from the official website works, although it's easier to maintain through Homebrew:

```console
$ brew install --cask sublime-text
```

After installing, open Sublime Text and switch to the `Adaptive` theme in settings.

You'll also get a `subl` command-line helper:

```console
$ # How to open a file
$ subl my_file.txt

$ # How to open a project directory
$ subl Documents/project
```

## Better Terminal tools

Using `grep` and `find` to search for files from the Terminal is totally fine. Also, using `cd` to enter directories is fine, and `ls` to list the contents is fine. The same goes for `sed`. But all of these can start feeling very repetitive if you often go through a deep structure of directories, and they lack features for when you need to perform advanced data manipulation.

I found some nice utilities built on top of these core ideas that are (1) faster, and (2) provide a better user experience.

**1. [AutoJump](https://github.com/wting/autojump)**

This one learns from your usage of `cd`, and gives you the ability to jump across directories with only a few characters typed. We use `j` to jump.

Here's an example of what you can do with AutoJump:

```console
$ pwd
/Users/milosmns

$ j open
Jumped to 'open-source'

$ pwd
/Users/milosmns/dev/open-source
```

It can also guess correctly even with simpler and shorter jump directions, like this one:

```console
$ pwd
/Users/milosmns

$ j a
Jumped to 'android'

$ pwd
/Users/milosmns/dev/android
```

**2. [RipGrep](https://github.com/BurntSushi/ripgrep)**

This tool provides remarkably fast text search.

{:refdef: style="text-align: center;"}
![RipGrep](/images/posts/mac-setup-ripgrep.png)
*Usage of **rg** in a directory*
{: refdef}

In my case, it takes around 100ms to search any text through all of my projects (27 project directories, including the `.git` directories).

**3. [Tree](http://mama.indstate.edu/users/ice/tree)**

This tool is used for displaying deep directory structures, nicely, in the Terminal.

```console
$ tree .how-to
.how-to
├── assets
│   ├── css
│   │   └── style.css
│   └── img
│       ├── analytics.png
│       ├── config.png
│       ├── disqus.png
│       ├── page.png
│       └── post.png
├── index.html
└── styleguide.md

3 directories, 8 files
```

**4. [FD](https://github.com/sharkdp/fd#on-macos)**

While `find` works fine, `fd` is a simple, fast and user-friendly alternative to it. It doesn't aim to support all of `find`'s functionality 1:1, but it provides sensible (and opinionated) defaults for the majority of use cases.

```console
$ fd mac

_posts/op-ed/2020-03-23-Preparing-Mac-Engineering.md
images/posts/keyboard-mac.png
images/posts/mac-setup-iterm.png
images/posts/mac-setup-keyboard.png
images/posts/mac-setup-modifiers.png
images/posts/mac-setup-ripgrep.png
images/posts/mac-setup-terminal.png
images/posts/work-desk-mac.jpg

$ fd --extension txt --exclude LG-WebOS-CLI

ZeBadge/zeapp/server/src/main/resources/names.txt
aimages/requirements.txt
appifyhub/charts/secrets-check/templates/NOTES.txt
code-stats/src/commonMain/resources/web/info.txt
demo.github.io/robots.txt
```

**5. [SD](https://github.com/chmln/sd#macos)**

Unix's default [`sed`](https://www.gnu.org/software/sed/manual/sed.html) (stream editor) is notoriously awkward to use. `sd` is a cleaner alternative with intuitive syntax and sensible defaults.

Removing chars and whitespace looks like this:

```console
$ echo '"lots((([]))) of special chars"' | sd -s '((([])))' ''
"lots of special chars"

$ echo '"lorem ipsum 23   "' | sd '\s+$' ''
"lorem ipsum 23"
```

Replacing text in a file or in a project looks like this:

```console
$ sd 'window.fetch' 'fetch' http.js
Replaced in http.js

$ sd 'from "react"' 'from "preact"' $(fd --type file)
Replaced in all files
```

**6. [K9S](https://k9scli.io)**

Do you interact with Kubernetes clusters? Kubernetes interaction using `kubectl` can be quite verbose, and `k9s` aims to make it easy, intuitive and usable. Once you enter the `k9s` dashboard, your Terminal becomes a modern graphical user interface!

{:refdef: style="text-align: center;"}
![K9S](/images/posts/k9s-screenshot.png)
*The **k9s** dashboard*
{: refdef}

**7. [jq](https://jqlang.org) & [yq](https://github.com/mikefarah/yq)**

For slicing, filtering, and transforming JSON (`jq`) and YAML (`yq`) directly in the terminal, especially for API control.

**8. [GitHub CLI (gh)](https://cli.github.com)**

Brings pull requests, issues, releases, and GitHub Actions straight into your terminal without having to context-switch to the browser.

**9. [Tokei](https://github.com/XAMPPRocky/tokei)**

A blazingly fast code statistics tool that counts lines of code, comments, and blanks across languages in a repository.

**10. [Glow](https://github.com/charmbracelet/glow)**

Renders Markdown files directly in the terminal with clean formatting and syntax highlighting.

**11. [Colima](https://github.com/abiosoft/colima)**

Lightweight, open-source container runtime for macOS, alternative to Docker Desktop that still works with the standard `docker` command.

**12. [Terraform](https://www.terraform.io) & [Helm](https://helm.sh)**

For managing infrastructure-as-code or Kubernetes deployments.

## The Terminal

Terminal is the main dish of this guide! I used to recommend iTerm2, but I've since moved on to faster, more modern options.

In the age of AI agents, [Rex](https://superlogical.com/rex) (and **Rex Server**) has become a **must-have** for me. Built around `libghostty` with a built-in multiplexer, Rex keeps your terminal sessions, tabs, and panes alive across app restarts, disconnects, and reboots. When you're running multiple coding agents across local and remote machines, being able to detach, switch devices (Mac, Windows, iPhone/iPad, or other Linux servers), and pick up right where every agent left off makes a huge difference:

```console
$ brew install --cask rex-app
```

If you just want a fast, native, GPU-accelerated standalone terminal emulator, [Ghostty](https://ghostty.org) is a great choice:

```console
$ brew install --cask ghostty
```

## Z-Shell framework & prompt

#### Prezto

I used to recommend Oh My Zsh with Powerlevel10k, but **I no longer recommend Oh My Zsh for performance reasons** – as you add plugins, shell startup time degrades noticeably.

Instead, I now use [Prezto](https://github.com/sorin-ionescu/prezto), a lightweight and much faster configuration framework for Zsh, paired with the built-in `paradox` prompt theme.

To install Prezto, clone the repository into `~/.zprezto`:

```console
$ git clone --recursive https://github.com/sorin-ionescu/prezto.git "${ZDOTDIR:-$HOME}/.zprezto"
```

Then configure your modules and prompt theme in `~/.zshrc` (before sourcing `init.zsh`):

```bash
# Load Prezto
zstyle ':prezto:load' pmodule \
  'environment' 'terminal' 'completion' 'autosuggestions' 'history' \
  'prompt' 'git' 'docker' 'utility' 'directory' \
  'syntax-highlighting' 'history-substring-search'
zstyle ':prezto:module:prompt' theme 'paradox'
source "${ZDOTDIR:-$HOME}/.zprezto/init.zsh"
```

Restart your Terminal after this change. You get autosuggestions, syntax highlighting, history substring search, and Git/Docker helpers with snappy startup times.

## Language Version Managers

Rather than installing a single global runtime and fighting version mismatches across projects, I use version managers for each ecosystem:

- **Java – [Jabba](https://github.com/shyiko/jabba):** Lets you list available JDK distributions (`jabba ls-remote`), install whichever one you prefer, and switch between them effortlessly.
- **Node.js – [fnm](https://github.com/Schniz/fnm):** Fast Node Manager written in Rust; automatically switches Node versions when you `cd` into a project (`eval "$(fnm env --use-on-cd)"`).
- **Python – [pipenv](https://pipenv.pypa.io) & [pyenv](https://github.com/pyenv/pyenv):** `pyenv` handles installing and switching Python versions, while `pipenv` manages per-project virtual environments and dependencies.
- **Ruby – [chruby](https://github.com/postmodern/chruby):** Simple, minimal Ruby version switcher.

## Environment Variables

To be future-proof, and to make sure that all of my Java programs run with the same (default) JVM version, I specify the `JAVA_HOME` variable in my `~/.zshrc` file. There are also some other things I configure in that file, like `ANDROID_HOME`, which is useful for automated processes and testing CI, as well as Android Studio's configuration. Android SDK now comes bundled with your Android Studio installation, so you can simply point to that directory.

Here's a trimmed snippet from my `.zshrc` config that sets up Java and the Android SDK, but also updates the global `PATH` to include all of the tools I need.

```bash
# Custom locations
LOCAL_LINKS_HOME=$HOME/bin:/usr/local/bin
SCRIPTS_HOME=$HOME/Scripts
export JAVA_HOME=$(/usr/libexec/java_home)
export ANDROID_HOME=$HOME/Library/Android/sdk
export GRADLE_HOME=/usr/local/Cellar/gradle/5.6.4

# Here's a multi-line PATH hack!
export PATH=$ANDROID_HOME/platform-tools:$PATH
export PATH=$ANDROID_HOME/tools:$PATH
export PATH=$JAVA_HOME/bin:$PATH
export PATH=$SCRIPTS_HOME:$PATH
export PATH=$LOCAL_LINKS:$PATH
```

Oh, `GRADLE_HOME`? Did I mention that you can also install a local distribution of Gradle using `brew install gradle`? All your Gradle-based projects can start using the same Gradle version!

## Code Editors

- **JetBrains IDEs:** I use [JetBrains Toolbox](https://www.jetbrains.com/toolbox-app/) with [settings sync](https://www.jetbrains.com/help/idea/sharing-your-ide-settings.html#IDE_settings_sync) turned on to manage IDE versions and keep configurations consistent across machines.
- **VS Code:** [Visual Studio Code](https://code.visualstudio.com) (`brew install --cask visual-studio-code`) for general-purpose editing and agentic projects.
- **Sublime Text:** Still my go-to for instant, zero-friction text editing (`subl`).

## AI Coding Assistant

My main go-to AI tool for engineering work is [Oh My Pi (`omp.sh`)](https://omp.sh). It's a fast, terminal-native AI coding harness that integrates directly into my shell workflow, handles multi-step codebase tasks, and works across models and tools without locking me into a single AI provider. It also plays great with modern terminals.

### Other tips

- Check for discounts at [Humble Bundle](https://www.humblebundle.com) and [Stack Social](https://www.stacksocial.com/)
- Migrating your scripts? I keep all of mine in a dedicated `~/Scripts` directory – that way I can back them up and restore them easily.
- Migrating Xcode configurations? They're stored in `~/Library/Developer/Xcode/UserData`, including key mappings and color schemes.

I also recommend checking out my [Curated list of Mac tools](/2020/03/22/Mac-Curated-List) for other ideas.
