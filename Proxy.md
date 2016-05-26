The proxy is used to transport data from [[sync]] and [[sync_strict]] plugins to Score-P.

## Usage

```c++
Proxy& p;

double my_data;

p.write(my_data);
```

## Methods

### `void write(T v)`

Writes v data to the underlying data structure

### `void store(T v)`

Alias for `void write(T v)`

### `operator bool()`

Returns whether a values was written or not.