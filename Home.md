# このレポジトリについて
このレポジトリではRaspberry Piを使用したロボット開発プロジェクトです。

# 動作環境
- Raspbian Buster
- ROS Melodic

# ROSのセットアップ
セットアップにはRaspberry Piで以下のスクリプトを実行すれば完了します。

[install_ros_melodic_raspi.sh](https://gist.github.com/Miura55/4d7c4002d939280dcc441fa1b210ec15#file-install_ros_melodic_raspi-sh)

## ワークスペースの作成
Rober用にワークスペースを作成します。以下のコマンドを実行することでワークスペースが作成されます。

```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
```
後はREADMEの手順に沿ってコードのクローン、ビルドすれば試していただけます。

https://github.com/Miura55/ros_rober#readme

# DEMO Movie
[![image](https://user-images.githubusercontent.com/24681988/205235324-87a9eb3e-205d-44af-ab58-fa6c9cb1b406.png)](https://youtu.be/Z5F_c2MIDOw)

[![image](https://user-images.githubusercontent.com/24681988/205235632-13b005df-65f4-4f81-8cfc-e061fe13e80b.png)](https://youtu.be/Sp4Mwq5sBfg)

# ブログまとめ

- [ROSで動かすロボットカー作り(きれいに地図を作成できるようにしてみた編)](https://supernove.hatenadiary.jp/entry/2022/06/19/103456)
- [ROSで動かすロボットカー作り(SLAMをできるようにしてみた編その2)](https://supernove.hatenadiary.jp/entry/2022/05/06/013801)
- [ROSで動かすロボットカー作り(SLAMをできるようにしてみた編)](https://supernove.hatenadiary.jp/entry/2022/05/03/220402)
- [ROSで動かすロボットカー作り(ゲームコントローラーで操作できるようにしてみた編)](https://supernove.hatenadiary.jp/entry/2022/04/09/015551)
- [ROSで動かすロボットカー作り(Lidarセンサーを装備してみた編)](https://supernove.hatenadiary.jp/entry/2022/03/17/152949)
- [ROSで動かすロボットカー作り(別PCから遠隔操作できるようにしてみた編)](https://supernove.hatenadiary.jp/entry/2022/01/23/230036)
- [ROSで動かすロボットカー作り(旋回・超音波センサの値を配信できるようになった編)](https://supernove.hatenadiary.jp/entry/2022/01/02/000731)
- [ROSで動かすロボットカー作り(センサーを使って実機走行してみた編)](https://supernove.hatenadiary.jp/entry/2022/01/17/234506)
- [ROSで動かすロボットカー作り(前進・後退だけできるようになった編)](https://supernove.hatenadiary.jp/entry/2021/12/31/235527)

# Contact Me
Twitter: [@k_miura_io](https://twitter.com/k_miura_io)