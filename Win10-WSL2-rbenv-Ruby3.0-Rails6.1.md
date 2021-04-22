## WSL2
https://qiita.com/kenchan1193/items/74edfc67910b51469b45

## vscode  

VSCodeのWSL上で作業する

拡張機能: Remote Development  
https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack

左下の `><` から

```
Remote-WSL: New Window
```

## ruby いれる
参考: https://qiita.com/Hirororocky/items/d5a035a2a1a7961cf12a

```
# Jaistに変更
sudo sed -i'~' -E "s@http://(..\.)?(archive|security)\.ubuntu\.com/ubuntu@http://ftp.jaist.ac.jp/pub/Linux/ubuntu@g" /etc/apt/sources.list
sudo apt update
sudo apt full-upgrade

# rbenvインストール
git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL -l

# rbenv-buildインストール
mkdir -p ~/.rbenv/plugins
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

# ruby3.0インストール
sudo apt install gcc
sudo apt install build-essential
sudo apt install libssl-dev libreadline-dev zlib1g-dev

rbenv install 3.0.0
rbenv global 3.0.0
```

## Rails いれる

```
gem install rails

# sqlite
sudo apt install libsqlite3-dev
gem install sqlite3

# node.js
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
exec $SHELL -l
nvm install --lts

# yarn
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update && sudo apt install -y yarn

# rails new まずは適当に
rails new Rails6.1_hands_on -T --skip-action-mailer --skip-action-mailbox --skip-action-text --skip-active-storage

rails s
```

```
Webpacker successfully installed 🎉 🍰
```