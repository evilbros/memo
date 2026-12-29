# some links

* https://www.desmos.com/calculator
* http://eugen.dedu.free.fr/projects/bresenham/
* https://www.redblobgames.com/grids/line-drawing.html
* http://incompleteideas.net/book/ebook/the-book.html

# armbian: prevent from sleeping
```
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

# install nodejs

```
wget https://registry.npmmirror.com/-/binary/node/v26.15.1/node-v26.15.1-linux-x64.tar.gz
tar -C /usr/local -xf node-v26.15.1-linux-x64.tar.gz
mv /usr/local/node-v26.15.1-linux-x64 /usr/local/node
rm -rf node-v26.15.1-linux-x64.tar.gz

npm config -g set registry=https://registry.npmmirror.com
```

# install uv

```
curl -LsSf https://astral.sh/uv/install.sh | sh

mkdir -p ~/.config/uv
cat > ~/.config/uv/uv.toml <<EOF
[[index]]
url = "https://mirrors.ustc.edu.cn/pypi/simple"

[[index]]
url = "https://mirrors.aliyun.com/pypi/simple/"
default = true
EOF
```

# install rust

```
# 官方脚本 + 镜像
RUSTUP_UPDATE_ROOT=https://mirrors.aliyun.com/rustup/rustup \
RUSTUP_DIST_SERVER=https://mirrors.aliyun.com/rustup \
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# crates.io 镜像
cat > ~/.cargo/config.toml <<EOF
[source.crates-io]
replace-with = 'aliyun'
[source.aliyun]
registry = "sparse+https://mirrors.aliyun.com/crates.io-index/"
EOF
```

# install docker

```
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://mirrors.ustc.edu.cn/docker-ce/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-compose-plugin
```

# install playwright
```
sudo env PATH="$PATH" npm install -g playwright
sudo sed -i '/mirrors: \[/a\ "https://registry.npmmirror.com/-/binary/playwright",' \
    /usr/local/node/lib/node_modules/playwright/node_modules/playwright-core/lib/coreBundle.js
sudo sed -i '/PLAYWRIGHT_CDN_MIRRORS = \[/a\ "https://registry.npmmirror.com/-/binary/playwright",' \
    /usr/local/node/lib/node_modules/playwright/node_modules/playwright-core/lib/coreBundle.js
sudo env PATH="$PATH" playwright install-deps
playwright install chromium-headless-shell
```

# podman notes

* enable podman-restart.service
* start container with --restart=always
* loginctl enable-linger 1000
* config file:

```
[storage]
driver = "overlay"
graphroot = "/home/user/.podman-data/graph"
runroot = "/home/user/.podman-data/run"
```

# git config

```
[user]
    name = evil
    email = evil@x.com

[push]
    default = simple
[pull]
    rebase = false

[color]
    ui = auto
[diff]
    tool = vimdiff

[core]
    autocrlf = false

[init]
    defaultBranch = main
```

# generate self-signed certificate

```bash
FN=test
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout ${FN}.key -out ${FN}.cert
openssl pkcs12 -inkey ${FN}.key -in ${FN}.cert -export -out ${FN}.pfx
```
