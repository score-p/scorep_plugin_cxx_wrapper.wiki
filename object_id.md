The `object_id` policy is used to improve the handling of id and event names.

## Required methods

### `void add_counter(Handle& h)`

Signifies, that the metric represented by the given handle h should be recorded on the executing thread.

> Arguments:

> * h - the handle defined

### `void get_all_values(Handle& h, Cursor& c)`

This function gets called in [[async]] plugins after the measurement was stopped, or after [[delta_t|post_mortem]] ticks.

> Arguments:

> * h - the handle defined
> * c - the [[Cursor]] used to write data

### `bool get_optional_value(Handle& h, Proxy& p)`

This function gets called for [[sync]] plugins at every enter and leave event.

> Arguments:

> * h - the handle defined
> * p - the [[Proxy]] used to write data

> Returns:

> * bool - signifies, whether a value was written or not

### `void get_current_value(std::int32_t id, Proxy& p)`

This function gets called for [[sync_strict]] plugins at every enter and leave event.

> Arguments:

> * h - the handle defined
> * p - the [[Proxy]] used to write data


## Provided methods

* `int32_t add_counter(const std::string&)`
* `void get_all_values(std::int32_t id, Cursor& c)`
* `void get_current_value(std::int32_t id, Proxy& p)`
* `bool get_optional_value(std::int32_t id, Proxy& p)`


## See also

* [[base|Plugin Base]]
* [[async]]
* [[sync]]
* [[sync_strict]]