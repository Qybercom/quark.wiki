Here are listed FAQs and some knowed issues, that are depending of server configuration or client behavior


***
**Q**
Error in response:

`Fatal error:  Class '\Foo\BarService' not found in $QUARK_PATH/Quark.php on line 2322`

**A**
This is usually happens when service' file name is correct, but service' class name not, or service' class name doesn't match file name. Simply make sure they both are correct and identical.


***
**Q**
`Warning:  Missing boundary in multipart/form-data POST data in Unknown on line 0`

**A**
This happens when client send a `multipart/form-data` request to a service through `QuarkFPMEnvironmentProvider` and didn't specify `boundary` parameter in this header. Simple specify that header like `Content-Type: multipart/form-data; boundary=[some_unique_boundary]`


***
**Q**
Error in virtual host' log:

`PHP Warning:  MongoClient::__construct(): php_network_getaddresses: getaddrinfo failed: Name or service not known`

**A**
This usually occures when you try to connect to specified MongoDB database with user, that doesn't have enough permissions (even if root). Please, ensure that specified user can connect to specified database.


***
**Q**
Message in log:

`[warn] 2016-04-20 16:24:21 [QuarkFile::Upload] The [tmp_name:] or parent dir of [location:/project/root/uploads/some_uploaded_file.ext]. does not exists`

**A**
This usually happens when you try to upload a file, which size exceeds `upload_max_filesize` limit set in `php.ini`.


***
**Q**
Message in log:

`[warn] 2016-04-20 16:37:16 [QuarkFile::Upload] Cannot move from [tmp_name:/tmp/phpLwPZo3] to [location:/project/root/uploads/some_uploaded_file.ext]. rename(/tmp/phpLwPZo3,/project/root/uploads/some_uploaded_file.ext): Permission denied`

**A**
Check out permissions of both project and php tmp directories.


***
**Q**
Message in log:

`[fatal] 2015-07-25 10:21:12 Common exception: localhost:27017: $or requires nonempty array
 at $QUARK_PATH/DataProviders/MongoDB.php:241`

or

`[fatal] 2015-07-25 10:35:23 Common exception: localhost:27017: Can't canonicalize query: BadValue $or needs an array
 at $QUARK_PATH\DataProviders\MongoDB.php:241`

**A**
This happens when You try to provide a non-iterative structure for key `$or` in query criteria. For example, criteria below ISN'T valid:

```php
$criteria = array(
    '$or' => array(
         'foo' => 'bar'
         'a' => 'b'
    )
);
```

The correct version for this example must be:

```php
$criteria = array(
    $or' => array(
        array('foo' => 'bar'),
        array('a' => 'b')
    )
);
```

Same issue can be with `$and` qualificator.
Note, that this behavior is a part of MongoDB PHP driver


***
**Q**
Message in log:

`[fatal] 2016-01-15 21:46:01 Common exception: localhost:27017: Found $id field without a $ref before it, which is invalid.
 at $QUARK_PATH/DataProviders/MongoDB.php:193`

**A**
This is happening when You try to save in `MongoDB` a model, which have another `QuarkModel` in tree. In most cases, this mean that You wanted to mark subtree model as `IQuarkLinkedModel` and forgot that. Simple mark subtree model as `IQuarkLinkedModel`
This can also be happen when You set the `MongoDB` data provider as storage for `Session` and called `Commit` on `Session` object. The main problem is that the `Session` component call `Export` to current `$user`, which **DOES NOT** affect the `_id` field, and the `PECL MongoDB` driver throws an exception of invalid sub-document.
In that case You can implement `IQuarkModelWithAfterExport` in your authorizable model like this:
```php
/**
 * @param $operation
 * @param $options
 *
 * @return mixed
 */
public function AfterExport ($operation, $options) {
	if ($operation == QuarkModel::OPERATION_EXPORT && isset($options[QuarkModel::OPTION_EXPORT_SUB_MODEL]) && $options[QuarkModel::OPTION_EXPORT_SUB_MODEL])
		$this->_id = (string)$this->_id;
}
```


***
**Q**
Message in log:

`[fatal] 2016-05-04 17:20:48 Common exception: zero-length keys are not allowed, did you use $ with double quotes?
 at $QUARK_PATH/DataProviders/MongoDB.php:260`

**A**
This is usually happens when You try to query a `MongoDB` collection with an instance of a class with `private` or `protected` fields, for example `QuarkDate` or something simillar, which represents an abstraction of data type. The problem is that `PECL` `MongoDB` driver **IS NOT** understand `private` or `protected` fields in an object, or in case of `QuarkDate` or simillar - **IS NOT** casting an object to `string`, even if it has a `__toString()` method.
Solution: for all cases - check that given object doesn't have `private` or `protected` fields; for cases with `__toString()` or something simillar - manually cast to string that object; for `QuarkDate` - call one of `DateTime`, `Date`, `Time` or `Format` methods in query array. For example:

```php
$query = array(
	'birthday' => array(
		'$lte' => QuarkDate::GMTNow()->Offset('-18 years')->Date()
	)
)
```


***
**Q**
Why sometimes I can't see text rendered with `GDTextAction`?

**A**
In most cases it happens when You set incorrect `font` argument: no such default system font, or unrecognized font file. Make sure that You specified correct font for `GDTextAction`


***
**Q**
Why sometimes my `ViewResources` doesn't added to view output?

**A**
This usually occures if memory usage passes the memory allocation size specified by config option `Alloc`. This is additional runtime control mechanism. Some time ago it was defaulted by `5 MB`, now it defaults to `10 MB`. You can increase it by calling

```php
$config->Alloc(/* new alloc value in megabytes*/);
```

Also, You can completely disable it by specifying `0`.


***
**Q**
I'm on Ubuntu OS and have a PHP 5.5.* version. Why my Quark CLI environment increase CPU usage to *very much percentage*?

**A**
This is a BUG in `usleep()` implementation. Untill March 2015 all worked fine: CPU usage was at 0%-1.5%. Since then usage was increased. On Windows ALL WORKS FINE.

There is a [bug report](https://bugs.php.net/bug.php?id=70130) of that issue

When that behavior was discovered, I have implemented a config option named `Tick()` which set a tick interval for Quark CLI environment. Default value is `10000 microseconds (10 milliseconds, 0.010 seconds)`. That is a value of compromiss between latence/CPU usage.

If You found that this value is not enough for reducing CPU usage, increase it by calling

```php
$config->Tick(/* new tick value in microseconds*/);
```

In case that You can't affect the CPU usage by using this feature, please send me a report and send a comment to my bug-report above with your PHP version and CPU model.


***
**Q**
I send a PushNotification on Android device, `Send` return `true`, but notification is not delivered

**A**
There can be several reasons of that. First of all, check, if You don't have a `from` key in your notification payload. This is a knowing issue, when GCM return `"data" key "from" is a reserved keyword`. Here is [a discussion](https://groups.google.com/d/msg/android-gcm/8gJnBDVcfCo/qwzchxDcYesJ) about this


***
**Q**
Why the service `MySuperService` responds on `/mysuper` on Windows, and doesn't responds on Linux?

**A**
This is a case-sensitive issue on theese platforms. Linux have strong case sensitivity, and Windows not. For this issue is a simple solution: call your service by matched case: `/MySuper`. We work for solving this.


***
**Q**
I have multiple messages like below in terminal\console:

    Warning: date(): It is not safe to rely on the system's timezone settings. You are *required* to use the date.timezone setting or the date_default_timezone_set() function. In case you used any of those methods and you are still getting this warning, you most likely misspelled the timezone identifier. We selected the timezone 'UTC' for now, but please set date.timezone to select your timezone. in D:\dev\quark\Quark.php on line 5933

**A**
Simple follow specified instructions, set correct default and current timezones in your `php.ini` settings


***
**Q**
Why my `stream API \ cluster controller \ async queue \ other network feature` is not available, even if `php` process is working and no errors in log?

**A**
There is a strange behavior in port availability check during `bind\listen` in `PHP`, when not always port usage is detected. In most cases it affects port usage by same process (e.g. 2 or more php processes with `Quark` network features doesn't seems to be detected). Simply find process(es), which use your port in task manager and terminate it(them) and then restart your app.


***
**Q**
I am using `QuarkDate::GMTNow` and discovered memory leak

**A**
It is a real memory leak. [Here](http://grokbase.com/t/php/php-bugs/092ar223ad/47351-new-memory-leak-in-datetime) is a discussion about this. You can notice that in that discussion target `php` version was `5.2.x`, but this bug also presents in `5.4.x` and `5.6.x`


***
**Q**
Also a memory leak in a high-load application (network `Data` event fires very often)

**A**
It is also a memory leak in `stream_get_contents` implementation. I think it is caused by incorrect memory allocation for inner buffers


***
**Q**
Why my app, that uses `Quark` network features, sometimes leak some memory, even there is only basic network feature code?

**A**
It is caused by some strange bug in `stream_socket_client` php implementation. Sometimes it affects user's code, sometimes not. [Here](https://github.com/swiftmailer/swiftmailer/issues/236) is a user mentioning of that issue. I also tried to wrote a [test](http://pastebin.com/Vdit1abH), but, as was sayed, bugged behavior not usually appears