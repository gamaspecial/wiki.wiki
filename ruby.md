https://study-process-r.hatenablog.com/entry/2019/07/25/120000#-rails-new%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E5%AE%9F%E8%A1%8C
https://yamap55.hatenablog.com/entry/2014/11/09/225409
https://qiita.com/hakshu/items/98ed12c32da97474b68d

## ruby
インストール
```
choco install ruby # latest
choco install ruby --version=2.6.4.1 --force

```

固定
```
choco pin add -n=ruby --version=2.6.4.1
```

環境変数設定
```
set path=%path%;C:\ruby30\bin
```

## devkit
```
choco install ruby.devkit

or...
```

## rails

gem
```
gem install bundler
gem install rails
```

## create project

```
rails new ${project_name} -BCMT --skip-coffee -d ${db_name}
```

```
bundle lock --add-platform x64-mingw32 x86-mingw32
```

