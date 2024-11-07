The **`KeyBinding`** component maps key-down presses to commands that make 
callbacks and actions. The **`KeyBinding.ActiveStates`** determine which 
contexts the key-down presses will apply. Changing the **`KeyBinding`** 
state affects all **`KeyBinding`** components in the scene.

> [!CAUTION]
> The enabled state of a **`KeyBinding`** component ultimately determines if a **`KeyBinding`** applies. Set any **`KeyBinding`** components to **disabled** if they should not apply on startup, or explicitly call **`KeyBinding.SetDefaultState()`** or **`KeyBinding.SetState()`** immediately after startup.

> [!WARNING]
> Key presses are evaluated invidually, instead of as combinations. These means that if there are key presses defined for **A** and **Shift**+**A**, then both will be triggered if **Shift**+**A** is pressed. We hope to change this behavior in the future.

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

## Add a key press

``` csharp
static void CallbackFunction()
{
    Debug.Log("Named callback function");
}

// Initialize one of the KeyCommand types
KeyBinding.UnityEventKeyCommand unityEventKeyCommand = new() {
    name = "Keypress Callback",
    unityEvent = new(),
    ctrl = false,
    win = false,
    alt = false,
    shift = true,
    key = KeyCode.Space
};

// Add an anonymous callback function
unityEventKeyCommand.unityEvent.AddListener(() => { 
    Debug.Log("Anonymous callback function"); 
});
// Or, a named callback function
unityEventKeyCommand.unityEvent.AddListener(CallbackFunction);

// Add the keypress to a KeyBinding
keyBinding.AddKey(unityEventKeyCommand);
```

## Set the key binding state

``` csharp
// Set to the default state
KeyBinding.SetDefaultState();

// Set to the previous state
// Calling multiple times toggles between current and previous states
KeyBinding.SetPreviousState();

// Set to a custom state based on string name
KeyBinding.SetState("Custom State Name");
```

## Access the default state name

``` csharp
// Print the default state name
Debug.Log(KeyBinding.kDefaultState);

// An example of the output this code produces:
/*
    Default
*/
```

## Enable key press logging

``` csharp
// Enable key press logging in the Editor Console or Player log
keyBinding.logKeys = true;
```

## Using the `UnityEventKeyCommand`

``` csharp
static void CallbackFunction()
{
    Debug.Log("Named callback function");
}

// Initialize the UnityEventKeyCommand
KeyBinding.UnityEventKeyCommand unityEventKeyCommand = new();
unityEventKeyCommand.name = "Keypress Callback";
unityEventKeyCommand.ctrl = false;
unityEventKeyCommand.win = false;
unityEventKeyCommand.alt = false;
unityEventKeyCommand.shift = true;
unityEventKeyCommand.key = KeyCode.Space;

// Fields specific to UnityEventKeyCommand
unityEventKeyCommand.unityEvent = new();
unityEventKeyCommand.onKeyUp = false;

// Add an anonymous callback function
unityEventKeyCommand.unityEvent.AddListener(() => {
    Debug.Log("Anonymous callback function");
});
// Or, a named callback function
unityEventKeyCommand.unityEvent.AddListener(CallbackFunction);

// Trigger the UnityEvent and all callbacks
unityEventKeyCommand.Invoke();

// Print the key press, modifier keys, and persistent UnityEvent names
Debug.Log(unityEventKeyCommand.ToString());

// An example of the output this code produces:
/*
    SHIFT+Space: [Events]
*/
```

## Using the `GameObjectKeyCommand`

``` csharp
// Initialize the GameObjectKeyCommand
KeyBinding.GameObjectKeyCommand gameObjectKeyCommand = new();
gameObjectKeyCommand.name = "Toggle GameObject";
gameObjectKeyCommand.ctrl = false;
gameObjectKeyCommand.win = false;
gameObjectKeyCommand.alt = false;
gameObjectKeyCommand.shift = true;
gameObjectKeyCommand.key = KeyCode.Space;

// Fields specific to GameObjectKeyCommand
gameObjectKeyCommand.gameObject = exampleGameObject;

// Toggle the GameObject active/inactive
gameObjectKeyCommand.Invoke();

// Print the key press, modifier keys, and GameObject name
Debug.Log(gameObjectKeyCommand.ToString());

// An example of the output this code produces:
/*
    SHIFT+Space: [GameObject] Directional Light
*/
```

## Using the `ButtonKeyCommand`

``` csharp
// Initialize the ButtonKeyCommand
KeyBinding.ButtonKeyCommand buttonKeyCommand = new();
buttonKeyCommand.name = "Trigger UI Button";
buttonKeyCommand.ctrl = false;
buttonKeyCommand.win = false;
buttonKeyCommand.alt = false;
buttonKeyCommand.shift = true;
buttonKeyCommand.key = KeyCode.Space;

// Fields specific to ButtonKeyCommand
buttonKeyCommand.button = exampleButton;

// Trigger the Button.onClick() event
buttonKeyCommand.Invoke();

// Print the key press, modifier keys, and Button name
Debug.Log(buttonKeyCommand.ToString());

// An example of the output this code produces:
/*
    SHIFT+Space: [Button] Example Button
*/
```

## Using the `ToggleKeyCommand`

``` csharp
// Initialize the ToggleKeyCommand
KeyBinding.ToggleKeyCommand toggleKeyCommand = new();
toggleKeyCommand.name = "Trigger UI Toggle";
toggleKeyCommand.ctrl = false;
toggleKeyCommand.win = false;
toggleKeyCommand.alt = false;
toggleKeyCommand.shift = true;
toggleKeyCommand.key = KeyCode.Space;

// Fields specific to ToggleKeyCommand
toggleKeyCommand.toggle = exampleToggle;

// Trigger the Toggle on/off
toggleKeyCommand.Invoke();

// Print the key press, modifier keys, and Toggle name
Debug.Log(toggleKeyCommand.ToString());

// An example of the output this code produces:
/*
    SHIFT+Space: [Toggle] Example Toggle
*/
```

## See also

* [KeyBinding class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding.html)
* [KeyBinding.ActiveState class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_active_state.html)
* [KeyBinding.KeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_key_command.html)
* [KeyBinding.UnityEventKeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_unity_event_key_command.html)
* [KeyBinding.ButtonKeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_button_key_command.html)
* [KeyBinding.ToggleKeyCommand class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_key_binding_1_1_toggle_key_command.html)