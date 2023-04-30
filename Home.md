Welcome to the yt-dlp-pro wiki!


Installation
colons edited this page Apr 7, 2023 · 13 revisions
Pages 6

[Home](https://github.com/yt-dlp/yt-dlp/wiki)
[FAQ](https://github.com/yt-dlp/yt-dlp/wiki/FAQ)
[Forks](https://github.com/yt-dlp/yt-dlp/wiki/Forks)
[Installation](https://github.com/yt-dlp/yt-dlp/wiki/Installation)

    [Using the release binary](https://github.com/yt-dlp/yt-dlp/wiki/Installation#using-the-release-binary)
    [With pip](https://github.com/yt-dlp/yt-dlp/wiki/Installation#with-pip)
    [Third-party package managers](https://github.com/yt-dlp/yt-dlp/wiki/Installation#third-party-package-managers)
    [Linux/MacOS](https://github.com/yt-dlp/yt-dlp/wiki/Installation#linuxmacos)
    [Homebrew](https://github.com/yt-dlp/yt-dlp/wiki/Installation#homebrew)
    [pacman](https://github.com/yt-dlp/yt-dlp/wiki/Installation#pacman)
    [APT](https://github.com/yt-dlp/yt-dlp/wiki/Installation#apt)
    [MacPorts](https://github.com/yt-dlp/yt-dlp/wiki/Installation#macports)
    [Alpine Linux](https://github.com/yt-dlp/yt-dlp/wiki/Installation#alpine-linux)
    [Windows](https://github.com/yt-dlp/yt-dlp/wiki/Installation#windows)
    [Scoop](https://github.com/yt-dlp/yt-dlp/wiki/Installation#scoop)
    [Chocolatey](https://github.com/yt-dlp/yt-dlp/wiki/Installation#chocolatey)
    [winget](https://github.com/yt-dlp/yt-dlp/wiki/Installation#winget)
    [Android](https://github.com/yt-dlp/yt-dlp/wiki/Installation#android)

[Plugin Development](https://github.com/yt-dlp/yt-dlp/wiki/Plugin-Development)

    [Plugins](https://github.com/yt-dlp/yt-dlp/wiki/Plugins)

Clone this wiki locally

You can install yt-dlp either using one of the official releases, or with your favorite package manager

    If you are unfamilar with the command line, you may use one of the many third-party GUIs available

Using the release binary

You can simply download the [correct binary file](https://github.com/yt-dlp/yt-dlp#release-files) for your OS

Windows Linux MacOS Other variants

In UNIX-like OSes (MacOS, Linux, BSD), you can also install the same in one of the following ways:

sudo curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp
sudo chmod a+rx /usr/local/bin/yt-dlp  # Make executable

sudo wget https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -O /usr/local/bin/yt-dlp
sudo chmod a+rx /usr/local/bin/yt-dlp  # Make executable

sudo aria2c https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp --dir /usr/local/bin -o yt-dlp
sudo chmod a+rx /usr/local/bin/yt-dlp  # Make executable

To update, run:

sudo yt-dlp -U

With [pip](https://pypi.org/project/pip)

You can install the [PyPI package](https://pypi.org/project/yt-dlp) with:

python3 -m pip install -U yt-dlp

You can install without any of the optional dependencies using:

python3 -m pip install --no-deps -U yt-dlp

If you want to be on the cutting edge, you can also install the master branch with:

python3 -m pip install -U pip setuptools wheel
python3 -m pip install --force-reinstall https://github.com/yt-dlp/yt-dlp/archive/master.tar.gz

On some systems, you may need to use py or python instead of python3

To update, run:

python3 -m pip install -U yt-dlp

Third-party package managers

Note: These packages are manitained by third-parties and may not be up-to-date. Please report any issues to the respective package maintainers
Packaging status
Linux/MacOS
[Homebrew](https://formulae.brew.sh/formula/yt-dlp)

macOS or Linux users that are using Homebrew can also install it by:

brew install yt-dlp

To update, run:

brew upgrade yt-dlp

[pacman](https://archlinux.org/packages/community/any/yt-dlp/)

Arch Linux users can install it from the official community repository:

sudo pacman -Syu yt-dlp

pacman will now automatically download the correct dependencies and keep the package up-to-date whenever you update your system with:

sudo pacman -Syu

[APT](https://en.wikipedia.org/wiki/APT_(software))

You can download and install yt-dlp for recent Ubuntu and other related Debian-based distributions by adding the [this PPA](https://launchpad.net/~tomtomtom/+archive/ubuntu/yt-dlp)

sudo add-apt-repository ppa:tomtomtom/yt-dlp    # Add ppa repo to apt
sudo apt update                                 # Update package list
sudo apt install yt-dlp                         # Install yt-dlp

Your system's package manager will now automatically download the correct dependencies and keep the package updated with the rest of your system whenever you run:

sudo apt update
sudo apt install yt-dlp

[MacPorts](https://ports.macports.org/port/yt-dlp/)

You can install yt-dlp on macOS using MacPorts:

sudo port install yt-dlp

To update, run:

sudo port selfupdate
sudo port upgrade yt-dlp

[Alpine Linux](https://alpinelinux.org/)

Make sure you're on the latest version (or edge) - older versions don't receive updates for community repo.

To install yt-dlp on Alpine Linux:

doas apk -U add yt-dlp

Or alternatively, without any optional dependencies:

doas apk -U add yt-dlp-core

yt-dlp should upgrade with your system. If you want to do that explicitly:

doas apk -U upgrade yt-dlp

To uninstall:

doas apk del yt-dlp

On [postmarketOS](https://postmarketos.org/) you might have to use sudo instead of doas.
Windows
[Scoop](https://scoop.sh/)

scoop install yt-dlp

To update, run:

scoop update yt-dlp

[Chocolatey](https://community.chocolatey.org/packages/yt-dlp)

choco install yt-dlp

To update, run:

choco upgrade yt-dlp

[winget](https://docs.microsoft.com/en-us/windows/package-manager/winget/)

winget install yt-dlp

To update, run:

winget upgrade yt-dlp

Android

You can use yt-dlp on Android using [Termux](https://termux.dev/). Once Termux is installed, open it and run the following commands:

termux-setup-storage       # Allow termux to download files into your phone's storage
pkg update && pkg upgrade  # Update all packages
pkg install python         # Install python
pip install -U yt-dlp      # Install yt-dlp
pkg install ffmpeg         # OPTIONAL: Install ffmpeg

To update, run:

pip install -U yt-dlp