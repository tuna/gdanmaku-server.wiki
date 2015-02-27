# GDanmaku Server APIs Reference

##Get exist APIs list

###URL
```
/api/v1/channels
```
###Method
GET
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