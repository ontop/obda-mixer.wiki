## The Mixer

The mixer is a [maven](http://maven.apache.org/) project born with the intent of testing OBDA systems. Unlike other testing platforms, it does not query SPARQL endpoints through the SPARQL protocol---in its current version, but rather it queries the system through the provided Java OWL APIs. The reason for this choice is that, unlike classical Knowledge Base Systems like (e.g., triple-stores), the only execution time on each query tells very little information about the quality of the system. In facts, an appropriate OBDA-benchmark should provide the access to additional OBDA-specific metrics like the _unfolding time_ and the _rewriting time_ so as to highlight bottlenecks and strenghts of each system. Observe that these additional metrics cannot be accessed through the SPARQL protocol.

## Structure

Mixer is an abstract class, providing certain abstract methods to override. The implementations of these methods depends on the OBDA system under test. At the moment, we implemented the methods for testing -ontop-. In order to keep the structure clean, implementations are organized in maven modules.

## How to Test -ontop-

In order to test -ontop- you need to instantiate the Mixer with a MixerOntop object in the constructor of the MixerMain class, e.g.

~~~~~~~~
/** Modify this line in order to test other systems **/
		mixer = new MixerOntop(configuration);
~~~~~~~~

Then, you need to set up the [configuration file](Set Up the Configuration File).

TODO
