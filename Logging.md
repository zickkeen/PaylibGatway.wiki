Terdapat LoggerInterface dan NullLogger default. Anda bisa menyuntikkan logger custom:

```php
$gateway->setLogger($myLogger);
```

Catatan: dukungan PSR-3 akan ditambahkan; untuk sekarang gunakan interface internal atau implement NullLogger sebagai contoh.

---