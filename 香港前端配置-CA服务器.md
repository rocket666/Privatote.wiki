网络配置

[root@linux ~]# route -n  
Kernel IP routing table  
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface  
0.0.0.0         192.168.0.1     0.0.0.0         UG    100    0        0 em1  
0.0.0.0         192.168.3.1     0.0.0.0         UG    101    0        0 em3  
192.168.0.0     0.0.0.0         255.255.255.0   U     100    0        0 em1  
192.168.122.0   0.0.0.0         255.255.255.0   U     0      0        0 virbr0  
228.0.0.0       0.0.0.0         255.0.0.0       U     0      0        0 em3  
