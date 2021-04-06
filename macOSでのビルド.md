1. XQuartsのインストール

> XQuarts 2.8以降ではM1アーキテクチャに対応している。

2. autogen.shの修正

> Homebrewでインストールしたlibtoolに含まれているlibtoolizeコマンドはglibtoolizeというコマンド名なので、autogen.shの26行目のlibtoolizeをglibtoolizeに変更する。

3. autogen.sh実行

> ./autogen.sh

4. configure実行

> ./configure --prefix=/opt/GLE

5. make

> make
> make install
