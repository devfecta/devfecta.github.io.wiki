# Install PHP (Ubuntu)
```
sudo apt install php<version-number>
// Use if switching/upgrading versions
sudo a2dismod php<old-version-number>
sudo a2enmod php<new-version-number>

sudo systemctl restart apache2
```
# PHP Extensions
#### List Installed Packages/Extensions
```
dpkg -l | grep php | tee packages.txt
```
## Recommended
```
php-mysql php-xml php-xmlrpc php-curl php-gd php-imagick php-dev php-imap php-mbstring php-soap php-zip php-intl
```
# PDO
## Install MySQL PDO Extension
```
sudo phpenmod pdo_mysql
sudo service apache2 restart
```
## Database Connection
```
$connection = new PDO("mysql:host=<localhost or URL>;dbname=<databaseName>", "<username>", "<password>");
$query->fetchAll(PDO::FETCH_ASSOC) <- Assoicative Arrays 
$query->fetchAll(PDO::FETCH_OBJ) <- Objects 
$query->fetchAll(PDO::FETCH_CLASS, '<class name>') <- Classs
```
#### SQL Statement Example
```
$connection->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

try
{
    $query = $connection->prepare($sql);
    $query->bindParam(':name', $name);
    $query->execute();

    $result = $query->fetch(PDO::FETCH_ASSOC);
}
catch (Exception $ex)
{
    echo "{$ex->getMessage()}<br/>";
}
```
## Setting Attributes for Query Results
### Database columns
```
$connection->setAttribute(PDO::ATTR_CASE, PDO::CASE_LOWER);
```
PDO::ATTR_CASE: Force column names to a specific case.

PDO::CASE_LOWER: Force column names to lower case.

PDO::CASE_NATURAL: Leave column names as returned by the database driver.

PDO::CASE_UPPER: Force column names to upper case.

### Error Reporting
```
$connection->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
```
PDO::ATTR_ERRMODE: Error reporting.

PDO::ERRMODE_SILENT: Just set error codes.

PDO::ERRMODE_WARNING: Raise E_WARNING.

PDO::ERRMODE_EXCEPTION: Throw exceptions.

### Conversion of NULL and empty strings
```
$connection->setAttribute(PDO::ATTR_ORACLE_NULLS, PDO::NULL_NATURAL);
```
PDO::ATTR_ORACLE_NULLS (available with all drivers, not just Oracle): Conversion of NULL and empty strings.

PDO::NULL_NATURAL: No conversion.

PDO::NULL_EMPTY_STRING: Empty string is converted to NULL.

PDO::NULL_TO_STRING: NULL is converted to an empty string.

### Additional Attributes
PDO::ATTR_STRINGIFY_FETCHES: Convert numeric values to strings when fetching. Requires bool.
```
$connection->setAttribute(PDO::ATTR_STRINGIFY_FETCHES, true);
```
PDO::ATTR_STATEMENT_CLASS: Set user-supplied statement class derived from PDOStatement. Cannot be used with persistent PDO instances. Requires array(string classname, array(mixed constructor_args)).
```
$connection->setAttribute(PDO::ATTR_STATEMENT_CLASS, array('Custom', array($db)));
```
PDO::ATTR_TIMEOUT: Specifies the timeout duration in seconds. Not all drivers support this option, and its meaning may differ from driver to driver. For example, sqlite will wait for up to this time value before giving up on obtaining an writable lock, but other drivers may interpret this as a connect or a read timeout interval. Requires int.

PDO::ATTR_AUTOCOMMIT (available in OCI, Firebird and MySQL): Whether to autocommit every single statement.

PDO::ATTR_EMULATE_PREPARES Enables or disables emulation of prepared statements. Some drivers do not support native prepared statements or have limited support for them. Use this setting to force PDO to either always emulate prepared statements (if TRUE and emulated prepares are supported by the driver), or to try to use native prepared statements (if FALSE). It will always fall back to emulating the prepared statement if the driver cannot successfully prepare the current query. Requires bool.

PDO::MYSQL_ATTR_USE_BUFFERED_QUERY (available in MySQL): Use buffered queries.

PDO::ATTR_DEFAULT_FETCH_MODE: Set default fetch mode. Description of modes is available in PDOStatement::fetch() documentation.



# Error Reporting
## Display and Hide Errors
Locate php.ini
```
/etc/php/<version number>/apache2/php.ini

sudo nano /etc/php/<version number>/apache2/php.ini
```
Set error_reporting to: 
```
error_reporting = E_ALL & E_NOTICE & E_WARNING

Set display_errors to: 
display_errors = On
```
Report all errors except E_NOTICE:
```
error_reporting = E_ALL & ~E_NOTICE;
```
Restart Apache for changes to take effect.
```
sudo service apache2 restart
```