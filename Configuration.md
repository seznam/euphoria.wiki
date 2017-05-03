Euphoria Flink Executor

* `euphoria.flink.streaming.windowing.only.after.shuffle`: Normally RBK and RSBK operator's input elements are windowed and transformed before shuffle to reduce the amount of data being transferred. However,  under certain circumstances, it can be beneficial to do this only after shuffling the original input elements.  See [#47](https://github.com/seznam/euphoria/issues/47) for more information. Note that the time-sliding windowing mentioned in that ticket received a very efficient serialization implementation.
