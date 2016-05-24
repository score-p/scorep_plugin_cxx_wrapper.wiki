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

Any logged messages will be filtered by their severity. The level of severity needed to show a message is read from the [[Environment]]. 

## Create a logging output