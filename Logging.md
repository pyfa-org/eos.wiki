Eos uses built-in python facilities for logging. It means, that by default:

* For output, stderr will be used
* Only warnings, errors and more severe messages will be printed
* Only messages themselves will be printed, no details (like time or module which emitted it)

You can reconfigure it at any time. Refer to Python [logging howto](https://docs.python.org/3.5/howto/logging.html#logging-basic-tutorial) for further info.