> _Unity Package Manager, or UPM for short, is Unity's new solution for managing
> packages so they don't need to be included inside the /Assets folder._
> 
> Have a look at the [Unity Package Manager docs][upm-docs] for more info.

<a href="https://openupm.com/"><img src="images/openupm-icon-and-text.png" alt="OpenUPM icon" align="right" /></a>

OpenUPM is wonderful initiative by [@favoyang][openupm-favoyang]
that takes this one step further by providing a unified registry and
command-line tool for distributing various packages supporting UPM deployment.

## Prerequisites

1. Requires Unity Editor `2018.1` or above, as UPM was first shipped with `2018.1`.

2. You already have installed Newtonsoft.Json installed to your Unity project.

    You may visit the any of the
    **"Getting started > Install Newtonsoft.Json-for-Unity"**
    wiki pages to install that beforehand.

3. [![OpenUPM icon](images/openupm-icon-16.png) OpenUPM-CLI][openupm-cli]

## Installing the package (Cloudsmith registry)

Run the following on the command line:

```sh
openupm --registry https://npm.cloudsmith.io/jillejr/newtonsoft-json-for-unity/ add jillejr.newtonsoft.json-for-unity.converters
```

This installs the latest package from <https://cloudsmith.io/~jillejr/repos/newtonsoft-json-for-unity/packages/?q=name%3A%27%5Ejillejr.newtonsoft.json-for-unity.converters%24%27>

## Installing the package (OpenUPM registry)

Run the following on the command line:

```sh
openupm add jillejr.newtonsoft.json-for-unity.converters
```

This installs the latest package from <https://openupm.com/packages/jillejr.newtonsoft.json-for-unity.converters/>

## Updating the package

Updating the UPM package, even if installed via OpenUPM, is identical to the instructions found in the wiki page [Installation via UPM - Updating the package][wiki-Installation-via-UPM#Updating-the-package].

[upm-docs]: https://docs.unity3d.com/Packages/com.unity.package-manager-ui@2.1/manual/index.html
[openupm-cli]: https://openupm.com/docs/getting-started.html#installing-openupm-cli
[openupm-favoyang]: https://github.com/favoyang
[wiki-Installation-via-UPM#Updating-the-package]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Installation-via-UPM#updating-the-package
[converters-version-explanation.png]: images/converters-version-explanation.png
