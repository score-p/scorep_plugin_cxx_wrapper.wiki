
In the namespace `scorep::environment` are some functions, which allows the access to some runtime environment settings.

## Plugin name

These functions are used to determine the name and the prefix of the plugin.

### `std::string& plugin_name()`

This function returns the name of the plugin.

> Returns:

> * string - the name of the plugin

> Attention:
>
> You shall not modify the return value of this function.


### `std::string plugin_prefix()`

This function returns the prefix used for environment variables. It uses the plugin name.

> Returns:

> * string - the plugin prefix

## Environment variables

There are two functions, which gives access to environment variables.

### `std::string get_global_variable(const std::string& name, const std::string& default = "")`

This function is a nice wrapper around the C library function `getenv()`.

> Arguments:

> * name - the name of the variable
> * default - the default value, if the variable `name` wasn't set in the environment

> Returns:

> * string - the content of the environment variable or `default`

### `std::string get_variable(const std::string& name, const std::string& default_ = "")`

The function is a convenience function, which prepends the plugin prefix to the given variable name and returns its value.

> Arguments:

> * name - the name of the variable, will be prefixed with the plugin prefix
> * default - the default value, if the variable `name` wasn't set in the environment

> Returns:

> * string - the content of the environment variable or `default`

### `std::string get_variable_name(const std::string& name)`

The function returns the prefixed environment variable name of the given variable.

> Arguments:

> * name -  the name of the variable

> Returns:

> * string - the prefixed variable name