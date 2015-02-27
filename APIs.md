# GDanmaku Server APIs Reference
all response is encode as json.
##Get exist APIs list

###URL
```
/api/v1/channels
```
###Method
GET
###Authorized
false
###Request Params
None
###Response Params
| Key | Force | Type | Comments |
| --- |:-----:|:----:|:--------|
| channels | true | array | channels information |
| :name | true | string | Channel name |
| :desc | true | string | the password for user|
###Example
Request:
```
GET /api/v1/channels HTTP 1.1
```
Response:
```
{"channels": [{"name": "demo", "desc": "\u6f14\u793a\u9891\u9053, \u53d1\u5e03\u3001\u8ba2\u9605\u5747\u65e0\u9700\u5bc6\u7801"}, {"name": "tuna", "desc": "TUNA \u534f\u4f1a\u9891\u9053"}]}
```


##Register for a new channel

###URL
```
/api/v1/channels
```
###Method
POST
###Authorized
false
###Request Type
json/form
###Request Params
| Key | Force | Type | Comments |
| --- |:-----:|:----:|:--------|
| name | true | string | Channel name |
| desc | true | string | the password for user|
| ttl | true | integer | time to use this channel (in hours) |
| sub_password | true | string | password for danmaQ to get danmakus from server |
| pub_password | false | string | password for user to post new danmakus to server |
###Response Params
| Key | Force | Type | Comments |
| --- |:-----:|:----:|:--------|
| url | true | string | url to post danmakus from web |
###Example
Request:
```
POST /api/v1/channels HTTP 1.1
{
"name":"hello",
"desc":"hellooooo",
"ttl":"2",
"sub_password":"hello"
}
```
Response:
```
{"url":"/channel/hello"}
```