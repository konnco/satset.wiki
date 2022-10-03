Dalam perjalanan kami dalam mengembangkan api response, format terbaik yang dapat kami gunakan adalah default format dari laravel itu sendiri, sebagai contoh untuk response sukses

```php
// response code 200

[
   "data" => [
       "name" => "Franky"
   ] 
]
```

Error validasi

```php
// response code 422

[
   "data" => [
       "errors" =>  [],
       "message" => "Some data not valid"
   ] 
]
```

dan juga default wrapper dari JsonResponse milik laravel semuanya dibungkus menggunakan `data`.

Berikut adalah contoh penggunaan responsenya.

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

## Kostum Builder
atau anda juga dapat menggunakan kostum builder sebagai dasar untuk response Anda

```php
use Konnco\SatSet\SSResponse;

$user = User::find(1);

SSResponse::make()
   ->content("")
   ->code(200)
   ->headers([])
   ->send();
```