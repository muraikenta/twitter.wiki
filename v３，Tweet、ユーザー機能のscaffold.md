### ■Twitterアプリの作成・環境設定  
$ rails new twitter  
$ cd twitter

・config/environments以下の3つのファイルで1行目を以下で書き換え  
```
Twitter::Application.configure do
```

・rake secretの設定  
**config/initializers/secret_token.rb**
```rb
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

・Gemfileを以下からコピー  
https://github.com/muraikenta/twitter/blob/master/Gemfile  
の内容をアプリ直下のGemfileに書き換え

・Gemでライブラリをいれる  
$ bundle install --without production  
$ bundle update  
$ bundle install


・rails serverで表示されるか確認 (Ctrl + Cで中止)


### ■Tweet、ユーザーをつくる  
・tweetをscaffoldで生成  
$ rails generate scaffold Tweet content:string user_id:integer  

$ rake db:migrate  

・140字に文字を投稿を制限する  
**app/models/tweet.rb**  
```rb
class Tweet < ActiveRecord::Base
  validates :content, length: { maximum: 140 }
end
```


・userをscaffoldで生成  
> **【課題】**  
> name:string  
> email:string  
> をカラムにもつUserモデルをscaffoldしてください。

  
・マイグレーション（データベースに反映させる）  
$ rake db:migrate

・userとtweetを関連付ける  
**app/models/user.rb**  
```rb
class User < ActiveRecord::Base
  has_many :tweets
end
```

**app/models/tweet.rb**
```rb
class Tweet < ActiveRecord::Base
  belongs_to :user
  validates :content, length: { maximum: 140 }
end
```

・user/showでtweetを表示  
**app/views/users/show.html.erb**  
```rhtml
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
```  

### ■CSS、.gitignoreをコピー  
・app/assets/stylesheets/custom.css.scssをコピー    https://github.com/muraikenta/twitter/edit/master/app/assets/stylesheets/custom.css.scss  
からコピペ

.gitignoreをコピー  
https://github.com/muraikenta/twitter/blob/master/.gitignore  
からコピペ

・サンプルコードはbranchのchapter3を参照
https://github.com/muraikenta/twitter/tree/chapter3　　


・app/assets/stylesheets/scaffold.css.scssを削除

・sublime text にpackage controlを導入
「View > Show Console」でコンソール画面を出して、以下をコピペ
```
import urllib2,os; pf='Package Control.sublime-package'; ipp = sublime.installed_packages_path(); os.makedirs( ipp ) if not os.path.exists(ipp) else None; urllib2.install_opener( urllib2.build_opener( urllib2.ProxyHandler( ))); open( os.path.join( ipp, pf), 'wb' ).write( urllib2.urlopen( 'http://sublime.wbond.net/' +pf.replace( ' ','%20' )).read()); print( 'Please restart Sublime Text to finish installation') 
```

・scssのシンタックス追加
- ⌘ Shift + Pで package controlを呼び出し、install Packageを選択
- scssを選択