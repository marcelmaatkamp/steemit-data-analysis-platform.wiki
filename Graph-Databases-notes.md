# Comparisons
 * https://www.researchgate.net/publication/261076480_A_Comparison_of_Current_Graph_Database_Models AND
 * http://www.renzoangles.net/files/gdm2012.pdf
 * https://www.predictiveanalyticstoday.com/top-graph-databases/

# Links
 * https://alternativeto.net/software/gephi/

# Implementations

## ArrangoDB
 * https://www.arangodb.com/2017/12/spring-coming-arangodb-meets-spring-data/
 * https://github.com/arangodb/arangojs/tree/v6.0.0

## GrapheneDB
https://elements.heroku.com/addons/graphenedb

## SparklingGraph

## DataStax Enterprise Graph
## AllegroGraph 5.0
## JanusGraph
## Stardog


## Neo4j
 * https://neo4j.com/docs/developer-manual/current/
 * https://neo4j.com/docs/ogm-manual/current/tutorial/
 * https://neo4j.com/docs/rest-docs/current/
 * https://github.com/jexp/neo4j-shell-tools
 * https://neo4j.com/blog/neo4j-object-mapping-gorm-groovy-spring-boot
 * http://guides.grails.org/neo4j-movies/guide/index.html
 * https://github.com/neo4j-examples/neo4j-movies-groovy-gorm-spring-boot
 * https://github.com/brikteknologier/seraph
 * https://github.com/graphaware/neo4j-framework/tree/master/tests#graphunit
 * https://github.com/neo4j-contrib/neo4j-mazerunner
 * https://github.com/neo4j-contrib/neo4j-graph-algorithms
 * https://github.com/neo4j-contrib/neo4j-spark-connector

```
public interface MovieRepository extends Neo4jRepository<Movie, Long> {

    @Query("MATCH (movie:Movie)-[r:RATING]\->(), (movie)<-[:ACTS_IN]-(actor:Actor) " +
           "WHERE movie.id={0} " +
           "RETURN movie as movie, COLLECT(actor) AS 'cast', AVG(r.stars) AS 'averageRating'")
    MovieData getMovieData(String movieId);

    @QueryResult
    public class MovieData {
        Movie movie;
        Double averageRating;
        Set<Actor> cast;
    }

}
```

and conversion from json to neo4j via rest:

https://stackoverflow.com/questions/40979121/json-to-relationshipentity-via-spring-boot

# Other
 * https://netflix.github.io/falcor
 * http://graphql.org/
 * https://dev-blog.apollodata.com/graphql-vs-falcor-4f1e9cbf7504
 * https://www.apollographql.com/
 * http://www.adonisjs.com/
 * http://titan.thinkaurelius.com/
 * http://janusgraph.org
 * https://stackoverflow.com/questions/45347593/what-is-difference-between-titan-and-neo4j-graph-databse
 * https://www.predictiveanalyticstoday.com/top-graph-databases/



