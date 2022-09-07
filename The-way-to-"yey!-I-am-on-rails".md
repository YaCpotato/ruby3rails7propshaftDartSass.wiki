# 手順
## docker-compose.yml作成
```
version: '3'
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - .:/myapp
    ports:
      - '3000:3000'
    depends_on:
      - db
    environment:
      REDIS_URL: redis://redis:6379
    env_file:
      - .env
  db:
    platform: linux/x86_64
    image: mysql:8.0
    volumes:
      - db-store:/var/lib/mysql
      - ./logs:/var/log/mysql
      - ./docker/mysql/my.cnf:/etc/mysql/conf.d/my.cnf
    ports:
      - '3306:3306'
    environment:
      - MYSQL_DATABASE=wawawa
      - MYSQL_USER=wawawa
      - MYSQL_PASSWORD=wawawa
      - MYSQL_ROOT_PASSWORD=wawawa
      - TZ=Asia/Tokyo
volumes:
  db-store:
```
## Dockerfile作成
```
FROM ruby:3.1

RUN apt-get update
RUN apt-get install -y curl apt-transport-https wget
RUN wget -qO - https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -
RUN echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list

RUN apt-get update -qq && apt-get install -y nodejs yarn openssl default-mysql-client vim
RUN mkdir /myapp
WORKDIR /myapp
```
## entrypoint.sh作成
```
set -e

rm -f /myapp/tmp/pids/server.pid

exec "$@"
```
## Gemfile作成
```
source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby "3.1.2"

gem "rails", "~> 7.0.3"
```
## Dockerfile編集
```
+++
COPY Gemfile /myapp/Gemfile
COPY Gemfile.lock /myapp/Gemfile.lock
COPY . /myapp

RUN yarn install
RUN bundle install
```
## Dockerコンテナ起動
```
% docker compose build
% docker compose up -d
```
## rails new
```
% docker compose run /bin/bash
# rails new . -a propshaft
# bundle install
```
## dart-sassのインストール
```
# bundle add dartsass-rails
# rails dartsass:install
```
## bin/devで起動することを確認
```
# bin/dev
```
http://localhost:3000から見えず
## Procfile.dev編集
```
web: bin/rails server -p 3000 -b '0.0.0.0'
css: bin/rails dartsass:watch

```
## Dockerfile編集
1. 3000番ポートを開ける
2. 起動コマンド追記
```
+++
# Add a script to be executed every time the container starts.
COPY entrypoint.sh /usr/bin/
RUN chmod +x /usr/bin/entrypoint.sh
ENTRYPOINT ["entrypoint.sh"]
EXPOSE 3000

# Start the main process.
CMD ["bin/dev"]
```

参考にしたサイト
- https://techracho.bpsinc.jp/hachi8833/2022_03_02/116014