# Welcome to the Newtonsoft.Json-for-Unity wiki!

![Logo](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/blob/master/Doc/icons/logo-with-unity.png)

## ⚠ Deprecation warning

Since late February 2022, **Unity has now published an updated version of their
package**: [`com.unity.nuget.newtonsoft-json@3.0`](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.0/manual/index.html)

Their package has been a fork of my package ever since,
`com.unity.nuget.newtonsoft-json@v2.0.0-preview.1`, but it has not been intended
for public use. But since now that has changed!

v3.0 of their package is still a fork of my package, but now dedicated Unity
employees will maintain and support it instead of me. All future versions of
their package will from now on continue branching off from my package, while my
package remains marked as **deprecated**.

I will not add features nor publish any bug fixes. It is recommended to
transition to Unity's package as soon as possible to ensure you get the latest
patches.

I will **not** remove my package from Cloudsmith. It will remain published until
the end of Cloudsmith or their free open source tier.

## About this repository

Json.NET is a popular high-performance JSON framework for .NET

This repo is a **fork** of [Newtonsoft.Json][jamesnk.newtonsoft.json] containing
custom builds for regular standalone, but more importantly AOT targets such as
all **IL2CPP builds (WebGL, iOS, Android, Windows, Mac OS X)** and portable .NET
**(UWP, WP8)**.

Available for installation with

- [**Unity Package Manager (UPM)**][wiki-Installation-via-UPM]
- [**OpenUPM** ![OpenUPM icon](images/openupm-icon-16.png)][wiki-Installation-via-OpenUPM] `new!`
- ~~UniGet~~ _(coming soon)_
- ~~Unity Asset packages~~ _(coming soon)_
- ~~Unity Asset Store~~ _(coming soon)_

## About this wiki

This Wiki is for this repository, Newtonsoft.Json-for-Unity, and will **not**
contain pages with how-to lists that solely aim at the official
[Newtonsoft.Json by JamesNK][jamesnk.newtonsoft.json].

### What you'll find here

- ✔ Installation guide into your Unity project,
  via [UPM][wiki-Installation-via-UPM],
  [OpenUPM][wiki-Installation-via-OpenUPM],
  ~~UniGet, UnityPackage, and the Assets Store.~~ <sub>_Coming soon<sup>tm</sup>_</sub>

- ✔ How to update the package, via [UPM][wiki-Updating-via-UPM],
  ~~UniGet, UnityPackage, and the Assets Store.~~ <sub>_Coming soon<sup>tm</sup>_</sub>

- ✔ [How to fix various no ahead of time (AOT) errors][wiki-Fix-AOT-compilation-errors]

- 🕓 ~~Guides how to serialize/deserialize Unity objects _(GameObject, Vector3,
  Scenes, et<i></i>.al)_~~ ***//todo***

- 🕓 ~~Using Newtonsoft.Json in your own class library you've imported into Unity.~~
  ***//todo***

- 🕓 ~~Using third party dependencies (DLLs) inside Unity that themselves use
  Newtonsoft.Json.~~ ***//todo***

### What you won't find here

- ❌ Guides and help about how to serialize/deserialize using Newtonsoft.Json
- ❌ What's the difference between the names Newtonsoft.Json and Json.NET?
- ❌ Game development tutorials
- ❌ ~~How to make a fortune with Bitcoins (₿) in 5 easy steps~~ 🤪

To receive info about one of these topics I'm omitting from this wiki, visit one
of the official Json.NET links below:

