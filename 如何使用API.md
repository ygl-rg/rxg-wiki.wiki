&nbsp; 使用任何http客户端发送符合json格式的数据然后等待回应. 仅支持POST方法。

示例: 

Python版本:
```python
import requests
resp = requests.post("service_host", json={"method": "ListDevice", "params": [{"list_no": "all"}], "id": 1})
res = resp.json()
print res['result'], res['error']
```

&nbsp;


Js版本(使用JQuery):
```javascript
$.ajax({type: "POST",
        url: "service_host",
        data: JSON.stringify({"method": "ListDevice", "params": [{"list_no": "all"}], "id": 1}),
        success: function(resp) {
                     console.log(resp['result']);
                 },
        dataType: "json"});
```

&nbsp;


PHP版本[使用Guzzle](http://docs.guzzlephp.org/en/stable/):
```php
    $r = $client->request('POST', 'service_host', ['json' => ['method' => 'ListDevice', 'params':[['list_no'=>'all']], 'id'=>1 ]]);
```


客户端需要检查result['error']是否为null, 如果非null,则意味着方法调用出现异常,需要检查error。



