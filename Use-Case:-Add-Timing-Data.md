To add timing data
##### POST <engine path>/timing/create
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

## Relevant GitHub issues:
* [1](ss/rails_monitoring_engine/issues/1)
