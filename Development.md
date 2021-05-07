## Build

The following Gradle properties must be set to run `compileJava` and `test`
```
ossrhUsername
ossrhPassword
```

They only need to have the correct values when doing a release, otherwise they can be empty, e.g.
```
./gradlew -PossrhUsername="" -PossrhPassword="" compile
```

## Release

Required Gradle properties
```
ossrhUsername
ossrhPassword
signing.keyId
signing.password
signing.secretKeyRingFile
```

Build, [sign](https://docs.gradle.org/current/userguide/signing_plugin.html) and [upload the artifacts to Sonatype](https://central.sonatype.org/publish/publish-gradle/)
```
TRAVIS_TAG=0.4.0 ./gradlew uploadArchives
```

