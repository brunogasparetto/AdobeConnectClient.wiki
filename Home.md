# Adobe Connect Client

The Adobe Connect Client is a PHP Library to Adobe Connect API v9.5.4.

The Client actions are the same as [Adobe Connect Endpoints](https://helpx.adobe.com/adobe-connect/webservices/topics/action-reference.html), but in camelCase.

## Installation

The package is available on [Packagist](https://packagist.org/packages/brunogasparetto/adobe-connect-client). You can install it using [Composer](http://getcomposer.org/).

```bash
$ composer require brunogasparetto/adobe-connect-client
```
## Basic Usage

```php
use AdobeConnectClient\Connection\Curl\Connection;
use AdobeConnectClient\Client;

$connection = new Connection('https://hostname.adobeconnect.com');
$client =  new Client($connection);
$commonInfo = $client->commonInfo();
```
Some actions accept Filters and Sorters.

```php
use AdobeConnectClient\Connection\Curl\Connection;
use AdobeConnectClient\Client;
use AdobeConnectClient\SCO;
use AdobeConnectClient\Filter;
use AdobeConnectClient\Sorter;

$connection = new Connection('https://hostname.adobeconnect.com');
$client =  new Client($connection);

$client->login('username', 'password');

$folderId = 123;

$filter = Filter::instance()
  ->dateAfter('dateBegin', new DateTimeImmutable())
  ->like('name', 'ClassRoom');

$sorter = Sorter::instance()
  ->asc('dateBegin');

$scos = $client->scoContents($folderId, $filter, $sorter);
```

***

_Note: We don't have any relation with Adobe._