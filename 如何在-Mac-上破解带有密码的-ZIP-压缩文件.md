# 一、下载 Homebrew
可以直接在 [Homebrew 官网](https://brew.sh/index_zh-cn) 下载（最好使用ladder）。或者参考关于[如何下载 Homebrew 的教程](https://blog.csdn.net/qq_42351033/article/details/116566478?spm=1001.2014.3001.5501) 。
# 二、安装 fcrackzip
安装fcrackzip 压缩工具。打开终端（在**聚焦搜索**中搜索**terminal**,选中终端），在命令行中输入：
``` python
brew install fcrackzip
```
然后回车即可安装。
## 三、关于 fcrackzip 的参数
在终端输入 fcrackzip -h 命令可以查看关于压缩时的详细参数
## 四、使用 fcrackzip 解压带密码的压缩文件
在终端中输入命令：
``` python
fcrackzip  -b -c 'aA1' -l 1-10 -u
```
然后在命令后面加上解压文件的绝对路径（直接把你的文件拖动到终端也可），如：
``` python
fcrackzip  -b -c 'aA1' -l 1-10 -u fcrackzip -v -b -c 'aA1' -l 1-10 -u /Users/Downloads
```
**建议**

建议把文件名改为纯英文字母，比如 aaa 等，因为有的粉丝的文件名包括但不限于 反斜杠 \ 、空 格、特殊符号如 #，%，*，[，<，《，+，& 等。

最后按下 Enter 键，然后等待 fcrackzip 暴力破解密码就行，破解时间与密码的复杂度和硬件的性能相关。

————————————————
版权声明：本文为博主原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接和本声明。
                        
原文链接：https://blog.csdn.net/qq_42351033/article/details/117826817






