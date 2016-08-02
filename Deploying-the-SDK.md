To deploy the SDK to be used with Maven, the files need to be released to the Central Repository. The POM file is already configured to Sonatype's Open Source repository, but in the event it needs to be recreated, instructions can be found at http://central.sonatype.org/pages/apache-maven.html

Steps taken:

1. Created a ticket with Sonatype

2. Deploy artifact to OSSRH (hidden from the public)

3. Release artifact to the Central Repository (visible to the public)

# Deploying New Versions
For future releases, the artifacts only need to be redeployed and released. We deploy with Apache Maven. To do so via the IntelliJ IDE, open up the _Maven Projects_ sidebar via View -> Tool Windows -> Maven Projects. Under Lifecycles, there will be list of _phases_ that need to be run before deployment.

## Lifecycle Phases
### clean
Removes most files/folders in `target/`

### validate
Inspects the build

### compile