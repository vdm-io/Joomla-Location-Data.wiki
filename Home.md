# Location Data API
## Use Location Data in Your Own Component

In your helper class add this method
```
/**
* 	make sure location data is loaded
**/
public static function loadLocationData()
{
	if (!class_exists('LocationdataHelper', FALSE))
	{
		$path = JPATH_ADMINISTRATOR . '/components/com_locationdata/helpers/locationdata.php';
		if (file_exists($path))
		{
			// make sure to load the helper
			JLoader::register('LocationdataHelper', $path);
			return true;
		}
		return false;
	}
	return true;
}
```

Then use it to get various data
```
/**
* 	Load the data for IP and Currency 
**/
public static function getLocationdata($ip = null, $protocol = null, $key = null, $base = 'USD', $mode = 0, $string = 0, $value = 1.00)
{		
	if (self::loadLocationData())
	{
		return LocationdataHelper::getLocationdata($ip, $protocol, $key, $base, $mode, $string, $value);
	}
	return false;
}

/**
 * returns ExchangeRates
 *
 * @return string
 */
public static function getExchangeRate($from, $fromValue, $to = 'USD')
{
	if (self::loadLocationData())
	{
		return LocationdataHelper::getExchangeRate($from, $fromValue, $to);
	}
	return false;
}
```
Really a powerful tool.
