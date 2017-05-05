## How to make a release and deploy to maven central

* See http://central.sonatype.org/pages/apache-maven.html
* In short:
  1. `mvn release:prepare release:perform -Psign -Pregular-build`
  2. Checkout the corresponding tag
  3. `mvn clean deploy -Psign -Pregular -Prelease`
  4. Go to https://oss.sonatype.org/
  5. In the "staging repositories", verify the uploaded artifacts
  6. "Close" the uploaded staging repo and resolve all reported errors
  7. Finally "Release" the staging repo
  8. It'll takes a few minutes for the artifact to become available (and a few hours until them make it into the index on https://search.maven.org)
