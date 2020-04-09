### Request
##### URI

| HTTP method | URI |
| --- | --- |
| GET | /ipv4 |

##### 지원하는 Request Header 종류 (선택)

* X-Forwarded-For
* Proxy-Client-IP
* WL-Proxy-Client-IP
* HTTP_CLIENT_IP
* HTTP_X_FORWARDED_FOR

##### Request 예시
[예시1]
```shell script
curl -XGET http://127.0.0.1:8080/ipv4
```

[예시2 - 'X-Forwarded-For' 헤더값이 존재하는 경우]
```shell script
curl -XGET -H "X-Forwarded-For:10.0.0.1" http://127.0.0.1:8080/ipv4
```
---

### Response
* Content-Type : application/json
* Status code / body
  * 접근 허용된 client IP 인 경우
     * status code : 200 OK
     * body
```json
{
  "resultMessage":"Allow",
  "clientIp":"1.1.1.1"
}
```
  * 접근 차단된 client IP 인 경우
    * status code : 403 FORBIDDEN
    * body
```json
{
  "resultMessage":"Deny",
  "clientIp":"200.0.0.255"
}
```
  * 기타 status code
    * 400 BAD REQUEST : request header 의 client IP 가 잘못된 IP 형식인 경우 (ex. 255.266.266.266)
