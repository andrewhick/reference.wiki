This guide shows how I set up and customise a new Mac for coding, as well as some Windows equivalents.

## Initial installs

Start installing Visual Studio Code.

Open Terminal and:

* set preferred theme (I use Ocean)
* make the window size larger, for example, 120 x 48
* set the profile to open on restart
* go to your home directory and create a .zshrc file: `touch .zshrc` (you'll use this later to customise Terminal)
* `mkdir projects` to create a projects folder
* `cd projects` to enter the directory

In general, with Terminal, if you've installed or reconfigured something, you'll often need to restart Terminal for the changes to take effect.

Then install more tools. Each one might take some time:

* Command Line Developer Tools - essential for computery things. One way to do this is `git --version` (which prompts you to install the tool) or `xcode-select --install`
* [Homebrew](https://brew.sh/) - to help you install other things
* Git: `brew install git`

## Set up Git

[Read Alan Cruikshanks' Git setup guide](https://github.com/Cruikshanks/mac-setup/blob/main/git.md) and:

* set user name
* set email address as the no-reply one

Create or clone the repo you're going to work with. For example, go to `projects` and `git clone https://github.com/andrewhick/reference.git`

On first push you'll need to [set up authentication using a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens):

* set up your personal access token
* cache your personal access token in your keychain

[More information about working with Git](git)

## If you're working with Ruby

* `brew install rbenv`
* `rbenv install -l` to get a list of latest stable versions. If the version you want isn't there, then run brew upgrade ruby-build.rbenv
* `rbenv install 3.3.0` (or whatever the latest version is)
* `rbenv global 3.3.0` (set the global default version) 
* add `eval "$(rbenv init - zsh)"` to .zshrc
* restart Terminal
* `gem install bundler` - installs the thing that helps you install things
* `bundle install` - installs all the things you need for your current repository, based on your repository's Gemfile.lock file

### Ruby troubleshooting

If things don't work, then a combination of the following might help:

* `bundle install`
* `bundle update`
* restart Terminal
* reinstall Ruby

## If you're working with Node

(For example, Middleman uses Node)

* `brew install node`

## Customise VS Code

You can either edit Settings using the user interface or a JSON file. To edit the JSON file, open settings and look for then look for an icon in the top right (curled arrow pointing at document) which opens the custom settings.json file.

I use the following:

```json
{
    "editor.tabSize": 2,
    "editor.occurrencesHighlight": "off", // this stops similar words being highlighted when you click them)
    "editor.scrollBeyondLastLine": false,
    "editor.wordWrap": "on",
    "editor.occurrencesHighlight": "off", // this stops similar words being highlighted when you click them)
    "files.autoSave": "afterDelay",
    "workbench.colorCustomizations": {
        "editorBracketMatch.background": "#00ff",
        "editorBracketMatch.border": "#00ff",
        "editor.selectionBackground": "#26cf", // makes the current selection more prominent (there's no border option)
        "editor.selectionHighlightBackground": "#000e", // less prominent formatting for words similar to those selected
        "editor.selectionHighlightBorder": "#ccfe" // less prominent formatting for words similar to those selected
    },
    "update.showReleaseNotes": false,
    "workbench.editor.tabSizing": "shrink",
    "workbench.iconTheme": "vscode-icons",
    "workbench.colorTheme": "Tomorrow Night Blue"
}
```

Also:

* ensure you can run Code from the shell (command line): https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line (needed for interactive commands like rebase).
* enable Autosave - via settings, default delay is 1 second
* word wrap by default (settings > user > text editor > Word Wrap)

## To make shortcuts in Terminal

For example, you might want to type `be` instead of `bundle exec`:

* open .zshrc
* add, for example, `alias be='bundle exec'`
* restart terminal

## Other general things

* Set Finder to show folders at top of window (Finder > Settings > Advanced)
* Set up tabbing for accessibility testing

## Windows equivalents

* install / update VS Code
* open command prompt (start, cmd) or PowerShell
* set preferred layout - in cmd, right click title bar and select Properties
* try `git --version` to see if Git is installed or needs updating
* install Ruby via [RubyInstaller](https://rubyinstaller.org/) (probably don't need MSYS2 addon)
* install [Node.js](https://nodejs.org/en/download). This includes installing `chocolatey` which is similar to Homebrew on Mac.