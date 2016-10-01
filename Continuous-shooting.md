Continuous shooting is the one of the most complicated function of Sony cameras.
There are 4 types of continuous shooting mode.


| Continuous shooting mode           | Supported by          | Trigger method               | Continuous shooting speed |
|------------------------------------|-----------------------|------------------------------|---------------------------|
| Burst shooting                     | Action Cam            | `#capture_still`             | available                 |
| Motion shot                        | Action Cam            | `#capture_still`             | available                 |
| Continuous shooting                | except for Action Cam | `#start_continuous_shooting` | not available             |
| Speed priority continuous shooting | except for Action Cam | `#start_continuous_shooting` | available                 |

## Burst shooting

Burst shooting takes 10 pictures at a shot time, which is mainly supported by Action Cam.
You need to set shoot mode by `#change_function_to_shoot('still', 'Burst')` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'Burst'
filenames = cam.capture_still
puts filename		#=> ['DSC_xxxx.JPGe', 'DSC_yyyy.JPG', 'DSC_zzzz.JPG' ... ] 
```

You can specify the prefix of saved image files by `prefix` keyword argument.
Then sequential number is appended to the prefix for each file, which are like "<prefix>_0.JPG", "<prefix>_1.JPG".

```ruby
filenames = cam.capture_still prefix: 'TEST', dir: 'images'
puts filename		#=> ['TEST_0.JPG', 'TEST_1.JPG', 'TEST_2.JPG' ... ]
```

If the file is already exists, the next sequential number is used (not overwritten).

In Burst shooting, you can change the shooting speed by setting **Continuous Shooting Speed** parameter, which is referred as `:ContShootingSpeed`. 
For example, you can set shooting speed to 10 fps (1 second) by:

```ruby
cam.set_parameter :ContShootingSpeed, '10fps 1sec'
```


## Motion shot

Motion Shot takes 10 pictures, and combine them into one picture rendering the object's movement trajectory.
You need to set shoot mode by `#change_function_to_shoot('still', 'MotionShot')` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'MotionShot'
filename = cam.capture_still filename: 'TEST.JPG', dir: 'images'
puts filename		#=> 'DSC_xxxx.JPG'
```

Note that `filename` keyword argument is available, not `prefix`.
you can change the shooting speed by setting **Continuous Shooting Speed** parameter as well as Burst shooting, that lead to change the frame intervals in the movement trajectory.


## Continuous shooting

*Continuous shooting* continues to take a number of pictures as you like in short intervals.
You can start it by `#start_continous_shooting`, and then stop by `#stop_continous_shooting`.
You need to set shooting mode by `#change_function_to_shoot('still', 'Continuous') before shooting.

*Continuous shooting* can be started by `#start_continous_shooting`, and then it continues to take pictures until it is stopped by  You must call ` or  `#change_function_to_shoot('still', 'Spd Priority Cont.')` before shooting.

```ruby
cam.change_function_to_shoot 'still', 'Continuous'
cam.start_continuous_shooting
sleep 5
filenames = cam.stop_continuous_shooting transfer: true, prefix: 'TEST', dir: 'image'
puts filename		#=> ['TEST_0.JPG', 'TEST_1.JPG', 'TEST_2.JPG' ... ]
```

Note that transfer is disabled by default, due to the possibility of large transfer size.
Keyword argument `prefix` and `dir` are available as well as Burst Shooting.


