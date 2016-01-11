# システム構成
## サーバー
- 本番サーバーはHPと同じものを利用
- PHP + MySQL
- SlimPHPを利用して、WebAPIを提供

## クライアント
- Gulpで管理
- Bootstrap
- Browserify
- ReactをBabelで解釈。ES6も利用可能にする
- Uglify

## テスト環境
### サーバー
- PHPUnit

### クライアント
- PhantomJS
- Jasmine
- Selenium( https://ics.media/entry/5759 )

