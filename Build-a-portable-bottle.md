The bottles for `binutils`, `patchelf` and `zlib` are special. Because they are installed before `glibc`, they must be able to run on host systems using an older version of `glibc`. Linuxbrew supports host systems with `glibc` 2.5 and newer. We use CentOS 5 with `glibc` 2.5 to build portable bottles.

Follow [these instructions to install CentOS 5 on Docker](https://github.com/Linuxbrew/brew/wiki/CentOS5) up until "Install dependencies of Linuxbrew". Stop before `brew install gcc git ruby`.

Build a portable bottle for `binutils`.

```sh
export HOMEBREW_NO_AUTO_UPDATE=1
brew install --build-bottle binutils
brew bottle binutils
````

Add the `sha256` of the bottle to the `binutils` formula.

```sh
brew edit binutils
```

Test the bottle.

```sh
version=$(brew list --versions binutils | sed 's/.* //')
brew remove binutils
brew install ./binutils-$version.x86_64_linux.bottle.tar.gz
brew test binutils
```

Upload the bottle to Bintray.

```sh
curl -u$BINTRAY_USER:$BINTRAY_KEY -T binutils-$version.x86_64_linux.bottle.tar.gz "https://api.bintray.com/content/linuxbrew/bottles/binutils/$version/binutils-$version.x86_64_linux.bottle.tar.gz?publish=1"
```


Commit and push the formula to GitHub.

```sh
git commit binutils.rb -m"binutils: update $version bottle for Linuxbrew.

This portable bottle was built using glibc 2.5 on CentOS 5."
git push
```
