To deploy the SDK to be used with Maven, the files need to be released to the Central Repository. The POM file is already configured to Sonatype's Open Source repository, but in the event it needs to be recreated, instructions can be found at http://central.sonatype.org/pages/apache-maven.html

Steps taken:

1. Created a ticket with Sonatype

2. Deploy artifact to OSSRH (hidden from the public)

3. Release artifact to the Central Repository (visible to the public)

# Publishing New Versions of the Code
For future releases, the artifacts only need to be redeployed and released. We deploy with Apache Maven. To do so via the IntelliJ IDE, open up the _Maven Projects_ sidebar via View -> Tool Windows -> Maven Projects. Under Lifecycles, there will be list of _phases_ that need to be run before deployment.

## Lifecycle Phases
### clean
Removes most files/folders in `target/`.

### validate
Inspects the build.

### compile
Creates `.class` files out of the code.

### test
Runs any tests on our code from `src/test/java` if there are any.

### package
Generates `.jar`, `javadoc.jar`, and `sources.jar` files along with other necessary files.

### verify
Signs the artifacts with an OpenPGP key. This requires the installation of [The GNU Privacy Guard](https://www.gnupg.org/) and will ask for a passphrase to unlock your secret key. Our public key should be published on http://keyserver.ubuntu.com/, a hosting service for public keys. Key IDs are always the last 16 bytes of the public key.

### install
Installs our packaged artifacts to a set local repository on the machine.

### site
Generates reports based on specified attributes in `pom.xml`.

### deploy
Deploys the artifact to OSSRH by creating a staging repository, and upon success closes the staging repository and by default will release the artifacts to the Central Repository. It may take up to two hours for project to appear upon search.