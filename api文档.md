api文档也可以通过访问/api/schema/swagger-ui/获得

---
title: API v0.0.0
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: false
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="api"> v0.0.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

<h1 id="api-api">api</h1>

## api_auth_admin_login_create

<a id="opIdapi_auth_admin_login_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/admin/login/

```

```http
POST /api/auth/admin/login/ HTTP/1.1

```

```javascript

fetch('/api/auth/admin/login/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/auth/admin/login/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/auth/admin/login/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/admin/login/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/admin/login/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/admin/login/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/auth/admin/login/`

<h3 id="api_auth_admin_login_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_auth_login_create

<a id="opIdapi_auth_login_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/login/

```

```http
POST /api/auth/login/ HTTP/1.1

```

```javascript

fetch('/api/auth/login/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/auth/login/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/auth/login/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/login/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/login/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/login/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/auth/login/`

<h3 id="api_auth_login_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_auth_logout_create

<a id="opIdapi_auth_logout_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/logout/

```

```http
POST /api/auth/logout/ HTTP/1.1

```

```javascript

fetch('/api/auth/logout/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/auth/logout/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/auth/logout/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/logout/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/logout/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/logout/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/auth/logout/`

<h3 id="api_auth_logout_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_auth_profile_retrieve

<a id="opIdapi_auth_profile_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/auth/profile/

```

```http
GET /api/auth/profile/ HTTP/1.1

```

```javascript

fetch('/api/auth/profile/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/auth/profile/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/auth/profile/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/auth/profile/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/profile/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/auth/profile/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/auth/profile/`

<h3 id="api_auth_profile_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_auth_profile_update

<a id="opIdapi_auth_profile_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api/auth/profile/

```

```http
PUT /api/auth/profile/ HTTP/1.1

```

```javascript

fetch('/api/auth/profile/',
{
  method: 'PUT'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.put '/api/auth/profile/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.put('/api/auth/profile/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api/auth/profile/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/profile/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api/auth/profile/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PUT /api/auth/profile/`

<h3 id="api_auth_profile_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_auth_register_create

<a id="opIdapi_auth_register_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/auth/register/

```

```http
POST /api/auth/register/ HTTP/1.1

```

```javascript

fetch('/api/auth/register/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/auth/register/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/auth/register/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/auth/register/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/register/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/auth/register/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/auth/register/`

<h3 id="api_auth_register_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_auth_users_retrieve

<a id="opIdapi_auth_users_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/auth/users/

```

```http
GET /api/auth/users/ HTTP/1.1

```

```javascript

fetch('/api/auth/users/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/auth/users/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/auth/users/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/auth/users/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/auth/users/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/auth/users/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/auth/users/`

<h3 id="api_auth_users_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_forum_follow_create

<a id="opIdapi_forum_follow_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/forum/follow/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /api/forum/follow/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "following_id": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/forum/follow/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/api/forum/follow/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/api/forum/follow/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/forum/follow/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/follow/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/forum/follow/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/forum/follow/`

关注/取消关注用户

> Body parameter

```json
{
  "following_id": 0
}
```

```yaml
following_id: 0

```

<h3 id="api_forum_follow_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UserFollow](#schemauserfollow)|false|none|

> Example responses

> 201 Response

```json
{
  "id": 0,
  "follower": 0,
  "follower_name": "string",
  "following": 0,
  "following_name": "string",
  "created_at": "2019-08-24T14:15:22Z"
}
```

<h3 id="api_forum_follow_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[UserFollow](#schemauserfollow)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_follow_destroy

<a id="opIdapi_forum_follow_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/forum/follow/

```

```http
DELETE /api/forum/follow/ HTTP/1.1

```

```javascript

fetch('/api/forum/follow/',
{
  method: 'DELETE'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.delete '/api/forum/follow/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.delete('/api/forum/follow/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/forum/follow/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/follow/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/forum/follow/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /api/forum/follow/`

取消关注

<h3 id="api_forum_follow_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_follow_check_retrieve

<a id="opIdapi_forum_follow_check_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/follow/check/{user_id}/

```

```http
GET /api/forum/follow/check/{user_id}/ HTTP/1.1

```

```javascript

fetch('/api/forum/follow/check/{user_id}/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/forum/follow/check/{user_id}/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/forum/follow/check/{user_id}/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/follow/check/{user_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/follow/check/{user_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/follow/check/{user_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/follow/check/{user_id}/`

检查当前用户是否关注了指定用户

<h3 id="api_forum_follow_check_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|user_id|path|integer|true|none|

<h3 id="api_forum_follow_check_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_notifications_list

<a id="opIdapi_forum_notifications_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/notifications/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/notifications/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/notifications/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/notifications/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/notifications/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/notifications/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/notifications/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/notifications/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/notifications/`

获取通知列表

<h3 id="api_forum_notifications_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "notification_type": "new_post",
      "title": "string",
      "content": "string",
      "related_post": 0,
      "related_post_title": "string",
      "related_reply": 0,
      "related_reply_id": "string",
      "is_read": true,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="api_forum_notifications_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedNotificationList](#schemapaginatednotificationlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_notifications_read_create

<a id="opIdapi_forum_notifications_read_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/forum/notifications/{notification_id}/read/

```

```http
POST /api/forum/notifications/{notification_id}/read/ HTTP/1.1

```

```javascript

fetch('/api/forum/notifications/{notification_id}/read/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/forum/notifications/{notification_id}/read/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/forum/notifications/{notification_id}/read/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/forum/notifications/{notification_id}/read/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/notifications/{notification_id}/read/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/forum/notifications/{notification_id}/read/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/forum/notifications/{notification_id}/read/`

标记通知为已读

<h3 id="api_forum_notifications_read_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|notification_id|path|integer|true|none|

<h3 id="api_forum_notifications_read_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_notifications_count_retrieve

<a id="opIdapi_forum_notifications_count_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/notifications/count/

```

```http
GET /api/forum/notifications/count/ HTTP/1.1

```

```javascript

fetch('/api/forum/notifications/count/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/forum/notifications/count/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/forum/notifications/count/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/notifications/count/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/notifications/count/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/notifications/count/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/notifications/count/`

获取未读通知数量

<h3 id="api_forum_notifications_count_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_list

<a id="opIdapi_forum_posts_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/posts/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/posts/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/posts/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/posts/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/posts/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/posts/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/posts/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/posts/`

通用帖子列表，可按板块、标签、排序方式筛选。

<h3 id="api_forum_posts_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|
|page_size|query|integer|false|Number of results to return per page.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "author_name": "string",
      "author_id": 0,
      "section_name": "string",
      "views": 4294967295,
      "replies_count": 4294967295,
      "likes": 4294967295,
      "is_hot": true,
      "tags": null,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="api_forum_posts_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedForumPostListList](#schemapaginatedforumpostlistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_retrieve

<a id="opIdapi_forum_posts_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/posts/{id}/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/posts/{id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/posts/{id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/posts/{id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/posts/{id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/posts/{id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/{id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/posts/{id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/posts/{id}/`

<h3 id="api_forum_posts_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "author_name": "string",
  "author_id": 0,
  "section_name": "string",
  "tags": null,
  "views": 0,
  "replies_count": 0,
  "likes": 0,
  "is_hot": true,
  "is_liked": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "replies": "string"
}
```

<h3 id="api_forum_posts_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ForumPostDetail](#schemaforumpostdetail)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_update_update

<a id="opIdapi_forum_posts_update_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api/forum/posts/{id}/update/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
PUT /api/forum/posts/{id}/update/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/forum/posts/{id}/update/',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.put '/api/forum/posts/{id}/update/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.put('/api/forum/posts/{id}/update/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api/forum/posts/{id}/update/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/{id}/update/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api/forum/posts/{id}/update/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PUT /api/forum/posts/{id}/update/`

更新帖子，要求登录且是作者。

> Body parameter

```json
{
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}
```

```yaml
section_id: 0
title: string
content: string
tags: null

```

<h3 id="api_forum_posts_update_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|
|body|body|[ForumPostCreate](#schemaforumpostcreate)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}
```

<h3 id="api_forum_posts_update_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ForumPostCreate](#schemaforumpostcreate)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_update_partial_update

<a id="opIdapi_forum_posts_update_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/forum/posts/{id}/update/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
PATCH /api/forum/posts/{id}/update/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/forum/posts/{id}/update/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.patch '/api/forum/posts/{id}/update/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.patch('/api/forum/posts/{id}/update/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/forum/posts/{id}/update/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/{id}/update/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/forum/posts/{id}/update/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /api/forum/posts/{id}/update/`

更新帖子，要求登录且是作者。

> Body parameter

```json
{
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}
```

```yaml
section_id: 0
title: string
content: string
tags: null

```

<h3 id="api_forum_posts_update_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|
|body|body|[PatchedForumPostCreate](#schemapatchedforumpostcreate)|false|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}
```

<h3 id="api_forum_posts_update_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ForumPostCreate](#schemaforumpostcreate)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_like_create

<a id="opIdapi_forum_posts_like_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/forum/posts/{post_id}/like/

```

```http
POST /api/forum/posts/{post_id}/like/ HTTP/1.1

```

```javascript

fetch('/api/forum/posts/{post_id}/like/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/forum/posts/{post_id}/like/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/forum/posts/{post_id}/like/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/forum/posts/{post_id}/like/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/{post_id}/like/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/forum/posts/{post_id}/like/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/forum/posts/{post_id}/like/`

帖子点赞/取消点赞接口，记录用户-帖子点赞关系。

<h3 id="api_forum_posts_like_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|post_id|path|integer|true|none|

<h3 id="api_forum_posts_like_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_replies_create

<a id="opIdapi_forum_posts_replies_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/forum/posts/{post_id}/replies/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /api/forum/posts/{post_id}/replies/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "parent": 0,
  "content": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/forum/posts/{post_id}/replies/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/api/forum/posts/{post_id}/replies/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/api/forum/posts/{post_id}/replies/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/forum/posts/{post_id}/replies/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/{post_id}/replies/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/forum/posts/{post_id}/replies/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/forum/posts/{post_id}/replies/`

对某个帖子发表评论，要求登录（在此视图内通过 JWT 检查）。

> Body parameter

```json
{
  "parent": 0,
  "content": "string"
}
```

```yaml
parent: 0
content: string

```

<h3 id="api_forum_posts_replies_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|post_id|path|integer|true|none|
|body|body|[ForumReply](#schemaforumreply)|true|none|

> Example responses

> 201 Response

```json
{
  "id": 0,
  "post": 0,
  "parent": 0,
  "parent_author_name": "string",
  "author_name": "string",
  "content": "string",
  "likes": 0,
  "is_liked": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "children": "string"
}
```

<h3 id="api_forum_posts_replies_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[ForumReply](#schemaforumreply)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_by_title_retrieve

<a id="opIdapi_forum_posts_by_title_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/posts/by-title/{title}/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/posts/by-title/{title}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/posts/by-title/{title}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/posts/by-title/{title}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/posts/by-title/{title}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/posts/by-title/{title}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/by-title/{title}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/posts/by-title/{title}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/posts/by-title/{title}/`

根据标题查询帖子详情（用于前端路由 /forum/post/:title）

<h3 id="api_forum_posts_by_title_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|title|path|string|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "author_name": "string",
  "author_id": 0,
  "section_name": "string",
  "tags": null,
  "views": 0,
  "replies_count": 0,
  "likes": 0,
  "is_hot": true,
  "is_liked": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "replies": "string"
}
```

<h3 id="api_forum_posts_by_title_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ForumPostDetail](#schemaforumpostdetail)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_create_create

<a id="opIdapi_forum_posts_create_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/forum/posts/create/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /api/forum/posts/create/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/forum/posts/create/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/api/forum/posts/create/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/api/forum/posts/create/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/forum/posts/create/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/create/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/forum/posts/create/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/forum/posts/create/`

创建新帖子，要求登录（在此视图内通过 JWT 检查）。

> Body parameter

```json
{
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}
```

```yaml
section_id: 0
title: string
content: string
tags: null

```

<h3 id="api_forum_posts_create_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ForumPostCreate](#schemaforumpostcreate)|true|none|

> Example responses

> 201 Response

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}
```

<h3 id="api_forum_posts_create_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[ForumPostCreate](#schemaforumpostcreate)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_hot_list

<a id="opIdapi_forum_posts_hot_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/posts/hot/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/posts/hot/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/posts/hot/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/posts/hot/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/posts/hot/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/posts/hot/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/hot/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/posts/hot/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/posts/hot/`

热门帖子列表，只显示标记为热门的帖子，按浏览量/回复排序，带缓存和分页

<h3 id="api_forum_posts_hot_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|
|page_size|query|integer|false|Number of results to return per page.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "author_name": "string",
      "author_id": 0,
      "section_name": "string",
      "views": 4294967295,
      "replies_count": 4294967295,
      "likes": 4294967295,
      "is_hot": true,
      "tags": null,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="api_forum_posts_hot_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedForumPostListList](#schemapaginatedforumpostlistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_posts_latest_list

<a id="opIdapi_forum_posts_latest_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/posts/latest/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/posts/latest/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/posts/latest/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/posts/latest/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/posts/latest/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/posts/latest/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/posts/latest/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/posts/latest/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/posts/latest/`

最新帖子列表，带缓存和分页

<h3 id="api_forum_posts_latest_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|
|page_size|query|integer|false|Number of results to return per page.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "author_name": "string",
      "author_id": 0,
      "section_name": "string",
      "views": 4294967295,
      "replies_count": 4294967295,
      "likes": 4294967295,
      "is_hot": true,
      "tags": null,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="api_forum_posts_latest_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedForumPostListList](#schemapaginatedforumpostlistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_replies_like_create

<a id="opIdapi_forum_replies_like_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/forum/replies/{reply_id}/like/

```

```http
POST /api/forum/replies/{reply_id}/like/ HTTP/1.1

```

```javascript

fetch('/api/forum/replies/{reply_id}/like/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/forum/replies/{reply_id}/like/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/forum/replies/{reply_id}/like/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/forum/replies/{reply_id}/like/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/replies/{reply_id}/like/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/forum/replies/{reply_id}/like/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/forum/replies/{reply_id}/like/`

回复点赞/取消点赞接口，记录用户-回复点赞关系。

<h3 id="api_forum_replies_like_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|reply_id|path|integer|true|none|

<h3 id="api_forum_replies_like_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_forum_sections_list

<a id="opIdapi_forum_sections_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/forum/sections/ \
  -H 'Accept: application/json'

```

```http
GET /api/forum/sections/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/forum/sections/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/forum/sections/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/forum/sections/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/forum/sections/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/forum/sections/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/forum/sections/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/forum/sections/`

论坛板块列表，带缓存

<h3 id="api_forum_sections_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|
|page_size|query|integer|false|Number of results to return per page.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "name": "string",
      "title": "string",
      "description": "string",
      "icon": "http://example.com",
      "order": 4294967295,
      "post_count": 0
    }
  ]
}
```

<h3 id="api_forum_sections_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedForumSectionList](#schemapaginatedforumsectionlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_debug_html_retrieve

<a id="opIdapi_m_league_debug_html_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/debug-html/

```

```http
GET /api/m-league/debug-html/ HTTP/1.1

```

```javascript

fetch('/api/m-league/debug-html/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/debug-html/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/debug-html/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/debug-html/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/debug-html/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/debug-html/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/debug-html/`

调试接口：返回网页HTML结构（用于分析）
GET /api/mleague-scraper/debug-html/?url=https://m-league.jp

<h3 id="api_m_league_debug_html_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_player_stats_retrieve

<a id="opIdapi_m_league_player_stats_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/player-stats/

```

```http
GET /api/m-league/player-stats/ HTTP/1.1

```

```javascript

fetch('/api/m-league/player-stats/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/player-stats/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/player-stats/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/player-stats/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/player-stats/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/player-stats/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/player-stats/`

获取M-League选手统计数据（从数据库读取）
GET /api/m-league/player-stats/

<h3 id="api_m_league_player_stats_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_player_stats_retrieve_2

<a id="opIdapi_m_league_player_stats_retrieve_2"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/player-stats/{player_name}/

```

```http
GET /api/m-league/player-stats/{player_name}/ HTTP/1.1

```

```javascript

fetch('/api/m-league/player-stats/{player_name}/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/player-stats/{player_name}/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/player-stats/{player_name}/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/player-stats/{player_name}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/player-stats/{player_name}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/player-stats/{player_name}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/player-stats/{player_name}/`

获取指定选手的详细统计数据（从数据库读取）
GET /api/m-league/player-stats/{player_name}/

<h3 id="api_m_league_player_stats_retrieve_2-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|player_name|path|string|true|none|

<h3 id="api_m_league_player_stats_retrieve_2-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_points_retrieve

<a id="opIdapi_m_league_points_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/points/

```

```http
GET /api/m-league/points/ HTTP/1.1

```

```javascript

fetch('/api/m-league/points/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/points/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/points/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/points/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/points/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/points/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/points/`

获取M-League积分数据（从数据库读取）
GET /api/m-league/points/?type=total_points

<h3 id="api_m_league_points_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_rankings_retrieve

<a id="opIdapi_m_league_rankings_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/rankings/

```

```http
GET /api/m-league/rankings/ HTTP/1.1

```

```javascript

fetch('/api/m-league/rankings/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/rankings/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/rankings/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/rankings/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/rankings/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/rankings/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/rankings/`

获取M-League最新排名数据（从数据库读取）
GET /api/m-league/rankings/

<h3 id="api_m_league_rankings_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_schedule_retrieve

<a id="opIdapi_m_league_schedule_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/schedule/

```

```http
GET /api/m-league/schedule/ HTTP/1.1

```

```javascript

fetch('/api/m-league/schedule/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/schedule/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/schedule/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/schedule/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/schedule/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/schedule/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/schedule/`

获取M-League比赛日程数据（从数据库读取）
GET /api/m-league/schedule/?year=2025&month=12
对于历史赛季（2024年及以前），可以只提供year参数
如果不提供year和month参数，则使用当前日期

<h3 id="api_m_league_schedule_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_test_retrieve

<a id="opIdapi_m_league_test_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/m-league/test/

```

```http
GET /api/m-league/test/ HTTP/1.1

```

```javascript

fetch('/api/m-league/test/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/m-league/test/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/m-league/test/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/m-league/test/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/test/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/m-league/test/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/m-league/test/`

测试抓取器，获取最新排名数据
GET /api/mleague-scraper/test/

<h3 id="api_m_league_test_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_m_league_trigger_all_create

<a id="opIdapi_m_league_trigger_all_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/m-league/trigger/all/

```

```http
POST /api/m-league/trigger/all/ HTTP/1.1

```

```javascript

fetch('/api/m-league/trigger/all/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/m-league/trigger/all/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/m-league/trigger/all/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/m-league/trigger/all/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/trigger/all/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/m-league/trigger/all/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/m-league/trigger/all/`

手动触发所有数据抓取
POST /api/mleague-scraper/trigger/all/

<h3 id="api_m_league_trigger_all_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_m_league_trigger_player_stats_create

<a id="opIdapi_m_league_trigger_player_stats_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/m-league/trigger/player-stats/

```

```http
POST /api/m-league/trigger/player-stats/ HTTP/1.1

```

```javascript

fetch('/api/m-league/trigger/player-stats/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/m-league/trigger/player-stats/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/m-league/trigger/player-stats/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/m-league/trigger/player-stats/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/trigger/player-stats/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/m-league/trigger/player-stats/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/m-league/trigger/player-stats/`

手动触发选手统计数据抓取
POST /api/mleague-scraper/trigger/player-stats/

<h3 id="api_m_league_trigger_player_stats_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_m_league_trigger_points_create

<a id="opIdapi_m_league_trigger_points_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/m-league/trigger/points/

```

```http
POST /api/m-league/trigger/points/ HTTP/1.1

```

```javascript

fetch('/api/m-league/trigger/points/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/m-league/trigger/points/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/m-league/trigger/points/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/m-league/trigger/points/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/trigger/points/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/m-league/trigger/points/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/m-league/trigger/points/`

手动触发积分数据抓取
POST /api/mleague-scraper/trigger/points/

<h3 id="api_m_league_trigger_points_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_m_league_trigger_rankings_create

<a id="opIdapi_m_league_trigger_rankings_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/m-league/trigger/rankings/

```

```http
POST /api/m-league/trigger/rankings/ HTTP/1.1

```

```javascript

fetch('/api/m-league/trigger/rankings/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/m-league/trigger/rankings/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/m-league/trigger/rankings/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/m-league/trigger/rankings/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/trigger/rankings/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/m-league/trigger/rankings/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/m-league/trigger/rankings/`

手动触发最新排名数据抓取
POST /api/mleague-scraper/trigger/rankings/

<h3 id="api_m_league_trigger_rankings_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_m_league_trigger_schedule_create

<a id="opIdapi_m_league_trigger_schedule_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/m-league/trigger/schedule/

```

```http
POST /api/m-league/trigger/schedule/ HTTP/1.1

```

```javascript

fetch('/api/m-league/trigger/schedule/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/m-league/trigger/schedule/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/m-league/trigger/schedule/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/m-league/trigger/schedule/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/m-league/trigger/schedule/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/m-league/trigger/schedule/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/m-league/trigger/schedule/`

手动触发赛程数据抓取
POST /api/mleague-scraper/trigger/schedule/
请求体参数:
- year: 年份（可选）
- month: 月份（可选）
- current_season: bool, 如果为true，则抓取整个当前赛季的数据（忽略year和month）

<h3 id="api_m_league_trigger_schedule_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_chinitsu_create

<a id="opIdapi_mahjong_chinitsu_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mahjong/chinitsu/

```

```http
POST /api/mahjong/chinitsu/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/chinitsu/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/mahjong/chinitsu/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/mahjong/chinitsu/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mahjong/chinitsu/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/chinitsu/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mahjong/chinitsu/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/mahjong/chinitsu/`

计算牌效率处理
请求体应包含：
- hand: 手牌字符串表示
- melds: 明杠、碰等副露信息列表（可选）

<h3 id="api_mahjong_chinitsu_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_mahjong_efficiency_create

<a id="opIdapi_mahjong_efficiency_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mahjong/efficiency/

```

```http
POST /api/mahjong/efficiency/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/efficiency/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/mahjong/efficiency/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/mahjong/efficiency/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mahjong/efficiency/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/efficiency/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mahjong/efficiency/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/mahjong/efficiency/`

计算牌效率处理
请求体应包含：
- hand: 手牌字符串表示
- melds: 明杠、碰等副露信息列表（可选）

<h3 id="api_mahjong_efficiency_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_mahjong_images_retrieve

<a id="opIdapi_mahjong_images_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mahjong/images/{tiles}/

```

```http
GET /api/mahjong/images/{tiles}/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/images/{tiles}/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/mahjong/images/{tiles}/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/mahjong/images/{tiles}/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mahjong/images/{tiles}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/images/{tiles}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mahjong/images/{tiles}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/mahjong/images/{tiles}/`

代理请求到 Mahjim Go 服务生成麻将牌图片

<h3 id="api_mahjong_images_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|tiles|path|string|true|none|

<h3 id="api_mahjong_images_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_mahjong_naze300_list

<a id="opIdapi_mahjong_naze300_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mahjong/naze300/ \
  -H 'Accept: application/json'

```

```http
GET /api/mahjong/naze300/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/mahjong/naze300/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/mahjong/naze300/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/mahjong/naze300/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mahjong/naze300/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mahjong/naze300/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/mahjong/naze300/`

何切300问题目视图集

<h3 id="api_mahjong_naze300_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "question_id": 4294967295,
      "title": "string",
      "difficulty": "easy",
      "category": "basic",
      "hand_tiles": "string",
      "discard_options": null,
      "round_wind": "string",
      "player_wind": "string",
      "tsumi_number": 4294967295,
      "dora_indicators": "string",
      "ura_dora_indicators": "string",
      "correct_discard": "string",
      "correct_reason": "string",
      "additional_notes": "string",
      "total_attempts": 0,
      "correct_attempts": 0,
      "correct_rate": "string"
    }
  ]
}
```

<h3 id="api_mahjong_naze300_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedNaze300QuestionList](#schemapaginatednaze300questionlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_mahjong_naze300_create

<a id="opIdapi_mahjong_naze300_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mahjong/naze300/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST /api/mahjong/naze300/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/mahjong/naze300/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '/api/mahjong/naze300/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('/api/mahjong/naze300/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mahjong/naze300/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mahjong/naze300/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/mahjong/naze300/`

何切300问题目视图集

> Body parameter

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string"
}
```

```yaml
question_id: 4294967295
title: string
difficulty: easy
category: basic
hand_tiles: string
discard_options: null
round_wind: string
player_wind: string
tsumi_number: 4294967295
dora_indicators: string
ura_dora_indicators: string
correct_discard: string
correct_reason: string
additional_notes: string

```

<h3 id="api_mahjong_naze300_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Naze300Question](#schemanaze300question)|true|none|

> Example responses

> 201 Response

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string",
  "total_attempts": 0,
  "correct_attempts": 0,
  "correct_rate": "string"
}
```

<h3 id="api_mahjong_naze300_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|none|[Naze300Question](#schemanaze300question)|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_naze300_retrieve

<a id="opIdapi_mahjong_naze300_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mahjong/naze300/{question_id}/ \
  -H 'Accept: application/json'

```

```http
GET /api/mahjong/naze300/{question_id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/mahjong/naze300/{question_id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/mahjong/naze300/{question_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/mahjong/naze300/{question_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mahjong/naze300/{question_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/{question_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mahjong/naze300/{question_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/mahjong/naze300/{question_id}/`

何切300问题目视图集

<h3 id="api_mahjong_naze300_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|question_id|path|integer|true|none|

> Example responses

> 200 Response

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string",
  "total_attempts": 0,
  "correct_attempts": 0,
  "correct_rate": "string"
}
```

<h3 id="api_mahjong_naze300_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[Naze300Question](#schemanaze300question)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_mahjong_naze300_update

<a id="opIdapi_mahjong_naze300_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT /api/mahjong/naze300/{question_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
PUT /api/mahjong/naze300/{question_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/mahjong/naze300/{question_id}/',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.put '/api/mahjong/naze300/{question_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.put('/api/mahjong/naze300/{question_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','/api/mahjong/naze300/{question_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/{question_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "/api/mahjong/naze300/{question_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PUT /api/mahjong/naze300/{question_id}/`

何切300问题目视图集

> Body parameter

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string"
}
```

```yaml
question_id: 4294967295
title: string
difficulty: easy
category: basic
hand_tiles: string
discard_options: null
round_wind: string
player_wind: string
tsumi_number: 4294967295
dora_indicators: string
ura_dora_indicators: string
correct_discard: string
correct_reason: string
additional_notes: string

```

<h3 id="api_mahjong_naze300_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|question_id|path|integer|true|none|
|body|body|[Naze300Question](#schemanaze300question)|true|none|

> Example responses

> 200 Response

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string",
  "total_attempts": 0,
  "correct_attempts": 0,
  "correct_rate": "string"
}
```

<h3 id="api_mahjong_naze300_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[Naze300Question](#schemanaze300question)|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_naze300_partial_update

<a id="opIdapi_mahjong_naze300_partial_update"></a>

> Code samples

```shell
# You can also use wget
curl -X PATCH /api/mahjong/naze300/{question_id}/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
PATCH /api/mahjong/naze300/{question_id}/ HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('/api/mahjong/naze300/{question_id}/',
{
  method: 'PATCH',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.patch '/api/mahjong/naze300/{question_id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.patch('/api/mahjong/naze300/{question_id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PATCH','/api/mahjong/naze300/{question_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/{question_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PATCH");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PATCH", "/api/mahjong/naze300/{question_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PATCH /api/mahjong/naze300/{question_id}/`

何切300问题目视图集

> Body parameter

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string"
}
```

```yaml
question_id: 4294967295
title: string
difficulty: easy
category: basic
hand_tiles: string
discard_options: null
round_wind: string
player_wind: string
tsumi_number: 4294967295
dora_indicators: string
ura_dora_indicators: string
correct_discard: string
correct_reason: string
additional_notes: string

```

<h3 id="api_mahjong_naze300_partial_update-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|question_id|path|integer|true|none|
|body|body|[PatchedNaze300Question](#schemapatchednaze300question)|false|none|

> Example responses

> 200 Response

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string",
  "total_attempts": 0,
  "correct_attempts": 0,
  "correct_rate": "string"
}
```

<h3 id="api_mahjong_naze300_partial_update-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[Naze300Question](#schemanaze300question)|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_naze300_destroy

<a id="opIdapi_mahjong_naze300_destroy"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE /api/mahjong/naze300/{question_id}/

```

```http
DELETE /api/mahjong/naze300/{question_id}/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/naze300/{question_id}/',
{
  method: 'DELETE'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.delete '/api/mahjong/naze300/{question_id}/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.delete('/api/mahjong/naze300/{question_id}/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','/api/mahjong/naze300/{question_id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/{question_id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "/api/mahjong/naze300/{question_id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /api/mahjong/naze300/{question_id}/`

何切300问题目视图集

<h3 id="api_mahjong_naze300_destroy-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|question_id|path|integer|true|none|

<h3 id="api_mahjong_naze300_destroy-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_naze300_submit_create

<a id="opIdapi_mahjong_naze300_submit_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mahjong/naze300/{question_id}/submit/

```

```http
POST /api/mahjong/naze300/{question_id}/submit/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/naze300/{question_id}/submit/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/mahjong/naze300/{question_id}/submit/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/mahjong/naze300/{question_id}/submit/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mahjong/naze300/{question_id}/submit/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/{question_id}/submit/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mahjong/naze300/{question_id}/submit/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/mahjong/naze300/{question_id}/submit/`

何切300问答案提交视图

<h3 id="api_mahjong_naze300_submit_create-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|question_id|path|integer|true|none|

<h3 id="api_mahjong_naze300_submit_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_naze300_progress_retrieve

<a id="opIdapi_mahjong_naze300_progress_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/mahjong/naze300/progress/

```

```http
GET /api/mahjong/naze300/progress/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/naze300/progress/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/mahjong/naze300/progress/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/mahjong/naze300/progress/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/mahjong/naze300/progress/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/naze300/progress/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/mahjong/naze300/progress/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/mahjong/naze300/progress/`

用户何切300问进度统计视图

<h3 id="api_mahjong_naze300_progress_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="success">
This operation does not require authentication
</aside>

## api_mahjong_points_create

<a id="opIdapi_mahjong_points_create"></a>

> Code samples

```shell
# You can also use wget
curl -X POST /api/mahjong/points/

```

```http
POST /api/mahjong/points/ HTTP/1.1

```

```javascript

fetch('/api/mahjong/points/',
{
  method: 'POST'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.post '/api/mahjong/points/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.post('/api/mahjong/points/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','/api/mahjong/points/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/mahjong/points/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/api/mahjong/points/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /api/mahjong/points/`

计算麻将手牌点数
请求体应包含：
- type: 请求类型。如果为"practice"，则不需要后面的参数，
- hand: 手牌字符串表示
- win_tile: 和牌的牌字符串表示
- win_tile_is_dora: 和牌是否为宝牌（可选，默认 False）
- agari_types: 和牌类型字典（可选）
- melds: 明杠、碰等副露信息列表（可选）

<h3 id="api_mahjong_points_create-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_articles_list

<a id="opIdapi_news_articles_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/articles/ \
  -H 'Accept: application/json'

```

```http
GET /api/news/articles/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news/articles/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news/articles/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news/articles/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/articles/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/articles/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/articles/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/articles/`

<h3 id="api_news_articles_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "summary": "string",
      "cover_image": "http://example.com",
      "category_name": "string",
      "author_name": "string",
      "published_at": "2019-08-24T14:15:22Z",
      "views": 4294967295,
      "status": "draft"
    }
  ]
}
```

<h3 id="api_news_articles_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedArticleListList](#schemapaginatedarticlelistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_articles_retrieve

<a id="opIdapi_news_articles_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/articles/{id}/ \
  -H 'Accept: application/json'

```

```http
GET /api/news/articles/{id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news/articles/{id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news/articles/{id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news/articles/{id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/articles/{id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/articles/{id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/articles/{id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/articles/{id}/`

<h3 id="api_news_articles_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "category_name": "string",
  "author_name": "string",
  "title": "string",
  "content": "string",
  "summary": "string",
  "cover_image": "http://example.com",
  "status": "draft",
  "views": 4294967295,
  "published_at": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "author": 0,
  "category": 0
}
```

<h3 id="api_news_articles_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ArticleDetail](#schemaarticledetail)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_categories_list

<a id="opIdapi_news_categories_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/categories/ \
  -H 'Accept: application/json'

```

```http
GET /api/news/categories/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news/categories/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news/categories/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news/categories/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/categories/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/categories/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/categories/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/categories/`

<h3 id="api_news_categories_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "name": "string",
      "slug": "string",
      "label": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="api_news_categories_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedCategoryList](#schemapaginatedcategorylist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_home_retrieve

<a id="opIdapi_news_home_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/home/

```

```http
GET /api/news/home/ HTTP/1.1

```

```javascript

fetch('/api/news/home/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/news/home/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/news/home/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/home/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/home/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/home/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/home/`

获取新闻首页数据（三个模块的数据）

<h3 id="api_news_home_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_industry_list

<a id="opIdapi_news_industry_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/industry/ \
  -H 'Accept: application/json'

```

```http
GET /api/news/industry/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news/industry/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news/industry/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news/industry/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/industry/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/industry/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/industry/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/industry/`

<h3 id="api_news_industry_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "summary": "string",
      "cover_image": "http://example.com",
      "category_name": "string",
      "author_name": "string",
      "published_at": "2019-08-24T14:15:22Z",
      "views": 4294967295,
      "status": "draft"
    }
  ]
}
```

<h3 id="api_news_industry_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedArticleListList](#schemapaginatedarticlelistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_majsoul_list

<a id="opIdapi_news_majsoul_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/majsoul/ \
  -H 'Accept: application/json'

```

```http
GET /api/news/majsoul/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news/majsoul/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news/majsoul/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news/majsoul/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/majsoul/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/majsoul/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/majsoul/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/majsoul/`

雀魂新闻视图 - 返回预设的新闻数据

<h3 id="api_news_majsoul_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "description": "string",
      "link": "http://example.com",
      "image_url": "http://example.com",
      "published_at": "2019-08-24T14:15:22Z",
      "category": "string",
      "source": "string",
      "last_updated": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="api_news_majsoul_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedMajSoulNewsList](#schemapaginatedmajsoulnewslist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_majsoul_retrieve

<a id="opIdapi_news_majsoul_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news/majsoul/{id}/ \
  -H 'Accept: application/json'

```

```http
GET /api/news/majsoul/{id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news/majsoul/{id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news/majsoul/{id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news/majsoul/{id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news/majsoul/{id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news/majsoul/{id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news/majsoul/{id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news/majsoul/{id}/`

雀魂新闻详情视图

<h3 id="api_news_majsoul_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "description": "string",
  "link": "http://example.com",
  "image_url": "http://example.com",
  "published_at": "2019-08-24T14:15:22Z",
  "category": "string",
  "source": "string",
  "last_updated": "2019-08-24T14:15:22Z"
}
```

<h3 id="api_news_majsoul_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MajSoulNews](#schemamajsoulnews)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_articles_list

<a id="opIdapi_news_api_articles_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/articles/ \
  -H 'Accept: application/json'

```

```http
GET /api/news_api/articles/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news_api/articles/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news_api/articles/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news_api/articles/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/articles/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/articles/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/articles/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/articles/`

<h3 id="api_news_api_articles_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "summary": "string",
      "cover_image": "http://example.com",
      "category_name": "string",
      "author_name": "string",
      "published_at": "2019-08-24T14:15:22Z",
      "views": 4294967295,
      "status": "draft"
    }
  ]
}
```

<h3 id="api_news_api_articles_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedArticleListList](#schemapaginatedarticlelistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_articles_retrieve

<a id="opIdapi_news_api_articles_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/articles/{id}/ \
  -H 'Accept: application/json'

```

```http
GET /api/news_api/articles/{id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news_api/articles/{id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news_api/articles/{id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news_api/articles/{id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/articles/{id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/articles/{id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/articles/{id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/articles/{id}/`

<h3 id="api_news_api_articles_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "category_name": "string",
  "author_name": "string",
  "title": "string",
  "content": "string",
  "summary": "string",
  "cover_image": "http://example.com",
  "status": "draft",
  "views": 4294967295,
  "published_at": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "author": 0,
  "category": 0
}
```

<h3 id="api_news_api_articles_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ArticleDetail](#schemaarticledetail)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_categories_list

<a id="opIdapi_news_api_categories_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/categories/ \
  -H 'Accept: application/json'

```

```http
GET /api/news_api/categories/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news_api/categories/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news_api/categories/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news_api/categories/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/categories/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/categories/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/categories/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/categories/`

<h3 id="api_news_api_categories_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "name": "string",
      "slug": "string",
      "label": "string",
      "description": "string"
    }
  ]
}
```

<h3 id="api_news_api_categories_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedCategoryList](#schemapaginatedcategorylist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_home_retrieve

<a id="opIdapi_news_api_home_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/home/

```

```http
GET /api/news_api/home/ HTTP/1.1

```

```javascript

fetch('/api/news_api/home/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/api/news_api/home/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/api/news_api/home/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/home/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/home/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/home/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/home/`

获取新闻首页数据（三个模块的数据）

<h3 id="api_news_api_home_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_industry_list

<a id="opIdapi_news_api_industry_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/industry/ \
  -H 'Accept: application/json'

```

```http
GET /api/news_api/industry/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news_api/industry/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news_api/industry/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news_api/industry/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/industry/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/industry/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/industry/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/industry/`

<h3 id="api_news_api_industry_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "summary": "string",
      "cover_image": "http://example.com",
      "category_name": "string",
      "author_name": "string",
      "published_at": "2019-08-24T14:15:22Z",
      "views": 4294967295,
      "status": "draft"
    }
  ]
}
```

<h3 id="api_news_api_industry_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedArticleListList](#schemapaginatedarticlelistlist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_majsoul_list

<a id="opIdapi_news_api_majsoul_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/majsoul/ \
  -H 'Accept: application/json'

```

```http
GET /api/news_api/majsoul/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news_api/majsoul/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news_api/majsoul/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news_api/majsoul/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/majsoul/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/majsoul/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/majsoul/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/majsoul/`

雀魂新闻视图 - 返回预设的新闻数据

<h3 id="api_news_api_majsoul_list-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer|false|A page number within the paginated result set.|

> Example responses

> 200 Response

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "description": "string",
      "link": "http://example.com",
      "image_url": "http://example.com",
      "published_at": "2019-08-24T14:15:22Z",
      "category": "string",
      "source": "string",
      "last_updated": "2019-08-24T14:15:22Z"
    }
  ]
}
```

<h3 id="api_news_api_majsoul_list-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedMajSoulNewsList](#schemapaginatedmajsoulnewslist)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_news_api_majsoul_retrieve

<a id="opIdapi_news_api_majsoul_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/news_api/majsoul/{id}/ \
  -H 'Accept: application/json'

```

```http
GET /api/news_api/majsoul/{id}/ HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('/api/news_api/majsoul/{id}/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '/api/news_api/majsoul/{id}/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/news_api/majsoul/{id}/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/news_api/majsoul/{id}/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/news_api/majsoul/{id}/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/news_api/majsoul/{id}/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/news_api/majsoul/{id}/`

雀魂新闻详情视图

<h3 id="api_news_api_majsoul_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "description": "string",
  "link": "http://example.com",
  "image_url": "http://example.com",
  "published_at": "2019-08-24T14:15:22Z",
  "category": "string",
  "source": "string",
  "last_updated": "2019-08-24T14:15:22Z"
}
```

<h3 id="api_news_api_majsoul_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[MajSoulNews](#schemamajsoulnews)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## api_schema_retrieve

<a id="opIdapi_schema_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/schema/ \
  -H 'Accept: application/vnd.oai.openapi'

```

```http
GET /api/schema/ HTTP/1.1

Accept: application/vnd.oai.openapi

```

```javascript

const headers = {
  'Accept':'application/vnd.oai.openapi'
};

fetch('/api/schema/',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/vnd.oai.openapi'
}

result = RestClient.get '/api/schema/',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/vnd.oai.openapi'
}

r = requests.get('/api/schema/', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/vnd.oai.openapi',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/api/schema/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/api/schema/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/vnd.oai.openapi"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/api/schema/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /api/schema/`

OpenApi3 schema for this API. Format can be selected via content negotiation.

- YAML: application/vnd.oai.openapi
- JSON: application/vnd.oai.openapi+json

<h3 id="api_schema_retrieve-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|format|query|string|false|none|
|lang|query|string|false|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|format|json|
|format|yaml|
|lang|af|
|lang|ar|
|lang|ar-dz|
|lang|ast|
|lang|az|
|lang|be|
|lang|bg|
|lang|bn|
|lang|br|
|lang|bs|
|lang|ca|
|lang|ckb|
|lang|cs|
|lang|cy|
|lang|da|
|lang|de|
|lang|dsb|
|lang|el|
|lang|en|
|lang|en-au|
|lang|en-gb|
|lang|eo|
|lang|es|
|lang|es-ar|
|lang|es-co|
|lang|es-mx|
|lang|es-ni|
|lang|es-ve|
|lang|et|
|lang|eu|
|lang|fa|
|lang|fi|
|lang|fr|
|lang|fy|
|lang|ga|
|lang|gd|
|lang|gl|
|lang|he|
|lang|hi|
|lang|hr|
|lang|hsb|
|lang|hu|
|lang|hy|
|lang|ia|
|lang|id|
|lang|ig|
|lang|io|
|lang|is|
|lang|it|
|lang|ja|
|lang|ka|
|lang|kab|
|lang|kk|
|lang|km|
|lang|kn|
|lang|ko|
|lang|ky|
|lang|lb|
|lang|lt|
|lang|lv|
|lang|mk|
|lang|ml|
|lang|mn|
|lang|mr|
|lang|ms|
|lang|my|
|lang|nb|
|lang|ne|
|lang|nl|
|lang|nn|
|lang|os|
|lang|pa|
|lang|pl|
|lang|pt|
|lang|pt-br|
|lang|ro|
|lang|ru|
|lang|sk|
|lang|sl|
|lang|sq|
|lang|sr|
|lang|sr-latn|
|lang|sv|
|lang|sw|
|lang|ta|
|lang|te|
|lang|tg|
|lang|th|
|lang|tk|
|lang|tr|
|lang|tt|
|lang|udm|
|lang|uk|
|lang|ur|
|lang|uz|
|lang|vi|
|lang|zh-hans|
|lang|zh-hant|

> Example responses

> 200 Response

```json
{
  "property1": null,
  "property2": null
}
```

<h3 id="api_schema_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

<h3 id="api_schema_retrieve-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|any|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

<h1 id="api-health">health</h1>

## health_retrieve

<a id="opIdhealth_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /health/

```

```http
GET /health/ HTTP/1.1

```

```javascript

fetch('/health/',
{
  method: 'GET'

})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

result = RestClient.get '/health/',
  params: {
  }

p JSON.parse(result)

```

```python
import requests

r = requests.get('/health/')

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','/health/', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("/health/");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "/health/", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /health/`

<h3 id="health_retrieve-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|No response body|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

# Schemas

<h2 id="tocS_ArticleDetail">ArticleDetail</h2>
<!-- backwards compatibility -->
<a id="schemaarticledetail"></a>
<a id="schema_ArticleDetail"></a>
<a id="tocSarticledetail"></a>
<a id="tocsarticledetail"></a>

```json
{
  "id": 0,
  "category_name": "string",
  "author_name": "string",
  "title": "string",
  "content": "string",
  "summary": "string",
  "cover_image": "http://example.com",
  "status": "draft",
  "views": 4294967295,
  "published_at": "2019-08-24T14:15:22Z",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "author": 0,
  "category": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|category_name|string|true|read-only|none|
|author_name|string|true|read-only|none|
|title|string|true|none|none|
|content|string|true|none|none|
|summary|string|false|none|none|
|cover_image|string(uri)¦null|false|none|none|
|status|[StatusEnum](#schemastatusenum)|false|none|* `draft` - 草稿<br>* `published` - 已发布<br>* `archived` - 已归档|
|views|integer(int64)|false|none|none|
|published_at|string(date-time)¦null|false|none|none|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|
|author|integer|true|none|none|
|category|integer|true|none|none|

<h2 id="tocS_ArticleList">ArticleList</h2>
<!-- backwards compatibility -->
<a id="schemaarticlelist"></a>
<a id="schema_ArticleList"></a>
<a id="tocSarticlelist"></a>
<a id="tocsarticlelist"></a>

```json
{
  "id": 0,
  "title": "string",
  "summary": "string",
  "cover_image": "http://example.com",
  "category_name": "string",
  "author_name": "string",
  "published_at": "2019-08-24T14:15:22Z",
  "views": 4294967295,
  "status": "draft"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|title|string|true|none|none|
|summary|string|false|none|none|
|cover_image|string(uri)¦null|false|none|none|
|category_name|string|true|read-only|none|
|author_name|string|true|read-only|none|
|published_at|string(date-time)¦null|false|none|none|
|views|integer(int64)|false|none|none|
|status|[StatusEnum](#schemastatusenum)|false|none|* `draft` - 草稿<br>* `published` - 已发布<br>* `archived` - 已归档|

<h2 id="tocS_Category">Category</h2>
<!-- backwards compatibility -->
<a id="schemacategory"></a>
<a id="schema_Category"></a>
<a id="tocScategory"></a>
<a id="tocscategory"></a>

```json
{
  "id": 0,
  "name": "string",
  "slug": "string",
  "label": "string",
  "description": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|name|string|true|none|none|
|slug|string|true|none|none|
|label|string|false|none|如果设置，前端将显示此标签而不是分类名称|
|description|string|false|none|none|

<h2 id="tocS_CategoryEnum">CategoryEnum</h2>
<!-- backwards compatibility -->
<a id="schemacategoryenum"></a>
<a id="schema_CategoryEnum"></a>
<a id="tocScategoryenum"></a>
<a id="tocscategoryenum"></a>

```json
"basic"

```

* `basic` - 基础
* `intermediate` - 进阶
* `advanced` - 高级

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `basic` - 基础<br>* `intermediate` - 进阶<br>* `advanced` - 高级|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|basic|
|*anonymous*|intermediate|
|*anonymous*|advanced|

<h2 id="tocS_DifficultyEnum">DifficultyEnum</h2>
<!-- backwards compatibility -->
<a id="schemadifficultyenum"></a>
<a id="schema_DifficultyEnum"></a>
<a id="tocSdifficultyenum"></a>
<a id="tocsdifficultyenum"></a>

```json
"easy"

```

* `easy` - 简单
* `medium` - 中等
* `hard` - 困难

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `easy` - 简单<br>* `medium` - 中等<br>* `hard` - 困难|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|easy|
|*anonymous*|medium|
|*anonymous*|hard|

<h2 id="tocS_ForumPostCreate">ForumPostCreate</h2>
<!-- backwards compatibility -->
<a id="schemaforumpostcreate"></a>
<a id="schema_ForumPostCreate"></a>
<a id="tocSforumpostcreate"></a>
<a id="tocsforumpostcreate"></a>

```json
{
  "id": 0,
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}

```

用于创建帖子的序列化器，前端只需传入板块、标题、内容和标签。

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|section_id|integer|true|write-only|none|
|title|string|true|none|none|
|content|string|true|none|none|
|tags|any|false|none|none|

<h2 id="tocS_ForumPostDetail">ForumPostDetail</h2>
<!-- backwards compatibility -->
<a id="schemaforumpostdetail"></a>
<a id="schema_ForumPostDetail"></a>
<a id="tocSforumpostdetail"></a>
<a id="tocsforumpostdetail"></a>

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "author_name": "string",
  "author_id": 0,
  "section_name": "string",
  "tags": null,
  "views": 0,
  "replies_count": 0,
  "likes": 0,
  "is_hot": true,
  "is_liked": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "updated_at": "2019-08-24T14:15:22Z",
  "replies": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|title|string|true|none|none|
|content|string|true|none|none|
|author_name|string|true|read-only|none|
|author_id|integer|true|read-only|none|
|section_name|string|true|read-only|none|
|tags|any|false|none|none|
|views|integer|true|read-only|none|
|replies_count|integer|true|read-only|none|
|likes|integer|true|read-only|none|
|is_hot|boolean|true|read-only|none|
|is_liked|string|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|updated_at|string(date-time)|true|read-only|none|
|replies|string|true|read-only|none|

<h2 id="tocS_ForumPostList">ForumPostList</h2>
<!-- backwards compatibility -->
<a id="schemaforumpostlist"></a>
<a id="schema_ForumPostList"></a>
<a id="tocSforumpostlist"></a>
<a id="tocsforumpostlist"></a>

```json
{
  "id": 0,
  "title": "string",
  "author_name": "string",
  "author_id": 0,
  "section_name": "string",
  "views": 4294967295,
  "replies_count": 4294967295,
  "likes": 4294967295,
  "is_hot": true,
  "tags": null,
  "created_at": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|title|string|true|none|none|
|author_name|string|true|read-only|none|
|author_id|integer|true|read-only|none|
|section_name|string|true|read-only|none|
|views|integer(int64)|false|none|none|
|replies_count|integer(int64)|false|none|none|
|likes|integer(int64)|false|none|none|
|is_hot|boolean|false|none|none|
|tags|any|false|none|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_ForumReply">ForumReply</h2>
<!-- backwards compatibility -->
<a id="schemaforumreply"></a>
<a id="schema_ForumReply"></a>
<a id="tocSforumreply"></a>
<a id="tocsforumreply"></a>

```json
{
  "id": 0,
  "post": 0,
  "parent": 0,
  "parent_author_name": "string",
  "author_name": "string",
  "content": "string",
  "likes": 0,
  "is_liked": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "children": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|post|integer|true|read-only|none|
|parent|integer¦null|false|none|none|
|parent_author_name|string|true|read-only|none|
|author_name|string|true|read-only|none|
|content|string|true|none|none|
|likes|integer|true|read-only|none|
|is_liked|string|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|
|children|string|true|read-only|none|

<h2 id="tocS_ForumSection">ForumSection</h2>
<!-- backwards compatibility -->
<a id="schemaforumsection"></a>
<a id="schema_ForumSection"></a>
<a id="tocSforumsection"></a>
<a id="tocsforumsection"></a>

```json
{
  "id": 0,
  "name": "string",
  "title": "string",
  "description": "string",
  "icon": "http://example.com",
  "order": 4294967295,
  "post_count": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|name|string|true|none|none|
|title|string|true|none|none|
|description|string|false|none|none|
|icon|string(uri)|false|none|none|
|order|integer(int64)|false|none|none|
|post_count|integer|true|read-only|none|

<h2 id="tocS_MajSoulNews">MajSoulNews</h2>
<!-- backwards compatibility -->
<a id="schemamajsoulnews"></a>
<a id="schema_MajSoulNews"></a>
<a id="tocSmajsoulnews"></a>
<a id="tocsmajsoulnews"></a>

```json
{
  "id": 0,
  "title": "string",
  "description": "string",
  "link": "http://example.com",
  "image_url": "http://example.com",
  "published_at": "2019-08-24T14:15:22Z",
  "category": "string",
  "source": "string",
  "last_updated": "2019-08-24T14:15:22Z"
}

```

雀魂新闻序列化器

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|title|string|true|none|none|
|description|string|false|none|none|
|link|string(uri)|true|none|none|
|image_url|string(uri)|false|none|none|
|published_at|string(date-time)|true|none|none|
|category|string|false|none|如: maintenance, events, news等|
|source|string|false|none|none|
|last_updated|string(date-time)|true|read-only|none|

<h2 id="tocS_Naze300Question">Naze300Question</h2>
<!-- backwards compatibility -->
<a id="schemanaze300question"></a>
<a id="schema_Naze300Question"></a>
<a id="tocSnaze300question"></a>
<a id="tocsnaze300question"></a>

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string",
  "total_attempts": 0,
  "correct_attempts": 0,
  "correct_rate": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|question_id|integer(int64)|true|none|题目编号 (1-300)|
|title|string|true|none|题目标题|
|difficulty|[DifficultyEnum](#schemadifficultyenum)|false|none|* `easy` - 简单<br>* `medium` - 中等<br>* `hard` - 困难|
|category|[CategoryEnum](#schemacategoryenum)|false|none|* `basic` - 基础<br>* `intermediate` - 进阶<br>* `advanced` - 高级|
|hand_tiles|string|true|none|手牌字符串表示（14张牌）|
|discard_options|any|true|none|可选切牌列表|
|round_wind|string|false|none|场风|
|player_wind|string|false|none|自风|
|tsumi_number|integer(int64)|false|none|巡目/本场数|
|dora_indicators|string|false|none|宝牌指示牌|
|ura_dora_indicators|string|false|none|里宝牌指示牌|
|correct_discard|string|true|none|正确切牌|
|correct_reason|string|true|none|正确切牌理由|
|additional_notes|string|false|none|补充说明|
|total_attempts|integer|true|read-only|总尝试次数|
|correct_attempts|integer|true|read-only|正确次数|
|correct_rate|string|true|read-only|none|

<h2 id="tocS_Notification">Notification</h2>
<!-- backwards compatibility -->
<a id="schemanotification"></a>
<a id="schema_Notification"></a>
<a id="tocSnotification"></a>
<a id="tocsnotification"></a>

```json
{
  "id": 0,
  "notification_type": "new_post",
  "title": "string",
  "content": "string",
  "related_post": 0,
  "related_post_title": "string",
  "related_reply": 0,
  "related_reply_id": "string",
  "is_read": true,
  "created_at": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|notification_type|[NotificationTypeEnum](#schemanotificationtypeenum)|true|none|* `new_post` - 新帖通知<br>* `reply` - 回复通知<br>* `like` - 点赞通知|
|title|string|true|none|none|
|content|string|true|none|none|
|related_post|integer¦null|false|none|none|
|related_post_title|string|true|read-only|none|
|related_reply|integer¦null|false|none|none|
|related_reply_id|string|true|read-only|none|
|is_read|boolean|false|none|none|
|created_at|string(date-time)|true|read-only|none|

<h2 id="tocS_NotificationTypeEnum">NotificationTypeEnum</h2>
<!-- backwards compatibility -->
<a id="schemanotificationtypeenum"></a>
<a id="schema_NotificationTypeEnum"></a>
<a id="tocSnotificationtypeenum"></a>
<a id="tocsnotificationtypeenum"></a>

```json
"new_post"

```

* `new_post` - 新帖通知
* `reply` - 回复通知
* `like` - 点赞通知

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `new_post` - 新帖通知<br>* `reply` - 回复通知<br>* `like` - 点赞通知|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|new_post|
|*anonymous*|reply|
|*anonymous*|like|

<h2 id="tocS_PaginatedArticleListList">PaginatedArticleListList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedarticlelistlist"></a>
<a id="schema_PaginatedArticleListList"></a>
<a id="tocSpaginatedarticlelistlist"></a>
<a id="tocspaginatedarticlelistlist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "summary": "string",
      "cover_image": "http://example.com",
      "category_name": "string",
      "author_name": "string",
      "published_at": "2019-08-24T14:15:22Z",
      "views": 4294967295,
      "status": "draft"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[ArticleList](#schemaarticlelist)]|false|none|none|

<h2 id="tocS_PaginatedCategoryList">PaginatedCategoryList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedcategorylist"></a>
<a id="schema_PaginatedCategoryList"></a>
<a id="tocSpaginatedcategorylist"></a>
<a id="tocspaginatedcategorylist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "name": "string",
      "slug": "string",
      "label": "string",
      "description": "string"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[Category](#schemacategory)]|false|none|none|

<h2 id="tocS_PaginatedForumPostListList">PaginatedForumPostListList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedforumpostlistlist"></a>
<a id="schema_PaginatedForumPostListList"></a>
<a id="tocSpaginatedforumpostlistlist"></a>
<a id="tocspaginatedforumpostlistlist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "author_name": "string",
      "author_id": 0,
      "section_name": "string",
      "views": 4294967295,
      "replies_count": 4294967295,
      "likes": 4294967295,
      "is_hot": true,
      "tags": null,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[ForumPostList](#schemaforumpostlist)]|false|none|none|

<h2 id="tocS_PaginatedForumSectionList">PaginatedForumSectionList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedforumsectionlist"></a>
<a id="schema_PaginatedForumSectionList"></a>
<a id="tocSpaginatedforumsectionlist"></a>
<a id="tocspaginatedforumsectionlist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "name": "string",
      "title": "string",
      "description": "string",
      "icon": "http://example.com",
      "order": 4294967295,
      "post_count": 0
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[ForumSection](#schemaforumsection)]|false|none|none|

<h2 id="tocS_PaginatedMajSoulNewsList">PaginatedMajSoulNewsList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedmajsoulnewslist"></a>
<a id="schema_PaginatedMajSoulNewsList"></a>
<a id="tocSpaginatedmajsoulnewslist"></a>
<a id="tocspaginatedmajsoulnewslist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "title": "string",
      "description": "string",
      "link": "http://example.com",
      "image_url": "http://example.com",
      "published_at": "2019-08-24T14:15:22Z",
      "category": "string",
      "source": "string",
      "last_updated": "2019-08-24T14:15:22Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[MajSoulNews](#schemamajsoulnews)]|false|none|[雀魂新闻序列化器]|

<h2 id="tocS_PaginatedNaze300QuestionList">PaginatedNaze300QuestionList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatednaze300questionlist"></a>
<a id="schema_PaginatedNaze300QuestionList"></a>
<a id="tocSpaginatednaze300questionlist"></a>
<a id="tocspaginatednaze300questionlist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "question_id": 4294967295,
      "title": "string",
      "difficulty": "easy",
      "category": "basic",
      "hand_tiles": "string",
      "discard_options": null,
      "round_wind": "string",
      "player_wind": "string",
      "tsumi_number": 4294967295,
      "dora_indicators": "string",
      "ura_dora_indicators": "string",
      "correct_discard": "string",
      "correct_reason": "string",
      "additional_notes": "string",
      "total_attempts": 0,
      "correct_attempts": 0,
      "correct_rate": "string"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[Naze300Question](#schemanaze300question)]|false|none|none|

<h2 id="tocS_PaginatedNotificationList">PaginatedNotificationList</h2>
<!-- backwards compatibility -->
<a id="schemapaginatednotificationlist"></a>
<a id="schema_PaginatedNotificationList"></a>
<a id="tocSpaginatednotificationlist"></a>
<a id="tocspaginatednotificationlist"></a>

```json
{
  "count": 123,
  "next": "http://api.example.org/accounts/?page=4",
  "previous": "http://api.example.org/accounts/?page=2",
  "results": [
    {
      "id": 0,
      "notification_type": "new_post",
      "title": "string",
      "content": "string",
      "related_post": 0,
      "related_post_title": "string",
      "related_reply": 0,
      "related_reply_id": "string",
      "is_read": true,
      "created_at": "2019-08-24T14:15:22Z"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|false|none|none|
|next|string(uri)¦null|false|none|none|
|previous|string(uri)¦null|false|none|none|
|results|[[Notification](#schemanotification)]|false|none|none|

<h2 id="tocS_PatchedForumPostCreate">PatchedForumPostCreate</h2>
<!-- backwards compatibility -->
<a id="schemapatchedforumpostcreate"></a>
<a id="schema_PatchedForumPostCreate"></a>
<a id="tocSpatchedforumpostcreate"></a>
<a id="tocspatchedforumpostcreate"></a>

```json
{
  "id": 0,
  "section_id": 0,
  "title": "string",
  "content": "string",
  "tags": null
}

```

用于创建帖子的序列化器，前端只需传入板块、标题、内容和标签。

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|false|read-only|none|
|section_id|integer|false|write-only|none|
|title|string|false|none|none|
|content|string|false|none|none|
|tags|any|false|none|none|

<h2 id="tocS_PatchedNaze300Question">PatchedNaze300Question</h2>
<!-- backwards compatibility -->
<a id="schemapatchednaze300question"></a>
<a id="schema_PatchedNaze300Question"></a>
<a id="tocSpatchednaze300question"></a>
<a id="tocspatchednaze300question"></a>

```json
{
  "question_id": 4294967295,
  "title": "string",
  "difficulty": "easy",
  "category": "basic",
  "hand_tiles": "string",
  "discard_options": null,
  "round_wind": "string",
  "player_wind": "string",
  "tsumi_number": 4294967295,
  "dora_indicators": "string",
  "ura_dora_indicators": "string",
  "correct_discard": "string",
  "correct_reason": "string",
  "additional_notes": "string",
  "total_attempts": 0,
  "correct_attempts": 0,
  "correct_rate": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|question_id|integer(int64)|false|none|题目编号 (1-300)|
|title|string|false|none|题目标题|
|difficulty|[DifficultyEnum](#schemadifficultyenum)|false|none|* `easy` - 简单<br>* `medium` - 中等<br>* `hard` - 困难|
|category|[CategoryEnum](#schemacategoryenum)|false|none|* `basic` - 基础<br>* `intermediate` - 进阶<br>* `advanced` - 高级|
|hand_tiles|string|false|none|手牌字符串表示（14张牌）|
|discard_options|any|false|none|可选切牌列表|
|round_wind|string|false|none|场风|
|player_wind|string|false|none|自风|
|tsumi_number|integer(int64)|false|none|巡目/本场数|
|dora_indicators|string|false|none|宝牌指示牌|
|ura_dora_indicators|string|false|none|里宝牌指示牌|
|correct_discard|string|false|none|正确切牌|
|correct_reason|string|false|none|正确切牌理由|
|additional_notes|string|false|none|补充说明|
|total_attempts|integer|false|read-only|总尝试次数|
|correct_attempts|integer|false|read-only|正确次数|
|correct_rate|string|false|read-only|none|

<h2 id="tocS_StatusEnum">StatusEnum</h2>
<!-- backwards compatibility -->
<a id="schemastatusenum"></a>
<a id="schema_StatusEnum"></a>
<a id="tocSstatusenum"></a>
<a id="tocsstatusenum"></a>

```json
"draft"

```

* `draft` - 草稿
* `published` - 已发布
* `archived` - 已归档

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|string|false|none|* `draft` - 草稿<br>* `published` - 已发布<br>* `archived` - 已归档|

#### Enumerated Values

|Property|Value|
|---|---|
|*anonymous*|draft|
|*anonymous*|published|
|*anonymous*|archived|

<h2 id="tocS_UserFollow">UserFollow</h2>
<!-- backwards compatibility -->
<a id="schemauserfollow"></a>
<a id="schema_UserFollow"></a>
<a id="tocSuserfollow"></a>
<a id="tocsuserfollow"></a>

```json
{
  "id": 0,
  "follower": 0,
  "follower_name": "string",
  "following": 0,
  "following_id": 0,
  "following_name": "string",
  "created_at": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|read-only|none|
|follower|integer|true|read-only|none|
|follower_name|string|true|read-only|none|
|following|integer|true|read-only|none|
|following_id|integer|false|write-only|none|
|following_name|string|true|read-only|none|
|created_at|string(date-time)|true|read-only|none|

