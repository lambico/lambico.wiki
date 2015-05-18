# Introduction #

This document contains notes for the Lambico developers about building and deploying the Lambico artifacts.


# The reference guide #

  1. go to the `lambico-reference-guide` directory;
  1. build the guide typing:
```
mvn clean install
```
  1. you'll find the result starting from the `lambico-reference-guide/target/site/reference` directory, in html and pdf formats.
  1. _(you need ssh access rights on the documentation server for this)_ deploy the reference guide on the documentation server (doc.lambico.org) typing:
```
mvn site:deploy
```