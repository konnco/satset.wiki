Berikut adalah contoh-contoh fleksibilitas dalam response login controller kita.

## Custom Controller
custom controller anda dapat dengan extending `Konnco\SatSet\Tests\Features\Login\Controllers\LoginController`

## Custom Auth Model
`private function model(): string|Model`

`protected string $model;`

## Modifikasi Query

`public function modelQuery(): Builder`

## Multifield auth
```
public function columnIdentifier(): array
{
        return [
            'email' => 'email',
        ];
}
```

## Custom Validation Rules
```
public function rules(): array
    {
        return [
            'email' => 'required',
            'password' => 'required',
        ];
    }
```