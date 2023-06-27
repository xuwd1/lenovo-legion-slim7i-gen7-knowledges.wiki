# 关于Legion Zone的一些信息

### 预装区域
显然Legion Zone只是中国区销售机型上被预装，海外用户使用的应当是Lenovo Vantage

### 实现方式
目前已知的信息为，Legion Zone对笔记本的控制都是通过BIOS提供的ACPI表中定义的[WMI](https://en.wikipedia.org/wiki/Windows_Management_Instrumentation)对象实现的. 关于这款机型ACPI表和WMI对象的更多细节，请参考本仓库wiki中的对应页面

### 与[LenovoLegionToolkit](https://github.com/BartoszCichecki/LenovoLegionToolkit)的兼容性
LenovoLegionToolkit要求此机型安装JYCN39WW以上的BIOS才可以正常使用，但事实上任意版本的BIOS都有可能受到其支持，这是因为如JYCN34WW的版本同样在ACPI表中定义了一系列WMI对象来对机器进行控制。目前并不清楚原作者的用意，但可能是由于JYCN39WW以上的BIOS才支持了CPU交叉负载功耗调节。本仓库的拥有者没有对该项目提交代码的计划。

### 与[LenovoLegionLinux](https://github.com/johnfanv2/LenovoLegionLinux)的兼容性
LenovoLegionLinux目前对此机型的支持不佳. 表现为，除了对模式的调节外，其余功能几乎都不可用，认为这是由于LenovoLegionLinux的实现中的错误的导致的。具体的，其程序在调用WMI方法的实现上与本机型有部分不兼容，并且其对笔记本中的嵌入式控制器(EC)的访问方法是基于对一些旧机型的逆向工程得到的，对本机型并不适用。本仓库的拥有者有向其提交代码，或制作一个专门用于本机型的软件的计划。

### 有趣的点
~~在与一位朋友共同研究在虚拟机上安装Legion Zone时，发现可以给Legion Zone的安装程序加入`\debug`参数强迫其在任意机器上安装，但Legion Zone在打开时会首先通过WMI检查机器的可调节选项，因此界面中并不会加载任何调节选项~~

