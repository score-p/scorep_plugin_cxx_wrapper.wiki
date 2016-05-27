The `frequent` policy is used to set the `delta_t` property of the plugin. This property defines, how often the `get_all_values` handler of an [[async]] plugin is called. This policy will set that property to a user defined value.

## Required methods

### `static std::uint64_t get_metric_gather_interval()`

This method is called during the initialisation of the plugin. It shall return an appropriate value for the `delta_t` property of the plugin.

> Returns:

> * int64 - the minimal number of ticks between `get_all_values` calls.

## Provided methods

This policy doesn't provide any methods.

## See also

* [[async]]
* [[post_mortem]]
