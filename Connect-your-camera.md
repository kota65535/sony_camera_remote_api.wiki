The first step to utilize Sony Camera Remote API is connecting camera to your PC (or device) with Direct Wi-Fi. If you want to do it automatically rather than clicking a GUI button, you can use `SonyCameraRemoteAPI::Shelf` class. It is introduced to manage Wi-Fi connections of multiple cameras.  
When initialize `Shelf` class instance, you can specify the file path where you want to save the setting. If not given, the default path `~/sonycam.shelf` is used.  
Next, you have to add your camera's connection configurations by `shelf#add`. A Connection configuration consists of 3 elements: SSID, password and interface by which you connect. Once added cameras, they are saved immediately to the setting file. So you need not to add cameras each time.

```ruby
require 'sony_camera_remote_api'

shelf = SonyCameraRemoteAPI::Shelf.new
shelf.add 'DIRECT-xxxx:HDR-AZ1', 'xxxxxxxx', 'wlan0'
shelf.add 'DIRECT-xxxx:ILCE-QX1', 'xxxxxxxx', 'wlan0'
```

To select the camera which you want to use, call `shelf#select` method with its SSID. Given SSID can be its partial string as long as it is unique among all cameras. You can connect to the selected camera by calling `shelf#connect`. It will return true if succeeded, otherwise false.

```ruby
shelf.select 'AZ1'
unless shelf.connect
  puts 'Failed to connect!'
  exit 1
end
```






