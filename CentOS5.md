# Install Linuxbrew on CentOS 5

```sh
# Run CentOS 5 using Docker
docker run -it centos:5

# Fix yum. CentOS 5 is end-of-life as of 2017-03-31.
curl -Lo /etc/yum.repos.d/CentOS-Base.repo https://gist.github.com/sjackman/132b65c33b62a89c45671e9c605025bc/raw/CentOS-Base.repo
curl -Lo /etc/yum.repos.d/libselinux.repo https://gist.github.com/sjackman/132b65c33b62a89c45671e9c605025bc/raw/libselinux.repo

# Install dependencies of Linuxbrew
yum install -y curl gcc gcc44 gcc44-c++ make sudo which

# Create the Linuxbrew user
useradd -m -s /bin/bash linuxbrew
echo 'linuxbrew ALL=(ALL) NOPASSWD:ALL' >>/etc/sudoers
su -l linuxbrew

# Install Traveling Ruby
mkdir ~/.traveling-ruby
curl http://d6r77u77i8pq3.cloudfront.net/releases/traveling-ruby-20150715-2.2.2-linux-x86_64.tar.gz | tar -xz -C ~/.traveling-ruby
PATH=$HOME/.traveling-ruby/bin:$PATH

# Install Linuxbrew/brew
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin:$PATH
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"

# Create symlinks for GCC 4.4
ln -s /usr/bin/gcc44 ~/.linuxbrew/bin/gcc-4.4
ln -s /usr/bin/g++44 ~/.linuxbrew/bin/g++-4.4

# Install a recent version of file that supports --print0
HOMEBREW_BUILD_FROM_SOURCE=1 HOMEBREW_NO_AUTO_UPDATE=1 brew install file-formula

# Install dependencies of Linuxbrew
brew install gcc git ruby
brew test gcc

# Remove Traveling Ruby
rm -rf ~/.traveling-ruby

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