> _Unity Package Manager, or UPM for short, is Unity's new solution for managing
> packages so they don't need to be included inside the /Assets folder._
>
> Have a look at the [Unity Package Manager docs][upm-docs] for more info.

This guide shows how to install the
[jilleJr/Newtonsoft.Json-for-Unity.Converters][gh-jilleJr/Newtonsoft.Json-for-Unity.Converters]
project via UPM.

The converters project contains lots of converters to be able
to successfully read and write JSON data that uses Unity types, such as
**Vector3, Quaternion, Bounds, LayerMask**, *et.<span></span>al.*

## Versioning format

👀 *Be aware of my crazy versioning scheme!*

**Not using semantic versioning.** As Unity does not support assembly binding
redirects, this repo was forced to have multiple releases one for each version
of Newtonsoft.Json.

As Newtonsoft.Json assemblies only have major version defined
(ex: 12.0.1, 12.0.2, and 12.0.3 all technically have assembly version 12.0.0.0)
then we are able to abuse that and only having to re-publish this package once
for every major Json .NET version.

Therefore, the major version is reserved to mimic the Newtonsoft.Json major
version. As such, we're masking out the major in our versions.

- The first release of Newtonsoft.Json-for-Unity.Converters is `x.1.0`.
- To use together with Newtonsoft.Json 12.0.3, use the UPM version `12.1.0`

## Prerequisites

1. Requires Unity Editor `2018.1` or above, as UPM was first shipped with `2018.1`.

2. You already have installed Newtonsoft.Json installed to your Unity project.

    You may visit the any of the
    "Getting started > Install Newtonsoft.Json-for-Unity"
    wiki pages to install that beforehand.

## Installing the package

### If you already have the jilleJr/Newtonsoft.Json-for-Unity scoped registry configured

> ⚠ This guide **does not** apply if you have installed Newtonsoft.Json via some
> other source, such as the [GlitchEnzo/NuGetForUnity][gh-GlitchEnzo/NuGetForUnity]
> utility.
> 
> This only applies if you have installed the
> `jillejr.newtonsoft.json-for-unity` UPM package.

1. Open the Package Manager UI `Window > Package Manager`

    ![preview of where window button is](https://i.imgur.com/0FvA5W6.png)

2. Make sure you're viewing "All packages" and not just "In Project"

3. Search for `json`

4. Click the "Json .NET Converters of Unity types" package

    ![showing search results][upm-list-search-converters]

5. Click "Install"

    ![install button down at bottom right][upm-install-button]

6. Done!

### If you don't have the jilleJr/Newtonsoft.Json-for-Unity scoped registry configured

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
    "jillejr.newtonsoft.json-for-unity": "12.0.101",
    "jillejr.newtonsoft.json-for-unity.converters": "12.1.0",

    //...
  }
}
```

<sub>`// ...` signals the rest of the packages you have in the manifest.json, such as all the `"com.unity.*"` dependencies</sub>

Done!

## Updating the package

### Updating via the UI

Open the Package Manager UI `Window > Package Manager`

![where to open package manager window][upm-menu-item]

Followed by pressing the "Update to x.x.x" button down at the lower right while
having the `jillejr.newtonsoft.json-for-unity.converters` package selected.

![outdated package in package list][upm-list-outdated-converters]

![update button][upm-update-button]

[upm-docs]: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@2.1/manual/index.html
[gh-GlitchEnzo/NuGetForUnity]: https://github.com/GlitchEnzo/NuGetForUnity
[gh-jilleJr/Newtonsoft.Json-for-Unity.Converters]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity.Converters
[converters-version-explanation.png]: images/converters-version-explanation.png
[upm-list-search-converters]: images/upm-list-search-converters.png
[upm-list-outdated-converters]: images/upm-list-outdated-converters.png
[upm-menu-item]: images/upm-menu-item.png
[upm-update-button]: images/upm-update-button.png
[upm-install-button]: images/upm-install-button.png
