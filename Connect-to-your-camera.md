The first step to utilize Sony Camera Remote API is connecting your camera to the PC (or device) with Direct Wi-Fi. If you want to do it automatically rather than clicking GUI buttons, you can use `SonyCameraRemoteAPI::Shelf` class. It is introduced to manage Wi-Fi connections of multiple cameras.  
`Shelf` class uses one file where connection settings are saved. Its default file path is `~/sonycam.shelf`, or you can specify other file at initialization.  
Next, you can add your camera's connection setting by `shelf#add`. A connection setting consists of 3 elements: SSID, password and interface by which you connect. Once added cameras, they are saved immediately to the file. So you don't have to add cameras each time.

```ruby
require 'sony_camera_remote_api'

shelf = SonyCameraRemoteAPI::Shelf.new
shelf.add 'DIRECT-xxxx:HDR-AZ1', 'passwd00', 'wlan0'
shelf.add 'DIRECT-xxxx:ILCE-QX1', 'passwd01', 'wlan0'
```

To select the camera you want to use from the above, call `shelf#select` with its SSID. Given SSID can be its partial string as long as it is unique among all cameras. You can connect to the selected camera by calling `shelf#connect`. It returns true if succeeded, otherwise false.

```ruby
shelf.select 'AZ1'
unless shelf.connect
  puts 'Failed to connect!'
  exit 1
end
```

After connection is succeeded, all you have to do is creating a `SonyRemoteCameraAPI::Camera` class instance, which is the entry-point of all APIs and wrapper methods. It can be initialized by giving `Shelf` instance.

```ruby
cam = SonyCameraRemoteAPI::Camera.new shelf
```

Excellent!, let's move on the other tutorials of the various useful shooting functions.


