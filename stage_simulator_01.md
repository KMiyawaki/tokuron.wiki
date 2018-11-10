# Stage Simulator (1)

2次元平面上を動くロボットのシミュレーション

IM 宮脇

[actuator/Home](Home)

---

## Stage のサンプルを実行する

* 参考 [ROS stage のページ](http://wiki.ros.org/stage)

* ターミナルを全て閉じて開き直し、以下のコマンドを実行。

```shell
roslaunch turtlebot_stage turtlebot_in_stage.launch
```

### 画面の説明

* Stage が生成したシミュレーションの世界

![Screenshot from 2018-08-29 09-26-01.png](wiki/images/2188994898-Screenshot%20from%202018-08-29%2009-26-01.png)

* RViz （**重要**）
    * ROS のシステムで頻繁に使用する可視化ソフト。
    * 今回のサンプルではあらかじめ取得されている地図上にロボットが置かれている様子が表示されている。

![Screenshot from 2018-08-29 09-30-47.png](wiki/images/3409191766-Screenshot%20from%202018-08-29%2009-30-47.png)

* Joint State Publisher
    * GUI 上でロボットの関節角を設定するソフト。特に使用しない。

![Screenshot from 2018-08-29 09-30-25.png](wiki/images/963433937-Screenshot%20from%202018-08-29%2009-30-25.png)

## ロボットのナビゲーション

* ロボット用語としてのナビゲーションは、任意の位置にロボットを自律移動させることを指す。次の 2 つのステップから成る。

1. 自己位置推定
2. 障害物回避しながら目標位置への移動

### 自己位置推定

* あらかじめ取得された地図の形と、ロボット搭載の LRF から得られたデータを比較することでロボットが現在地図上のどこにいるかを推定する。
* RViz 上で`2D Pose Estimate`ボタンをクリックし、地図上のロボットがいるであろう場所から向いている方向に向かって左ドラッグして離す。
* LRFのデータ（赤い細い線で示されている）が地図の壁とおおよそ一致すればOK。
* **注意** 
    * このシミュレーションではもともとロボットの自己位置推定が完了した状態で始まっているので、推定の効果が分かりにくいかもしれない。
    * しかし、実際のロボットは電源投入時に地図のどこに置かれたかはわからないため、自己位置推定は必須である。

![Screenshot from 2018-08-29 10-07-25.png](wiki/images/3907804794-Screenshot%20from%202018-08-29%2010-07-25.png)

### ナビゲーションゴールの指定

* RViz 上で`2D Nav Goal`ボタンをクリックし、ゴール地点でロボットを向かせたい方向に向けて左ドラッグして離す。

![Screenshot from 2018-08-29 10-15-24.png](wiki/images/209347187-Screenshot%20from%202018-08-29%2010-15-24.png)

* 経路が計算され、ナビゲーションが始まる。ゴールに到着し、指定された方向を向くと終了する。

![Screenshot from 2018-08-29 10-15-30.png](wiki/images/2920154783-Screenshot%20from%202018-08-29%2010-15-30.png)

## 参考文献

* [How to Use Player/Stage](http://player-stage-manual.readthedocs.io/en/stable/)

---

[actuator/Home](Home)