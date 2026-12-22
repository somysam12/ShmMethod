# Host app manifest change for MundoCore vcore (BGMI 4.7.0)

Apply this to the host app (SimpCunt) that uses MundoCore, in the app module's
`src/main/AndroidManifest.xml`. Change nothing else.

1. On the root `<manifest>` element, make sure the tools namespace is declared:

   ```xml
   xmlns:tools="http://schemas.android.com/tools"
   ```

2. On the `<application>` element, add these two attributes:

   ```xml
   android:appComponentFactory="com.mundo.vcore.VCoreComponentFactory"
   tools:replace="android:appComponentFactory"
   ```

   If `<application>` already has a `tools:replace`, add `android:appComponentFactory`
   to its comma-separated list instead of adding a second `tools:replace`.
   If it already has `android:appComponentFactory`, replace the value with the one above.

Why: BGMI and androidx both declare `androidx.core.app.CoreComponentFactory`.
`VCoreComponentFactory` replaces it, delegates to it everywhere, and also creates BGMI's
classes inside the `:vcore` processes. vcore still works without it, only without that backstop.

## Then build

Build MundoCore (from mundocore-v6-vcore-bgmi-4.7.0.zip) and then the host app.
The MundoCore manifest already contains the generated vcore block for
com.pubg.imobile versionCode 21735 (4.7.0). Do not edit that block by hand.

## If the manifest merger fails with a duplicate component

The host app may ship a library that BGMI also ships, for example Firebase, Google Play
services, androidx.work or androidx.room. The merger then reports a conflict on that
class name, e.g. on `android:process` or `android:exported`. Fix it in the MundoCore project, not
in the host manifest:

```
python3 tools/vcore/vcore_gen.py /path/to/Battleground.India_4.7.0.apk \
    --host-merged-manifest <host>/app/build/intermediates/merged_manifests/<variant>/AndroidManifest.xml
```

This leaves out every class the host itself declares. Those then run through the vcore stub
classes in the same process. A single class can also be left out with `--exclude <class>`. Rebuild
MundoCore and the host app afterwards.

## Version rule

vcore only launches directly when BGMI installed inside MundoCore is versionCode 21735 (4.7.0).
Any other installed version launches the normal stub way. After a BGMI update, run
`tools/vcore/vcore_gen.py` on the new APK and rebuild.
