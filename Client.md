# Client

The Client is responsible to load the action Command (all actions are Commands and represents an endpoint) and persist the session cookie.

To connect in Adobe Connect is necessary a ConnectionInterface object.

```php
use AdobeConnectClient\Connection\Curl\Connection;
use AdobeConnectClient\Client;

$connection = new Connection('https://hostname.adobeconnect.com');
$client = new Client($connection);
$client->login('username', 'password');
```

**All actions can throw an Exception.**