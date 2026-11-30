# Work Macbook Configs

My configs, scripts, and other files for setting up my work laptop (Macbook M4 16 Inch). Try to keep it as close to my personal Linux machines.

## Preview

![My Sick Setup](./media/preview.png)

## Main Tools

- Window Manager: Aerospace
- Package Manager: Homebrew
- Shell: Zsh
- Terminal Emulator: Kitty
- Browser: Firefox
- IDE: VSCode
- Text Editor: Neovim, Kate
- Windows Remote: Windows App

## Setup Instructions

### Pre-reqs

- Homebrew

### Install Homebrew Packages

``` bash
cd homebrew
brew bundle install
```

### Setup Aerospace

Below is for my Aerospace workflow (0.20.2-Beta). Check [docs](https://nikitabobko.github.io/AeroSpace/guide) in case of changes.

#### 1. Set keyboard shortcut settings

- Go to `Settings -> Keyboard -> Keyboard Shortcuts`
- Leave `Modifier Keys` at defaults; Karabiner-Elements does the swapping (see below)
- In `Windows -> Halves`, change all the tile keybindings to something random since I use those keybindings for aerospace
- Turn off all potential keyboard shortcut conflicts, some are:
  - `Mission Control` shortcuts
  - Most `Windows` shortcuts

#### 1b. Karabiner-Elements (modifier swap)

- Link the config: `ln -sf ~/macos-config-work/karabiner/karabiner.json ~/.config/karabiner/karabiner.json`
- Karabiner only reloads when the symlink itself changes, so after editing the repo file run `touch -h ~/.config/karabiner/karabiner.json`
- PC keyboards (Ctrl, Super, Alt): Ctrl -> Command, Super -> Option, Alt -> Ctrl
- MacBook built-in keyboard: Command and Ctrl swapped
- Outside kitty/VSCode, Ctrl+Left/Right is sent as macOS Control+arrow and `keybindings/DefaultKeyBinding.dict` turns that into word skip/select (works in Chrome; not Teams/TextEdit). Link it: `mkdir -p ~/Library/KeyBindings && ln -sf ~/macos-config-work/keybindings/DefaultKeyBinding.dict ~/Library/KeyBindings/DefaultKeyBinding.dict`. Revert: remove the symlink and the last Karabiner rule
- Inside kitty, Ctrl stays a real Ctrl so nvim/opencode keybinds match Linux
- If Karabiner is ever unavailable: swap the keys per keyboard in `Modifier Keys` instead and restore the cmd bindings in kitty's `macos.conf` (nix-config commit `7fb04e0`)

#### 2. Fix Mission Control Windows Size

Enable Group windows by application, either with:

``` bash
defaults write com.apple.dock expose-group-apps -bool true && killall Dock
```

or in `System Settings → Desktop & Dock → Group windows by application`


#### 3. Turn off 'Displays have separate Spaces'

Either with: 

``` bash
defaults write com.apple.spaces spans-displays -bool true && killall SystemUIServer
```

or in `System Settings → Desktop & Dock → Displays have separate Spaces` and turn it off for more stable experience

#### 4. Setup Aeorospace config

Can add symlink or just copy contents into config file, then refresh config.

``` bash
ln -s aerospace/.aerospace.toml ~/.aerospace.toml
```

## Side Notes

Since this machine is managed by IT with Zscaler, my colleague suggested I use Homebrew only instead of Nix even though I use NixOS on my personal machine and have Nixpkgs setup. This is because Zscaler cert inspection tool often causes trouble with Nix.

Anyways for me, Brewfile + config files + bash scripts will do the "declarative config" approach good enough for now. I may explore using Nix-Darwin + Home Manager later on, but I'm not really an expert on Nix anyways and haven't tried with Mac before only on NixOS.
