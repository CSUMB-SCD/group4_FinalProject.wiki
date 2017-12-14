### Link
[https://circleci.com/gh/CSUMB-SCD/group4_FinalProject](https://circleci.com/gh/CSUMB-SCD/group4_FinalProject)

### Process

|        | More Info          | Description  |
| ------------- |:-------------:| -----:|
| Testing PHP    | https://phpunit.de/getting-started.html | A PHP Archive (PHAR) that contains everything you need in order to use PHPUnit |
| Testing JQuery (trying)   | https://github.com/chaijs/chai-jquery     |   chai-jquery is an extension to the chai assertion library that provides a set of jQuery-specific assertions |

* In general, throughout our code we also included alerts and if/else statements to ensure we were getting the correct data.
* On each of our forum items, we ensured there was validation. For example, when the user is creating an account.
* Also, on the "My Predictions page" - we have a pop up that appears only if you aren't logged in.

### PHP Unit Set Up
➜ wget https://phar.phpunit.de/phpunit.phar

➜ chmod +x phpunit.phar

➜ sudo mv phpunit.phar /usr/local/bin/phpunit

➜ phpunit --version
PHPUnit 6.5.0 by Sebastian Bergmann and contributors.

### Chai-jquery Set Up
Include chai-jquery.js in your test file, after jquery.js and chai.js (version 1.0.0-rc1 or later):

<script src="jquery.js"></script> <br>
<script src="chai.js"></script> <br>
<script src="chai-jquery.js"></script> <br>
Note that jquery.js and chai.js can be inserted one before another (order does not matter here).

Use the assertions with chai's expect or should assertions.