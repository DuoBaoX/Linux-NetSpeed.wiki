在之前的文章里我说过：对于出口带宽，我们常常采用BBR，锐速等TCP加速软件来争夺带宽提高自己的速度。

但是原版的BBR并没有太多侵略性，在这个人人都用TCP加速的大环境下，BBR的加速功效就略显不足了。loc的大佬专门改进了下这个BBR，使BBR具有了侵略性。

最近我也连续购买了几个服务器，每次都手动搭建，感觉到十分麻烦，干脆写个脚本吧。由于是第一次接触shell脚本这一方面的内容，写起来感觉十分吃力，且与一般的高级语言语法~~差别有些大~~。所有有些不足的地方欢迎在下方评论反馈。

同时也加入了锐速一键换内核，锐速一键安装，自动根据vps情况优化锐速参数，一键优化内核参数。

也可以在锐速，BBR，BBR魔改版中自由切换。

一键脚本
小白不要使用
![](https://www.94ish.me/usr/uploads/2017/11/557206173.png)

cd /usr/src && wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh