# 看台平面描述语言的几何组合与发布核位

examples/source.txt 是场地方提交的演练源码。examples/scenario.json 保存合成场景、设备回执及交接记录。引用均指本地虚构地点和对象。

## 资料约定

位置和宽高使用场地图尺，数值单位为米。extent 以左下角为基准，本版示例镜像轴沿模块纵向对称线。像素密度为有理数 [分子,分母]，点击栅格使用向下取整。world 内 illustrated_edges 是现场测得的净通道范围两边，边用有理数表示。staging 是低精度终端实际读到的点击坐标。

## 检查交接

使用 Python 3.11 或更新版本，依赖为标准库。根目录执行 `python3 -m unittest -v` 检查输入及字节指纹。运行 `python3 bundle.py` 查看资料清单和源行数，运行 `python3 bundle.py --source` 查看原文。可以传入同结构的目录。manifest.json 保存源码与场景的字节指纹。
