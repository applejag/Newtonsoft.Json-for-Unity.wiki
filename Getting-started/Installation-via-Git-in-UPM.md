> _Unity Package Manager, or UPM for short, is Unity's new solution for managing
> packages so they don't need to be included inside the /Assets folder._
> 
> Have a look at the [Unity Package Manager docs][upm-docs] for more info.

This guide shows how to install Newtonsoft.Json-for-Unity using Git via UPM.

## Prerequisites

1. Requires Unity Editor `2018.1` or above, as UPM was first shipped with `2018.1`.

2. Git installed on your machine. See download instructions here:
    <https://git-scm.com/downloads>

## Finding your version

No matter if you're installing or updating, you will be wanting to know which
version you will install beforehand.

1. First go to the list of tags:
    <https://github.com/jilleJr/Newtonsoft.Json-for-Unity/tags>

2. To install to Unity using UPM via Git, you want to find a tag that starts
    with `upm/*`. For example `upm/12.0.301`

## Installing the package

1. First find the version you wish to install as instructed above.

2. Open `<project>/Packages/manifest.json`, add the package in the list of
    dependencies, replacing the tag after the hash sign (`#`) with your version
    of choice.

À la:

```json
{
  "dependencies": {
    "jillejr.newtonsoft.json-for-unity": "https://github.com/jilleJr/Newtonsoft.Json-for-Unity.git#upm/12.0.301",

    /* ... rest of Unity packages ... */
  }
}
```

Done!

## Updating the package

1. First find the version you wish to update to as instructed above.

2. Open `<project>/Packages/manifest.json`, change the version of the package in
    the list of dependencies by changing the value after the hash sign.
    For example, from `#upm/12.0.101` to `#upm/12.0.301`.

3. Then also remove the version lock for the package to force UPM to fetch the
    new version of the package.

Sample changeset:

```diff
@@ Packages/manifest.json @@
{
  "dependencies": {
-    "jillejr.newtonsoft.json-for-unity": "https://github.com/jilleJr/Newtonsoft.Json-for-Unity.git#upm/12.0.101",
+    "jillejr.newtonsoft.json-for-unity": "https://github.com/jilleJr/Newtonsoft.Json-for-Unity.git#upm/12.0.301",

    /* ... rest of Unity packages ... */
  },
  "lock": {
-    "jillejr.newtonsoft.json-for-unity": {
-      "hash": "9b9871e395be2f53e53f830af9ab586ee6e1ee3d",
-      "revision": "upm/12.0.101"
-    }
  }
}
```

[upm-docs]: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@2.1/manual/index.html
[gh-GlitchEnzo/NuGetForUnity]: https://github.com/GlitchEnzo/NuGetForUnity
[gh-jilleJr/Newtonsoft.Json-for-Unity]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity
