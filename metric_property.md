The `metric_property` is used to represent a single metric.

## Fields

### `std::string name`

The name of the metric. Used in `add_metric` for identification.

### `std::string description`

The description of the metric

### `std::string unit`

The unit of the metric values for this metric

### `SCOREP_MetricMode mode`

The mode of this metric. This is given by the cross product of `ABSOLUTE`, `RELATIVE`, and `ACCUMULATED` with `POINT`, `LAST`, `NEXT`, and `START`.

### `SCOREP_MetricValueType type`

The type of the metric values. This can one of:

* `double`
* `int64`
* `uint64`

### `SCOREP_MetricBase base`

The base of the metric values. Can be decimal or binary.

### `int64 exponent`

The exponent of the metric values.

## Methods


### `metric_property(std::string name, std::string description = "", std::string unit = "")`
### `metric_proprty& absolute_point()`
### `metric_proprty& absolute_last()`
### `metric_proprty& absolute_next()`
### `metric_proprty& accumulated_point()`
### `metric_proprty& accumulated_last()`
### `metric_proprty& accumulated_next()`
### `metric_proprty& accumulated_start()`
### `metric_proprty& relative_point()`
### `metric_proprty& relative_last()`
### `metric_proprty& relative_next()`
### `metric_proprty& value_double()`
### `metric_proprty& value_int()`
### `metric_proprty& value_uint()`
### `metric_proprty& decimal()`

Sets the base to 10.

### `metric_proprty& binary()`

Sets the base to 2.

### `metric_proprty& value_exponent(int64_t)`

Sets the exponent to the given value.


## Base and exponent

Base and exponent are used to scale metric values. For a given input value `x` the resulting scaled metric value will be calculated by:

```c++
T metric_value = x * pow(base, exponent);
```