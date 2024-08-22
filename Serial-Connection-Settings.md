The **`SerialConnectionSettings`** is a data structure to store [**`SerialConnection`**](Serial-Connection) 
and [**`SerialConnectionLoader`**](Serial-Connection-Loader) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings).

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | A unique name to identify this [**`SerialConnection`**](Serial-Connection). | | X |
| Com Port | The COM port to use for this [**`SerialConnection`**](Serial-Connection). | | X |
| Baud Rate | The baud rate to use for this [**`SerialConnection`**](Serial-Connection). | | X |
| Prefix Error Message | A message that will be added before the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Replacement Error Message | A message that will replace the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Suffix Error Message | A message that will be added after the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |


## Example XML file

This is an example of the **`SerialConnectionSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <serialConnectionSettings id="Arduino">
    <comPort>7</comPort>
    <baudRate>9600</baudRate>
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </serialConnectionSettings>
</ActivitySettings>
```

## See also

* [SerialConnectionSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_serial_connection_settings.html)