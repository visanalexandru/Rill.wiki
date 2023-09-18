# Overview

Before we build a stream-based programming language, we need to understand what streams are and why we should use them.

According to [Wikipedia](https://en.wikipedia.org/wiki/Stream_(computing)), a stream is a sequence of data elements made available over time. A stream can be thought of as items on a conveyor belt. For example, I/O devices can be interpreted as streams because they produce and consume potentially unlimited data over time. 

## Code readability

Many programming languages implement stream processing through standard or third-party libraries. Streams are used primarily to improve the readability of code that processes data.

Let's look at an example written in the Java language. We want to compute the sum of numbers greater than 10 from the ```numbers.in``` file:

```
> numbers.in

13
4125
123
5642
9
3
```

Let's first try to achieve this without using streams:

```java
public static void main(String[] args) throws IOException {
      Scanner scanner = new Scanner(Paths.get("numbers.in"));
      int result = 0;
      while (scanner.hasNextInt()) {
          int number = scanner.nextInt();
          if (number > 10) {
              result += number;
          }
      }
      System.out.println(result);
}
```

And now, using streams:

```java
public static void main(String[] args) throws IOException {
      Stream<String> stream = Files.lines(Paths.get("numbers.in"));
      int result = stream.map(Integer::parseInt).filter(n -> n > 10).reduce(0, Integer::sum);
      System.out.println(result);
}
```

You can see that streams are more declarative and lead to easier-to-read code.

## Pipeline parallelism

When writing code using stream processing, we are essentially building a pipeline. Data flows from the source to the sink.

We apply transformations on the data using **kernels**. Ultimately, we construct a graph of computation kernels that communicate via data streams.

Our previous example constructs the following graph:

```mermaid
graph TD;
    LinesStream --> StringToInt;
    StringToInt --> GreaterThan10;
    GreaterThan10 --> Sum;
    Sum --> StdOut;
```
Notice that we have split a task into a sequence of processing stages. Each kernel takes the result from the previous stage as input and immediately passes the results downstream. Also, each kernel performs a self-contained action.

Similar to an automobile assembly line, where each station simultaneously works on a partly assembled car, the kernels can work in parallel. This can drastically increase the performance of stream processing.