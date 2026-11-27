巡检机器人仿真场景库 v1（Gazebo Fortress / ROS 2 Humble）
================================================================

一、怎么打开（二选一）
  ign gazebo -v 4 s1_corridor.sdf
  ros2 launch ros_gz_sim gz_sim.launch.py world:=$PWD/s1_corridor.sdf

  建议先放一条命令在终端里试：
  cd 到本文件夹的 worlds/ 下，再执行上面的第一条。

  附带的 layout.png 是 12 个场景的俯视对照图，先看一眼布局再开。

二、文件清单（12 个）
  s1_corridor.sdf        S1 直廊基线     20 x 2.0 m，18 m 处有巡检点标记
  s2_corner.sdf          S2 L 形转角     12 + 10 m，宽 1.8 m
  s3_hall.sdf            S3 大厅与柱     12 x 10 m，4 根直径 0.4 m 柱
  s4_doorway.sdf         S4 门洞         门净宽 0.9 m，墙厚 0.2 m，带门楣
  s5_narrow_10.sdf       S5 窄道 1.0 m   4 x 1.0 m
  s6_narrow_08.sdf       S6 窄道 0.8 m   4 x 0.8 m
  s7_crowd.sdf           S7 对向人流     8 x 1.8 m，5 个圆柱行人
  s8_crossing.sdf        S8 横穿         大厅 12 x 10 m，2 个圆柱行人
  s9_change_add.sdf      S9 变化-新增    走廊 + 3 个纸箱
  s10_change_move.sdf    S10 变化-移动   走廊 + 椅子（A 点）+ B 点标记
  s11_occlusion.sdf      S11 遮挡-移除   走廊 + 消防栓 + 挡住它的行人
  s12_glass.sdf          S12 玻璃与反光  走廊 + 半透明玻璃隔断

三、坐标约定
  所有走廊场景：x 为前进方向，原点在走廊起点、地面中心，y 为横向。
  s1 的巡检点在 (18, 0)；s2 的终点在 (12, 10)；其余终点见文件里的 goal_marker。

四、重要说明
  1. 所有模型都是 static。现在只用来"看"和"量"，不参与物理。
     以后加机器人时，机器人才是唯一的动态物体；纸箱、椅子这些道具
     在需要"被推动"或"被移动"时，再把 static 改成 false（或由脚本改位姿）。
  2. 话题前缀用 world 名，例如 /world/corridor_s1/clock、/world/doorway_s4/clock。
  3. 行人是半径 0.25 m、高 1.7 m 的圆柱，只是占位。
     后面用 Python 节点按 scenario.yaml 的轨迹驱动，同时发布真值 TF。
  4. 没有引用任何外部 mesh，所以不依赖模型库，任何机器上都能直接加载。
  5. 尺寸与《仿真场景库设计》一致；改宽度、长度只需改两堵墙的 pose 和 size。

五、常见改动
  改走廊宽度：把 wall_left 的 pose y 从 +1.1 改成 +(half+0.1)，
             wall_right 改成 -(half+0.1)；两根墙的 size x 是长度。
  加一个道具：复制任意一个 <model>，改 name、pose、size 即可。
  删巡检点：删掉 goal_marker 那个 model。

六、校验
  这些文件用 lxml 做过 XML 结构校验，三个插件齐全。
  在 Fortress 里加载时如报"插件找不到"，检查是不是把这份文件用在了
  Harmonic（gz sim）上——那份要换 gz-sim- 前缀。
