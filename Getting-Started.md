 * Checkout and build warc-discovery - `$ mvn clean install`
 * Spin up a test server as indiciated in warc-discovery/warc-solr-test-server - `$ mvn jetty:run-exploded`
 * Use the warc-indexer JAR to load test ARCs/WARCs into the server - `$ mvn clean install` `$ java -jar target/warc-indexer-1.1.2-SNAPSHOT-jar-with-dependencies.jar -s http://localhost:8080/ src/test/resources/wikipedia-mona-lisa/flashfrozen-jwat-recompressed.warc.gz`
 * Poke around in Solr built-in UI to check that worked on http://localhost:8080 in a browser
 * Then configure this project to point at the solr server - check shine/conf/application.conf points to `host = "http://localhost:8080/discovery/`
 * Postgresql - create a database named 'shine' with a user 'shine'
 * `$ play run`
 * http://localhost:9000 in the browser
 * Demo site can be found at http://192.168.45.220/
 * `$ play test` to run integration tests