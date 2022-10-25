## API 명

### 기본 정보
```http
GET /sample HTTP/1.1
Host: api.sample.com
Authorization: Sample
```
내용설명

### Request
- Parameter

|Name|Type|Description|Required|
|:---|:---|:---|:---|
|내용|타입|설명|필요|

### Response
- data

|Name|Type|Description|
|:---|:---|:---|
|내용|타입|설명|


### Sample
- Request

```bash
curl -v -X GET "host/url?data" \
  -H "Authorization: Sample"
```

- Response
- 성공
```json
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
  "data": "sample"
}
```
- 실패
```json
HTTP/1.1 404 ERROR
Content-Type: application/json;charset=UTF-8
{
  "data": "sample"
}
```
