# Install Linuxbrew on Alpine Linux

### Start alpine docker image
```sh
docker run -it alpine /bin/sh
```

### Install dependencies
```sh
apk update
apk add bash build-base curl file git gzip libc6-compat ncurses ruby ruby-dbm ruby-etc ruby-irb ruby-json sudo
```

### Create a user
```sh
adduser -D -s /bin/bash linuxbrew
echo 'linuxbrew ALL=(ALL) NOPASSWD:ALL' >>/etc/sudoers
su -l linuxbrew
```

### Install Linuxbrew/brew
```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"
PATH=$HOME/.linuxbrew/bin:$HOME/.linuxbrew/sbin:$PATH
```

### Update Linuxbrew
```sh
brew update
brew doctor
```