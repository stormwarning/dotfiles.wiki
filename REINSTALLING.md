# THE RE-INSTALL
## PRE
1. Clone drive with SuperDuper
2. De-authorize iTunes/iCloud
3. De-authorize Adobe
4. Disconnect Dropbox

## POST
- Sign-in to iCloud
- Run Software Update

1. **Basic Access**
    * Install [Google Chrome]
    * Install [Dropbox]
        * Sync Solarized, 1Password, wallpaper
    * Install [1Password] and browser extensions
2. **Basic Environment**
    * Install Command-line Tools
        * `xcode-select --install`
    * Install [Homebrew]
        * `ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
    * Install oh-my-zsh
        * `brew install wget`
        * `wget --no-check-certificate https://github.com/robbyrussell/oh-my-zsh/raw/master/tools/install.sh -O - | sh`
        * `brew install git`
    * Clone .dotfiles
        * `ln -f .dotfiles/zsh/sturm-drang.zsh-theme .oh-my-zsh/themes/sturm-drang.zsh-theme`
        * Run `.osx` to set OS-level prefs
    * Install toolchain
        * `gem install sass`
        * `brew install node`
        * `npm install grunt-cli bower yo`
    * Install Coda2
    * Install [CodeKit]
    * Install [Tower]
    * Install [Kaleidoscope]
    * Install [MAMP Pro]
3. **Working Files**
    * Restore Projects folder
        * Reset Project SSH keys
        * Check git status
4. **Essential Utilities**
    * Set up Mail account
    * Install [Transmit]
    * Install [Hazel]
    * Install [Bartender]
    * Install [Alfred]
    * Install Cloud
    * Install Writer
    * Install FontCase and setup base collection
        * Fetch metadata from Typedia
        * or, load Library
    * Install Fantastical
    * Install [Rdio]

*Restart computer*


### FORK
#### Home
* Install Adobe Creative Cloud
    * Lightroom catalog
    * Configure Lightroom prefs
    * Configure Lightroom presets
* Check FontCase


#### Work
* Install Harvest
* Set up Time Machine backups
* Install MS Office
    * Install Lync
    * Run Office AutoUpdate
* Check FontCase
* Install Parallels
* Install Adobe Creative Cloud
    * Lightroom catalog
    * Configure Lightroom prefs
    * Configure Lightroom presets
    * Install [CSSHat]
* Check FontCase


### GOING FORWARD
*Clone drive from this point*

* Add VMs to Parallels
