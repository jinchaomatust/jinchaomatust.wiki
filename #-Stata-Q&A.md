# 1. 频率直方图绘制

```
help distplot
distplot variable
```

``recast(area)`` 表示是否着色；``fc()``表示着色透明度，如%25，%50，%75，不加fc()，则默认%100； ``color() ``表示颜色选择，如red，gray等 

```
distplot variable if variable<=20, recast(area) fc(%25) color(red)
```
[source](https://zhuanlan.zhihu.com/p/583647369)