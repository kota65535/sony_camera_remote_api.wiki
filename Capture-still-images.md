Sony cameras have various still shooting functions, which can be divided into following 5 types.

* Single shooting
* Burst shooting
* Motion shot
* Continuous shooting
* Interval still recording


## Single shooting

Single shooting takes one picture at a time.
You must call `#change_function_to_shoot 'still'` before shooting. 
If your camera supports Continuous Shooting Mode, call `#change_function_to_shoot 'still', 'Single'` instead of it.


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


## Burst shooting

Burst shooting takes 10 pictures at a shot time, which is mainly supported by Action Cam.
You must call `#change_function_to_shoot 'still', 'Burst'` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'Burst'
filenames = cam.capture_still
puts filename		#=> ['DSC_xxxx.JPG', 'DSC_yyyy.JPG', 'DSC_zzzz.JPG' ... ] 
```

You can specify the prefix of saved image files by `prefix` keyword argument.
Then sequential number is appended to the prefix for each file, which is like "<prefix>_0.JPG", "<prefix>_1.JPG".

```ruby
filenames = cam.capture_still prefix: 'TEST', dir: 'images'
puts filename		#=> ['TEST_0.JPG', 'TEST_1.JPG', 'TEST_2.JPG' ... ]
```

If the file is already exists, the next sequential number is used (not overwritten).

