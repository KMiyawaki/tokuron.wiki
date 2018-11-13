# ロボットの姿勢を指定する

[Home](Home)

---

## move_base にコマンドを送る（改）

* ゴールに到着した際に特定の方向を向かせたい場合は次のようにする。
* `import`を追加。

```python
import math
import tf
```

* `MoveBaseGoal`の`target_pose.pose.orientation`がロボットの姿勢をクォータニオンで表現している。
    * [move_base_msgs/MoveBaseGoal Message](http://docs.ros.org/fuerte/api/move_base_msgs/html/msg/MoveBaseGoal.html)
* オイラー角からクォータニオンに変換して代入する。

```python
    goal.target_pose.pose.position.x = 5.5
    goal.target_pose.pose.position.y = 1.2
    quat = tf.transformations.quaternion_from_euler(0, 0, math.radians(45))
    goal.target_pose.pose.orientation.x = quat[0]
    goal.target_pose.pose.orientation.y = quat[1]
    goal.target_pose.pose.orientation.z = quat[2]
    goal.target_pose.pose.orientation.w = quat[3]
```

---

[Home](Home)
