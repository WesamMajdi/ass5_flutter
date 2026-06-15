# Debug Session: gradle-daemon-crash

Status: OPEN

## Symptom
- Gradle daemon disappears unexpectedly while building `assembleDebug`.
- Crash report points to `android/hs_err_pid5880.log`.

## Initial Hypotheses
- H1: The bundled JBR/Java 21 process crashes because of an incompatible JVM option or Gradle/AGP/JDK combination.
- H2: A native library loaded by Gradle or Android tooling crashes the JVM before Gradle can print a normal stack trace.
- H3: Gradle daemon memory settings or environment-specific JVM state trigger a fatal VM error during Android build startup.
- H4: The crash is caused by corrupted Gradle caches/daemon state rather than the Flutter app code itself.
- H5: A plugin/toolchain mismatch in Android build configuration triggers the daemon crash during task graph execution.

## Evidence To Collect
- `android/hs_err_pid5880.log`
- `C:\Users\HP\.gradle\daemon\8.13\daemon-5880.out.log`
- Android Gradle and wrapper config
- Java/Gradle environment versions

## Next Step
- Inspect the JVM fatal error log and daemon log before making any code changes.

## Evidence Summary
- `hs_err_pid5880.log` confirms native JVM OOM: `Native memory allocation (mmap) failed` and `Out of Memory Error`.
- The daemon was started with `-Xmx8G -XX:MaxMetaspaceSize=4G`, which is excessive for a 15 GB machine during Android builds.
- A verification build using reduced JVM args and `--no-daemon` succeeded.

## Applied Fix
- Reduced Gradle JVM heap/metaspace/code cache in `android/gradle.properties`.
- Limited Gradle workers to `2` to reduce concurrent memory pressure.

## Verification
- `flutter build apk --debug` completed successfully after the configuration change.
