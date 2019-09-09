## 访问地址

接口请求域名: [https://jexzb.gaj.sh.gov.cn](https://jexzb.gaj.sh.gov.cn)

测试地址:https://live.test2.youinsh.cn



## 创建文档
```
POST /api/v1/course/document/add/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|直播的id|
|doc_name|`str`|是|文档名称，上传的文件的名字|
|images|`list`|是|转换后图片地址，按顺序组成list|


#### 请求示例
```json
POST /api/v1/course/document/add/{{id}}/

Content-Type: application/json
{
    "doc_name":"测试文档2",
    "images":["1.jpg","2.jpg","3.jpg","4.jpg","5.jpg"]
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "doc_id": 3//创建成功后返回的文档id
    }
}
```

## 删除文档
```
POST /api/v1/course/document/del/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|创建文档返回的文档id|


#### 请求示例
```json
POST /api/v1/course/document/del/{{id}}/

Content-Type: application/json

```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
    }
}
```


## 设置当前文档为使用或者不使用，前端只显示使用中的文档
```
POST /api/v1/course/document/active/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`str`|是|创建文档返回的文档id|
|active|`int`|是|1使用，0不使用|


#### 请求示例
```json
POST /api/v1/course/document/active/{{id}}/

Content-Type: application/json

{
    "active":0
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
    }
}
```


## 获取文档详细信息（有因前端使用）
```
GET /api/v1/course/document/details/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|直播的id|

#### 请求示例

```json
GET /api/v1/course/document/details/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": [
        {
            "id": 1,        //文档id
            "course": 36,   //视频直播id
            "video_id": "c2dbcdca516411e991c300163e00398d",//直播的video_id
            "doc_name": "测试文档1",//文档名
            "images": [     //文档的图片，按顺序
                "1.jpg",
                "2.jpg",
                "3.jpg",
                "4.jpg",
                "5.jpg"
            ]
        },
        {
            "id": 2,
            "course": 36,
            "video_id": "c2dbcdca516411e991c300163e00398d",
            "doc_name": "测试文档2",
            "images": [
                "1.jpg",
                "2.jpg",
                "3.jpg",
                "4.jpg",
                "5.jpg"
            ]
        }
    ]
}
```

## 获取推流地址(智慧教室对接使用)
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