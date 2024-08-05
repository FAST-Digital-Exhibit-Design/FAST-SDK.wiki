Assets from file use the file system to load assets at runtime. Only one 
skin at a time can be loaded, but you can load multiple languages at once. 
Loading files at runtime, allows you to change the content skin for a template 
experience without any programming or rebuilding the executable.

> [!TIP]
> Use `AssetFromFile` to automatically switch the current language of an asset 
for you. When `Application.ChangeLanguage()`, `Application.ChangeLanguageByIndex()`, 
or `Application.ChangeLanguageByName()` is called, any `AssetFromFiles` that 
exist when the Activity scene loaded, will automattically be reloaded in the new language.

## Asset Components

* **[Asset From File](Asset-From-File)**

    * **[Audio Clip From File](Audio-Clip-From-File)** 

    * **[Audio Source From File](Audio-Source-From-File)**

    * **[Image From File](Image-From-File)**

    * **[Image Player From File](Image-Player-From-File)**

    * **[Sprite From File](Sprite-From-File)** 

    * **[Texture From File](Texture-From-File)** 

    * **[Video Player From File](Video-Player-From-File)** 

