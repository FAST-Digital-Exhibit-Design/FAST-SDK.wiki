The **`WhiteScreenSettings`** is a data structure to store [**`WhiteScreenManager`**](White-Screen-Manager) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings).  

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| On Screen Message | A message that will be displayed in the center of the screen. For example, `Touch the screen to begin.` | | X |
| Duration Minutes | The amount of time in minutes that the white screen is shown for. | | X |
| Is Touch Input | Set to `true` if touch input should dismiss the white screen. | | X |
| Is Mouse Input | Set to `true` if mouse input should dismiss the white screen. | | X |
| Is Axis Input | Set to `true` if joystick input should dismiss the white screen. | | X |
| Is Keypress Input | Set to `true` if key and mouse button press input should dismiss the white screen. | | X |
| Is Serial Input | Set to `true` if serial input should dismiss the white screen. | | X |
| Serial Input Count | The number of serial messages that must be recieved to dismiss the white screen. This can be helpful if the input is noisy or very sensitive. | | X |
| Is Udp Input | Set to `true` if UDP input should dismiss the white screen. | | X |
| Udp Input Count | The number of UDP datagrams that must be recieved to dismiss the white screen. This can be helpful if the input is noisy or very sensitive. | | X |

## Access the white screen settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
WhiteScreenSettings whiteScreenSettings = activitySettings.whiteScreenSettings;
```

## Example XML file

This is an example of the **`WhiteScreenSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <whiteScreenSettings>
    <onScreenMessage />
    <durationMinutes>0</durationMinutes>
    <isTouchInput>false</isTouchInput>
    <isMouseInput>false</isMouseInput>
    <isAxisInput>false</isAxisInput>
    <isKeypressInput>false</isKeypressInput>
    <isSerialInput>false</isSerialInput>
    <serialInputCount>10</serialInputCount>
    <isUdpInput>false</isUdpInput>
    <udpInputCount>1</udpInputCount>
  </whiteScreenSettings>
</ActivitySettings>
```

## See also

* [WhiteScreenSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_white_screen_settings.html)