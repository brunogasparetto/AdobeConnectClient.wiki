# Connection

To access the Adobe Connect you can use any library wich implements the ConnectionInterface and returns a ResponseInterface.

The package has one Connection class using CURL.

```php
use AdobeConnectClient\Connection\Curl\Connection;

$connection = new Connection('https://hostname.adobeconnect.com');
```

The CURL Connection class accepts an array of parameters to set the CURL.

```php
use AdobeConnectClient\Connection\Curl\Connection;

$connection = new Connection(
    'host',
    [
        CURLOPT_CONNECTTIMEOUT => 0,
        CURLOPT_TIMEOUT=> 300
    ]
);
```

