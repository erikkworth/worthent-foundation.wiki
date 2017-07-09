Welcome to the worthent-foundation wiki!

This project provides core utilities for the Worth Enterprises suite of software components.

These utilities are provided with a very minimal set of dependencies on third party components to make it easy for others to adopt without having to pull in and manage a bunch of transient dependencies.  They are designed to be utilized in both client and server projects.  The only runtime dependency is for SLF4j (logging facade).  There are more test dependencies.  It requires Java 8.

The 1.0.0 version of the utilities provides a simple implementation for a finite state machine.  It is documented [here](https://github.com/erikkworth/worthent-foundation/blob/master/doc/state/state.md).

**Download from Maven Central:**
```xml
<dependency>
    <groupId>com.worthent.foundation</groupId>
    <artifactId>worthent-foundation</artifactId>
    <version>1.0.0</version>
</dependency>
```

**Gradle:**
```
compile 'com.worthent.foundation:worthent-foundation:1.0.0'
```

**License:**
[Eclipse Public License - v 1.0](https://github.com/erikkworth/worthent-foundation/blob/master/LICENSE)
