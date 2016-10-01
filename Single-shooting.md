*Single shooting* takes one picture at a time. Before shooting, you should set camera function and shoot mode by calling `#change_function_to_shoot('still', 'Single')`.
If your camera does not support *Continuous Shooting Mode*, just call `#change_function_to_shoot('still')`.
You can perform *Single shooting* by `#capture_still` method as following:

```ruby
cam = SonyCameraRemoteAPI::Camera.new
cam.change_function_to_shoot 'still', 'Single'
filename = cam.capture_still
puts filename		#=> 'DSC_xxxx.JPG'
```

By running this code, A post-view image of the captured image is transferred immediately to the client PC, and then its filename is returned. 

You can specify the filename of the saved image and directory by `filename` and `dir` keyword argument.
In this example, transferred post-view is saved as 'TEST.JPG' in the 'images' directory. 
If 'TEST.JPG' already exists, it will be overwritten.

```ruby
filename = cam.capture_still filename: 'TEST.JPG', dir: 'images'
puts filename		#=> 'TEST.JPG'
```

In some cases, you may not need to get high pixel images as original ones saved in the camera storage.
You can get compressed images transferred by setting **Postview Image Size** parameter.
In this example, **Postview Image Size** is set to 2 Mega pixels, which is much faster to be transferred than original size.

```ruby
cam.set_parameter :PostviewImageSize, '2M'
```