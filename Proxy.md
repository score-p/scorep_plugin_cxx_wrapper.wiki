The proxy is used to transport data from [[sync]] and [[sync_strict]] plugins to Score-P.

## Usage

```c++
Proxy& p;

double my_data;

p.write(my_data);
```

> Note:
>
> The `write()` and `store()` methods of the proxy are overloaded in such way, that they distinguish between signed and unsigned integers, and float and double values.
> However, you should absolutely make sure, that the value type of the metric matches with the type of the value, which is written to the proxy.


## Methods

### `void write(T v)`

Writes v data to the underlying data structure

### `void store(T v)`

Alias for `void write(T v)`

> Note:
>
> For symmetry reasons with [[Cursor]], you are encouraged to use `void write(T v)` instead of this alias function.

### `operator bool()`

Returns whether a value was written or not.

## See also

* [[sync]]
* [[sync_strict]]
* [[Cursor]]