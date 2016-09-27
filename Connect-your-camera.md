The first step to utilize Sony Camera Remote API is connecting camera to your PC (or device) with Direct Wi-Fi. 
If you want to do it automatically rather than clicking a GUI button, `SonyCameraRemoteAPI::Shelf` class will help you.
This class is introduced to manage Wi-Fi connections of multiple cameras.
When initialize `Shelf` class instance, you can specify the file path where you want to save the setting. If not given, the default path `~/sonycam.shelf` is used.  
Next, you have to add your camera's connection configurations by `shelf#add`.
Connection configuration consists of 3 elements: SSID, password and interface by which you connect.
Once you add a camera, it is saved immediately to the setting file. So you need not to add cameras each time.

```
require 'sony_camera_remote_api'

shelf = SonyCameraRemoteAPI::Shelf.new
shelf.add
shelf.add
```

To select the camera which you want to use, call `shelf#select` method with its SSID. SSID is not 



