# Install Linuxbrew on Ubuntu 12.04 LTS (Precise Pangolin)

# Using Docker

```sh
docker build -t linuxbrew-precise https://raw.githubusercontent.com/Linuxbrew/docker/master/precise/Dockerfile
docker run -it --name=linuxbrew-precise linuxbrew-precise
```

# With sudo

Follow the [Linuxbrew installation instructions](http://linuxbrew.sh/#install-linuxbrew).

# Without sudo

Building glibc 2.23 requires GCC 4.7 or later, and Ubuntu 12 provides GCC 4.6, so install GCC before building glibc.

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin:$PATH
HOMEBREW_NO_AUTO_UPDATE=1 brew install --only-dependencies glibc
HOMEBREW_NO_AUTO_UPDATE=1 brew install --ignore-dependencies gmp isl libmpc mpfr gcc
HOMEBREW_NO_AUTO_UPDATE=1 brew install glibc
```
