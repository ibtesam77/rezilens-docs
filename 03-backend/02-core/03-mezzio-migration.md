
# Mezzio Migration

## Attention
This is an initial version of the guide and will be updated in the future after the practical migration of one of the modules.

## Overview

This document shows how to migrate a Laminas MVC **User** module (like `pi-engine/user`) into a **Mezzio** (PSR‑15) JSON‑only API module.  
Assumptions: you already use **middleware + PSR‑15** and want **no template layer** (pure JSON responses).

---

## 1) Target Structure

```
src/User/
  ConfigProvider.php
  Handler/
    UserProfileHandler.php
    Factory/
      UserProfileHandlerFactory.php
  Service/
    UserService.php
    Factory/
      UserServiceFactory.php
```

---

## 2) Install (if starting fresh)

```bash
composer create-project mezzio/mezzio-skeleton my-app
cd my-app
# Choose your router (FastRoute or Laminas Router) and container (ServiceManager is fine).
# For JSON apps you do NOT need a template engine.
```

Ensure your pipeline has JSON body parsing & error handling (see `config/pipeline.php` in the skeleton).

---

## 3) ConfigProvider (replaces `module.config.php`)

```php
<?php
namespace App\User;

use Mezzio\Application;

class ConfigProvider
{
    public function __invoke(): array
    {
        return [
            'dependencies' => [
                'factories' => [
                    Handler\UserProfileHandler::class => Handler\Factory\UserProfileHandlerFactory::class,
                    Service\UserService::class       => Service\Factory\UserServiceFactory::class,
                ],
            ],
        ];
    }

    public static function registerRoutes(Application $app): void
    {
        $app->get('/user/{id}',   Handler\UserProfileHandler::class, 'user.profile');
        // Examples for later expansion:
        // $app->post('/user/register', Handler\UserRegisterHandler::class, 'user.register');
        // $app->post('/user/login',    Handler\UserLoginHandler::class,    'user.login');
    }
}
```

Register routes in `config/routes.php`:

```php
<?php
use App\User\ConfigProvider;

return static function (\Mezzio\Application $app): void {
    ConfigProvider::registerRoutes($app);
};
```

---

## 4) Handler (Controller → PSR-15 Handler)

```php
<?php
namespace App\User\Handler;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Laminas\Diactoros\Response\JsonResponse;
use App\User\Service\UserService;

class UserProfileHandler implements RequestHandlerInterface
{
    private UserService $userService;

    public function __construct(UserService $userService)
    {
        $this->userService = $userService;
    }

    public function handle(ServerRequestInterface $request): ResponseInterface
    {
        $userId = $request->getAttribute('id');
        $user   = $this->userService->getUser($userId);

        // Always return JSON
        return new JsonResponse([
            'user' => $user,
            'meta' => ['source' => 'mezzio', 'module' => 'user'],
        ]);
    }
}
```

---

## 5) Handler Factory

```php
<?php
namespace App\User\Handler\Factory;

use Psr\Container\ContainerInterface;
use App\User\Handler\UserProfileHandler;
use App\User\Service\UserService;

class UserProfileHandlerFactory
{
    public function __invoke(ContainerInterface $container): UserProfileHandler
    {
        return new UserProfileHandler($container->get(UserService::class));
    }
}
```

---

## 6) Service (can reuse most logic from the MVC module)

```php
<?php
namespace App\User\Service;

class UserService
{
    public function getUser($id): array
    {
        // Replace with your real data source (DB/repository)
        return [
            'id'       => (string) $id,
            'username' => 'demo-user',
            'email'    => 'demo@example.com',
            'roles'    => ['user'],
        ];
    }
}
```

---

## 7) Service Factory

```php
<?php
namespace App\User\Service\Factory;

use Psr\Container\ContainerInterface;
use App\User\Service\UserService;

class UserServiceFactory
{
    public function __invoke(ContainerInterface $container): UserService
    {
        // Pull DB adapters, repositories, caches, config, etc. from the container here.
        return new UserService();
    }
}
```

---

## 8) Notes & Tips (JSON‑only)

- Use `JsonResponse` everywhere (no templates).
- Enable JSON body parsing middleware so `POST/PUT/PATCH` can read JSON bodies via `$request->getParsedBody()`.
- Standardize error payloads (e.g., a problem‑details style).
- Keep business logic in services; keep handlers thin.
- Each MVC controller action → one PSR‑15 handler; register routes in `ConfigProvider::registerRoutes()`.

---

## 9) How to Drop This Into Your App

1. Copy the `src/User` tree into your Mezzio app.
2. Wire `ConfigProvider::registerRoutes()` from `config/routes.php`.
3. Adjust namespaces to match your app root (`App\...`).
4. Replace the `UserService` stub with real logic.
5. Test: `GET /user/{id}` returns JSON.

---

## 10) Downloadable Scaffold

A ready‑to‑use scaffold zip is available (same structure as this document’s examples).  
Use it as a starting point and expand with more handlers (register/login, etc.).
