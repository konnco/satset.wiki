## Respons Sukses

```php
use Konnco\SatSet\SSResponse;

$user = User::find(1);

SSResponse::success(content: $user->toArray(), headers: []);
```

## Respons Error

```php
use Konnco\SatSet\SSResponse;

$user = User::find(1);

SSResponse::error(message: 'Cannot find data', content: $user->toArray(), headers: []);
```