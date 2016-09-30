There are roughly 3 ways to shoot still images for Sony cameras:

* Single shooting
* Continuous shooting
* Interval still recording

## Interval still recording

This is so called 'Time-lapse' shooting. Inteval still recording can be started by `#start_interval_recording`, and then it continues to take pictures by a fixed interval until it is stopped by `#stop_interval_recording`. You must call `#change_function_to_shoot('intervalstill')` before shooting.

```ruby
cam.change_function_to_shoot 'intervalstill'
cam.start_interval_recording
sleep 5
filenames = cam.stop_interval_recording transfer: true, prefix: 'TEST', dir: 'image'
```

Transferring images is also disabled by default, as well as Continuous shooting.
You can use `prefix` and `dir` keyword arguments as well as Burst Shooting.

You can change the interval time by setting +Interval time+ parameter. For example, this set interval time to 2 secounds.

```
cam.set_parameter :IntervalTime, '2'
```

