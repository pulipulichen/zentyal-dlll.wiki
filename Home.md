Welcome to the zentyal-dlll wiki!

參考來源：[Zentyal 3.0動手做模組入門 / Zentyal 3.0 Module Development](http://pulipuli.blogspot.tw/2013/07/zentyal-30.html)

1. 安裝必要資料庫

```
sudo apt-get -y install build-essential gcc zbuildtools fakeroot git pound
```

2. 下載模組框架

```
wget https://raw.github.com/Zentyal/zentyal/master/extra/scripts/zentyal-module-skel
chmod +x zentyal-module-skel
```

./zentyal-module-skel SSH ssh