# Terraform Mirror

Реализация [Terraform Provider Network Mirror Protocol](https://developer.hashicorp.com/terraform/internals/provider-network-mirror-protocol).

Альтернативное решение `terraform providers mirror` для локального зеркалирования, с возможностью проксирования запрашиваемых провайдеров напрямую клиенту Terraform/OpenTofu с кэшированием через NGINX.

## Быстрый старт (Production)

```bash
docker compose up -d
```

## Локальное тестирование (Dev)

> ⚠️ **Требования:** VPN включён, Docker Desktop запущен

### 1. Сертификаты HTTPS

Terraform требует HTTPS для network_mirror. Используем [mkcert](https://github.com/FiloSottile/mkcert):

```bash
# Установка CA (один раз)
mkcert -install

# Генерация сертификатов
mkdir -p certs && cd certs
mkcert localhost 127.0.0.1
mv localhost+1.pem localhost.pem
mv localhost+1-key.pem localhost-key.pem
```

### 2. Запуск

```bash
docker compose up -d

# Проверка
curl -k https://localhost/health
# {"status":"ok"}
```

### 3. Конфигурация Terraform

```bash
cat > ~/.terraformrc << 'EOF'
provider_installation {
  network_mirror {
    url     = "https://localhost/v1/providers/"
    include = ["registry.terraform.io/*/*"]
  }
  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
EOF
```

### 4. Тестирование

```bash
cd example
terraform init
```

**Ожидаемый вывод:**
```
Initializing the backend...
Initializing provider plugins...
- Finding scinfra-pro/aeza versions matching "~> 0.3.1"...
- Installing scinfra-pro/aeza v0.3.1...
- Installed scinfra-pro/aeza v0.3.1 (unauthenticated)

Terraform has been successfully initialized!
```

Добавить хеши для всех платформ (убрать warning):
```bash
terraform providers lock -platform=darwin_amd64 -platform=darwin_arm64 -platform=windows_amd64
```

Повторный init — чистый, без warnings:
```
- Reusing previous version of scinfra-pro/aeza from the dependency lock file
- Using previously-installed scinfra-pro/aeza v0.3.1

Terraform has been successfully initialized!
```

> 📖 Подробнее: [docs/local-testing.md](docs/local-testing.md)

## Кэширование

Кэширование реализовано через NGINX `proxy_cache`:

| Тип файла | TTL | Описание |
|-----------|-----|----------|
| `index.json` | 1 час | Список версий провайдера |
| `{version}.json` | 24 часа | Информация о платформах |
| `*.zip` | 1 год | Архивы провайдеров (immutable) |

## Документация

- [Описание проекта](docs/main.md)
- [План реализации](docs/plan.md)
- [Локальное тестирование](docs/local-testing.md)
- [Сравнение решений кэширования](docs/ref.md)

## Inspired by

- [Собственный Terraform registry network mirror](https://habr.com/ru/articles/944720/) — статья на Habr
- [kashtan404/tf-mirror](https://github.com/kashtan404/tf-mirror) — реализация Terraform Registry Mirror (по статье)
- [bdalpe/tf-registry-mirror](https://github.com/bdalpe/tf-registry-mirror) — кэширующий прокси на TypeScript

## Лицензия

MIT


