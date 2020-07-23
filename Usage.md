

<h2>Usage</h2>

<hr>

<h2>Unlock Account</h2>

Unlock account with Console artisan

```php
php artisan lockout:unlock username
```

Unlock account programmatically

```php
use Lockout;
use Request;

class UserManage {
	public function account_unlock(Request $request){
        Lockout::unlock($request->email);
        return redirect()->back();
    }
}
```



<h2> Lock Account manually</h2>

Lock account with Console artisan

```
php artisan lockout:lock username
```

Lock Account programmatically

```php
use Lockout;
use Request;

class UserManage {
	public function account_unlock(Request $request){
        Lockout::lock($request->email);
        return redirect()->back();
    }
}
```

<h3>Check Locked Account</h3>

```
use Lockout;
use Request;

class UserManage {
	public function account_unlock(Request $request){
        $check = Lockout::isLocked($request->email);//return boolean
        if($check){
        	return "Locked";
        } else{
        	return "Unlocked";
        }
        
    }
}
```



<h2> Check Login Attemps</h2>

View login attemps with Console artisan

```
php artisan lockout:check username
```

Check Login attemps programmatically

```php
use Lockout;
use Request;

class UserManage {
	public function account_unlock(Request $request){
        $lockout = Lockout::check($request->email);
        foreach($lockout as $data){
            echo $data->username."\n";
            echo $data->attemps."\n";
            echo $data->ip."\n";
            echo $data->last_attemps."\n";
        }
    }
}
```

<h2>Clear all Login Attemps</h2>

```
php artisan lockout:clear
```

Clear all programmatically

```php
use Lockout;
use Request;

class UserManage {
	public function account_unlock(Request $request){
       Lockout::clearAll();
    }
}
```

------

**Other Commands**

```php
php artisan lockout:info //Show more info this package
php artisan lockout:diagnose //diagnose and testing lockout account
```
-------

<h3>Change Messages</h3>
You can change message in `resources/lang/{language}/lockoutMessage.php`

<h3>Show Message</h3>

```php+HTML
Lockout::message()
```

-------
<h3>How to Uninstall</h3>

1. **Run this command** 
   ( if your application runs in production it is recomended to run ``php artisan down`` before running this command)

```php
composer remove irfa/lockout
```

2. **Remove service provider for this package in config/app.php**

```php
'providers' => [
      	 ....
         Irfa\Lockout\LockoutAccountServiceProvider::class, 
     ];
```

3. **Remove aliases for this package in config/app.php**

```php
'aliases' => [
         ....
    	'Lockout' => Irfa\Lockout\Facades\Lockout::class,
],
```

4. **Remove file config/irfa/lockout.php** 
   ( if your application runs in production it is recomended to run ``php artisan up`` after running this command)

