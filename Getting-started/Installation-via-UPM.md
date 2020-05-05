> _Unity Package Manager, or UPM for short, is Unity's new solution for managing
> packages so they don't need to be included inside the /Assets folder._
> 
> Have a look at the [Unity Package Manager docs][upm-docs] for more info.

Like many other similar systems (such as NPM, NuGet, Maven), you only reference
the package name (and optionally from which registry to find it). The benefit of
this is that you can safely push your list of package references to your version
control system of choice (git, mercury, TFS), without having to push the entire
list of binaries. Saving a lot of duplicated binaries and annoying updating
procedures in the process.

Have a look at the [Unity Package Manager docs][upm-docs] for more info.

## Prerequisites

1. Requires Unity Editor `2018.1` or above, as UPM was first shipped with `2018.1`.

## Installing the package

Open `<project>/Packages/manifest.json`, add scope for `jillejr`, then add the
package in the list of dependencies.

À la:

```json
{
  "scopedRegistries": [
    {
      "name": "Packages from jillejr",
      "url": "https://npm.cloudsmith.io/jillejr/newtonsoft-json-for-unity/",
      "scopes": ["jillejr"]
    }
  ],
  "dependencies": {
    "jillejr.newtonsoft.json-for-unity": "12.0.201",

    // ...
  }
}
```

<sub>`// ...` signals the rest of the packages you have in the manifest.json, such as all the `"com.unity.*"` dependencies</sub>

## Updating the package

### Updating via the UI

Open the Package Manager UI `Window > Package Manager`

![preview of where window button is](https://i.imgur.com/0FvA5W6.png)

Followed by pressing the update button on the `jillejr.newtonsoft.json-for-unity`
package

![preview of update button](https://i.imgur.com/H6LhK2n.png)

### Updating manually via the manifest file

> _(This is an alternative for updating. Following the guide above will suffice
> if your Package Manager is functional)_

Change the version field. You will have to know the new version beforehand.
You can find the version here: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/releases

Example, with this as old:

```json
{
  "scopedRegistries": [
    {
      "name": "Packages from jillejr",
      "url": "https://npm.cloudsmith.io/jillejr/newtonsoft-json-for-unity/",
      "scopes": ["jillejr"]
    }
  ],
  "dependencies": {
    "jillejr.newtonsoft.json-for-unity": "12.0.101",

    // ...
  }
}
```

New, updated:

```json
{
  "scopedRegistries": [
    {
      "name": "Packages from jillejr",
      "url": "https://npm.cloudsmith.io/jillejr/newtonsoft-json-for-unity/",
      "scopes": ["jillejr"]
    }
  ],
  "dependencies": {
    "jillejr.newtonsoft.json-for-unity": "12.0.201",
                                               ^ change here

    // ...
  }
}
```

<sub>`// ...` signals the rest of the packages you have in the manifest.json, such as all the `"com.unity.*"` dependencies</sub>

[upm-docs]: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@2.1/manual/index.html
