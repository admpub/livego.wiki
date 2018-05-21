## rtmp流状态指引
livego的rtmp配置是基于json格式，简单好用。<br/> 
{<br/> 
    "listen": 1935,<br/> 
    "httpoper": "enable",<br/> 
    "operport": 8090,<br/> 
    "servers":[<br/> 
        {<br/> 
        "servername":"live"<br/> 
        }<br/> 
    ]<br/> 
}<br/> 
* 配置"httpoper": "enable"，使能http控制;
* 配置"operport": 8090，设置http控制端口为8090

#### 获取统计信息:<br/> 
通过http客户端发送http命令：
curl -v "http://127.0.0.1:8090/stat/livestat" <br/> 
服务器收到http命令后的操作, 返回json格式的流统计信息:<br/> 
{"publishers":[{"key":"live/stream2_1","Url":"rtmp://10.111.59.49/live/stream2_1","StreamId":1,"VideoTotalBytes":23987135,"VideoSpeed":1447,"AudioTotalBytes":405635,"AudioSpeed":23},{"key":"live/stream2_0","Url":"rtmp://10.111.59.49/live/stream2_0","StreamId":1,"VideoTotalBytes":24046696,"VideoSpeed":1447,"AudioTotalBytes":406609,"AudioSpeed":23},{"key":"live/stream2_3","Url":"rtmp://10.111.59.49/live/stream2_3","StreamId":1,"VideoTotalBytes":23816096,"VideoSpeed":1377,"AudioTotalBytes":402671,"AudioSpeed":24},{"key":"live/stream2_2","Url":"rtmp://10.111.59.49/live/stream2_2","StreamId":1,"VideoTotalBytes":23737336,"VideoSpeed":1377,"AudioTotalBytes":401915,"AudioSpeed":24},{"key":"live/stream2_4","Url":"rtmp://10.111.59.49/live/stream2_4","StreamId":1,"VideoTotalBytes":23693250,"VideoSpeed":1377,"AudioTotalBytes":400933,"AudioSpeed":24}],<br/>  
"players":[{"key":"live/stream1_","Url":"rtmp://10.111.59.49:1935/live/stream1_","StreamId":0,"VideoTotalBytes":0,"VideoSpeed":0,"AudioTotalBytes":0,"AudioSpeed":0},{"key":"live/stream1_","Url":"rtmp://10.111.59.49:1935/live/stream1_","StreamId":0,"VideoTotalBytes":0,"VideoSpeed":0,"AudioTotalBytes":0,"AudioSpeed":0},{"key":"live/stream2_1","Url":"rtmp://10.111.59.49/live/stream2_1","StreamId":1,"VideoTotalBytes":23987135,"VideoSpeed":1443,"AudioTotalBytes":402615,"AudioSpeed":24},{"key":"live/stream2_0","Url":"rtmp://10.111.59.49/live/stream2_0","StreamId":1,"VideoTotalBytes":24046696,"VideoSpeed":1446,"AudioTotalBytes":401743,"AudioSpeed":23},{"key":"live/stream2_3","Url":"rtmp://10.111.59.49/live/stream2_3","StreamId":1,"VideoTotalBytes":23816096,"VideoSpeed":1476,"AudioTotalBytes":400657,"AudioSpeed":23}]}<br/>  
* publishers: 包括所有推流统计数据，接收总音频、视频字节总数，接收音视频速率;
* players: 包括所有拉流统计数据，接收总音频、视频字节总数，接收音视频速率;
