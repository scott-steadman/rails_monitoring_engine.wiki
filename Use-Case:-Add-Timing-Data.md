# Work in Progress #

To add timing data
##### POST &lt;engine path&gt;/timing/create
using the following format:

```
{
  'created_at': 'YYYY-MM-DD hh:mm:ss.mmm',
  '<item>.<units>': nnn,
  'queue_delay.ms': nnn,
  'total.ms': nnn,
  'error.count': nn,
   '???'
}
```
The data is a series of key-value pairs.
The key comes in two parts _item_ (ex: queue_delay, database, view, render)
and _units_ (eg ms, ns, count, boolean)

A successful result will return a 201 status code with no data.

A 500 status code and an [Error](/ss/rails_monitoring_engine/wiki/Error) will be returned otherwise.

## Notes:

- If the ```created_at``` timestamp is omitted, the current timestamp will be used.


## Relevant GitHub issues:
* [1](ss/rails_monitoring_engine/issues/1)
