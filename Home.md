## The Mixer [BEING EDITED. TEMPORARY VERSION]

The mixer is a [maven](http://maven.apache.org/) project born with the intent of testing OBDA systems. It operates in three modes:

* OWL Java API Mode: _Mixer_ is an abstract class contained in the project _mixer-interface_, providing certain abstract methods to override. To work in this mode,  . At the moment, we implemented the methods for testing -ontop-.

Unlike other testing platforms, it does not query SPARQL endpoints through the SPARQL protocol---in its current version, but rather it queries the system through the provided Java OWL APIs. The reason for this choice is that, unlike classical Knowledge Base Systems like (e.g., triple-stores), the only execution time on each query tells very little information about the quality of OBDA systems. In facts, an appropriate OBDA-benchmark should provide the access to additional OBDA-specific metrics like the _unfolding time_ and the _rewriting time_ so as to highlight bottlenecks and strenghts. Observe that these additional metrics cannot be accessed through the SPARQL protocol.

## Structure

_Mixer_ is an abstract class contained in the project _mixer-interface_, providing certain abstract methods to override. The implementations of these methods depends on the OBDA system under test. At the moment, we implemented the methods for testing -ontop-. In order to keep the structure clean, implementations are organized in maven modules.

## First Steps

See [[Build and Run the Mixer]].