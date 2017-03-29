[ ] Verify changes.txt, update version being released in changes.txt
[ ] Don't need to change the versions in the POMs, they are automatically updated to release by the build. 
[ ] Authorized person (Lasse) releases. 
[ ] Wait for new version artifacts to become available in <a href="http://search.maven.org/">Maven Central</a>, verify <a href="http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.neo4j%22%20AND%20a%3A%22neo4j-ogm-core%22">here</a>.
[ ] Once the release process is complete, tag the release
[ ] Create the Github release, associating it with the created tag
[ ] Update sample applications <a href="https://github.com/neo4j-examples/sdn4-university">SDN University</a>  and <a href="https://github.com/neo4j-examples/neo4j-ogm-university">OGM University</a> to use new OGM version. 
[ ] Verify that SDN builds correctly against new the new version of OGM in Maven Central, then update OGM sub-module POMS on any respective branches (micro, minor or major) to declare a new version. Also update OGM README with new versions.
[ ] When the TeamCity build is done, collaborate with the authorized person (Lasse) to get the new snapshot version published at https://m2.neo4j.org/content/repositories/snapshots/org/neo4j/neo4j-ogm-core/
[ ] Update SDN poms to use the new OGM snapshot if required
[ ] Announce the release on slack channels