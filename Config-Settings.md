The **`ConfigSettings`** is a data structure to store application configuration 
settings.

> [!WARNING]
> Having a **config.xml** file in the root of the activity directory is 
> required. See [File Structure](File-Structure) for more details about 
> the expected file structure.

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Skin | The name of the activity skin. | | X |

## Example XML file

This is an example **config.xml** file from the **FAST Object Investigation** template.

``` xml
<?xml version="1.0"?>
<ConfigSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <skin>Geology</skin>
</ConfigSettings>
```

## See also

* [ConfigSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_config_settings.html)