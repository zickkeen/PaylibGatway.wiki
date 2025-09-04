Library menggunakan custom exceptions:
- PaymentException: error umum library
- ProviderException: error dari provider (HTTP/API)

Contoh penggunaan:

```php
try {
  $gateway->login('unknown', '0812');
} catch (\zickkeen\PaylibGateway\Exceptions\ProviderException $e) {
  // handle provider errors
} catch (\zickkeen\PaylibGateway\Exceptions\PaymentException $e) {
  // handle generic payment errors
}
```

Periksa properti pada ProviderException untuk endpoint dan kode HTTP.

---