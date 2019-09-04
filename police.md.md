## 访问地址

接口请求域名: xxx



## 获取推流地址
```
GET /api/v1/course/push_stream_url/{{id}}/?key=xxx
```

### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|`id`|`int`|是|课程id|
|`key`|`string`|是|请求密钥|

#### 请求示例

```json
GET /api/v1/course/push_stream_url/33/?key=21604aebb8d97cbb56dd10b1cc0c441b

Content-Type: application/json
```

#### 参数说明
```
id：课程的唯一标识，id是正整型
key：访问接口的签名

签名计算方法：当天日期+streankey+课程id  组成字符串使用md5加密

如今天是2019年9月4日，课程id为33
则组成字符串为20190904streankey33
使用md5加密得到21604aebb8d97cbb56dd10b1cc0c441b
```

### 返回

```json
{
    "msg": "success",//成功返回success，失败返回错误信息
    "code": 200,//成功返回code=200，失败返回400
    "result": {
        "pulish_url": "rtmp://jexlmt.gaj.sh.gov.cn:2935/hls/enterprise4third1567578277",//推流完整地址
        "domain": "rtmp://jexlmt.gaj.sh.gov.cn:2935/hls/",//推流domain
        "stream_name": "enterprise4third1567578277"//流密钥名称
    }
}
```