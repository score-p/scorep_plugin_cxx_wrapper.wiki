# Environment

In the namespace `scorep::environment` are some functions, which allows the access to some runtime environment settings.


# Plugin name

The function `std::string& plugin_name()` returns the name of the plugin.

> Attention:
>
> You shall not modify the return value of this function.


# Plugin prefix

The function `std::string plugin_prefix()` returns the prefix used for environment variables. It uses the plugin name.

# Environment variables



