react-native 初始化和调试

初始化命令：

react-native init <项目名称>

例如：react-native init tootoo

调试步骤

（1）先开启react-native 服务: react-native start
注意：将目录切换到<项目名称>下

（2）然后再开发相应的模拟器，如果是Android，有：sdk里面模拟器，或者模拟神器 或者Android手
机，如果是ios，可以直接打开xcode自动的模拟器。

（3）最后运行安装：Android环境：react-native run-android;ios环境：react-native run-ios;

注意：输入命令时，先将目录切换到<项目名称>下

当修改完成后要在手机或者模拟器上看时，执行摇晃一下手机出现浮动框，选择Reload，就ok了，如是ios则需要点击控制栏里面的刷新就行。
