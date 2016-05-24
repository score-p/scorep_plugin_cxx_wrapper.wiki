# Plugin base

The class template `scorep::plugin::base` is the parent class for all plugins written with the C++ wrapper.

The first template argument is the class of the written plugin itself.
Every following argument is a [[policy|Policies]].

## Policies

The policies influence the type and behaviour of the plugin.
See [[Policies]].

## Defining methods

Most policies requires the plugin class to define a specific set of methods with a certain signature.
For details, refer to the appropriate [[policy|Policies]].
This will be checked with the help of several `static_assert`.

### Required methods

The following methods are required from the base class:

* `std::vector<scorep::plugin::metric_property> get_event_info(const std::string&);`
* `int32_t add_counter(const std::string&)`

## Lifetime handling

There **must not** be more than one instance of a plugin class. It is guaranteed, that the wrapper will not create another instance, aside from the one accessible with the `scorep::plugin::base::instance()` method. It is also guaranteed, that the wrapper will take care of the lifetime of the plugin instance, such that constructor and destructor of the sole instance are called at appropriate times.