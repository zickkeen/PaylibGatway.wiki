Opsi konfigurasi utama (array / Config class / file PHP/JSON):
- debug: boolean
- timeout: int (detik)
- retries: int
- providers: associative array per provider

Contoh config.php:

```php
return [
  'debug' => false,
  'timeout' => 30,
  'providers' => [
    'gopay' => ['enabled' => true, 'phone' => '08123456789', 'password' => '...']
  ]
];
```

Load dari file:

```php
use zickkeen\PaylibGateway\Config;
$config = Config::loadFromFile('/path/to/config.php');
$gateway = new PaymentGateway($config->all());
```

Environment variables: OVO_PHONE, OVO_DEVICE_ID, GOPAY_PHONE, GOPAY_PASSWORD, PAYLIB_DEBUG, PAYLIB_TIMEOUT.

---