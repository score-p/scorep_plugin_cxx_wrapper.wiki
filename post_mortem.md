The `post_mortem` policy is used to set the `delta_t` property of the plugin. This property defines, how often the `get_all_values` handler of an [[async]] plugin is called. This policy will set that property to a value, which tells Score-P to call the handler only once after the runtime of the instrumented application.

> This policy is conflicts with the [[frequent]] policy.

> This policy requires the [[async]] policy.

## Required methods

This policy doesn't require any methods.

## Provided methods

This policy doesn't provide any methods.

## See also

* [[async]]
* [[frequent]]
