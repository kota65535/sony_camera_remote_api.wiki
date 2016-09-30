Sony cameras have various setting parameters that control each shooting functions. 
Changing these parameters should take many things into consideration, e.g. whether it is supported, current camera status, shooting modes, and so on.
Rather than get the response of an API and check the error code, you can use following sophisticated accessor methods.

| Method           | Usage                                                    |
|------------------|----------------------------------------------------------|
| `#get_current <param-name>`   | Get current value of the parameter                       |
| `#get_parameter <param-name>` | Get currenet/available/supported values of the parameter |
| `#set_parameter <param-name> <value>` | Set the parameter to the specified value                 |

## Definition of a parameter

As you can see in the API reference, Each API is classified into an API group.
Some API groups are related to shooting functions, e.g. "Still capture" API group.
On the other hand, some groups have getter/setter API of the certain value that control the shooting behavior by the value, e.g. "Exposure Mode" API group.
We call the variable handled via such the latter API groups "Parameter".

You can see what parameters are available from [this link]().

Note that a parameter name is referred as a Symbol, which is the part of an API name of the corresponding API group.
For example, "Exposure Mode" parameter is referred as `:ExposureMode`, because the API group has `getExposureMode` and  `setExposureMode` API.


## Get current/available/supported values of the parameter

`#get_parameter` takes parameter name symbol as an argument, and returns the hash of current/available/supported values of the parameter. Parameter names are the part of its API group.

```ruby
cam.get_parameter :ZoomSetting
```

