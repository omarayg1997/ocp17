# Exam Essentials

**Write code that uses Optional.** Creating an Optional uses Optional.empty() or&#x20;Optional.of(). Retrieval frequently uses isPresent() and get(). Alternatively, there&#x20;are the functional ifPresent() and orElseGet() methods.

**Recognize which operations cause a stream pipeline to execute.** Intermediate operations&#x20;do not run until the terminal operation is encountered. If no terminal operation is in the&#x20;pipeline, a Stream is returned but not executed. Examples of terminal operations include&#x20;collect(), forEach(), min(), and reduce().

**Determine which terminal operations are reductions.** Reductions use all elements of the&#x20;stream in determining the result. The reductions that you need to know are collect(),&#x20;count(), max(), min(), and reduce(). A mutable reduction collects into the same object&#x20;as it goes. The collect() method is a mutable reduction.

**Write code for common intermediate operations.** The filter() method returns a&#x20;Stream filtering on a Predicate. The map() method returns a Stream, transforming each element of type T to another type R through a Function \<T,R>. The flatMap()&#x20;method flattens nested streams into a single level and removes empty streams.

**Compare primitive streams to Stream.** Primitive streams are useful for performing&#x20;common operations on numeric types, including statistics like average(), sum(), and so&#x20;on. There are three primitive stream classes: DoubleStream, IntStream, and LongStream.&#x20;There are also three primitive Optional classes: OptionalDouble, OptionalInt, and&#x20;OptionalLong. Aside from BooleanSupplier, they all involve the double, int, or long&#x20;primitives.

**Convert primitive stream types to other primitive stream types.** Normally, when mapping, you just call the map() method. When changing the class used for the stream, a&#x20;different method is needed. To convert to Stream, you use mapToObj(). To convert to&#x20;DoubleStream, you use mapToDouble(). To convert to IntStream, you use mapToInt().&#x20;To convert to LongStream, you use mapToLong().

**Use peek() to inspect the stream.** The peek() method is an intermediate operation often&#x20;used for debugging purposes. It executes a lambda or method reference on the input and&#x20;passes that same input through the pipeline to the next operator. It is useful for printing out&#x20;what passes through a certain point in a stream.

**Search a stream.** The findFirst() and findAny() methods return a single element&#x20;from a stream in an Optional. The anyMatch(), allMatch(), and noneMatch()&#x20;methods return a boolean. Be careful, because these three can hang if called on an infinite&#x20;stream with some data. All of these methods are terminal operations.

**Sort a stream.** The sorted() method is an intermediate operation that sorts a stream.&#x20;There are two versions: the signature with zero parameters that sorts using the natural&#x20;sort order, and the signature with one parameter that sorts using that Comparator as the&#x20;sort order.

**Compare groupingBy() and partitioningBy().** The groupingBy() method is a terminal&#x20;operation that creates a Map. The keys and return types are determined by the parameters&#x20;you pass. The values in the Map are a Collection for all the entries that map to that key.&#x20;The partitioningBy() method also returns a Map. This time, the keys are true and&#x20;false. The values are again a Collection of matches. If there are no matches for that&#x20;boolean, the Collection is empty.
