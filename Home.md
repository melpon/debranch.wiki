# 誤家庭運用メモ

## 構成

### インスタンスたち
* heeler: 踏み台、APTフロント、トリガーポート
* cow: ビルドするマン

### ボリュームたち
* aptrepo=heeler:/dev/vdc=/mnt/store --- .deb 置き場
* store=cow:/dev/vdc=/mnt/store --- ビルドに使う領域

## システム設定

### ユーザー
* ubuntu(default user): なんでもいい。踏み台とキックにしか使わない。
* builder: uid=1010 で heeler と cow に用意しておく
    - cow の /home/builder は /mnt/store/builder に bind mount しておく。heeler の /home/builder は空でよい。
    - heeler の ubuntu から cow の builder に ssh できるようにしておくこと

### パッケージ(heeler)
* lighttpd: /var/www/apt を /mnt/store/apt に bind mount して外から見えるようにしておく
* apt-utils

### パッケージ(cow)
> $ sudo apt-get install $(< depends)

で足りるはず


## デイリービルド
cow に builder でログインして
> $ ./build-all-packages -c -k -r

で deb/ に生成されるので、TBD

## トリガービルド
cow に builder でログインして
> $ ./build-all-packages --inc={ここに,パッケージ名を,並べる} -c -r -k -a

で deb/ に生成されるので、TBD

## 処理系の追加
TBD

## APTレポジトリ
TBD

