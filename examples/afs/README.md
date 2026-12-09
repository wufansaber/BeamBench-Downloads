# AFS 自动对焦案例

在同一套 490 nm 光路中比较扩展 LED 和相干高斯 LD。下表列出相对于独立衍射求解器的数值验证结果。实验条件为理想光学系统、均匀反射晶圆，四路功率采用相同的归一化方式。

| 光源 | 焦差信号零点附近斜率（µm⁻¹） | 四路功率最大相对误差 |
| --- | ---: | ---: |
| LED，光谱半高全宽 20 nm | 0.043468 | 0.0448% |
| 有限高斯 LD，倾斜入射 | 0.014031 | 0.4961% |

![离焦曲线和独立参考解](comparison.png)

## 运行案例

1. 解压 [Windows 便携包](https://github.com/wufansaber/BeamBench-Downloads/releases/tag/v0.1.3)，运行 **BeamBench.cmd**。
2. 通过 **File → Open project** 打开[三维工程](afs-grid50-example.bbproj)，查看光源、光栅、晶圆与探测支路。
3. 打开 **Wave optics**，在研究输入区载入 [LED 设置](LED.settings.json) 或 [LD 设置](LD.settings.json)，点击 **Run** 查看辐照度和扫焦读数。
4. [CSV 曲线](curves.csv)与[完整验证数据](results.json)给出了 21 个高度处的独立计算对照。参数文件采用五个高度，方便在界面中复算。包内 docs/afs-source-validation/README.md 说明完整扫描的重现方法与误差判据。

![三维装配与探测读数](assembly.png)

| LED 结果界面 | LD 结果界面 |
| --- | --- |
| ![LED](LED-screen.png) | ![LD](LD-screen.png) |
