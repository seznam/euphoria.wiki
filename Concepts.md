## Features

* Source API
  * Euphoria allows users to define their own input sources and output
    sinks.
* Stateless elementwise processing
  * `MapElements`, `FlatMap`, `Filter`
  * Operators allowing user code to process one element at a time to
    produce new, transformed datasets. There operators are stateless
    and typically executed distributed and in parallel over the
    process input dataset.
* Stateful processing
  * ReduceStateByKey, ReduceByKey, ...PerKey, Sort
  * Operators allowing aggregation of values (into a state) per
    key. These are normally used in conjuction with a windowing
    strategy (see below.)
  * Windowing
    * Types
      * Global windows
      * Fixed time windows
      * Sliding time windows
      * Session windows
      * Count windows
      * Custom windows
      * Custom merging windows
      * Timestamp control
    * Triggers
      * Event-time triggers
      * Custom triggers
      * Allowed lateness
      * Timers


## Terms

Euphoria client API consists of the following main items:

* __Dataset__: Represents a logical view on a - typically distributed - set of data. Such a data set may be files persisted on disk, data read from a Kafka topic, or transient data being the result of a computation. An important characteristic of a data set is:
  * __bounded__: A data set can be said to be __bounded__ if it is limited in its size, i.e. the data set "has an end".
  * __unbounded__: A data set which is not bounded, i.e. doesn't have an end is said to be __unbouded__.
* __DataSource__: A `DataSource` is the unit delivering data from external storages to Euphoria programs for processing.  Hadoop's `InputFormat`s are such sources and can be leveraged in Euphoria through a wrapper called `HadoopSource`. Another such a source is `KafkaSource` to consume data from a Kafka topic.
* __DataSink__: In contrast to a `DataSource` a `DataSink` is the unit responsible for writing out a data set to an application external destination.  For example, Hadoop's `OutputFormat`s can be leveraged in Euphoria through `HadoopSink` to persist data to disk or HDFS.
* __Operator__: An operator defines a transformation of a data set into another one. The exact form of the translformation itself is defined by the specific operator. There are four basic operators:
  * `FlatMap`: Takes a user provided function and applies it to every element of the input data set, while allowing the user code to produce zero, one, or more outputs for each of the processed input elements.  The type of the output elements can - and typically are - distinct from the type of the input elements.
  * `Repartition`: Allows changing the parallelism of a data set by assigning each input element a target partition on which it is consequently to be processed.  User code rarely needs to use this operator directly since partitioning is often provided as part of other, higher-level operators.
  * `ReduceStateByKey`: Reduces its input elements of a particular group/key to zero, one, or many values. This is a rather complex operator rarely used directly by user code.  Nevertheless, it is the base of other higher-level operators.
  * `Union`: A union allows viewing two data sets as one in subsequent processing. `Unions` are restricted two input data sets of the same element type.
* __Flow__: A chain of transformations/operators of data sets. The output of one operator typically serves as the input to another. Such chains form a _directed acyclic graph (DAG)_ starting with one or more `DataSources` while ending in one or more `DataSinks`. One  chain of transformations or simply flow is considered independend of another.


## Example walkthrough

The following "WordCount" example demonstrates the API:

```java

// Define a source of data to read text lines from.  We utilize an
// already predefined DataSource implementations hiding some of
// implementation details.  Note that at this point in time the data
// is not read.  The source files will be opened and read in a distributed
// manner only when the "WordCount" flow submitted for execution.
DataSource<String> dataSource = new SimpleHadoopTextFileSource(inputPath);

// Define a sink where to write the program's final results to.  As with
// the above defined source, no resources are opened for writing yet.
// Only when the program is submitted for execution, the sink will be
// instructed to open writers to the final, physical destination.  Here,
// we utilize an already predefined DataSink which simply writes a string
// on its own line.
DataSink<String> dataSink = new SimpleHadoopTextFileSink<>(outputPath);

// We start defining a new chain of transformations, giving it a name
// for debugging purposes. (There can be many, independent flows as part
// of a single program.)
Flow flow = Flow.create("WordCount");

// Now, we register the previously declared DataSource with this
// flow, which in turn will give us a Dataset that can be fed as
// input to other operators. This data set will become associated
// with the flow. Any operator consuming this data set will also
// automaticaly become registered with its flow.
Dataset<String> lines = flow.createInput(dataSource);

// We "map" a user defined function over the read lines from the input
// data set. This function merely breaks up each line into words. The
// whole operation will produce a data set which represents all the
// words - considered on its own - from the input source.
//
// Since this is a very short implementation we can define the code
// directly inline as a lambda. Generally, if the code would become more
// complex we would refactor it out into its own, properly named class,
// implementing the required interface.
Dataset<String> words = FlatMap.named("TOKENIZER")
    .of(lines)
    .using((String line, Context<String> context) -> {
      for (String word : line.split("\\s+")) {
        context.collect(word);
      }
    })
    .output();

// Given the "words" data set, we want to reduce it to a collection
// of word counts, i.e. a collection which counts the number occurances
// of every distinct word.
//
// From each input element we extract a key, which is the word itself
// here, and a value, which is the constant 1 in this example. Then, we
// reduce by the key - the operator ensures that all values for the same
// key end up being processed together.  It applies our `combineBy` user
// defined function to these values. The result of this user defined
// function is then emitted to the output along with its corresponding
// key.
Dataset<Pair<String, Long>> counted = ReduceByKey.named("COUNT")
    .of(words)
    .keyBy(w -> w)
    .valueBy(w -> 1L)
    .combineBy(Sums.ofLongs())
    .output();

// Finally, we like to produce human readable output.  Once again we
// "map" the input elements.  This time into a human readable form
// and "persist" the output to the previously declared data sink.
MapElements.named("FORMAT")
    .of(counted)
    .using(p -> p.getFirst() + "\n" + p.getSecond())
    .output()
    .persist(dataSink);

// So far, we've merely described our flow.  To execute it, we need to
// allocate an adapter to a particular execution engine.  For this
// example we've chosen the `FlinkExecutor`.  We submit the flow at which
// point the adapter will execute the flow and merely return a `Future`
// so that we can await its termination using the future's `.get` method.
//
// This is the part of our program which is specific to a particular
// technology. Further tweaking of the specific executor typically does
// occur here in form of supplying particular configuration settings. You want
// to keep this code separate from the definition of the flow to easily swap the
// executor for another one if desired.
Executor executor = new FlinkExecutor();
executor.submit(flow).get();
```


## Packaging and running

Euphoria flows translate to ordinary jobs on the targeted technology
at runtime.  Therefore, packaging up a euphoria program is no
different than preparing a job package let's say for Apache Flink or
Apache Spark.  Of course, you have to include the `euphoria` library
dependencies.

Given the above "WordCount" example, we would first wrap it into a
class with a main method submitting the flow to the `FlinkExecutor`,
Then we would prepare a "flat jar" including all required dependencies
and execute the program using Flink's job submission script:

```sh
$ flink run -m yarn-cluster \
            -yn 2 -ys 10 -ytm 1024 \
            -c cz.seznam.euphoria.examples.worldcount.SimpleWordCount \
            wordcount-assembly.jar \
            hdfs:///tmp/wc-input/ \
            hdfs://tmp/wc-output/
```

Similarly, for an execution on Apache Spark we would utilize the
`spark-submit` script. An example of how to package up the "flat jar"
is demonstrated in the [euphoria-examples module](https://github.com/seznam/euphoria/tree/master/euphoria-examples).