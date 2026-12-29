# Building FluxDown Plus Update 3

## Requirements

- JDK 17
- Python 3
- Apktool 3.0.3
- Android SDK Platform 35 (`android.jar`)
- Android Build Tools providing D8, zipalign with 16 KiB support, and apksigner
- The pinned, original ARM64 FluxDown 0.6.14 APK from [the upstream release](https://github.com/zerx-lab/FluxDown/releases/tag/v0.6.14):
  [FluxDown-0.6.14-android-arm64-v8a.apk](https://github.com/zerx-lab/FluxDown/releases/download/v0.6.14/FluxDown-0.6.14-android-arm64-v8a.apk)

Expected SHA-256:
```
4143f62f324168b49f93e044d3526ef99ff7fa893c99c8f0eeb561205e7f977b
```

This exact binary is an unchanged compiler input obtained from upstream's original release. The corresponding upstream source snapshot is bundled in `upstream/`. The original Rust/Android project can be inspected and built according to its own documentation; the Plus patch pipeline is pinned to the published release's optimized DEX/resource layout. It does not require a prior modified APK or the release signing key.

Run:

```bash
export UPSTREAM_APK=/absolute/path/FluxDown-0.6.14-android-arm64-v8a.apk
export APKTOOL_JAR=/absolute/path/apktool.jar
export ANDROID_JAR=/absolute/path/android-sdk/platforms/android-35/android.jar
export BUILD_TOOLS=/absolute/path/android-sdk/build-tools/35.0.0
./build_update3.sh
```

The script prepares an unsigned intermediate from the official APK, applies the pinned manifest and notice redirects, decodes and patches the navigation/updates bytecode, compiles the Java add-on and modified userspace WireGuard Java backend, bundles filter assets and the directly supplied WireGuard ARM64 library, and aligns the result. The unsigned output is `build/FluxDown-Plus-update3-unsigned.apk`.

To create an installable personal build, set `KEYSTORE` and `KEY_ALIAS` to an Android signing keystore you control. The signer prompts for your password. Never commit signing credentials. Different keys produce incompatible update signatures.

The complete Java code used by this build is in `src/` and `vendor/wireguard/java/`; the exact upstream WireGuard source and native build dependencies are in `vendor/wireguard/`. See vendor documentation for reconstructing the native library from pinned sources instead of using the official Maven binary. The project retains the upstream license and notices.

Filter-engine JVM tests:

```bash
mkdir -p build/test
javac -d build/test src/com/tharan/fluxplus/FilterEngine.java tests/FilterEngineTest.java
java -Xmx512m -cp build/test com.tharan.fluxplus.FilterEngineTest assets/fluxplus/filters/{local,easylist,easyprivacy,adguard-dns}.txt
```

Checksums for the public release are supplied separately in SHA256SUMS.txt. No private key, account credential, or API token is needed to reproduce the unsigned package.
