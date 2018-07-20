These instructions are legacy. Github and bintray require the tls 1.2 protocol for connections, and centos 5 has only version 1.1, so installing Homebrew on centos 5 is not working out of the box anymore. These instructions are here only for historical reasons.

# Install Linuxbrew on CentOS 5 using Docker

```sh
docker build -t linuxbrew-centos5 https://raw.githubusercontent.com/Linuxbrew/docker/master/centos5/Dockerfile
docker run -it --name=linuxbrew-centos5 linuxbrew-centos5
```

# Install Linuxbrew on CentOS 5

```sh
# Fix yum. CentOS 5 is end-of-life as of 2017-03-31
urlgrabber https://gist.github.com/sjackman/132b65c33b62a89c45671e9c605025bc/raw/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo
urlgrabber https://gist.github.com/sjackman/132b65c33b62a89c45671e9c605025bc/raw/libselinux.repo /etc/yum.repos.d/libselinux.repo

# Install dependencies of Linuxbrew
yum install -y curl gcc gcc44 gcc44-c++ make sudo which

# Create the Linuxbrew user
useradd -m -s /bin/bash linuxbrew
echo 'linuxbrew ALL=(ALL) NOPASSWD:ALL' >>/etc/sudoers
su -l linuxbrew

# Install Linuxbrew
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin:$PATH
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"

# Create symlinks for GCC 4.4
ln -s /usr/bin/gcc44 ~/.linuxbrew/bin/gcc-4.4
ln -s /usr/bin/g++44 ~/.linuxbrew/bin/g++-4.4

# Install a recent version of file that supports --print0
HOMEBREW_BUILD_FROM_SOURCE=1 HOMEBREW_NO_AUTO_UPDATE=1 brew install file-formula

# Install dependencies of Linuxbrew
brew install gcc git
brew test gcc

# Update Linuxbrew
brew update
brew doctor
```

## Dealing with locale errors
If GCC fails to install due to locale issues, retry after setting the following:
```sh
LC_ALL=en_US.UTF-8
LANG=en_US.UTF-8
LANGUAGE=en_US.UTF-8
```