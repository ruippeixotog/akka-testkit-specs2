### 0.5.0 (Dec 6, 2026)

Updated Pekko modules to Pekko 2.0.0, which requires Java 17+ (#370).

### 0.4.1 (Jan 20, 2026)

Improved reported error location in match failures (#311).

### 0.4.0 (Aug 1, 2025)

Updated Scala 3 version of akka-testkit-specs2 to specs2 v5.

### 0.3.5 (Jul 2, 2025)

Fixed incorrectly bumped Scala 3 version, reverting it to Scala 3.3 (LTS).

### 0.3.4 (Jun 26, 2025)

Updated dependency versions.

### 0.3.3 (Mar 10, 2025)

- New features
  - Added support for Pekko

### 0.3.2 (Nov 22, 2022)

Updated dependency versions (specs 4.19.0 + akka 2.6.2) and added support for Scala 3.

### 0.3.1 (Jul 13, 2022)

- New features
  - Akka classic and Akka typed matchers are now published as independent modules which can be used independently (`akka-testkit-specs2` will still work as before).

### 0.3.0 (Jan 12, 2020)

- New features
  - Added support for typed actors;
  - Defined a more stable matcher API stripped of implementation details ([api/package.scala](https://github.com/ruippeixotog/akka-testkit-specs2/blob/a238b863e081d3b37b13c711c0680c1b65754127/src/main/scala/net/ruippeixotog/akka/testkit/specs2/api/package.scala)).

### 0.2.4 (Dec 14, 2019)

Updated dependency versions (specs2 4.8.1 + akka 2.6.1) and added support for Scala 2.13.

### 0.2.3 (Nov 2, 2017)

Updated dependency versions (specs2 4.0.1 + akka 2.5.6).

### 0.2.2 (Oct 12, 2017)

Updated dependency versions (specs2 3.9.5 + akka 2.5.6).

### 0.2.1 (Feb 1, 2017)

Updated dependency versions (specs2 3.8.7 + akka 2.4.16).

### 0.2.0 (Nov 3, 2016)

- New features
  - Support for `receive.allOf(...).afterOthers`;
  - Support for Scala 2.12.0.

### 0.1.0 (Oct 23, 2016)

First version.
