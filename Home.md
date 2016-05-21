# 誤家庭運用メモ

## 構成

### インスタンスたち
* heeler: 踏み台、APTフロント、トリガーポート
* cow: ビルドするマン

### ボリュームたち
* aptrepo=heeler:/dev/vdc=/mnt/store .deb置き場
* store=cow:/dev/vdc=/mnt/store ビルドに使う領域

## システム設定

### ユーザー
* ubuntu(default user): なんでもいい。踏み台とキックにしか使わない。
* builder: uid=1010 で heeler と cow に用意しておく
- cow の /home/builder は /mnt/store/builder に bind mount しておく。heeler の builder は不要。
- heeler の ubuntu から cow の builder に ssh できるようにしておくこと


### パッケージ(heeler)
* lighttpd: /var/www/apt を /mnt/store/apt に bind mount して外から見えるようにしておく

### パッケージ(cow)
TBD


