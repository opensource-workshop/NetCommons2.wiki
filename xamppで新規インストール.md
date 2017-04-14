#### １．xamppの直下に移動
#### ２．git clone https://github.com/opensource-workshop/NetCommons2.git osws-nc2
##### ※osws-nc2の部分は何でも良い
#### ３．git checkout -b new-ncsite
##### ※ブランチを作成して切り替えておく　new-ncsiteは何でも良い
#### ４．\xampp\apache\conf\httpd.confを書き換える
`DocumentRoot "/xampplite/htdocs"　→　DocumentRoot "/xampplite/osws-nc2/html"`

`<Directory "/xampplite/htdocs">　→　<Directory "/xampplite/osws-nc2/html">`
#### ５．xamppを起動する
#### ６．http://localhostにアクセスしてNC2のインストール
#### 課題１．インストール後にinstall.inc.phpが変更されるのでコミットする時は注意すること
#### 課題２．インストール後に\templates_c\.gitkeepがいなくなってしまう