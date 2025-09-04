Persyaratan:
- PHP >= 8.0
- Composer
- Ekstensi: curl, json, mbstring

Instalasi:

```bash
composer require zickkeen/paylib-gateway
```

Contoh singkat:

```php
use zickkeen\PaylibGateway\PaymentGateway;

$config = [
  'providers' => [
    'ovo' => ['phone' => '08123456789'],
  ]
];
$gateway = new PaymentGateway($config);
$gateway->login('ovo', '08123456789');
```