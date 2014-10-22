## ■１，Macならいれるべきツール

・sublime text (http://www.sublimetext.com/)  
おすすめのエディタ

・better touch tool (http://www.boastr.net/)  
Macのトラックパッドをカスタマイズできる

・alfred (http://www.alfredapp.com/)  
ファイルとかアプリを簡単に探して起動できる


## ■環境設定

・Homebrew（ターミナルから簡単にインストールするためのツール）のインストール  
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

・Git のインストール  
$ brew install git

・rbenvとruby-buildのインストール  
$ brew install rbenv ruby-build

・パスの設定  
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile  
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile  
$ exec $SHELL -l  


・rubyのインストール  
$ rbenv install 2.0.0-p481

・railsプロジェクトを作成  
$ mkdir rails_projects

・railsプロジェクトに移動  
$ cd rails_projects

・rubyのローカルバージョン設定  
$ rbenv local 2.0.0-p481

・rubyのバージョン確認  
$ ruby -v

・railsのインストール  
$ gem install rails --no-ri --no-doc  
$ rbenv rehash

■twitterアプリの作成  
$ rails new twitter
$ cd twitter

・config/environments以下の3つのファイルで1行目を以下で書き換え
Twitter::Application.configure do

・rake secretの設定

```
config/initializers/secret_token.rb
require 'securerandom'
def secure_token
  token_file = Rails.root.join('.secret')
  if File.exist?(token_file)
    # Use the existing token.
    File.read(token_file).chomp
  else
    # Generate a new token and store it in token_file.
    token = SecureRandom.hex(64)
    File.write(token_file, token)
    token
  end
end

Twitter::Application.config.secret_key_base = secure_token
```



・rails serverで表示されるか確認 (Ctrl + Cで中止)


## ■投稿、ユーザーをつくる
・tweetを生成
$ rails generate scaffold Tweet content:string user_id:integer

・140字に文字を投稿を制限する
app/models/micropost.rb
class Tweet < ActiveRecord::Base
  validates :content, length: { maximum: 140 }
end
・userを生成
$ rails generate scaffold User name:string email:string

・userとtweetを関連付ける
app/models/user.rb
class User < ActiveRecord::Base
  has_many :tweets
end
app/models/tweet.rb
class Micropost < ActiveRecord::Base
  belongs_to :user
  validates :content, length: { maximum: 140 }
end
・user/showでtweetを表示
app/views/show.html.erb
<p id="notice"><%= notice %></p>

<p>
  <strong>Name:</strong>
  <%= @user.name %>
</p>

<p>
  <strong>Email:</strong>
  <%= @user.email %>
</p>

<%= link_to 'Edit', edit_user_path(@user) %> |
<%= link_to 'Back', users_path %>

<h2>Tweets </h2>
<% @user.tweets.each do |tweet| %>
	<div>
		<%= tweet.content %>
	</div>
	<hr>
<% end %>

・Aboutコントローラー作成
$ rails generate controller About index --no-test-framework

app/views/layouts/application.html.erb
<!DOCTYPE html>
<html>
  <head>
    <title><%= full_title(yield(:title)) %></title>
<link href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css" rel="stylesheet">
    <%= stylesheet_link_tag "application", media: "all",
                                           "data-turbolinks-track" => true %>
    <%= javascript_include_tag "application", "data-turbolinks-track" => true %>
    <%= csrf_meta_tags %>
    <!--[if lt IE 9]>
    <script src="http://html5shim.googlecode.com/svn/trunk/html5.js"></script>
    <![endif]-->
  </head>
  <body>
    <header class="navbar navbar-fixed-top navbar-inverse">
      <div class="navbar-inner">
        <div class="container">
          <%= link_to "sample app", '#', id: "logo" %>
          <nav>
            <ul class="nav pull-right">
              <li><%= link_to "Home",    '#' %></li>
              <li><%= link_to "Help",    '#' %></li>
              <li><%= link_to "Sign in", '#' %></li>
            </ul>
          </nav>
        </div>
      </div>
    </header>
    <div class="container">
      <%= yield %>
    </div>
  </body>
</html>