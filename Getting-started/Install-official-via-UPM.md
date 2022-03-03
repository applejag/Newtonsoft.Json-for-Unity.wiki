Since late February 2022, Unity's fork of this repo is now well maintained and
has gone from being declared as *"development package, for Unity internal use only"*
over to an officially maintained package!

- [com.unity.nuget.newtonsoft-json@1.0](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@1.0/manual/index.html):\
  ❌ *"This is an internal Unity tool and is not supported."*\
  (based on [Newtonsoft.Json NuGet v12.0.1](https://www.nuget.org/packages/Newtonsoft.Json/12.0.1), hence the package name)

- [com.unity.nuget.newtonsoft-json@2.0](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@2.0/manual/index.html):\
  ❌ *"This is a package intended for internal Unity Development Projects and as such this package is not supported. Use at your own risk."*\
  (based on [jilleJr/Newtonsoft.Json-for-Unity v12.0.101](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/releases/tag/12.0.101))

- [com.unity.nuget.newtonsoft-json@3.0](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.0/manual/index.html):\
  ✅ Fully intended and supported for public use!\
  (based on [jilleJr/Newtonsoft.Json-for-Unity v13.0.102](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/releases/tag/13.0.102))

At the time of writing (2022-03-03), your Unity version either:

- Already has this newer version installed, as some other Unity packages already
  depend on it. Should apply to Unity v2022 and above.

- *or* it is hidden from your Package Manager window.

They do intend on making it publicly visible later, but you can install it
manually by following this guide.

## Prerequisites

1. Requires Unity Editor `2018.1` or above, as UPM was first shipped with `2018.1`.

2. Uninstalling my package, `jillejr.newtonsoft.json-for-unity`, as the two packages cannot coexist.

   It is fine however to keep using the converters package, [`jillejr.newtonsoft.json-for-unity.converters`](https://github.com/jilleJr/Newtonsoft.Json-for-Unity.Converters), if you're already doing so, as Unity does not provide an equivalent package.

## Installing the package (via UPM window)

1. Step 1: Open Package Manager (UPM) window\
   ![step 1](../images/official-upm-1.png)

2. Step 2: Click add package\
   ![step 2](../images/official-upm-2.png)

3. Step 3: Click "Add package by name"\
   ![step 3](../images/official-upm-3.png)

   If you are using an older Unity version you may not have the "Add package by name" option here. In this case, instead follow the guide on installing via `manifest.json` below.

4. Step 4: Enter `com.unity.nuget.newtonsoft-json` as package name, and `3.0.1` as version ([Or find latest version here](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.0/manual/index.html))\
   ![step 4](../images/official-upm-4.png)

5. Done!

## Installing the package (via manifest.json)

Open `<project>/Packages/manifest.json`, then add the
package `com.unity.nuget.newtonsoft-json` in the list of dependencies.

À la:

```json
{
  "dependencies": {
    "com.unity.nuget.newtonsoft-json": "3.0.1",

    // ...
  }
}
```

<sub>`// ...` signals the rest of the packages you have in the manifest.json, such as all the `"com.unity.*"` dependencies</sub>

Version `3.0.1` was the latest at the time of writing (2022-03-03). You can find latest version here: <https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.0/manual/index.html>
