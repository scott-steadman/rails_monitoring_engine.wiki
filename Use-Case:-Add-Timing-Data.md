To add timing data
##### POST &lt;engine path&gt;/timing/create
using the following format:

```
{
  'created_at': 'YYYY-MM-DD hh:mm:ss.mmm',
   '???'
}
```
A successful result will return a 200 status code the following JSON:

```{"result": "OK"}```

A 500 status code and an [Error](/ss/rails_monitoring_engine/wiki/Error) will be returned otherwise.

## Notes:

- If the ```created_at``` timestamp is omitted, the current timestamp will be used.


## Relevant GitHub issues:
* [1](ss/rails_monitoring_engine/issues/1)
