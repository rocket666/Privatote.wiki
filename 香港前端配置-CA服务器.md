网络配置

[root@linux ~]# route -n  
Kernel IP routing table  
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface  
0.0.0.0         192.168.0.1     0.0.0.0         UG    100    0        0 em1  
0.0.0.0         192.168.3.1     0.0.0.0         UG    101    0        0 em3  
192.168.0.0     0.0.0.0         255.255.255.0   U     100    0        0 em1  
192.168.122.0   0.0.0.0         255.255.255.0   U     0      0        0 virbr0  
228.0.0.0       0.0.0.0         255.0.0.0       U     0      0        0 em3  

FFMPEG转码  
ffmpeg -loglevel quiet -re -i http://27.197.198.23:52001/101.ts -vcodec copy -streamid 0:481 -acodec copy -streamid 1:482 -mpegts_pmt_start_pid 480 -mpegts_transport_stream_id 101 -mpegts_service_id 1 -tables_version 6 -metadata service_name="Live" -metadata service_provider="Encoder"  -f mpegts udp://228.0.2.50:4000  

