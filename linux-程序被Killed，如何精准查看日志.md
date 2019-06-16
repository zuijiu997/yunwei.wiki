# linux 程序被Killed，如何精准查看日志
1.网上查经常是，查看日志，需要达到文件夹 log 找messages
cd /var/log/ 
 
发现massage是按天储存的，且当天的文件不显示，小白很无奈

2.在日志文件找kill
vi maillog-20180701 以编辑方法或者 可以通过cat 或tail 命令来查看

发现也看不懂什么

3.直接寻找错误，发现一个好方法：
dmesg | egrep -i -B100 'killed process'

## 或:
egrep -i 'killed process' /var/log/messages<br>
egrep -i -r 'killed process' /var/log<br>

## 或:
journalctl -xb | egrep -i 'killed process'<br>
 
把最近的killed process信息都输出了。感谢博客https://blog.csdn.net/green1893/article/details/78192017

4.参数说明
total-vm:31354724kB, anon-rss:30636060kB, file-rss:476kB, shmem-rss:0kB
1
我这个报错信息 
百度说 RSS：指明了当前实际占用了多少内存 
内存是30的，anon-rss值为30636060kBkB.RSS代表“驻留集大小”，即当前在进程中为RAM分配的内存量。file-rss是交换文件中对于该系统中所有进程为0KB的内存量。

明显的内存不够用了，接下来调代码啦
--------------------- 
作者：水...琥珀 
来源：CSDN 
原文：https://blog.csdn.net/shuihupo/article/details/80905641 
版权声明：本文为博主原创文章，转载请附上博文链接！
