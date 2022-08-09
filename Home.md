# JAVA HTTP Handler!
 - 스크래핑연습시 사이트와 통신할 HTTP handler제작

# Using Info
### IDE
 - Eclipse, IntelliJ
### Language
 - JAVA, MAVEN
### API
 - HttpClient, CloseableHttpClient

# How to Use
## Init Handler
HttpHandler _httpHandler=new HttpHandler();

## Add RequestHeader

## Get 통신
_httpHandler.Send(URL)

## Post 통신
_httpHandler.Send(URL, Post Data)

## Response 데이터
String responseData=_httpHandler.ResponseText;

## 계속 개발하며 수정예정!
