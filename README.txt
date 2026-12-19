RoboMiniLamp  |  机甲杯第一题  |  C++17 · OpenCV · ROS 2 Jazzy

当前目标
在仿真相机画面里自动标注待激活和已激活两种灯效。程序只订阅 /camera/image_raw，
不会控制仿真，不会改动原来的仿真仓库或 Visual Studio 工程。

从正在运行的仿真开始
1. 保留原来的仿真终端。确认 Image View 能看到 /camera/image_raw。
2. 在 Windows 里把压缩包全部解压。建议放在普通的英文路径，例如 C:\Users\Lenovo\Downloads。
3. 进入解压出的 RoboMiniLamp 文件夹，双击 Start_Lamp.cmd。第一次会在 WSL 内编译。
4. 出现 RoboMini Lamp 窗口，左上角显示 LIVE。拿它和 Image View 对比，确认亮灯位置一致。
5. 单击新窗口，切换英文输入法，按 S。回到解压目录中的 shots 文件夹。
   每次保存会在一个独立的 live_数字 子目录生成 raw.png 原图和 result.png 标注图。
   需要录屏时，把 LIVE 画面和仿真相机同时展示，保留原图供检查误判。

按键
S       保存当前帧和标注结果。控制台会打印保存目录。
1       检查本次截图中的仿真相机画面，预期有一个 Pending (4)。
2       检查练习图，预期中间是 Pending (4)，右边是 Activated (2)。
0       回到实时相机。只有 LIVE + live_ 开头的目录对应实时采集。
Esc     退出本识别程序。仿真由原来的终端管理。
以上按键要在新窗口使用。练习图和截图用于调试，不能替代你的实时采集结果。

理解代码
viewer.cpp   接收相机图像，转换到 BGR，显示并保存。
lamp.hpp     colorOf 按颜色差提取蓝、青或红色亮条。findLights 合并连在一起的像素并滤掉长线。
             darkPlate 检查灯条周围的暗色圆板。detect 以两条相对的灯确定中心，再检查另外两条。
overlay.hpp  在副本上绘制状态文字和方框，保留未画框的原图。
四条亮灯按近似十字排布时标 Pending。检测到完整圆板中只有两条相对灯条时标 Activated。
这里利用了比赛中的灯效组合，默认相对的两条亮灯对应靶面的局部左右。靶面转动后它们也会转动。
完全熄灭、位置不确定的灯板不标。程序不读 /rune/state，不按截图中的固定坐标画框。

使用范围
这是第一题的练习版本。对真实截图已核对过待激活灯效，两条灯亮的已激活状态只在练习图和合成数据上测试过。
视角太斜、灯板裁切、被遮挡、颜色偏差大或距离过远时可能漏检或误判。请用实时画面多保存几组样本复核。
固定靶模式下第一块待激活灯板会保持原状态。等待不会自动得到已激活样本。
请用仿真进度中实际出现的已激活帧再验证。展示两种状态可以用不同的帧。

排查问题
• 找不到窗口或编译出错时，先看黑色终端中第一条 error。不要重复启动 Gazebo。
• 如果不想双击脚本，在解压后的文件夹空白处按住 Shift 右键，选“在终端中打开”。
  在 PowerShell 中运行下面一行。当前文件夹应该能看到 run.sh。
  wsl.exe -d Ubuntu-24.04 --exec bash ./run.sh
• 等待相机时可先按 1 或 2 验证识别程序，再按 0。若 LIVE 仍等待，在原仿真同一个 Ubuntu 环境下运行
  source /opt/ros/jazzy/setup.bash
  ros2 topic hz /camera/image_raw
  看到频率后按 Ctrl+C 结束频率检查。若 rqt 也没图，先检查仿真是否在运行。
• 如果 LIVE 里有亮灯却没有标注，仍可按 S 保存原图。用 raw.png 检查颜色和几何条件。
• CMake 使用 Ubuntu 内的 ROS 2 Jazzy、ament_cmake、rclcpp、sensor_msgs、g++、libopencv-dev。
  run.sh 把生成的构建文件放在 WSL 用户目录的 .cache/robomini-lamp 下。脚本不安装软件。
• 可选的核心自测。在解压目录里的 Ubuntu 终端输入
  g++ -std=c++17 -O2 tests/geometry.cpp -o /tmp/robomini_lamp_geometry
  /tmp/robomini_lamp_geometry
  这是对颜色、转动方向和大小的合成测试，不能代表实拍识别准确率。

提交提醒
保留你自己实测的原图和带标注的结果。报告中说明颜色筛选和几何判断思路、测试条件与局限，
依照考核要求使用 Git 管理自己的代码，遵循团队对引用和辅助工具的规定。
