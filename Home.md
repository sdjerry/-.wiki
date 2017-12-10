Welcome to the - wiki!（用的win7）
学习anaconda好难，现在的Python还没有学好，在安装模块时遇到了问题就想偷懒，看到有anaconda可以自动配置和备份“环境”。觉得很好，可是用好几天anaconda，感觉在原地踏步一样，编程学习里面知识太多了，每天都在接触问题，感觉自己什么都不知道什么都不会。（2017.12.9）
anaconda真的好好方便 终于知道怎么用了 把自己原来在window原来装的python删除 重新安装pycharm 再次启动pytcharm他就能找到用anaconda安装的python,anaconda安装selenium很方便直接用：pip install selemium就可以。原来痛苦好几天的模块安装问题一下子就没有了，心情一下子变舒畅了，苦闷怀疑苦恼了几天终于看到光明了，哈哈！
   用anaconda安装模块成功率很高，比如安装selenium,不用去上网搜索下载安装,然后报错再查找原因。
anaconda换源：
制定清华的源：conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
所有有资源显示源地址：conda config --set show_channel_urls yes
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