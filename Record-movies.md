You can start recording movie by `#start_movie_recording` and stop by `#stop_movie_recording`.

```ruby
cam.start_movie_recording
sleep 10
cam.stop_movie_recording
```

You can specify the name of the saved movie file and directory by `filename` and `dir` keyword argument.

```
cam.start_movie_recording
sleep 10
cam.stop_movie_recording filename: 'TEST.MP4', dir: 'movies'
```

In this example, transferred movie is saved as 'TEST.MP4' in the 'movies' directory. 
If 'TEST.MP4' already exists, it will be overwritten.


## Loop recording

Recent Action Cam models support loop recording. It records a movie continuously by replacing oldest footage 
with the newest in the fixed recording time. You can start it by `#start_loop_recording` and stop by `#stop_loop_recording`.

```ruby
cam.start_movie_recording
sleep 10*60
cam.stop_movie_recording
```

The keyword argument `filename` and `dir` are also available.

```
cam.start_movie_recording
sleep 10*60
cam.stop_movie_recording filename: 'TEST.MP4', dir: 'movies'
```

The one of the important parameters is **Loop Recording Time**, that is referred as `:LoopRecTime`.
For example, you can set loop recording time to 60 minute by:

```
cam.set_parameter `:LoopRecTime`, '60'
```

