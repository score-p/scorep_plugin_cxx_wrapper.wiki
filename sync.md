The `sync` policy is used to create synchronous metrics. As the name suggests, such metrics are running synchronous to the actual instrumented application, i.e., the plugin is asked at every enter and leave event for a metric value.

The difference between the [[sync]] policy and the [[strictly_sync]] policy is, that the [[strictly_sync]] must provide a metric value, the [[sync]] can provide one.

> This policy is mutually exclusive with the [[async]] policy and the [[strictly_sync]] policy.

## Required methods

### `bool get_optional_value(std::int32_t, Proxy& p)`

This function gets called at every enter and leave event.

> Arguments:

> * id - the id returned to Score-p in `get_event_info()` (See [[Base|Plugin Base]])
> * p - the [[Proxy]] used to write data

> Returns:

> * bool - signifies, whether a value was written or not

## Provided methods

This policy doesn't provide any methods.

## See also

* [[strictly_sync]]
* [[synchronize]]
* [[object_id]]
* [[scorep_clock]]