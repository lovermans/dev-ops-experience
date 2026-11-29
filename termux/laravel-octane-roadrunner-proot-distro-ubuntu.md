- In Termux Before Login To Ubuntu
```sh
echo "4096" > ~/.fake_somaxconn
```

- Login To Ubuntu
```sh
proot-distro login ubuntu --user your-non-root-user --fix-low-ports --bind "$HOME/.fake_somaxconn:/proc/sys/net/core/somaxconn"
```

- Run Laravel Octane Roadrunner
```sh
php artisan octane:start --server=roadrunner --host=0.0.0.0 --port=8000
```

- Add Middleware
```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
    $middleware->trustProxies(headers: Request::HEADER_X_FORWARDED_FOR |
    Request::HEADER_X_FORWARDED_HOST |
    Request::HEADER_X_FORWARDED_PORT |
    Request::HEADER_X_FORWARDED_PROTO |
    Request::HEADER_X_FORWARDED_PREFIX
    );
})
```