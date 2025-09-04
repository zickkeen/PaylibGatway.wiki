Lihat file CHANGELOG.md di root repository. Proyek mengikuti Keep a Changelog dan Semantic Versioning (SemVer).

Langkah rilis singkat:

```bash
composer config version 1.1.0 --no-plugins
git add composer.json CHANGELOG.md
git commit -m "chore(release): v1.1.0"
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin HEAD && git push origin --tags
```

---