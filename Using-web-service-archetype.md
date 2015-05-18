# Introduction #

The Lambico Web Service Archetype is an archetype for producing a project with REST Web Service. After few seconds you will have a running service, ready for your next developments.

# Running the archetype #

Type the following command:

```
mvn -DarchetypeGroupId=org.lambico -DarchetypeArtifactId=lambico-ws-archetype -DarchetypeVersion=1.0-SNAPSHOT -DarchetypeRepository=https://oss.sonatype.org/content/repositories/snapshots --update-snapshots archetype:generate
```

You will be asked for the parameters of your own project (`groupId`, `artifactId` and `version`).

# Build your project #

Go to the main directory of your new project (the one with the `pom.xml` file).

The first operation You'll have to do is to update the licence header of your file.

Type:

```
mvn license:format
```

You can customize the header with your license updating the `LICENSE_HEADER` file in the main directory of the project.

Then build your project:

```
mvn clean install
```