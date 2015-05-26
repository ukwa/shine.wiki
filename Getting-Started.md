## Setup warc-discovery
 * Checkout and build warc-discovery - `$ mvn clean install`
 * Spin up a test server as indiciated in warc-discovery/warc-solr-test-server - `$ mvn jetty:run-exploded`
 * Use the warc-indexer JAR to load test ARCs/WARCs into the server - `$ mvn clean install` `$ java -jar target/warc-indexer-1.1.2-SNAPSHOT-jar-with-dependencies.jar -s http://localhost:8080/ src/test/resources/wikipedia-mona-lisa/flashfrozen-jwat-recompressed.warc.gz`
 * Poke around in Solr built-in UI to check that worked on http://localhost:8080 in a browser

## Setup shine
Currently Shine is based on [Play 2.2.3](http://downloads.typesafe.com/play/2.2.3/play-2.2.3.zip). Play requires a JDK to be installed and `javac` to be available in the path. 

Demo site can be found at http://192.168.45.220/shine

 * When checking out shine do a recursive clone in order to get the submodules used. `$ git clone --recursive https://github.com/ukwa/shine.git`

### Configure Postgresql
In Postgresql - create a user/role named `shine` with a password of your choice and create a database named `shine` with the user/role.

 * `$ createuser -DPERS shine`
 * `$ createdb shine -O shine`
 * `$ pg_ctl reload`

In `shine/conf/application.conf` set the user to `db.default.user=shine` and `db.default.password=______` to the password you created.

### Configure shine
 * Then configure this project to point at the solr server - check shine/conf/application.conf points to `host = "http://localhost:8080/discovery/"`
 * `$ play run`
 * Go to [localhost:9000/shine](http://localhost:9000/shine)
 * `$ play test` to run integration tests

## For deployment
 * Checkout from github
 * Navigate to shine - (play application directory)
 * `$ play clean stage`
 * `$ target/universal/stage/bin/shine -Dhttp.port=80 -Dhttp.proxyHost=explorer.bl.uk -Dhttp.proxyPort=3127 -Dhttp.port-Dhttp.port -DapplyEvolutions.default=true &` - to apply evolutions SQL scripts

 * port=9000 is the outside service
 * port=80 is the above demo site at http://192.168.45.220/shine