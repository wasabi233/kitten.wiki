# Making Request

- HTTP Request:
headers: (name: value)
```
GET /foo/example HTTP/1.1
host: www.example.com
browser:
User-Agent: ignore me
```

- HTTP Responses<br>
HTTP/1.1 200 OK <-- status line<br>
       status code + response phase
```
status code:
> 200 OK  basically success
> 302 Found   change another tech
> 404 Not Found
> 500 Server Error
```

HTTP Response
```
HTTP/1.1 200 OK
Data: Tue Mar 2017 09:22:22 GMT
Server: Apache /2.2.3
Content-Type: text/html
Content-length: 1234
```

- Servers
purpose: respond HTTP request

Static:
 
    pre-written file

    image

Dynamic:

    made on the fly...

web application