- [Source repository (github.com/JamesNK/Newtonsoft.Json)](https://github.com/JamesNK/Newtonsoft.Json)
- [Homepage (www.newtonsoft.com/json)](https://www.newtonsoft.com/json)
- [Documentation (www.newtonsoft.com/json/help)](https://www.newtonsoft.com/json/help)
- [Release Notes (github.com/JamesNK/Newtonsoft.Json/releases)](https://github.com/JamesNK/Newtonsoft.Json/releases)
- [Stack Overflow 'Json.NET' tag (stackoverflow.com/questions/tagged/json.net)](https://stackoverflow.com/questions/tagged/json.net)
- [Stack Overflow 'Unity3D' tag (stackoverflow.com/questions/tagged/unity3d)](https://stackoverflow.com/questions/tagged/unity3d)

## Alternative solutions

Unity has now published a **maintained fork** of my repo, and they will continue
to maintain their own fork and keep it up-to-date. The package can be found at
<https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.0/manual/index.html>,
and I've written some installation instructions here that you can refer to until
Unity has their own installation instructions: [Install official UPM package](https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Install-official-via-UPM)

Using `2017.*` or below? Here are some alternative projects that may suffice for
your Unity project:

- **Newtonsoft Json.NET for Unity3D** by SaladLab<br/>
  Delivers up to Newtonsoft.Json 9.0.1<br/>
  [github.com/SaladLab/Json.Net.Unity3D](https://github.com/SaladLab/Json.Net.Unity3D#readme)

- **JSON .NET for Unity** by ParentElement<br/>
  Delivers up to Newtonsoft.Json 8.0.3<br/>
  [parentelement.com/assets/json_net_unity](https://www.parentelement.com/assets/json_net_unity)<br/>
  [assetstore.unity.com/packages/tools/input-management/json-net-for-unity](https://assetstore.unity.com/packages/tools/input-management/json-net-for-unity-11347)

- **Unity.Newtonsoft.Json** by Ashley Davis<br/>
  Delivers up to Newtonsoft.Json 7.0.0<br/>
  ~~[github.com/codecapers/Unity.Newtonsoft.Json](https://github.com/codecapers/Unity.Newtonsoft.Json)~~
  _(archived)_<br/>
  [nuget.org/packages/Unity.Newtonsoft.Json](https://www.nuget.org/packages/Unity.Newtonsoft.Json/)

## But why another solution

SaladLab and ParentElement, among other unmentioned coders,
have done great work in making Json.NET work in Unity. _So why do we need mine?_

Both mentioned projects are discontinued, and outdated by some margin in result.
SaladLab's latest release targets Json.NET 9, and ParentElement's Json.NET 8.
We're at Json.NET 12 now! _(at time of writing)_

Changeset, compared to SaladLabs and ParentElements solutions:

- Json.NET version 12 _(let's see how long I can keep up with James repo)_
- Release available via Unity Package Manager
- Unit testing in Unity Editor
- Unit testing in IL2CPP built platforms _(ex: StandaloneWindows)_

A rework is in this case easier than jumping into SaladLabs project to update it.
Sorry Salad champ.

<sub>_Although, in the future this may also be old stuff too,
with the upcoming new [System.Text.Json][system.text.json]
namespace and need to keep the project up-to-date with Newtonsoft.Json.
But not for now!_</sub>

## Alternative, non-Newtonsoft.Json solutions

I (jilleJr) will wear this project with pride, but not enough to ignore the
other amazing works done by others.

While my repo will live for some time, for future reference here are some good
alternatives _**(that all work in Unity)**_ that I personally recommend if my
solution dips below your expectations:

- `OdinSerializer` [github.com/TeamSirenix/odin-serializer](https://github.com/TeamSirenix/odin-serializer#readme)
- `UTF8Json` [github.com/neuecc/Utf8Json](https://github.com/neuecc/Utf8Json#readme)
- `FastJSON` [assetstore.unity.com/packages/tools/input-management/fastjson-27220](https://assetstore.unity.com/packages/tools/input-management/fastjson-27220)
- `UltimateJson` [assetstore.unity.com/packages/tools/integration/ultimate-json-60845](https://assetstore.unity.com/packages/tools/integration/ultimate-json-60845)
- `SimpleJson` [wiki.unity3d.com/index.php/SimpleJSON](http://wiki.unity3d.com/index.php/SimpleJSON)
- `LitJson` [github.com/Mervill/UnityLitJson](https://github.com/Mervill/UnityLitJson#readme)
- `FullSerializer` [github.com/jacobdufault/fullserializer](https://github.com/jacobdufault/fullserializer#readme)
- `protobuf-net` [github.com/protobuf-net/protobuf-net](https://github.com/protobuf-net/protobuf-net#readme)

Of course I want my project to get better, so please
[create a GitHub issue on jilleJr/Newtonsoft.Json-for-Unity][new-issue]
when you have some troubles or want a new feature.

Happy Json parsing!

[jamesnk.newtonsoft.json]: https://github.com/JamesNK/Newtonsoft.Json#readme
[system.text.json]: https://devblogs.microsoft.com/dotnet/try-the-new-system-text-json-apis/
[new-issue]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/issues/new/choose
[wiki-Fix-AOT-compilation-errors]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Fix-AOT-compilation-errors
[wiki-Installation-via-UPM]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Installation-via-UPM
[wiki-Installation-via-OpenUPM]: https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Installation-via-OpenUPM
[wiki-Updating-via-UPM]:  https://github.com/jilleJr/Newtonsoft.Json-for-Unity/wiki/Installation-via-UPM#Updating-the-package
