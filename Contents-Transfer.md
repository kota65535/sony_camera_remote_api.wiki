You can always access to the contents recorded in the camera storage.
Contents transfer is divided into 3 steps:

1. Change **Camera Function** by `#change_function_to_transfer`
2. Get a list of content information by `#get_content_list`.
3. Transfer contents to your client PC by `#transfer_contents` giving the list of contents.

## Getting content information

`#get_content_list` can be used with many searching options as listed below.

| Argument   | Usage                                                    | If not specified |
|------------|----------------------------------------------------------|------------------|
| `type`     | Type of contents. `still`, `movie_mp4` or `movie_xavcs`. | All types        |
| `date`     | Creation date in the format of `YYYYMMDD`.               | All dates        |
| `sort`     | Sort order. `descending` or `ascending`.                 | descending       |
| `count`    | Number of contents to get.                               | All contents     |

`type` allows to be a list of types, such as `['movie_xavcs', 'movie_mp4']`.

```ruby
# Get all contents                                                                              
contents = cam.get_content_list                                                                 
# Get still contents created on 2016/8/1                                                        
contents = cam.get_content_list(type: 'still', date: '20160801')                                
# Get 3 oldest movie contents                                                                   
contents = cam.get_content_list(type: ['movie_xavcs', 'movie_mp4'], 
                                sort: 'ascending', count: 3)
```

### Getting list of dates and content counts

By `#get_date_list`, you can get or search dates and the number of contents of the date.
Following options are available.

| Argument      | Usage                                                    | If not specified |
|---------------|----------------------------------------------------------|------------------|
| type          | Type of contents. 'still', 'movie_mp4' or 'movie_xavcs'. | All types        |
| sort          | Sort order. 'descending' or 'ascending'.                 | descending       |
| date_count    | Number of date to get.                                   | All dates        |
| content_count | Number of minimum contents of a date                     | All contents     |

```ruby
# Get all dates and the number of contents of the date
dates = cam.get_date_list
# Get 5 newest dates that contains at least one XAVC-S movie content.
dates = cam.get_date_list(type: 'movie_xavcs', date_count: 5)
# Get all dates that contains at least 10 still contents.
dates = cam.get_date_list(type: 'still', content_count: 10)
```


