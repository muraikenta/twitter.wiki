### ■favoriteテーブル作成  
・favoriteモデル作成  
$ rails generate model Favorite user_id:integer tweet_id:integer  
$ rake db:migrate

・indexを追加、user_idとtweet_idをセットで一意にする  
**db/migrate/[timestamp]_create_favorites.rb**
```rb
class CreateFavorites < ActiveRecord::Migration
  def change
    create_table :favorites do |t|
      t.integer :user_id
      t.integer :tweet_id

      t.timestamps
    end
    add_index :favorites, :user_id
    add_index :favorites, :tweet_id
    add_index :favorites, [:user_id, :tweet_id], unique: true
  end
end

```

・マイグレーション  
$ rake db:migrate


### ■アソシエーションをつくる  
・favoriteモデル  
**app/models/favorite.rb**
```rb
class Favorite < ActiveRecord::Base
  belongs_to :user
  belongs_to :tweet
end
```

・userモデル  
**app/models/user.rb**
```rb
・・・
  # お気に入り
  has_many :favorites
  has_many :favorite_tweets, through: :favorites, source: :tweet
・・・
```

・tweetモデル  
**app/models/tweet.rb**
```rb
・・・
  has_many :favorites
  has_many :favoriting_users, through: :favorites, source: :user
・・・
```

### ■ルーティング  
**app/config/routes.rb**
```
Rails.application.routes.draw do
  root  'about#index'
  match '/signin',  to: 'sessions#new',         via: 'get'
  match '/signout', to: 'sessions#destroy',     via: 'delete'
  match '/about', to:'about#index', via:'get'
  resources :users do
    member do
      get :following, :followers, :favorite
    end
  end
  resources :tweets do
    member do
      get :favorite
    end
  end
  resources :sessions, only: [:new, :create, :destroy]
  resources :relationships, only: [:create, :destroy]
end
```

### ■favoriteのView  
・お気に入りボタンの設置  
**app/views/tweets/_tweet.html.erb**
```rhtml
<li>
	<%= link_to profile_image_for(tweet.user) %>
  <span class="user">
    <%= link_to tweet.user.name, tweet.user %>
  </span>
  <span class="content"><%= tweet.content %></span>
  <i class="fa fa-reply reply-btn"></i>
  <span id="tweet_<%= tweet.id %>">
    <%= render 'favorites/favorite_btn', tweet: tweet %>
  </span>
  <span class="timestamp">
    Posted <%= time_ago_in_words(tweet.created_at) %> ago.
  </span>
  <% if current_user?(tweet.user) %>
    <%= link_to "delete", tweet, method: :delete,
                                     data: { confirm: "You sure?" },
                                     title: tweet.content %>
  <% end %>
  <div class="reply">
    <%= form_for Tweet.new, url:{ controller: :tweets, action: :reply, id: tweet.id } do |f| %>
      <%= f.hidden_field :reply_to, value: tweet.id %>
      <%= text_area_tag 'tweet[content]', "@#{tweet.user.name}", placeholder: 'reply' %>
      <%= f.submit 'tweet', class: "btn btn-primary" %>
    <% end %>
  </div>
</li>
```

・