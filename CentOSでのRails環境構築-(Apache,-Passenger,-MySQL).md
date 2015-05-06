### さくらのOSインストール
OSインストールから「標準OSインストール」を選択

### sshの手順
①鍵の生成 $ ssh-keygen -t rsa

②サーバーログイン $ ssh ユーザー名@IPアドレス

### ユーザーの追加
$ useradd progate  
$ passwd progate  
パスワードを入力  
  
visudo
```
root    ALL=(ALL)       ALL
progate    ALL=(ALL)    ALL
```
ログアウトし、作成したユーザーでログインし直す。
$ ssh ユーザー名@ドメイン

## Rubyのインストール

### 実行環境構築

$ sudo yum -y update

$ sudo yum install
git make gcc-c++ patch
libyaml-devel libffi-devel libicu-devel
zlib-devel readline-devel
mysql mysql-server mysql-devel sqlite sqlite-devel


### rbenvのインストール

$ cd

$ git clone git://github.com/sstephenson/rbenv.git .rbenv

$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile

$ source .bash_profile

$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

$ exec $SHELL

$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

### Rubyインストール

$ rbenv install 2.0.0-p481

$ rbenv global 2.0.0-p481

$ gem install bundler --no-ri --no-rdoc


## Apache & Passenger のインストール

### Apacheのインストール

**必要なパッケージのインストール**

$ sudo yum install httpd httpd-devel curl-devel

**自動起動の設定**

$ chkconfig /etc/init.d/httpd

$ sudo chkconfig httpd on

$ chkconfig --list httpd

### Passengerのインストール

$ gem install passenger --no-ri --no-rdoc

$ sudo chmod o+x /home/ユーザー名

$ passenger-install-apache2-module

**sudo vi /etc/httpd/conf.d/passenger.conf**

LoadModule~の部分はpassenger-installのときに出てくるやつをコピペ

```
LoadModule passenger_module /usr/local/rbenv/versions/1.9.3-p392/lib/ruby/gems/1.9.1/gems/passenger-4.0.5/libout/apache2/mod_passenger.so
PassengerRoot /usr/local/rbenv/versions/1.9.3-p392/lib/ruby/gems/1.9.1/gems/passenger-4.0.5
PassengerDefaultRuby /usr/local/rbenv/versions/1.9.3-p392/bin/ruby

<VirtualHost *:80>
  ServerName sample
  DocumentRoot /var/www/html/progate/public
  RailsEnv production
  <Directory /var/www/html/progate/public>
    AllowOverride all
    Options -MultiViews
  </Directory>
</VirtualHost>
```

### サーバー再起動
$ sudo service httpd restart

### railsのインストール
$ gem install rails --no-ri --no-doc

$ rbenv rehash


### (必要ならば)ImageMagickのインストール

$ sudo yum install ImageMagick ImageMagick-devel

## Railsプロジェクトの作成
$ cd  
$ mkdir rails_projects  
$ cd rails_projects  
$ rails new progate  
$ cd progate  

### git
$ git init  
$ git add .  
$ git commit -am "first commit"  
$ git remote add github githubのリポジトリのURL  
$ git config --global user.email "test@example.com"  
$ git config --global user.name "Your Name"  
$ git pull github master  
CONFLICTがたくさん起きたら
$ git checkout --theirs .  
$ bundle install  
nokogiriがインストールできないとでたら、以下を入力 

$ sudo yum install libxml2-devel libxslt-devel

シンボリックリンクの作成  
$ sudo ln -s /home/ユーザー名/rails_projects/progate /var/www/html/progate

## MySQLのインストール

**Gemfile(追記)**

```
group :production do
  gem 'mysql2'

end
```

## MySQL初期化処理

```
sudo service mysqld start #初回の初期化処理
sudo mysqladmin -u root password pass(=passは任意のpassword※あとで使う)
sudo /sbin/chkconfig mysqld on
```

## MySQLをutf-8に

$ mysql --help | grep my.cnf

my.cnfの場所を調べて、

$ vim (my.cnfの場所)

http://babiy3104.hateblo.jp/entry/2014/02/13/000219

$ rake db:migrate RAILS_ENV=production

## databaseの作成

```
#db作成
mysql -u root -p
#password入力(先のmysqlで作った任意のpassword)
mysql> create database DB名 default character set utf8;
#ユーザーの作成（権限も与える）
mysql> GRANT ALL ON *.* TO ユーザ名@"localhost"IDENTIFIED BY "パスワード";
mysql exit;
```

$ bundle install --path vendor/bundle

**config/database.yml**

```
production:
  adapter: mysql2
  reconnect: false
  encoding: utf8
  database: DB名
  pool: 5
  username: ユーザー名
  password: パスワード
  socket: /var/lib/mysql/mysql.sock
```