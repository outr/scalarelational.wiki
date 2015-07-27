As you can see from the results below, the performance in ScalaRelational is significantly better than that of Slick. We will be adding additional tests and additional frameworks in the future.

``srInsertMapperMacros`` should be preferred over ``srInsertMapper`` in all cases except polymorphic inserts as ``srInsertMapper`` uses Reflection and the performance is much slower.

Here's the link to the benchmark project using JMH: https://github.com/outr/scalarelational-benchmarks

![Slick Comparison 01](http://captiveimagination.com/download/SlickComparison01.png?1)

![Slick Comparison 01](http://captiveimagination.com/download/SlickComparison02.png?1)

![Slick Comparison 01](http://captiveimagination.com/download/SlickComparison03.png?1)

![Slick Comparison 01](http://captiveimagination.com/download/SlickComparison04.png?1)