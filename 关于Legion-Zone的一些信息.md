# 关于Legion Zone的一些信息

### 预装区域
显然Legion Zone只是中国区销售机型上被预装，海外用户使用的应当是Lenovo Vantage

### 实现方式
目前已知的信息为，Legion Zone对笔记本的控制都是通过BIOS提供的ACPI表中定义的[WMI](https://en.wikipedia.org/wiki/Windows_Management_Instrumentation)对象实现的. 关于这款机型ACPI表和WMI对象的更多细节，请参考本仓库wiki中的对应页面

### 有趣的点
~~在与一位朋友共同研究在虚拟机上安装Legion Zone时，发现可以给Legion Zone的安装程序加入`\debug`参数强迫其在任意机器上安装，但Legion Zone在打开时会首先通过WMI检查机器的可调节选项，因此界面中并不会加载任何调节选项~~

