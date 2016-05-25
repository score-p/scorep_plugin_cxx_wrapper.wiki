# Logging 

The wrapper provides an easily usable logging interface. The interface can log string messages with a given severity.
Log output can be filtered by severity.

## List of severity levels

There are six different severity levels; In descending order, these are:

* `FATAL`
* `ERROR`
* `WARN`
* `INFO`
* `DEBUG`
* `TRACE`

## Filter by severity

Any logged messages will be filtered by their severity. The level of severity needed to show a message is read from the [[Environment]] using the variable `SCOREP_PLUGIN_${plugin_name}_VERBOSE`. If this variable is not set, the required severity is set to `WARN`. If the variable is set, its content is read for a valid severity level. If that fails, the required severity is set to `INFO`.

## Create a logging output

In order to have the needed definitions, you need to include the header `scorep/plugin/log.hpp`. That declares the class `scorep::plugin::log::logging`. This class has a static function for each severity level, which can be used to log a message like that.

```c++
scorep::plugin::log::logging::debug() << "This is just babble for debugging.";
scorep::plugin::log::logging::info() << "This is more a notice than an error.";
scorep::plugin::log::logging::fatal() << "Some fatal error happened.";
```

Of course, it may be useful to create an alias for that long name.
```c++
using scorep::plugin::log::logging;
logging::info() << "This is way shorter.";
```