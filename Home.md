Welcome to the firstrep wiki!


# Welcome to the firstrep wiki!
> okay this works.

hello
okay . 
para

1. item1
2. item2

* unorder
* plivo
* does this support multiple paragraphs?  
  okay then, it does

```python
import somemodule

print something
```
or


    this is some code
    okay



```python
import somemodule

print something
```

```ruby
require 'rubygems'
require 'plivo'
include Plivo
puts response
```

```php
<?php
    require 'vendor/autoload.php';
    use Plivo\RestAPI;
    echo "Message UUID : {$response['response']['message_uuid'][0]} <br>";

?>
```

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using RestSharp;
using Plivo.API;
Console.Write(resp.Content);
```

```java
package com.plivo.test;

import java.util.LinkedHashMap;
import com.plivo.helper.api.client.*;
import com.plivo.helper.api.response.message.MessageResponse;
import com.plivo.helper.exception.PlivoException;

public class SendMessage {
    public static void main(String[] args) {
      try{
        System.out.println("Message : " + msgResponse.message);

            if (msgResponse.serverCode == 202) {
                // Print the Message UUID
                System.out.println("Message UUID : " + msgResponse.messageUuids.get(0).toString());
            } else {
                System.out.println(msgResponse.error);
            }
        } catch (PlivoException e) {
            System.out.println(e.getLocalizedMessage());
        }
    }
}

```

```javascript
var plivo = require('plivo');
var p = plivo.RestAPI({
  authId: 'Your AUTH_ID',
  authToken: 'Your AUTH_TOKEN'
});

```

```golang
package main

import "fmt"

func main() {
  fmt.Printf("Hello, world.\n")
}
```

___

*trying* **out** _emphasis_ __now__

does `inline` code work?

<https://github.com/>

\* \_ \- \+

| foo | bar |
| --- | --- |
| baz | bim |



| abc | def |
| --- | --- |
| bar |
| bar | baz | boo |


This ~text~ ~~~is~~~ ~curious~.

___

*trying* **out** _emphasis_ __now__

does `inline` code work?

<https://github.com/>

\* \_ \- \+

| foo | bar |
| --- | --- |
| baz | bim |



| abc | def |
| --- | --- |
| bar |
| bar | baz | boo |


This ~text~ ~~~is~~~ ~curious~.