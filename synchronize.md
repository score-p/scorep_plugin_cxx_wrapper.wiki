The `synchronize` policy is used to provide a synchronize handler for non-[[async]] policies.

> This policy conflicts with the [[async]] policy.

## Required methods

### `void synchronize(bool is_responsible, SCOREP_MetricSynchronizationMode mode)`

This method gets called to synchronise the time between the plugin, Score-P and the measurement.

> Arguments:

> * is_responsible - signalises, whether the thread is used responsible to do the time synchronisation, e.g. master thread
> * mode - gives a hint, the the synchronisation is called

## Provided methods

This policy doesn't provide any methods.

## See also

* [[sync]]
* [[strictly_sync]]