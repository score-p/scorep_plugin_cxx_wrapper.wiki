# Policies

The policies influence the type and behaviour of the plugin.

## List of all policies

### synchronicity

These policies define, if metric data points are recorded synchronous or asynchronous to the application run.
These policies are mutually exclusive.

* [[async]]
* [[sync]]
* [[strictly_sync]]

### run per

These policies define, how often the plugin will collect data.
These policies are mutually exclusive.

* [[once]]
* [[per_host]]
* [[per_process]]
* [[per_thread]]

### Auxiliary

These policies are auxiliary policies. None of them are required, however they may provide useful additions depending on the plugin.

* [[initialize]]
* [[object_id]]
* [[post_mortem]]
* [[scorep_clock]]
* [[synchronize]]