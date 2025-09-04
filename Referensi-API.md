Kelas utama: PaymentGateway
Ringkasan metode penting:
- login(string $provider, string $phone): array
- verifyCode(string $provider, string $code): array
- logout(string $provider): bool
- isAuthenticated(string $provider): bool
- getBalance(string $provider): array
- getTransactions(string $provider, int $limit = 10): array
- getAvailableProviders(): array
- setLogger(LoggerInterface $logger): self

Format respons: array berisi keys 'success', 'message', 'data'.

---