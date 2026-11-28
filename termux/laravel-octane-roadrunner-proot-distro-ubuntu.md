- In Termux Before Login To Ubuntu
```sh
echo "4096" > ~/.fake_somaxconn
```

- Login To Ubuntu
```sh
proot-distro login ubuntu --user  hamba --fix-low-ports --bind "$HOME/.fake_somaxconn:/proc/sys/net/core/somaxconn"
```

- Run Laravel Octane Roadrunner
```sh
php artisan octane:start --server=roadrunner --host=0.0.0.0 --port=8000
```