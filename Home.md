# Contributing

This repository is contribution friendly :smiley:. If you're an algorithms enthusiast and want to add or improve an algorithm your contribution is welcome! Please be sure to include tests :kissing_heart:

# Getting started

This project uses [Gradle](https://gradle.org/) as a build system (and testing). Make sure you have [Java 8+ SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed and the gradle command-line tool. Run the build command to make sure you don't get any errors:

```bash
Algorithms$ gradle build
```

### Adding a new algorithm

The procedure to add a new algorithm or snippet of code is:

1) If there doesn't already exist an issue, then file a new issue explaining the algorithm/change you want to do.
2) Make sure the algorithm doesn't already exist! We don't want duplicate algorithms 😬
2) Identify the category folder your algorithm belongs to. For example, a matrix multiplication snippet would belong to the src/main/java/com/williamfiset/algorithms/linearalgebra folder. You may also create a new category folder if appropriate.
3) Add the algorithm implementation to: `src/main/java/com/williamfiset/algorithms/category/FooAlgorithm.java`
4) Add tests for FooAlgorithm in: `src/test/java/com/williamfiset/algorithms/category/FooAlgorithmTest.java`
5) Test your algorithm thoroughly (see testing section below)
6) Run ```gradle goJF``` to format all Java code according to Google Style Guide.
7) Send pull request for review :open_mouth:

### Testing

This repository places a large emphasis on good testing practice to ensure that published algorithms are bug free and high quality. **You will not be able to submit your pull request without providing tests to prove your algorithm's functionality**. Testing is done using a combination of frameworks including [JUnit](http://junit.org/junit4/), [Mockito](http://site.mockito.org/) and the [Google Truth](http://google.github.io/truth) framework.

```bash
Algorithms$ gradle test
```

However, when developing you likely do not want to run all tests but only a subset of them. For example, if you want to run the FloydWarshallSolverTest.java file under [src/main/test/com/williamfiset/algorithms/graphtheory/FloydWarshallSolverTest.java](https://github.com/williamfiset/algorithms/tree/master/src/test/java/com/williamfiset/algorithms/graphtheory/FloydWarshallSolverTest.java) you can execute:
```bash
Algorithms$ gradle test --tests "com.williamfiset.algorithms.graphtheory.FloydWarshallSolverTest"
```