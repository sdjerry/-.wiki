Window安装Anaconda后使用命令如下,在控制台，cmd回车输入即可： 
conda list 
但是，显示出错，“conda不是内部或者外部命令”，第一直觉，环境变量没配，这里同样可以在cmd输入： 
path 
即可查看现有的环境变量。 
但是！！！，你会发现，你已经配了环境变量(其实是没有配完整)，你看到的环境变量是： 
; xxx\Anaconda3
然后觉得已经配对了环境变量。其实这个是不完整的，还需要在这个后面加上另一个环境变量： 
;xxx\Anaconda2\Scripts 
这里xxx表示你的Anaconda安装路径很多人喜欢安装在D盘，即在环境变量后面加：(具体步骤，我的电脑-系统属性-高级系统设置-高级-环境变量-系统变量-找到Path，在里面加入下面这个句子，保存) 
;D:\Anaconda3\Scripts 
现在已经可以在cmd控制台中成功输入 
conda list

其实就是需要添加;xxx\Anaconda3和xxx\Anaconda3\Scripts两个才行。
另外也在  打开anaconda自带的 anaconda prompt![anaconda prompt](C:\Users\Administrator\Desktop\anaconda prompt.png)
anaconda控制台来更新或者安装管理。