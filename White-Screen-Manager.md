The `WhiteScreenManager` component manages the GUI for a white screen saver 
to help reduce display burn-in.

Since the `WhiteScreenManager` component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that you have a **White Screen Canvas** for each display 
that should show a white screen after startup.

![Screenshot of WhiteScreenManager component in Inspector](images/WhiteScreenManager-Inspector.png)

## Properties

The following properties are loaded from settings, if they are defined, otherwise the Inspector values are used:

| Property | Description |
| --- | --- |
| Duration Minutes | The amount of time in minutes that the white screen is shown for. |
| Is Touch Input | Set to `true` if touch input should dismiss the white screen. |
| Is Mouse Input | Set to `true` if mouse input should dismiss the white screen. |
| Is Axis Input | Set to `true` if joystick input should dismiss the white screen. |
| Is Keypress Input | Set to `true` if key and mouse button press input should dismiss the white screen. |
| Is Serial Input | Set to `true` if serial input should dismiss the white screen. |
| Serial Input Count | The number of serial messages that must be recieved to dismiss the white screen. |
| Is Udp Input | Set to `true` if UDP input should dismiss the white screen. |
| Udp Input Count | The number of UDP datagrams that must be recieved to dismiss the white screen. |


## Adding a canvas

If you need to add a canvas, select the **White Screen Canvas (1)** and duplicate it. 
Then adjust the **Target Display** property on the **Canvas** component.

![Screenshot of LoadingScreenManager component in Hierarchy](images/WhiteScreenManager-Hierarchy.png)

## See also

* [WhiteScreenManager class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_white_screen_manager.html)