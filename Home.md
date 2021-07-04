Welcome to the mykenkyu wiki!
## ローカルサーバが更新されない時
`
  // config.file_watcher = ActiveSupport::EventedFileUpdateChecker `
>
`
  config.file_watcher = ActiveSupport::FileUpdateChecker #更新されないやつ
`
# アプリケーション(mykenkyu)を作る。
` rails new "mykenkyu" `
# コントローラを生成する。
` rails generate controller god `
*  app/models/god_controller.rbでコントローラーを操作
*  config/routes.rbでアドレスと関数を結びつける。
# クエリパラメータを使う
http://アドレス?名前=値&名前=値&...
`  
   if params['msg']!= nil then
       msg= 'Hello, '+params['msg']+'!'   
   else  
      msg= 'this is sample page.'  
   end  
`
# ビューを利用する。
views/god/以下にコントローラーの添付ファイルを用意する。
* views/god/index.html.erb
* assets/stylessheets/god.scss
* views/layouts
  headタグの編集（webページ全体）
