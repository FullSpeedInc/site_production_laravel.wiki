## create migration

```
php artisan make:migration create_hoge_table or alter_hoge_table
```

__migrate__

```
php artisan migrate
```

## add seeder
```
php artisan make:seeder HogeTableSeeder
```

__edit DatabaseSeeder__

```
$this->call(HogeTableSeeder::class);
```

__reset data and insert__

```
php artisan migrate:refresh --seed
```