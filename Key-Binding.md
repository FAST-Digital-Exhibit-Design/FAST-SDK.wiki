The **`KeyBinding`** component maps key-down presses to commands that make 
callbacks and actions. The **`KeyBinding.ActiveStates`** determine which 
contexts the key-down presses will apply. Changing the **`KeyBinding`** 
state affects all **`KeyBinding`** components in the scene.

![Screenshot of KeyBinding component in Inspector](images/KeyBinding-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| Log Keys | Set to `true` if the key press should be logged to the Editor Console or Player log. |
| Is Always Active | Set to `true` if this key binding should apply in all states. |
| Active States | The list of states this key binding will apply to. Add named states to this list as needed using **`KeyBinding.StateType.Custom`**. |
| Unity Event Keys | The list of key presses that will trigger `UnityEvent` callbacks. |
| Game Object Keys | The list of key presses that will toggle `GameObjects` active/inactive. |
| Ui Button Keys | The list of key presses that will trigger UI `Button.onClick()` events. |
| Ui Toggle Keys | The list of key presses that will toggle UI `Toggles` on/off. |

## `ActiveState` Properties

Each **`KeyBinding`** is only active during the **`KeyBinding.ActiveStates`** listed. 
You can only use the **Default** state once per **`KeyBinding`**.

| Property | Description |
| :--- | :--- |
| Name | The name of the key binding state. |
| Type | The type of key binding state, either **`StateType.Default`** or **`StateType.Custom`**. |

## `KeyCommand` Properties

Each key press can trigger a **`KeyCommand`** assigned to **`KeyBinding.unityEventKeys`**, 
**`KeyBinding.gameObjectKeys`**, **`KeyBinding.uiButtonKeys`**, or **`KeyBinding.uiButtonKeys`**. 

> [!NOTE]
> All other key command types inherit **`KeyCommand`** properties.

| Property | Description |
| :--- | :--- |
| Name | The name of the key press and command. |
| Key | The primary key that triggers the command. |
| Ctrl | Set to `true` if the **Ctrl** key needs to be pressed at the same time. |
| Shift | Set to `true` if the **Shift** key needs to be pressed at the same time. |
| Alt | Set to `true` if the **Alt** key needs to be pressed at the same time. |
| Win | Set to `true` if the **Windows** key needs to be pressed at the same time. |

### `UnityEventKeyCommand` Properties

| Property | Description |
| :--- | :--- |
| On Key Up  | Set to `true` if the `UnityEvent` should be triggered on key-up, instead of key-down. |
| Unity Event  | Calls the function(s) subscribed to this `UnityEvent`. |

### `GameObjectKeyCommand` Properties

| Property | Description |
| :--- | :--- |
| Game Object  | The `GameObject` to toggle active/inactive. |

### `ButtonKeyCommand` Properties

| Property | Description |
| :--- | :--- |
| Button  | The UI `Button` to trigger. |

### `ToggleKeyCommand` Properties

| Property | Description |
| :--- | :--- |
| Toggle  | The UI `Toggle` to toggle on/off. |


## See also

* [KeyBinding class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding.html)
* [KeyBinding.ActiveState class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_active_state.html)
* [KeyBinding.KeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_key_command.html)
* [KeyBinding.UnityEventKeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_unity_event_key_command.html)
* [KeyBinding.ButtonKeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_button_key_command.html)
* [KeyBinding.ToggleKeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_toggle_key_command.html)