The `once` policy is used to set the run per property of an plugin. Plugins with this policy are only executed once, independently from the amount of involved host, processes, and threads.

There is no guarantee, which process and thread this plugin will execute. However, usually this is the master thread of the process with rank 0.

> This policy is mutually exclusive with the [[per_host]] policy, the [[per_process]] policy, and the [[per_thread]] policy.

## Required methods

This policy doesn't require any methods.

## Provided methods

This policy doesn't provide any methods.

## See also

* [[per_host]]
* [[per_process]]
* [[per_thread]]