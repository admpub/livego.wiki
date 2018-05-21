## rtmp配置指引
livego的rtmp配置是基于json格式，简单好用。<br/> 
{<br/> 
    "listen": 1935,<br/> 
    "hls": "enable",<br/> 
    "hlsport" : 8090,<br/> 
    "httpflv" : "enable",<br/> 
    "flvport" : 8011,<br/> 
    "httpoper": "enable",<br/> 
    "operport": 8070,<br/> 
    "servers":[<br/> 
        {<br/> 
        "servername":"live"<br/> 
        }<br/> 
    ]<br/> 
}<br/> 
如上配置，表明:<br/>    
* rtmp监听1935端口
* hls使能，并且监听8090端口
* httpflv使能，并且监听8011端口
* http 操作控制使能，并且监听8070端口

### 举例：
使用ffmpeg推流:<br/> 
ffmpeg -re -i test.flv -c copy -f flv rtmp://127.0.0.1/live/stream <br/> 
使用ffplay观看<br/> 
rtmp观看方式: ffplay rtmp://127.0.0.1/live/stream <br/> 
hls观看方式: ffplay http://127.0.0.1:8090/live/stream.meu8 <br/> 
http-flv观看方式: ffplay http://127.0.0.1:8011/live/stream.flv <br/>    
