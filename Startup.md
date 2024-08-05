Startup components are used during the startup process, when the Startup 
scene is loaded. During startup, dependencies are loaded and verified. 
The startup progress is displayed on screen using a progress bar and 
text messages for feedback. When loading is done, a white screen can be 
activated to help reduce burn-in on TVs or monitors.


## Startup Process

Most of the key concepts for developing with the FAST SDK are demonstrated in the startup process. 

> [!NOTE]
> After loading the activity settings, the order of loading other dependencies is flexible.

1. Load the startup scene

    * The startup scene must be set to `scene[0]` so Unity will load it first by default.

2. Load the primary directory paths in the FAST file structure
    
    * Activity directory path
    * Application directory path
    * Assets directory path
    * Logs directory path

3. Load the activity settings

    * The `config.xml` is loaded to read the content skin name.
    * The `skinName-settings.xml` is loaded to read the activity settings.

4. Verify the number of displays connected

    * The number of displays required to run the activity is specified in the activity settings.

5. Load the content skin assets

    * The languages to load are specified in the activity settings.

6. Verify IO connections

    * The IO connections could be serial, UDP, or web request connections and are specified in the activity settings.

7. Load custom dependencies

    * The could startup dependencies with your own custom loading scripts or settings.

8. Load the activity scene

    * The activity scene must be set to `scene[1]` so the SDK will additively load it to begin the activity.


## Startup Components

* **[Startup Prefab](Startup-Prefab)**

* **[Application](Application)**

* **[Startup Manager](Startup-Manager)**

* **[Startup Loader](Startup-Loader)**

    * **[Installation Loader](Installation-Loader)** 

    * **[Settings Loader](Settings-Loader)**

    * **[Display Loader](Display-Loader)**

    * **[Assets Loader](Assets-Loader)**

    * **[Serial Connection Loader](Serial-Connection-Loader)** 

    * **[Udp Connection Loader](Udp-Connection-Loader)** 

    * **[Web Request Loader](Web-Request-Loader)** 

    * **[Marker Tracking Settings Loader](Marker-Tracking-Settings-Loader)** 

* **[Loading Screen Manager](Loading-Screen-Manager)**

* **[Loading Progress](Loading-Progress)**

* **[White Screen Manager](White-Screen-Manager)**
