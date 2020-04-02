网络状态查看命令  
ifconfig  
网卡命令规则受biosdevname和net.ifnames两个参数影响
编辑 /etc/default/grub，增加biosdevname=0 net.ifnames=0
更新 grub
grub2-mkconfig -o /boot/grub2/grub.cfg
重启reboot
       biosdevname  net.ifnames   网卡名  
默认       0            1          ens33  
组合1      1            0          em1  
组合2      0            0          eth0  

查看网关  
route -n  
使用-n参数不解析主机名  

 
 
