+ [ ] Add to Slack
+ [ ] Add to the Slack `maintainers` channel
+ [ ] Introduce to existing members
+ [ ] Announce at [Linuxbrew Updates](https://github.com/Linuxbrew/brew/issues/1)
+ [ ] Add to the [GitHub team](https://github.com/orgs/Linuxbrew/teams/core)
+ [ ] Add to the [Bintray organization](https://bintray.com/linuxbrew/organization/edit)
+ [ ] Add to [Google Analytics](https://analytics.google.com) if desired
+ [ ] Add name to *Who Are You?* in [README.md](https://github.com/Linuxbrew/brew/blob/master/README.md#who-are-you)

# Install Linuxbrew

## Clone linuxbrew/brew

```sh
mkdir -p ~/.linuxbrew/bin
git clone https://github.com/Linuxbrew/brew ~/.linuxbrew/Homebrew
ln -s ../Homebrew/bin/brew ~/.linuxbrew/bin/
alias linuxbrew=~/.linuxbrew/bin/brew
```

## Tap linuxbrew/core and linuxbrew/developer

```sh
brew install hub
git config --global hub.protocol https
mkdir -p $(linuxbrew --repo homebrew/core)
cd $(linuxbrew --repo homebrew/core)
hub clone Linuxbrew/homebrew-core .
hub remote add homebrew
hub fork
linuxbrew tap linuxbrew/developer
```

# Merge homebrew/core

Determine the first bottle updated in Homebrew that is not yet in Linuxbrew. Merge that commit into Linuxbrew/core.

```sh
cd $(linuxbrew --repo homebrew/core)
git fetch homebrew
git log --oneline master..homebrew/master | grep 'bottle\.$' | tail
sha1=$(git log --oneline master..homebrew/master | grep 'bottle\.$' | tail -n1 | cut -d' ' -f1)
linuxbrew merge-homebrew --core $sha1
```
