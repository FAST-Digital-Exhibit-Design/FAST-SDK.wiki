The `Application` component provides access to FAST-related application 
runtime data through static methods.

Since the `Application` component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that the properties are configured as desired.

![Screenshot of Application component in Inspector](images/Startup-Application-Inspector.png)

## Properties

| Property | Description |
| --- | --- |
| Dont Destroy On Load | Set to true if this GameObject should not be destroyed when loading a new scene. |
| Hide Cursor | Set to true if the cursor should be hidden on startup. |

## See also

* [Application class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_application.html)