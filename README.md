# Setup Steps

***Note***: These steps are not complete. Additionally, these commands should work for MacOS and Ubuntu.

1. Setup GitHub SSH key:
    1. Switch to `~/.ssh` folder.
    2. `ssh-keygen -t rsa -b 4096 -a 100` with name of `github_id_rsa`
    3. Add public key as both auth and signing keys at `https://github.com/settings/keys`
    4. `vim` might not be installed so it can be installed with `sudo apt-get install vim`
    5. Add to `~/.ssh/config`:
        ```
        Host github.com
            IdentityFile ~/.ssh/github_id_rsa
            User git
        ```
2. If on Bash, switch to ZSH (`https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH`)
3. Clone this repo, `git clone git@github.com:MJones180/macos_setup.git`, then setup:
    - Git might not be installed so it can be installed with `sudo apt install git`
    - Create `~/.zshrc`
        - Add `source ~/macos_setup/.zshrc` to the first line
        - The conda init should go at the bottom of this file
    - Symlink other source controlled dot files, `ln -s macos_setup/.<file> .<file>`
        - Need to also symlink `.config/ruff`
4. Install the following applications:
    - Dia Browser (`https://www.diabrowser.com`)
    - Google Drive (`https://www.google.com/drive/download/`)
    - Google Gemini
    - Microsoft Outlook
    - Nord Pass (`https://nordpass.com/download/macos/`)
    - Nord VPN (`https://nordvpn.com/download/mac/`)
5. Install `brew` (`https://brew.sh`), then install:
    - Formulae:
        - `clang-format` (If this doesn't work, then do `sudo apt install clang-format`)
        - `fastfetch`
        - `fzf`
        - `lazygit`
        - `node`
        - `parallel`
        - `ruff`
        - `the_silver_searcher`
        - `tree`
        - `vim`
    - Casks:
        - `claude`
        - `ghostty`
        - `mactex` (`TeX` support)
        - `monitorcontrol`
        - `skim`
        - `xquartz`
        - `zotero`
6. Install `claude code` (`https://code.claude.com/docs/en/overview`).
7. Install `miniforge` (`conda` with `M1` support)
    - If on mac, this can be installed as a `brew` Cask
    - Otherwise, install directly (`https://github.com/conda-forge/miniforge`)
8. Setup `oh-my-zsh` (`https://github.com/ohmyzsh/ohmyzsh`) for the terminal
    1. The following `oh-my-zsh` plugins will require manual installation:
        - `zsh-syntax-highlighting` (`https://github.com/zsh-users/zsh-syntax-highlighting`)
        - `zsh-autosuggestions` (`https://github.com/zsh-users/zsh-autosuggestions`)
    2. Install `powerlevel10k` (`https://github.com/romkatv/powerlevel10k`)
9. Clone vim config, `git clone git@github.com:MJones180/vim.git`, then setup:
    1. Create `~/.vimrc` with line `source ~/vim/config.vim`
    2. Install `vim-plug` (`https://github.com/junegunn/vim-plug`)
    3. Run `:PlugInstall` inside `/.vimrc`
10. If on Ubuntu and the ability to SSH in needs to be setup:

        sudo apt update
        sudo apt upgrade
        sudo apt install ssh
        sudo systemctl enable ssh
        sudo ufw allow ssh
        sudo ufw enable
