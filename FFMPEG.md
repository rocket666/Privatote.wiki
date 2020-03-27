** FFmpeg 生成 HLS 切片__**

ffmpeg -i test.mp4 -c copy -start_number 0 -hls_time 10 -hls_list_size 0 -hls_segment_filename 'test%05d.ts' index.m3u8

该命令参数说明如下：
-i ，输入文件选项，可以是磁盘文件，也可以是媒体设备。

-c copy，表示只是进行封装格式的转换。不需要将多媒体文件中的音视频数据重新进行编码。

-start_number，表示 .ts 文件的起始编号，这里设置从 0 开始。当然，你也可以设置其他数字。

-hls_time，表示每个 .ts 文件的最大时长，单位是秒。这里设置的是 10s，表示每个切片文件的时长，为 10 秒。当然，由于没有进行重新编码，所以这个时长并不准确。

-hls_list_size，表示播放列表文件的长度，0 表示不对播放列表文件的大小进行限制。

-hls_segment_filename，表示指定 TS 文件的名称。

index.m3u8，表示索引文件名称。

文件格式规范，[RFC8216](https://tools.ietf.org/html/draft-pantos-hls-rfc8216bis-04#section-4) 草案

#EXTM3U
#EXT-X-VERSION:3 // 版本信息

#EXT-X-TARGETDURATION:11 // 每个分片的目标时长

#EXT-X-MEDIA-SEQUENCE:0 // 分片起始编号

#EXTINF:10.922578, // 分片实际时长

test000.ts // 分片文件

#EXTINF:9.929578, // 第二个分片实际时长

test001.ts // 第二个分片文件
...