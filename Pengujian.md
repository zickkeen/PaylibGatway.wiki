Jalankan unit & integration tests:

```bash
composer install --dev
vendor/bin/phpunit
```

Menjalankan test spesifik:

```bash
vendor/bin/phpunit tests/IntegrationTest.php
```

Debug tips:
- composer dump-autoload jika autoload error
- Pastikan permissions untuk temp dir (tests membuat file temporary)

---