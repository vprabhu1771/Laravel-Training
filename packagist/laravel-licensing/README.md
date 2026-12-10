```
https://github.com/masterix21/laravel-licensing
```

```
https://laravel-news.com/laravel-licensing
```

# Manage Software Licenses in Laravel with Laravel Licensing 

# Create a license:
```
$license = License::createWithKey([
    'licensable_type' => User::class,
    'licensable_id'   => $user->id,
    'max_usages'      => 5,
    'expires_at'      => now()->addYear(),
]);

$licenseKey = $license->license_key; // e.g., "LIC-A3F2-B9K1-C4D8-E5H7"
```
