## The Mixer

The mixer is a [maven](http://maven.apache.org/) project born with the intent of testing OBDA systems. Unlike other testing platforms, it does not query SPARQL endpoints through the SPARQL protocol---in its current version, but rather it queries the system through the provided Java OWL APIs. The reason for this choice is that, unlike classical Knowledge Base Systems like (e.g., triple-stores), the only execution time on each query tells very little information about the quality of the system. In facts, an appropriate OBDA-benchmark should provide the access to additional OBDA-specific metrics like the _unfolding time_ and the _rewriting time_ so as to highlight bottlenecks and strenghts of each system. Observe that these additional metrics cannot be accessed through the SPARQL protocol.

## Structure

Mixer is an abstract class, providing certain abstract methods to override. The implementations of these methods depends on the OBDA system under test. At the moment, we implemented the methods for testing -ontop-. In order to keep the structure clean, implementations are organized in maven modules.

## Instantiate the Mixer
### Instantiate the Mixer with Ontop

In order to test -ontop- you need to run with the following parameter

~~~~~~~~
--obda=ontop
~~~~~~~~

At the moment, ontop is the only value allowed for the --obda option. In the following we explain how to add other options in order to test your favourite OBDA system.

### Instantiate the Mixer with Another OBDA System

**First Step: Create a new Maven Module**

Other systems can be tested if they provide a Java interface for query answering. At the best of our knowledge, this is true for a number of OBDA systems different from -ontop-. The first step is to create a maven module, and to add a dependency to the _mixer-interface_ project in order to allow inheritance from the class _Mixer_. As an example, we report the pom file of the maven module _mixer-ontop_, containing the concrete class that implements the methods in Mixer through -ontop- API calls

~~~~~~~~
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>it.unibz.inf.mixer</groupId>
    <artifactId>mixer</artifactId>
    <version>0.0.1-SNAPSHOT</version>
  </parent>
  <artifactId>mixer-ontop</artifactId>
  <groupId>it.unibz.inf.mixer</groupId>	
  <version>0.0.1-SNAPSHOT</version>
  
  <dependencies>
	<!-- Dependency to the mixer-interface -->
	<dependency>
  		<artifactId>mixer-interface</artifactId>
  		<groupId>it.unibz.inf.mixer</groupId>
  		<version>0.0.1-SNAPSHOT</version>
  	</dependency>
  	
  	<!-- ONTOP -->
	<dependency>
		<groupId>it.unibz.inf.ontop</groupId>
		<artifactId>ontop-quest-owlapi3</artifactId>
		<version>1.11.0</version>
	</dependency>
  </dependencies>
</project>
~~~~~~~~

**Second Step: Provide Implementations to the Public Interface of _Mixer_

For example, the method "_executeQuery()_" is realized in -ontop- through the following API calls

~~~~~~~
	@Override
	public Object executeQuery(String query) {
		QuestOWLResultSet rs = null;
		try {
			if(conn == null) conn = new QuestOWLConnection(reasoner.getQuestInstance().getConnection());
			QuestOWLStatement st = conn.createStatement();
			rs = st.executeTuple(query);
			this.rewritingTime = st.getQuestStatement().getRewritingTime();
			this.unfoldingTime = st.getQuestStatement().getUnfoldingTime();
			
		} catch (OBDAException | OWLException e) {
			e.printStackTrace();
		} 
		return rs;
	}
~~~~~~~  

## Configuration
In order to run the Mixer, a number of parameters need to be passed through a [configuration file](Set Up the Configuration File).

