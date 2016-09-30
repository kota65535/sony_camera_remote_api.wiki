There are 5 ways to shoot still images for Sony cameras as followings:

* Single shooting
* Burst shooting
* Motion shot
* Continuous shooting
* Interval still recording


## Single shooting

Single shooting takes one picture at a time.
You must call `#change_function_to_shoot('still')` before shooting. 
If your camera supports Continuous Shooting Mode, call `#change_function_to_shoot('still', 'Single')` instead of it.


```ruby
cam.change_function_to_shoot 'still', 'Single'
filename = cam.capture_still
puts filename		#=> 'DSC_xxxx.JPG'
```

A Captured image is immediately transferred to the client PC, and the filename of the image is returned.
You can specify the filename of the image and directory by `filename` and `dir` keyword argument.
For example, when you want to save the image as 'TEST.JPG' to the 'images' directory:

```ruby
filename = cam.capture_still filename: 'TEST.JPG', dir: 'images'
puts filename		#=> 'TEST.JPG'
```

If 'TEST.JPG' already exists, it will be overwritten.

Maybe you feel the size of images are a little too big that it takes much time to complete transferring. 
You can change the transferred image size by setting +Postview Image Size+ parameter as following:

```
cam.set_parameter :PostviewImageSize, '2M'
```

This set +Postview Image Size+ to 2 Mega pixels, that makes a transfer much faster while the original images in the camera storage are not affected.


## Burst shooting

Burst shooting takes 10 pictures at a shot time, which is mainly supported by Action Cam.
You must call `#change_function_to_shoot('still', 'Burst')` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'Burst'
filenames = cam.capture_zstill
puts filename		#=> ['DSC_xxxx.JPGe', 'DSC_yyyy.JPG', 'DSC_zzzz.JPG' ... ] 
```

You can specify the prefix of saved image files by `prefix` keyword argument.
Then sequential number is appended to the prefix for each file, which is like "<prefix>_0.JPG", "<prefix>_1.JPG".

```ruby
filenames = cam.capture_still prefix: 'TEST', dir: 'images'
puts filename		#=> ['TEST_0.JPG', 'TEST_1.JPG', 'TEST_2.JPG' ... ]
```

If the file is already exists, the next sequential number is used (not overwritten).

You can change the shooting speed of Burst shooting by setting +Continuous shooting speed+ parameter. For example, This makes Burst shooting by 10 fps in 1 second:

```ruby
cam.set_parameter :ContShootingSpeed, '10fps 1sec'
```

## Motion shot

Motion Shot takes 10 pictures like Burst shooting, but they are combined into one picture rendering the object's movement.
You must call `#change_function_to_shoot('still', 'MotionShot')` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'MotionShot'
filename = cam.capture_still
puts filename		#=> 'DSC_xxxx.JPG'
```

You can use `filename` and `dir` keyword arguments as well as Single Shooting. And also, +Continuous shooting speed+ parameter can be used to change the intervals in the movement trajectory. 

## Continuous shooting

Continuous Shooting can be started by `#start_continous_shooting`, and then it continues to take pictures until it is stopped by `#stop_continous_shooting`. You must call `#change_function_to_shoot('still', 'Continuous')` or  `#change_function_to_shoot('still', 'Spd Priority Cont.')` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'Continuous'
cam.start_continuous_shooting
sleep 5
filenames = cam.stop_continuous_shooting transfer: true, prefix: 'TEST', dir: 'image'
puts filename		#=> ['TEST_0.JPG', 'TEST_1.JPG', 'TEST_2.JPG' ... ]
```

Note that `transfer: true` keyword argument is given to `#stop_continuous_shooting`, because it does not transfer pictures by default for the reason of the transfer time.
You can use `prefix` and `dir` keyword arguments as well as Burst Shooting.


## Interval still recording

This is so called 'Time-lapse' shooting. Inteval still recording can be started by `#start_interval_recording`, and then it continues to take pictures by a fixed interval until it is stopped by `#stop_interval_recording`. You must call `#change_function_to_shoot('intervalstill')` before shooting.

```ruby
cam.change_function_to_shoot 'intervalstill'
cam.start_interval_recording
sleep 5
filenames = cam.stop_interval_recording transfer: true, prefix: 'TEST', dir: 'image'
```

Note that `transfer: true` keyword argument is given to `#stop_interval_recording`, because it does not transfer pictures by default for the reason of the transfer time.
You can use `prefix` and `dir` keyword arguments as well as Burst Shooting.

You can change the interval time by setting +Interval time+ parameter. For example, this set interval time to 2 secounds.

```
cam.set_parameter :IntervalTime, '2'
```

