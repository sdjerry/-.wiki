Welcome to the - wiki!（用的win7）
学习anaconda好难，现在的Python还没有学好，在安装模块时遇到了问题就想偷懒，看到有anaconda可以自动配置和备份“环境”。觉得很好，可是用好几天anaconda，感觉在原地踏步一样，编程学习里面知识太多了，每天都在接触问题，感觉自己什么都不知道什么都不会。（2017.12.9）
anaconda真的好好方便 终于知道怎么用了 把自己原来在window原来装的python删除 重新安装pycharm 再次启动pytcharm他就能找到用anaconda安装的python,anaconda安装selenium很方便直接用：pip install selemium就可以。原来痛苦好几天的模块安装问题一下子就没有了，心情一下子变舒畅了，苦闷怀疑苦恼了几天终于看到光明了，哈哈！
   用anaconda安装模块成功率很高，比如安装selenium,不用去上网搜索下载安装,然后报错再查找原因。
anaconda换源：
制定清华的源：

conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/

所有有资源显示源地址：conda config --set show_channel_urls    yes

anaconda官网下载安装：https://www.continuum.io/downloads/

anaconda用法：

查看已经安装的包：
pip list 或者 conda list

安装和更新：

pip install requests

pip install requests --upgrade

或者

conda install requests

conda update requests

更新所有库
conda update --all

更新 conda 自身

conda update conda

更新 anaconda 自身

conda update anaconda

Conda 环境

# 创建一个名为python34的环境，指定Python版本是3.4
conda create --name python34 python=3.4

# 激活某个环境
activate python34 # for Windows

source activate python34 # for Linux & Mac

deactivate python34 # for Windows

source deactivate python34 # for Linux & Mac

# 删除一个已有的环境
conda remove --name python34 --all

作用	命令
python环境目录	~/anaconda/envs
查看已安装的环境	conda info -e
Conda包管理

# 安装xxxx
conda install xxxx

# 查看当前环境下已安装的包
conda list

# 查看某个指定环境的已安装包
conda list -n python34

# 查找package信息
conda search numpy

# 安装package
conda install -n python34 numpy # 如果不用-n指定环境名称，则被安装在当前活跃环境 也可以通过-c指定通过某个channel安装

Conda 更新

# 更新package
conda update -n python34 numpy

# 删除package
conda remove -n python34 numpy

# 更新conda，保持conda最新
conda update conda

# 更新anaconda
conda update anaconda

# 更新python
conda update python

Conda 源

# 添加Anaconda的TUNA镜像
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
# TUNA的help中镜像地址加有引号，需要去掉

# 设置搜索时显示通道地址
conda config --set show_channel_urls yes
