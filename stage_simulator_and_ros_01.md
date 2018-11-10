# Stage Simulator と ROS(1)

IM 宮脇

[actuator/Home](Home)

---

## 自作マップを使ったシミュレータを起動する

* 全てのターミナルを閉じる。
* 下記コマンドを実行

```shell
cd
cd catkin_ws/src/navigation_test/launch/simulation/
roslaunch stage.launch
```

* GUI のシミュレーション画面が起動するはず。
* 別ターミナルで`rostopic list`コマンドを実行してみる。
* 実行結果

```shell
/base_pose_ground_truth
/base_scan （仮想的なレーザレンジセンサのデータ）
/clock
/cmd_vel （ロボットに対する速度指令）
/odom （誤差を含むロボットの現在地）
/rosout
/rosout_agg
/tf
```

## コマンドでロボットを動かす

* 下記コマンドを入力するが、Tabキーを活用するので説明を聞くこと。
* コマンドを実行するとロボットが前進し、いつかは壁にぶつかって停止する。
    * `Ctrl+C`でコマンドの実行を停止する。

```shell
rostopic pub /cmd_vel geometry_msgs/Twist "linear:
 x: 0.3
 y: 0.0
 z: 0.0
angular:
 x: 0.0
 y: 0.0
 z: 0.0"  -r 10
```

## キーボードでロボットを動かす

* 新しいターミナルを開いて下記コマンドを入力し、入力したウィンドウでキーを使ってロボットを移動させることができる。

```shell
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

*  `i`：前進、`j`：左旋回、`l`：右旋回、`,`：後退。

## 自作マップでのナビゲーション

* 全てのターミナルを閉じる。
* 下記コマンドを実行

```shell
cd
cd catkin_ws/src/navigation_test/launch/simulation/
roslaunch navigation.launch
```

## Srage シミュレータで障害物を移動させる

* Stage シミュレータ上に配置されている黄色や青の障害物はドラッグ＆ドロップで移動可能。

![Screenshot from 2018-11-10 16-20-41.png](images/Screenshot%20from%202018-11-10%2016-20-41.png)

## 問題

* [前頁](stage_simulator_01)と同様の手順でロボットにゴールを指定してナビゲーションさせなさい。
* 移動中にロボットの前方に壁を置くなどして、動作を観察しなさい。
    * あまり至近距離に障害物を置くと、ロボットは停止してしまう。

---

[actuator/Home](Home)