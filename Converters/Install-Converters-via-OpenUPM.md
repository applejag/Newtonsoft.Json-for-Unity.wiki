> _Unity Package Manager, or UPM for short, is Unity's new solution for managing
> packages so they don't need to be included inside the /Assets folder._
> 
> Have a look at the [Unity Package Manager docs][upm-docs] for more info.

<a href="https://openupm.com/"><img src="images/openupm-icon-and-text.png" alt="OpenUPM icon" align="right" /></a>

OpenUPM is wonderful initiative by [@favoyang][openupm-favoyang]
that takes this one step further by providing a unified registry and
command-line tool for distributing various packages supporting UPM deployment.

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

1. You already have installed Newtonsoft.Json installed to your Unity project.

    You may visit the any of the
    "Getting started > Install Newtonsoft.Json-for-Unity"
    wiki pages to install that beforehand.

2. [![OpenUPM icon](images/openupm-icon-16.png) OpenUPM-CLI][openupm-cli]

## Installing the package (Cloudsmith registry)

> Requires Unity Editor `2018.1` or above, as UPM was first shipped with `2018.1`.

> ✔ This is the recommended solution.

Run the following on the command line:

```sh
openupm --registry https://npm.cloudsmith.io/jillejr/newtonsoft-json-for-unity/ add jillejr.newtonsoft.json-for-unity.converters
```

## Installing the package (OpenUPM registry)

//not yet available

## Updating the package

Updating the UPM package, even if installed via OpenUPM, is identical to the instructions found in the wiki page [Installation via UPM - Updating the package][wiki-Installation-via-UPM#Updating-the-package].

[upm-docs]: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@2.1/manual/index.html
[openupm-cli]: https://openupm.com/docs/getting-started.html#installing-openupm-cli
[openupm-favoyang]: https://github.com/favoyang
[wiki-Installation-via-UPM#Updating-the-package]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Installation-via-UPM#updating-the-package
[converters-version-explanation.png]: images/converters-version-explanation.png
