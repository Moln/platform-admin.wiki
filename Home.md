~~~
Http://localhost/users/123?Token=456&a=777
~~~

~~~
POST /users/123?Token=456&a=777 HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Accept: application/json

test=test+content&arr[a]=vala&arr[b]=valb&arr[c][]=a&arr[c][]=b
~~~


~~~
POST /users/{:user-id}?[Queries] HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Accept: application/json

ParsedBody()
~~~

~~~php
$req->getQueryParams(); //[token => 456, a=> 777] $_GET
$req->getParsedBody(); //[...]. $_POST
$req->getAttribute("user-id");  // 123
$req->getParam("token"); // body > Queries > attribute
~~~
