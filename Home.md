## The Mixer

The mixer is a [maven](http://maven.apache.org/) project born with the intent of testing OBDA systems. Unlike other testing platforms, it does not query SPARQL endpoints through the SPARQL protocol---in its current version, but rather it queries the system through the provided Java OWL APIs. The reason for this choice is that, unlike classical Knowledge Base Systems like (e.g., triple-stores), the only execution time on each query tells very little information about the quality of OBDA systems. In facts, an appropriate OBDA-benchmark should provide the access to additional OBDA-specific metrics like the _unfolding time_ and the _rewriting time_ so as to highlight bottlenecks and strenghts. Observe that these additional metrics cannot be accessed through the SPARQL protocol.

## Structure

_Mixer_ is an abstract class contained in the project _mixer-interface_, providing certain abstract methods to override. The implementations of these methods depends on the OBDA system under test. At the moment, we implemented the methods for testing -ontop-. In order to keep the structure clean, implementations are organized in maven modules.

## First Steps

The first thing that you need to do, in order to build *Mixer*, is to download the version of -ontop- provided with APIs for statistics collection. This special version is in the git branch 

~~~~~~
feature/benchmark
~~~~~~

The version always corresponds to the last release of -ontop- (currently, 1.13.1) decorated with APIs for statistics collection.

*Note:* Starting from the next release of _ontop_, every release will provide APIs for statistics collection.

You are now ready to [build and run the mixer](Build and Run the Mixer).