Sony cameras have various setting parameters that control each shooting functions. 
Changing these parameters should take many things into consideration, e.g. whether it is supported, current camera status, shooting modes, and so on.
Rather than get the response of an API and check the error code, you can use following sophisticated accessor methods.

| Method           | Arguments             | Usage                                                    |
|------------------|-----------------------|----------------------------------------------------------|
| `#get_current`   | parameter-name        | Get current value of the parameter                       |
| `#get_parameter` | parameter-name        | Get currenet/available/supported values of the parameter |
| `#set_parameter` | parameter-name, value | Set the parameter to the specified value                 |

## Definition of a parameter

As you can see in the API reference, Each API is classified into an API group.
Some API groups are related to shooting functions, e.g. "Still capture" API group.
On the other hand, some groups have getter/setter API of the certain variable that control the shooting behavior by its value, e.g. "Exposure Mode" API group.
We call the latter API groups **Parameter API groups**, and call the variable **Parameter**.

You can see what parameters are available from [this link]().

Note that a parameter name is referred as a Symbol, which is the part of an API name of the corresponding API group.
For example, "Exposure Mode" parameter is referred as `:ExposureMode`, because the API group has `getExposureMode` and  `setExposureMode` API.


## Get current values

`#get_current` takes parameter name symbol as an argument, and then returns the current value of the parameter.
For example, you can get current value of **Postview Image Size** by:

```ruby
cam = SonyCameraRemoteAPI::Camera.new
value = cam.get_current :PostviewImageSize
puts "current value   : #{result[:current]}"     #=> 'Original' or '2M', maybe.
```


## Get current/available/supported values

`#get_parameter` takes parameter name symbol as an argument, and returns a `Hash` object with not only the current value but also available and supported values.
Here are the difference of available values and supported values:

* Available values: Values that can be set currently.
* Supported values: All possible values of the parameter.

The number of available values can be smaller than supported values depending on the state of the camera.
For example, some Action Cam cannot set **Postview Image Size** to 'Original' if a SD card is not inserted.

```ruby
values = cam.get_parameter :PostviewImageSize
puts "current value   : #{result[:current]}"      #=> '2M'
puts "available values: #{result[:available]}"    #=> ['2M']
puts "supported values: #{result[:supported]}"    #=> ['2M', 'Original']
```


## Set parameters

`#set_parameter` takes parameter name symbol and value as arguments, and then tries to set the parameter and returns the result as `Hash`.
If the value is set successfuly, `result[:current]` is the new value and `result[:old]` is the old value.
If the new value and old value are equal, `result[:old]` is set `nil`.

```ruby
result = cam.set_parameter :PostviewImageSize, 'HQ'
if result[:old]
  puts "The value is changed from '#{result[:old]}' to '#{result[:current]}'."
else
  puts 'The value is not changed.'
end
puts "current value   : #{result[:current]}"
puts "available values: #{result[:available]}"
puts "old value       : #{result[:old]}"
```

## Exceptions

Possible exceptions raised by these methods are as followings:

| Exception         | Reason                                      |
|-------------------|---------------------------------------------|
| `APINotSupported` | The API is not supported by the camera.     |
| `APINotAvailable` | The API is supported but not available now. |
| `IllegalArgument` | Given argument is not available or illegal. |
| `APIForbidden`    | This API is forbidden to the general users. |


## Don't raise Exceptions: I know it.

Assume you are writing some program that can work with the several camera models.
It is annoying to catch every exceptions for almost parameters because it may be unsupported. 
In this situation, you can suppress exceptions by appending '!' to the end of method name like `set_parameter!`.
'!' marked methods return `nil` if it is failed instead of raising exceptions.

```ruby
cam.set_parameter! :ExposureMode, 'Program Auto'
```





