# Anser-Gateway

**Language**: [English](README.md) | [繁體中文](README_zh-TW.md)

Anser-Gateway is a PHP coroutine API gateway for distributed transactions, built on [Workerman](https://github.com/walkor/workerman) and the [Swow](https://github.com/swow/swow) coroutine extension. It routes HTTP requests to controllers (FastRoute), runs before/after filters, can discover backend services through Consul with load balancing, and uses [Anser-Action](https://github.com/SDPM-lab/Anser-Action) for its outgoing HTTP calls (for example to Consul).

> **Status:** development happens on the `dev` branch; the last commit is from 2024-07-18. The repository is not actively maintained. A Zero Trust feature was merged and then reverted on the same day (PR #17 / #19).

## Requirements

- PHP 8.1 or newer (the Docker image uses 8.2) with the `swow` extension (the `anser` launcher refuses to start without it)
- Composer
- Or Docker: the provided `Dockerfile` builds a `webdevops/php:8.2-alpine` image with the `swow`, `event`, `opcache` and `xdebug` extensions

## Initial Use

Use the docker-compose command to build the Anser-Gateway container dependencies.
```bash
docker-compose build
```

## Start the Container and Enter

```bash
docker-compose up -d
docker-compose exec app bash
```

Inside the container (the project is mounted at `/app`):

```bash
composer install
```

## Available Commands

Use the following commands in the project root directory.

Start the server (listens on port `8080`, which `docker-compose.yml` publishes to the host):

```bash
php anser serve start
```

Check that it is running: `GET /` is routed to the `HeartBeat` controller and returns `{"status":200,"msg":"AnserGateway is lived."}`.

```bash
curl http://localhost:8080/
```

Run the tests (PHPUnit 10, configured in `phpunit.xml` with `anser` as the bootstrap):

```bash
php anser test tests/system
```

## Configuration

Copy `env` to `.env` and uncomment the values you want to override. The defaults live in the classes under `config/`:

| File | What it configures |
| --- | --- |
| `config/Gateway.php` | Worker count and user, listening port (`8080`), SSL, buffer sizes, log file (`writable/logs/AnserGateway.log`), auto-reload mode, `enableServiceDiscovery` (default `false`) |
| `config/Routes.php` | Routes, e.g. `$route->get('/', [\App\Controllers\HeartBeat::class, 'index']);` |
| `config/Filters.php` | Filter aliases and global filters (the `jsonResponse` filter runs after every request by default) |
| `config/ServiceDiscovery.php` | Consul address, scheme, data center, reload interval, service groups and the load-balancing strategy (`random`) |
| `config/GatewayRegister.php` | How the gateway registers itself in Consul (id, name, tags, address, health-check route and interval) |
| `config/Path.php`, `config/Autoloader.php` | Directory locations and autoloading |

`.env` keys use the `gateway.*`, `gatewayregister.*` and `servicediscovery.*` prefixes; see the commented examples in `env`.

## Project Layout

```
├── anser                # CLI entry point: `serve` and `test`
├── app/
│   ├── HTTP/Controllers # BaseController, HeartBeat
│   ├── HTTP/Filters
│   ├── Services, Sagas, Orchestrators
├── config/              # Gateway, Routes, Filters, ServiceDiscovery, GatewayRegister, ...
├── system/              # Gateway core: router, filters, workers, service discovery, logging, .env loader
├── tests/               # PHPUnit tests for the system components
├── writable/logs/
├── Dockerfile
└── docker-compose.yml
```

## Authors

MonkenWu, Ping-yee and KAI (see `composer.json`), with later contributions from other SDPM-lab members.

## License

MIT License, see [LICENSE](LICENSE).
