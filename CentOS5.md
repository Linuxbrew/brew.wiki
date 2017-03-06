# Install Linuxbrew on CentOS 5

```sh
# Run CentOS 5 using Docker
docker run -it centos:5

# Install dependencies of Linuxbrew
yum groupinstall 'Development Tools'
yum install curl gcc44 gcc44-c++

# Create the Linuxbrew user
useradd -m -s /bin/bash linuxbrew
echo 'linuxbrew ALL=(ALL) NOPASSWD:ALL' >>/etc/sudoers
su -l linuxbrew

# Install Traveling Ruby
mkdir ~/.traveling-ruby
curl http://d6r77u77i8pq3.cloudfront.net/releases/traveling-ruby-20150715-2.2.2-linux-x86_64.tar.gz | tar -xz -C ~/.traveling-ruby
PATH=$HOME/.traveling-ruby/bin:$PATH

# Install Linuxbrew/brew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"
# Ignore the error message Error: Git must be installed and in your PATH!
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin:$PATH

# Tap Linuxbrew/core
mkdir -p ~/.linuxbrew/Library/Taps/homebrew/homebrew-core
curl -L https://github.com/Linuxbrew/homebrew-core/tarball/master | tar -xz --strip 1 -C ~/.linuxbrew/Library/Taps/homebrew/homebrew-core

# Tap Linuxbrew/dupes
mkdir -p ~/.linuxbrew/Library/Taps/homebrew/homebrew-dupes
curl -L https://github.com/Linuxbrew/homebrew-dupes/tarball/master | tar -xz --strip 1 -C ~/.linuxbrew/Library/Taps/homebrew/homebrew-dupes

# Create symlinks for GCC 4.4
ln -s /usr/bin/gcc44 ~/.linuxbrew/bin/gcc-4.4
ln -s /usr/bin/g++44 ~/.linuxbrew/bin/g++-4.4

# Download cacert.pm for openssl and curl to work around the error:
# curl: (51) SSL: certificate subject name 'anja.haxx.se' does not match target host name 'curl.haxx.se'
curl --insecure https://curl.haxx.se/ca/cacert-2017-01-18.pem -o ~/.cache/Homebrew/openssl--cacert-2017-01.pem

# Install dependencies of Linuxbrew
brew install gcc file-formula git ruby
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